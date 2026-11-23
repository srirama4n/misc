# Fargo Latency Optimizations

How to cut per-turn latency in the Fargo multi-agent banking assistant: Supervisor plus sub-agents (Accounts, Cards, Money Movement, Transfer to Human, Money Intelligence, Transactions, Rates-Fees-Limits).

> **Today:** each turn makes at least 4 sequential LLM calls (Supervisor routing, then three per sub-agent: choose tool, extract tool response, convert to ChatServiceResponse), plus one more per extra tool. Every event is its own Redis round trip.
>
> **Target:** 0 LLM calls on the fast path, 2 on the standard path, 2 on the complex path however many tools it uses. One Redis read and one Redis write per turn.

*Latency ranges in this document are typical figures for these techniques, not Fargo measurements. Tool names and utterances are examples.*

---

## Part 1: All optimizations at a glance

### 1. Routing (Supervisor)
1. **Lean Supervisor LLM call:** Flash-tier model, output limited to an enum of agent names, prompt caching. Measure this before building anything else.
2. **Routing cascade:** L0 rules → L1 encoder classifier → optional System One → L3 LLM fallback.
3. **L0 rules:** button payloads, deep links, hard triggers such as "talk to a person". Sticky routing keeps a user who is mid-flow with the same agent.
4. **L1 classifier:** SetFit now, a fine-tuned BERT/DeBERTa later. Multi-label head, out-of-scope class, calibrated confidence.
5. **Context-aware classifier input:** pass the previous turn and the active agent so follow-ups route correctly.
6. **Thresholds by risk:** high bar for Money Movement, recall-first for Transfer to Human. Gate on the margin between the top two scores.
7. **Hand-back:** a sub-agent returns a request that isn't in its scope, and it gets re-routed through the LLM.
8. **Speculative dispatch:** run the classifier and LLM in parallel, start the sub-agent on the classifier's answer, cancel if the LLM disagrees.
9. **Training loop:** feed reviewed LLM routing decisions back into the classifier. Shadow-test each new classifier before it takes live traffic.
10. **Keep System One only if it earns it:** it stays only if it beats the LLM fallback on hard cases at lower latency.

### 2. LLM calls in sub-agents
11. **Merge extraction and conversion** into one structured-output call (`SetModelResponseTool` on ADK 2.3.0). 3 calls → 2.
12. **Envelope in code:** the LLM produces only the content; code or Digital Service builds the ChatServiceResponse envelope.
13. **Projection per tool:** trim raw tool payloads to the needed fields with JSONPath or mappers, which removes the extraction call.
14. **Zero-LLM fast path:** intent → fixed tool → projection → template, using `skip_summarization`.
15. **Tool retrieval:** give the LLM only the 3–5 tools relevant to the intent.
16. **Prompt caching:** static content (system prompt, skills, tools) first, the utterance last.
17. **Model tiering:** Flash-class for tool selection, larger models only for reasoning-heavy agents.
18. **Streaming:** stream the final text so the first words appear quickly.
19. **Tiered paths:** fast (0 LLM calls), standard (2), complex (agent loop).
20. **Monetary values from tool data:** amounts always come from projected tool data, never from text the LLM generates.

### 3. Tool calls
21. **Parallel calls:** async tools, plus a prompt that tells the model to call independent tools together.
22. **Composite tools:** turn call chains that always run together into one tool.
23. **Session lookups:** resolve "my checking" from the cached account and card list, not with a lookup call.
24. **Fixed plans for common intents:** code runs the tool sequence; the LLM doesn't choose each step.
25. **Prefetch:** start the likely reads as soon as the router returns an intent.
26. **No duplicate calls in a turn:** reuse a result for the same tool and arguments.
27. **Plan once, run in code:** for multi-step requests, one LLM call produces a constrained plan and code runs it.
28. **Aggregation layer:** a BFF or GraphQL layer fetches nested data in one request.
29. **Per-tool timeouts and partial answers:** one slow call doesn't hold up the whole response.

### 4. Caching and data
30. **Freshness tiers:** static, slow-changing, fast-changing, authoritative. Never use cache for actions.
31. **Event-driven updates:** Kafka/Flink events from core banking keep the cache current; TTLs are only a backstop.
32. **Per-user customer context:** one record per user, kept by Flink, loaded in the same Redis read as the session.
33. **Customer context in the prompt:** a compact summary so read-only agents can answer without calling tools.
34. **Shared-answer cache:** whole responses for non-personal questions (fees, limits, FAQs).
35. **Refresh after the user's own actions:** update the cache from the write's response so the user sees their change immediately.
36. **Safeguards:** "as of" timestamps, fall back to the tool on a miss, encryption, per-user key scoping, retention rules.

### 5. Redis and session state
37. **One read and one write per turn:** load at the start of the turn, commit once at the end.
38. **CAS Lua script:** version check, writes, version bump and TTL refresh in one atomic round trip.
39. **Buffered ADK session service:** a custom `BaseSessionService` keeps `append_event` writes in memory and flushes once per turn.
40. **Checkpoint after side-effect tools:** write right after a money-movement tool returns, and pass idempotency keys.
41. **Append-only event storage:** events in a hash or stream; compact before writing.
42. **Conflict rule:** decide whether concurrent turns are rejected, re-merged or queued.

### 6. Infrastructure
43. **Connection reuse:** keep-alive and HTTP/2 for backend APIs and Redis.
44. **Co-location:** agents, Redis and the APIs in the same region or zone.
45. **Per-turn auth and permissions cache:** check once per turn, not on every tool call.

### 7. Measurement
46. **Per-turn traces:** LLM calls, tool calls, Redis round trips, and which path each turn took.
47. **Routing metrics:** share of traffic per layer, accuracy per agent, misroute and hand-back rate.
48. **Latency:** p50/p95 end to end and by stage. Find out first whether routing or the sub-agents dominate.
49. **Cache metrics:** hit rate, freshness lag, CAS conflict rate.

### 8. Context assembly (how the LLM knows the conversation)
50. **Rebuild the prompt from the in-memory session:** no Redis reads in the middle of a turn.
51. **Fixed prompt layout:** cached prefix, then per-user context, then per-turn content.
52. **Choose call 2's context:** the same agent with full context (default), or a lean formatter with `include_contents='none'`.
53. **ADK wiring:** state placeholders in instructions, `InstructionProvider` / `before_model_callback`, history from `session.events`.

### Suggested order
**1, 11–13, 37–39, 21–22, 32**, then the routing cascade (2–10). The first group is cheap and quick; the cascade is the biggest build.

---

## Part 2: Each optimization explained

### Baseline: today's flow

```mermaid
sequenceDiagram
  participant U as User / app
  participant API as Chat API
  participant SUP as Supervisor
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  participant T as Tools / APIs
  participant R as Redis
  U->>API: utterance
  API->>SUP: via Flink orchestrator
  SUP->>R: read session
  SUP->>LLM: route - utterance + agent list
  LLM-->>SUP: agent = Cards
  SUP->>R: write event
  SUP->>AG: dispatch
  AG->>LLM: call 1 - utterance + all tools + skills
  LLM-->>AG: tool_call
  AG->>R: write event
  loop each extra tool is another LLM turn
    AG->>T: call tool
    T-->>AG: raw payload (large)
    AG->>LLM: tool result, next tool?
    AG->>R: write event
  end
  AG->>LLM: call 2 - extract from raw payload
  AG->>LLM: call 3 - build ChatServiceResponse
  AG->>R: write events
  AG-->>API: ChatServiceResponse
  API-->>U: response
```

The user waits for at least 4 sequential LLM calls before seeing anything. The raw tool payload goes into the prompt twice (extract, then convert), and every event is a separate Redis round trip.

---

### 1. Routing (Supervisor)

#### 1.1 Lean Supervisor LLM call (#1)
Before building a cascade, make the existing routing call as cheap as possible:
- a Flash-tier model
- output limited to an enum of agent names, with no reasoning text
- the system prompt and agent descriptions cached

This needs no new models and often gives a large share of the gain. Measure it first. Also check how much of end-to-end latency is routing versus the sub-agent. If the sub-agent dominates, the cascade saves less than you'd expect.

```mermaid
flowchart LR
  A["Utterance + session"] --> B["Cached prefix: system prompt + agent cards"]
  B --> C["Flash-tier model"]
  C --> D["Constrained output: enum of agent names"]
  D --> E["Supervisor dispatches"]
```

#### 1.2 Routing cascade (#2, #10)
Each layer is slower and more capable than the one before. A request only drops to the next layer when the current one isn't confident. System One (a Jev-style decision model) gets a layer only if benchmarks show it beats the LLM fallback on hard cases at lower latency. Otherwise it's redundant.

```mermaid
flowchart TD
  IN["Utterance + session state"] --> L0{"L0: rules / state match?"}
  L0 -- yes, about 1 ms --> DISP["Dispatch to sub-agent"]
  L0 -- no --> L1{"L1: classifier confident?"}
  L1 -- yes, about 10-30 ms --> DISP
  L1 -- no --> L2{"L2: System One (optional)"}
  L2 -- confident --> DISP
  L2 -- not confident --> L3["L3: lean LLM route"]
  L3 --> DISP
```

#### 1.3 L0 rules (#3)
Deterministic routing for anything that doesn't need understanding:
- **Payloads:** button taps and quick replies already carry the intent.
- **Deep links:** the app entry point names the agent.
- **Sticky routing:** a user who is mid-flow (for example, filling in a transfer in Money Movement) stays with that agent.
- **Hard triggers:** "talk to a person" goes straight to Transfer to Human.

```mermaid
flowchart TD
  A["Incoming turn"] --> B{"Button / quick-reply payload?"}
  B -- yes --> Z["Agent from payload"]
  B -- no --> C{"Deep link?"}
  C -- yes --> Z
  C -- no --> D{"Active flow in session?"}
  D -- yes --> Y["Stay with active agent"]
  D -- no --> E{"Hard trigger e.g. talk to a person?"}
  E -- yes --> X["Transfer to Human"]
  E -- no --> F["Go to L1 classifier"]
```

#### 1.4 L1 classifier (#4, #5)
SetFit and a fine-tuned BERT are the same layer, so pick one, not both. Start with SetFit: it works with 8–64 examples per class. Move to a fully fine-tuned encoder (BERT/DeBERTa) once you have a few thousand real labeled utterances.
- **Multi-label sigmoid head:** detects requests that mix intents ("lock my card and show last transactions").
- **Out-of-scope class:** says "not mine" explicitly instead of making a forced guess.
- **Context-aware input:** the current utterance plus the active agent plus the previous turn, so follow-ups like "what about the other one?" route correctly.

```mermaid
flowchart LR
  U["Current utterance"] --> ENC["Encoder: SetFit, later fine-tuned BERT/DeBERTa"]
  P["Previous turn"] --> ENC
  A["Active agent"] --> ENC
  ENC --> H["Multi-label sigmoid head"]
  H --> S1["Per-agent scores"]
  H --> S2["Out-of-scope score"]
  S1 --> G["Threshold gate"]
  S2 --> G
```

#### 1.5 Thresholds by risk (#6)
One global confidence cutoff is wrong for banking, because a misroute costs different amounts per agent.

```mermaid
flowchart TD
  S["Top agent + score + margin to second"] --> A{"Agent = Money Movement?"}
  A -- yes --> A1{"Score above 0.95 and margin large?"}
  A1 -- yes --> OK["Route directly"]
  A1 -- no --> LLM["Escalate to LLM"]
  A -- no --> B{"Agent = Transfer to Human?"}
  B -- yes --> B1{"Score above 0.5?"}
  B1 -- yes --> OK
  B1 -- no --> LLM
  B -- no --> C{"Score above agent threshold and margin OK?"}
  C -- yes --> OK
  C -- no --> LLM
```

The numbers are illustrative. Calibrate each agent's threshold on held-out data.

#### 1.6 Hand-back (#7)
Once routing skips the Supervisor LLM, a misroute has to be recoverable. A sub-agent that decides a request isn't in its scope returns it instead of answering badly. This reduces the "wrong model selection" risk that ranked highest in the FMEA.

```mermaid
sequenceDiagram
  participant SUP as Supervisor
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  SUP->>AG: dispatch (agent, entities)
  AG->>AG: scope check
  alt in scope
    AG-->>SUP: result
  else out of scope
    AG-->>SUP: hand back with reason
    SUP->>LLM: re-route with full context
    LLM-->>SUP: correct agent
  end
```

#### 1.7 Speculative dispatch (#8)
You get the classifier's latency with the LLM as a safety net. The cost is extra LLM spend on every turn this runs.

```mermaid
sequenceDiagram
  participant SUP as Supervisor
  participant RTR as Router L1
  participant LLM as Tachyon LLM
  participant AG as Sub-agent
  par in parallel
    SUP->>RTR: classify
    RTR-->>SUP: Cards (fast)
    SUP->>AG: start Cards agent now
  and
    SUP->>LLM: route
    LLM-->>SUP: agent decision
  end
  alt LLM agrees
    AG-->>SUP: continue, no delay
  else LLM disagrees
    SUP->>AG: cancel
    SUP->>SUP: dispatch to LLM's choice
  end
```

#### 1.8 Training loop (#9)
The LLM fallback labels the hard cases. After review, those become training data, so the fast layers handle more traffic over time.

```mermaid
flowchart LR
  A["L3 LLM routing decisions"] --> B["Log with utterance + context"]
  B --> C["Human review sample"]
  C --> D["Labeled dataset"]
  D --> E["Retrain L1"]
  E --> F["Shadow mode: predict, do not route"]
  F --> G{"Beats current on accuracy and calibration?"}
  G -- yes --> H["Promote to live"]
  G -- no --> D
```

---

### 2. LLM calls in sub-agents

#### 2.1 Merge extraction and conversion (#11)
Extraction and conversion are both formatting. Have the LLM read the tool response and emit the final content schema in a single call. In ADK this is the turn that already happens after the tool returns. On 2.3.0, use the `SetModelResponseTool` path rather than native `output_schema`.

```mermaid
flowchart LR
  subgraph Before
    B1["Call 1: pick tool"] --> B2["Tool"] --> B3["Call 2: extract"] --> B4["Call 3: convert"]
  end
  subgraph After
    A1["Call 1: pick tool"] --> A2["Tool + projection"] --> A3["Call 2: DTO to content schema"]
  end
```

#### 2.2 Envelope in code (#12)
The LLM produces only the content: message text, key facts, which follow-ups to suggest. Code (or Digital Service) builds the ChatServiceResponse envelope: card types, buttons, disclaimers, metadata. Small schemas are faster and fail less, and compliance text stays deterministic.

```mermaid
flowchart LR
  L["LLM: small content schema"] --> C["Envelope builder in code / Digital Service"]
  D["Projected DTO: amounts, IDs"] --> C
  T["Templates: disclaimers, buttons"] --> C
  C --> R["ChatServiceResponse"]
```

#### 2.3 Projection per tool (#13)
Tools follow OpenAPI specs, so their responses are already structured. Map each one to a small DTO with JSONPath or a mapper class. This removes the extraction call. Any later LLM step reads about 200 tokens instead of 5,000, which also reduces hallucinated numbers.

```mermaid
flowchart LR
  A["Raw tool payload, about 5k tokens"] --> B["Per-tool projection: JSONPath / mapper"]
  B --> C["DTO, about 200 tokens"]
  C --> D["Template or LLM call 2"]
  C --> E["Session history (DTO only)"]
```

#### 2.4 Zero-LLM fast path (#14)
For common, high-confidence intents ("balance?", "lock my card", "last 5 transactions"), the router already knows the intent and entities. In ADK, `tool_context.actions.skip_summarization = True` ends the turn after the tool returns. Templates need tests for empty data, multiple accounts and errors.

```mermaid
sequenceDiagram
  participant U as User / app
  participant API as Chat API
  participant SUP as Supervisor
  participant AG as Sub-agent
  participant T as Tools / APIs
  participant DS as Digital Service
  participant R as Redis
  SUP->>AG: intent = balance, account = checking
  AG->>AG: resolve my checking from context
  alt value fresh in customer context
    AG->>AG: read balance from context
  else missing or older than limit
    AG->>T: get_balance (fixed tool)
    T-->>AG: payload
    AG->>AG: project to needed fields
  end
  AG->>AG: fill template (skip_summarization)
  AG->>DS: content + view type
  DS-->>API: ChatServiceResponse built in code
  API-->>U: answer with as-of time
  AG->>R: 1 CAS commit (Lua)
```

#### 2.5 Tool retrieval (#15)
Give the LLM only the 3–5 tools relevant to the routed intent, not the agent's whole catalog. That means fewer tokens and better tool selection.

```mermaid
flowchart LR
  I["Routed intent: card_limits"] --> R["Tool index: intent to tools map or embedding search"]
  R --> S["Top 3-5 tools"]
  S --> P["Call 1 prompt"]
  X["Full tool catalog, 30+ tools"] -.-> R
```

#### 2.6 Prompt caching (#16)
Stable content goes first so the cache serves it. Content that changes per user or per turn goes last.

```mermaid
flowchart TD
  A["System instruction + persona"] --> B["Skills"]
  B --> C["Tool definitions"]
  C --> D["Customer context summary"]
  D --> E["Compacted history"]
  E --> F["Routing output + utterance"]
  A -.- K["Cached prefix"]
  C -.- K
  D -.- L["Per user"]
  F -.- M["Per turn"]
```

#### 2.7 Model tiering (#17)
```mermaid
flowchart LR
  A{"Task type"} -- tool choice / arg filling --> B["Flash-class model"]
  A -- response from DTO --> B
  A -- multi-step reasoning, Money Intelligence --> C["Larger model"]
  A -- routing fallback --> B
```

#### 2.8 Streaming (#18)
Stream the final content to the client so users see the first words within a few hundred milliseconds. Perceived latency matters as much as total latency. The envelope can be sent first and filled in by the streamed text.

```mermaid
sequenceDiagram
  participant LLM as Tachyon LLM
  participant AG as Sub-agent
  participant API as Chat API
  participant U as User / app
  AG->>API: envelope skeleton (card type, buttons)
  API-->>U: render skeleton
  loop tokens
    LLM-->>AG: text chunk
    AG-->>API: chunk
    API-->>U: append text
  end
```

#### 2.9 Tiered paths (#19)
```mermaid
flowchart TD
  R["Routed request"] --> Q{"High-confidence common intent with entities resolved?"}
  Q -- yes --> F["Fast path: 0 LLM calls"]
  Q -- no --> M{"Multi-step analysis?"}
  M -- no --> S["Standard path: 2 LLM calls"]
  M -- yes --> C["Complex path: plan + narrative, 2 LLM calls"]
  F --> E["Envelope in code"]
  S --> E
  C --> E
```

#### 2.10 Monetary values from tool data (#20)
The LLM can write "Your balance is {balance}", but the number itself is inserted from the DTO in code. Even if the LLM writes a wrong figure, it's replaced or flagged by a check against the DTO.

```mermaid
flowchart LR
  D["DTO: balance = 2,340.17"] --> V["Validator / slot filler"]
  L["LLM text with balance slot"] --> V
  V --> O["Final text with amount from DTO"]
```

---

### 3. Tool calls

The expensive part of multiple tool calls is mostly the LLM round trips between them, not the tools. The goal is fewer sequential steps.

#### 3.1 Parallel calls (#21)
Make tools `async` so ADK runs them concurrently when the model returns several function calls in one response. Tell the model in the prompt to call independent tools together.

```mermaid
sequenceDiagram
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  participant T as Tools / APIs
  AG->>LLM: call 1
  LLM-->>AG: tool_calls get_balance + get_pending
  par concurrent
    AG->>T: get_balance
    T-->>AG: balance
  and
    AG->>T: get_pending
    T-->>AG: pending
  end
```

#### 3.2 Composite tools (#22)
Find chains in your traces that always run together (for example `get_accounts` → `get_transactions`) and make each chain one tool that calls the backend in code. Each chain replaced saves one LLM round trip.

```mermaid
flowchart LR
  subgraph Before
    B1["LLM"] --> B2["get_card"] --> B3["LLM"] --> B4["get_card_limits"] --> B5["LLM"]
  end
  subgraph After
    A1["LLM"] --> A2["get_card_details: both calls in code"] --> A3["LLM"]
  end
```

#### 3.3 Session lookups (#23)
Many chains exist only to find an ID. Put the user's account and card list into the session once, and resolve references from there.

```mermaid
flowchart LR
  U["my checking"] --> R{"Resolve from customer context"}
  R -- found --> ID["account_id ...1234"]
  R -- ambiguous --> Q["Ask: which checking account?"]
  ID --> T["Tool that does the work"]
```

#### 3.4 Fixed plans for common intents (#24)
```mermaid
flowchart LR
  I["intent = recent_txns, card = credit"] --> P["Plan registry"]
  P --> S1["get_card_account"]
  P --> S2["get_transactions last 10"]
  S1 --> J["Join + project in code"]
  S2 --> J
  J --> T["Template"]
```

#### 3.5 Prefetch (#25)
Start the likely reads as soon as the router returns an intent, in parallel with the sub-agent's first LLM call. If the LLM asks for that tool, the result is already there. If not, you've spent one cheap read call.

```mermaid
sequenceDiagram
  participant SUP as Supervisor
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  participant T as Tools / APIs
  SUP->>AG: intent = account_overview
  par start together
    AG->>LLM: call 1
  and
    AG->>T: prefetch balances + recent txns
  end
  LLM-->>AG: tool_call get_balances
  AG->>AG: prefetch hit, no wait
```

#### 3.6 No duplicate calls in a turn (#26)
```mermaid
flowchart LR
  C["Tool call: name + args"] --> K{"In per-turn result map?"}
  K -- yes --> H["Reuse result"]
  K -- no --> T["Call tool"] --> S["Store in map"] --> H
```

#### 3.7 Plan once, run in code (#27)
For Money Intelligence-style questions, the LLM writes one plan in a constrained format (not free-form code, for security). Code validates and runs it, and the LLM writes the narrative from the aggregates. That's two LLM calls however many tools the plan uses, and raw data never enters the prompt.

```mermaid
sequenceDiagram
  participant SUP as Supervisor
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  participant T as Tools / APIs
  SUP->>AG: why did my spending go up?
  AG->>LLM: plan in constrained format
  LLM-->>AG: fetch A and B, filter, aggregate
  AG->>AG: validate plan - allowed tools only
  par run in code
    AG->>T: transactions, last 3 months
  and
    AG->>T: subscriptions
  end
  AG->>AG: filter + aggregate in code
  AG->>LLM: narrative from aggregates
  LLM-->>AG: insight content
```

#### 3.8 Aggregation layer (#28)
A backend-for-frontend or GraphQL layer fetches nested data in one request. It complements composite tools: it reduces backend calls, while composite tools reduce LLM steps.

```mermaid
flowchart LR
  AG["Sub-agent tool"] --> BFF["BFF / GraphQL"]
  BFF --> A["Accounts API"]
  BFF --> B["Transactions API"]
  BFF --> C["Cards API"]
  BFF --> AG2["One nested response"]
```

#### 3.9 Per-tool timeouts and partial answers (#29)
```mermaid
flowchart TD
  P["Parallel tool calls"] --> A["get_balance: 120 ms OK"]
  P --> B["get_pending: timeout at 800 ms"]
  A --> R["Answer with balance"]
  B --> N["Note: could not load pending transactions right now"]
  N --> R
```

---

### 4. Caching and data

#### 4.1 Freshness tiers (#30)
The rule that makes caching safe in banking: **cached data can answer questions; actions are always checked against the live system.**

| Tier | Examples | Cache policy |
|---|---|---|
| Static | Rates, fees, limits, product terms, FAQs | Long TTL (hours) or refresh when published |
| Slow-changing | Account list, card list, payees, profile | Refresh when an event says it changed |
| Fast-changing | Balances, recent and pending transactions, card status | Refreshed by events, shown with an "as of" time |
| Authoritative | Funds check before transfer, card lock/unlock, any write | Never cached |

```mermaid
flowchart TD
  Q{"Read or action?"} -- read --> C{"Cached and fresh enough for its tier?"}
  C -- yes --> A["Answer from cache with as-of time"]
  C -- no --> T["Live tool call, then backfill cache"]
  Q -- action --> L["Always live system"]
```

#### 4.2 Event-driven updates and per-user customer context (#31, #32)
Kafka and Flink keep one record per user in Redis: accounts with balances, the last N transactions, cards and their status, upcoming payments, payees. It's loaded in the same Redis read as the session. TTLs are only a backstop.

```mermaid
sequenceDiagram
  participant CB as Core banking
  participant K as Kafka
  participant F as Flink
  participant R as Redis
  participant AG as Sub-agent
  participant T as Tools / APIs
  CB->>K: transaction posted, balance changed
  K->>F: consume
  F->>F: update per-user customer context
  F->>R: HSET ctx-user + refresh TTL
  Note over CB,R: Later, the user asks a question
  AG->>R: 1 read - session + ctx
  alt ctx fresh
    AG->>AG: answer from ctx, show as-of time
  else missing or too old
    AG->>T: tool call
    T-->>AG: payload
    AG->>R: backfill ctx
  end
```

#### 4.3 Customer context in the prompt (#33)
For read-only agents (Accounts, Transactions, Money Intelligence), put a compact summary of the record in the prompt, after the cached prefix. The LLM can often answer in one call without picking a tool. Keep it small, since it costs prompt tokens.

```mermaid
flowchart LR
  R["Redis customer context"] --> S["Compact summary builder"]
  S --> P["Prompt: after cached prefix"]
  P --> L["LLM answers directly, no tool call"]
```

#### 4.4 Shared-answer cache (#34)
Questions like "What's the wire transfer fee?" have the same answer for everyone. Cache the final response, keyed by intent or by semantic similarity of the question. Never do this for answers that depend on the user's own data.

```mermaid
flowchart TD
  Q["Question"] --> P{"Personal data needed?"}
  P -- yes --> AG["Normal agent path"]
  P -- no --> C{"Hit in answer cache: intent or semantic match?"}
  C -- yes --> A["Return cached answer"]
  C -- no --> AG2["Agent answers"] --> W["Store in answer cache"]
```

#### 4.5 Refresh after the user's own actions (#35) and safeguards (#36)
After a transfer or card lock, update the cached data right away from the write's own response, so the user immediately sees their change. Safeguards:
- "As of" timestamps on cached answers, and a way to force a refresh.
- Fall back to the tool on a miss or when data is older than its limit.
- Encrypt at rest and in transit, scope keys per user, and apply retention rules agreed with security and compliance.

```mermaid
sequenceDiagram
  participant AG as Sub-agent
  participant T as Tools / APIs
  participant R as Redis
  AG->>T: execute transfer
  T-->>AG: confirmation + new balances
  AG->>R: update ctx from write response
  Note over AG,R: Next question sees the new balance immediately
```

---

### 5. Redis and session state

#### 5.1 One read, one write per turn (#37) with a CAS Lua script (#38)
Load everything at the start of the turn, work in memory, and commit once. A Lua script does the version check, writes, version bump and TTL refresh atomically in one round trip. That's cleaner than WATCH/MULTI, which can need retries under contention.

```mermaid
sequenceDiagram
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  participant T as Tools / APIs
  participant R as Redis
  AG->>R: turn start - 1 Lua read (session, ctx, version v)
  loop each LLM or tool step
    AG->>LLM: LLM step
    AG->>T: tool step
    AG->>AG: buffer append_event in memory
  end
  AG->>R: turn end - Lua commit if version = v
  alt version matches
    R-->>AG: append events, bump v, refresh TTL
  else conflict
    R-->>AG: reject, re-merge or queue
  end
```

#### 5.2 Buffered ADK session service (#39)
ADK calls `append_event` for every event, which is likely where most Redis calls come from. Write a custom `BaseSessionService` that buffers events in memory and flushes once. Put it in the TSDK wrapper so every agent gets it automatically.

```mermaid
flowchart LR
  E1["LLM response event"] --> B["In-memory buffer"]
  E2["Tool call event"] --> B
  E3["Tool result event (DTO)"] --> B
  B --> F["Flush at turn end: 1 CAS Lua write"]
  F --> R["Redis"]
```

#### 5.3 Checkpoint after side-effect tools (#40)
If you only write at the end and the pod dies after a transfer runs, the session never records it, and a retry could run the transfer again. So checkpoint right after side-effect tools, and pass idempotency keys to those APIs.

```mermaid
sequenceDiagram
  participant U as User / app
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  participant T as Tools / APIs
  participant R as Redis
  U->>AG: send 200 dollars to my landlord
  AG->>LLM: extract amount + payee
  LLM-->>AG: arguments
  AG->>AG: resolve payee + account from context
  AG-->>U: confirm - 200, checking to landlord
  U->>AG: approve
  AG->>T: live funds check (never cached)
  T-->>AG: ok
  AG->>T: execute + idempotency key
  T-->>AG: confirmation
  AG->>R: checkpoint now (CAS Lua)
  AG->>AG: update cached balances from response
```

#### 5.4 Append-only event storage (#41)
```mermaid
flowchart LR
  N["New events this turn"] --> C["Compaction if history over budget"]
  C --> S["XADD / HSET new events only"]
  S --> R["Redis stream or hash"]
  X["Full session blob rewrite"] -.avoid.-> R
```

#### 5.5 Conflict rule (#42)
Concurrent turns on one session happen: a double tap, or a background personalized agent and live chat touching the same session. CAS detects the conflict; you still need a rule for what happens next.

```mermaid
flowchart TD
  C["CAS commit fails: version changed"] --> Q{"Turn type"}
  Q -- duplicate tap, same utterance --> D["Reject, return existing result"]
  Q -- independent read-only turn --> M["Re-read, re-merge events, retry once"]
  Q -- background agent vs live chat --> L["Queue behind live turn / per-session lock"]
```

---

### 6. Infrastructure

#### 6.1 Connection reuse, co-location, auth cache (#43, #44, #45)
- Keep connections to backend APIs and Redis open and reused (keep-alive, HTTP/2).
- Run agents, Redis and the APIs in the same region or zone.
- Check auth and entitlements once per turn and reuse the result for every tool call.

```mermaid
flowchart LR
  subgraph Same region / zone
    AG["Sub-agents"] -- pooled HTTP/2 --> API["Backend APIs"]
    AG -- pooled connections --> R["Redis"]
  end
  T["Turn start"] --> P["Auth + entitlements check once"]
  P --> C["Per-turn permissions cache"]
  C --> AG
```

---

### 7. Measurement

#### 7.1 What to track (#46–#49)
| Area | Metrics |
|---|---|
| Per turn | LLM calls, tool calls, Redis round trips, path taken (fast / standard / complex) |
| Routing | Share of traffic per layer, accuracy per agent, misroute rate, hand-back rate |
| Latency | p50/p95 end to end and per stage (routing, LLM, tools, Redis, envelope) |
| Cache | Hit rate, freshness lag, CAS conflict rate |

```mermaid
flowchart LR
  A["Each turn emits trace spans"] --> B["Routing span: layer, agent, confidence"]
  A --> C["LLM spans: model, tokens, latency"]
  A --> D["Tool spans: name, latency, cache hit"]
  A --> E["Redis spans: round trips, CAS result"]
  B --> F["Arize / Overwatch dashboards"]
  C --> F
  D --> F
  E --> F
```

---

### 8. Context assembly: how the LLM knows the conversation

#### 8.1 Rebuild the prompt from the in-memory session (#50)
The LLM keeps no memory between calls. On every call the sub-agent rebuilds the prompt from the session it loaded at the start of the turn:
- **Session events:** conversation history, already compacted.
- **Session state:** active agent, flow status, entities from earlier turns.
- **Customer context:** the per-user record Flink keeps current.
- **Routing output:** intent and entities from the Supervisor, via session state or A2A metadata.

```mermaid
sequenceDiagram
  participant SUP as Supervisor
  participant AG as Sub-agent
  participant LLM as Tachyon LLM
  participant T as Tools / APIs
  participant R as Redis
  AG->>R: turn start - session, state, ctx (1 read)
  SUP->>AG: routing output - intent + entities
  AG->>AG: build prompt - prefix, ctx, history, utterance
  AG->>LLM: call 1 (cached prefix reused)
  LLM-->>AG: tool_calls
  AG->>T: tool call
  T-->>AG: raw payload
  AG->>AG: project, only DTO enters history
  alt same agent, next turn (default)
    AG->>LLM: call 2 - call 1 content + tool call + DTO
  else lean formatter, include_contents = none
    AG->>LLM: call 2 - utterance + DTO + schema only
  end
  LLM-->>AG: content
  AG->>AG: buffer events in memory
  AG->>R: turn end - 1 CAS commit
```

#### 8.2 Fixed prompt layout (#51)
```
┌─ CACHED PREFIX (identical for every user) ─────────────┐
│ System instruction + agent persona                     │
│ Skills                                                 │
│ Tool definitions (only the 3–5 retrieved for intent)   │
├─ PER USER (changes rarely within a session) ───────────┤
│ Customer context summary (accounts, cards, as-of time) │
├─ PER TURN ─────────────────────────────────────────────┤
│ Compacted conversation history (last N turns + summary)│
│ Routing output: intent = card_limits, card = …4417     │
│ Current utterance                                      │
└────────────────────────────────────────────────────────┘
```

Follow-ups like "what about the other card?" work because the history and the card list are both in the prompt. Often the router has already resolved the reference to an ID.

**Rule:** never put changing data (balances, "as of" time) in the cached prefix, or every turn misses the cache.

#### 8.3 Choose call 2's context (#52)
- **Same agent, next turn (ADK default):** sees call 1 content plus the tool call plus the projected DTO. Full context, and the cached prefix is reused.
- **Lean formatter (`include_contents='none'`):** only the utterance, DTO, output schema, preferred name and locale. Faster and cheaper, but it can't refer to earlier turns. Use it for simple factual answers.

```mermaid
flowchart TD
  Q{"Does the answer need earlier turns?"} -- yes --> A["Same agent, next turn: full history + DTO"]
  Q -- no --> B["Lean formatter: utterance + DTO + schema"]
  A --> C["Content schema"]
  B --> C
```

#### 8.4 ADK wiring (#53)
- **State in instructions:** placeholders like `{intent}` or `{user:customer_ctx}` are filled from session state on each call.
- **Dynamic content:** an `InstructionProvider` or `before_model_callback` inserts the context summary and routing output, always in the same position.
- **History:** comes from `session.events`. Compaction keeps call 2 from re-reading the whole conversation.
- **Tool responses:** only the projected DTO is stored, never the raw payload.
- **Write-back:** the tool call, DTO and final content are committed in the single CAS write, so the next turn sees exactly what this turn produced.

```mermaid
flowchart LR
  S["Session state"] --> I["Instruction placeholders"]
  C["Customer context"] --> CB["InstructionProvider / before_model_callback"]
  RO["Routing output"] --> CB
  EV["session.events, compacted"] --> H["History contents"]
  I --> P["LLM request"]
  CB --> P
  H --> P
```
