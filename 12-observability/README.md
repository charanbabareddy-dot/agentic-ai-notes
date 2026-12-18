# 12 · Observability for AI Agents

![Observability overview](../images/12-observability.png)

When an agent gives a wrong, slow or expensive answer, the final text alone cannot tell you why. **Observability** is the ability to see inside every request: which steps ran, which tools were called, how long each took, what it cost, and where it went wrong.

> **Status:** 📘 Concepts learned · applied in my projects: LangSmith tracing in a LangGraph agent, a run log and an error workflow in an n8n agent. Theory notes with short code illustrations.
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

[← Back to all topics](../README.md)

## Contents
1. [Why agents need observability](#1-why-agents-need-observability)
2. [Metrics vs observability](#2-metrics-vs-observability)
3. [Logs, metrics and traces](#3-logs-metrics-and-traces)
4. [What to observe in an AI agent](#4-what-to-observe-in-an-ai-agent)
5. [Structured event logging](#5-structured-event-logging)
6. [Four capabilities: logging, real-time views, replay, trace visualization](#6-four-capabilities-logging-real-time-views-replay-trace-visualization)
7. [Tracing with LangSmith](#7-tracing-with-langsmith)
8. [Demo walkthrough (theory): event logs in a database, then analysis](#8-demo-walkthrough-theory-event-logs-in-a-database-then-analysis)
9. [Latency percentiles: why the average lies](#9-latency-percentiles-why-the-average-lies)
10. [Same answer, different execution](#10-same-answer-different-execution)
11. [Debugging an agent failure step by step](#11-debugging-an-agent-failure-step-by-step)
12. [Feedback and tracking](#12-feedback-and-tracking)
13. [🔭 Observability at scale](#13--observability-at-scale)
14. [Privacy and safety in logs](#14-privacy-and-safety-in-logs)
15. [Cheat sheet](#15-cheat-sheet)

---

## 1. Why agents need observability

**What it is**
A single user request to an agent can trigger many hidden steps: intent detection, retrieval, several LLM calls, tool calls, retries, a final answer. Observability records those steps so you can explain any result.

**How it works**
```mermaid
flowchart LR
    U["User request"]:::box --> I["Intent"]:::box --> R["Retrieve"]:::box --> L1["LLM plan"]:::box --> T["Tool call"]:::box --> L2["LLM answer"]:::box --> A["Response"]:::box
    O["Observability:<br/>record every step"]:::hi -.-> I
    O -.-> R
    O -.-> T
    O -.-> L2
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A user says "the bot told me my refund was approved, but it wasn't". With only the final reply logged, you cannot tell if the model invented it or a tool returned the wrong status. With a trace, you see the tool returned "pending" and the model misread it.

**Where it's used**
Every production agent, and during development to debug.

**Common mistake**
Logging only the final answer. That is almost useless for debugging multi-step agents.

**Interview questions**
1. **Q:** What is observability for agents? **A:** Recording each step of a request so you can understand and debug behavior.
2. **Q:** Why is the final answer not enough? **A:** Failures happen in hidden steps: retrieval, tools, routing, retries.
3. **Q:** When do you need it? **A:** During development and continuously in production.
4. **Q:** What questions should it answer? **A:** What happened, where it failed, how long it took, what it cost.
5. **Q:** How is an agent different from a normal API here? **A:** It makes decisions and takes variable paths, so you must observe the decisions too.

**In one line**
If you cannot see the steps, you cannot fix the agent.

---

## 2. Metrics vs observability

**What it is**
**Metrics** tell you **that** something changed (success rate fell, latency rose). **Observability** helps you find **why**.

**How it works**
| | Metrics | Observability |
|---|---|---|
| Answers | What happened, overall? | Why did it happen, for this request? |
| Form | Numbers over time | Detailed events and traces |
| Example | "Task success dropped from 92% to 81%" | "Since Tuesday, the order tool times out for one region" |

```mermaid
flowchart LR
    M["Metric alert:<br/>success rate down"]:::box --> O["Observability:<br/>open traces of failures"]:::hi --> C["Root cause found"]:::box --> F["Fix + verify with metrics"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A dashboard shows average cost per conversation doubled. Traces reveal one prompt change made the agent call search twice for every question.

**Where it's used**
Metrics on dashboards and alerts; observability for investigation (see [topic 15](../15-metrics-and-roi/README.md) for business metrics).

**Common mistake**
Building many dashboards but no way to drill down into a single failing request.

**Interview questions**
1. **Q:** Monitoring/metrics vs observability? **A:** Metrics detect that something is wrong; observability explains why.
2. **Q:** Give an agent metric. **A:** Task success rate, p95 latency, cost per conversation, tool error rate.
3. **Q:** What do you open after a metric alert? **A:** Traces and logs of the affected requests.
4. **Q:** Can metrics alone find root causes? **A:** Rarely; they show symptoms.
5. **Q:** How do they work together? **A:** Metrics point to the problem, traces explain it, metrics confirm the fix.

**In one line**
Metrics say something is wrong; observability says why.

---

## 3. Logs, metrics and traces

**What it is**
The three classic signals.

| Signal | What it is | Agent example |
|---|---|---|
| **Log** | A timestamped record of an event | "10:42:03 tool=order_lookup status=timeout order=A17" |
| **Metric** | A number aggregated over time | "Tool timeouts per hour: 14" |
| **Trace** | The full path of one request, as a tree of steps (spans) with timing | Request → retrieve (120 ms) → LLM (2.1 s) → tool (8 s, timeout) → fallback answer |

**How it works**
```mermaid
flowchart TB
    T["Trace: one request (11 s)"]:::hi --> S1["Span: retrieve 0.1 s"]:::box
    T --> S2["Span: LLM plan 2.1 s"]:::box
    T --> S3["Span: order tool 8.0 s ⚠ timeout"]:::box
    T --> S4["Span: LLM answer 0.8 s"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Metrics show p95 latency is 11 seconds. A trace shows 8 of those seconds are one tool. You fix the tool, not the prompt.

**Where it's used**
All production systems; AI tracing tools (LangSmith, Langfuse, Arize Phoenix) and general tools (OpenTelemetry-based platforms) use these signals.

**Common mistake**
Unstructured text logs ("something went wrong") that cannot be searched or counted.

**Interview questions**
1. **Q:** Three observability signals? **A:** Logs, metrics and traces.
2. **Q:** What is a span? **A:** One timed step inside a trace.
3. **Q:** What does a trace show that logs may not? **A:** How steps connect and how long each took within one request.
4. **Q:** Example of an agent metric built from logs? **A:** Tool error rate per hour.
5. **Q:** Why structure logs? **A:** So they can be filtered, counted and joined.

**In one line**
Logs record events, metrics count them, traces connect them.

---

## 4. What to observe in an AI agent

**What it is**
A checklist of what to capture, in five groups.

**How it works**
| Group | Capture |
|---|---|
| 1. User interaction | Request id, session/thread id, input (masked if sensitive), channel, timestamp |
| 2. LLM activity | Model name and version, prompt version, input and output tokens, latency, cost, finish reason |
| 3. Tool activity | Tool name, arguments (masked), result size, status, latency, errors, retries |
| 4. Agent execution | Route or intent chosen, number of steps, loops, guardrail triggers, human approvals, fallbacks |
| 5. Business outcome | Resolved or escalated, user rating, conversion, refund issued |

```mermaid
flowchart LR
    U["User"]:::box --> L["LLM"]:::box --> T["Tools"]:::box --> E["Agent decisions"]:::box --> B["Business outcome"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Without the **prompt version** field, you cannot tell whether yesterday's quality drop came from a prompt change or a model update.

**Where it's used**
Designing the logging for any agent before launch.

**Common mistake**
Not linking business outcomes to traces. You know the agent is "fast and cheap" but not whether it actually solved problems.

**Interview questions**
1. **Q:** Five areas to observe in an agent? **A:** User interaction, LLM activity, tool activity, agent execution, business outcomes.
2. **Q:** Why log the prompt version? **A:** To connect behavior changes to prompt changes.
3. **Q:** What tool details matter? **A:** Name, arguments, status, latency, errors and retries.
4. **Q:** Why log guardrail triggers? **A:** To see attacks, false blocks and policy issues.
5. **Q:** Why link business outcomes? **A:** Technical success does not guarantee the user's problem was solved.

**In one line**
Observe the user, the model, the tools, the decisions and the outcome.

---

## 5. Structured event logging

**What it is**
Logging **events** as structured records (JSON with consistent fields) instead of free text, and logging meaningful steps, not just the final answer.

**How it works**
A useless log:
```text
Agent ran. Something went wrong.
```
A useful log:
```json
{"timestamp": "2026-12-01T10:42:03Z", "request_id": "r-8812", "session_id": "s-31",
 "event": "tool_call", "tool": "order_lookup", "status": "timeout",
 "latency_ms": 8000, "prompt_version": "v3", "model": "gpt-5-mini", "intent": "order_status"}
```
Common agent events:

| Event | Fields |
|---|---|
| `request_received` | request id, user/session, channel |
| `intent_detected` | intent, confidence |
| `retrieval` | query, number of chunks, top score |
| `llm_call` | model, tokens in/out, latency, cost |
| `tool_call` | tool, status, latency, error |
| `guardrail` | rule, action (blocked, warned) |
| `human_approval` | requested, approved/rejected, by whom |
| `response_sent` | outcome (resolved/escalated), total latency, total cost |

```mermaid
flowchart LR
    E["Events with<br/>request_id"]:::box --> S[("Log store")]:::box --> Q["Ask questions:<br/>which intents fail most?<br/>which tool is slowest?"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The **request id** in every event is what lets you stitch one request's events together.

**Example**
With structured events you can answer: "Which intents failed most this week?" and "Which tool has the highest p95 latency?" with a simple query.

**Where it's used**
Any agent, even without a tracing platform. Python's `logging` module with a JSON formatter, or writing events to a database.

**Common mistake**
Logging different field names for the same thing ("latency", "time_ms", "duration") in different places. Pick one schema.

**Interview questions**
1. **Q:** What is structured logging? **A:** Logging events as records with consistent named fields, usually JSON.
2. **Q:** Why include a request id in every event? **A:** To reconstruct everything that happened for one request.
3. **Q:** Name three agent events worth logging. **A:** LLM calls, tool calls, guardrail triggers (also approvals and outcomes).
4. **Q:** What questions can structured logs answer? **A:** Failure rates by intent, slowest tools, cost per request.
5. **Q:** Why a fixed schema? **A:** So events can be queried and aggregated reliably.

**In one line**
Structured events with a request id turn logs into answers.

---

## 6. Four capabilities: logging, real-time views, replay, trace visualization

**What it is**
Four things a good agent observability setup lets you do.

| Capability | What it gives you | Example |
|---|---|---|
| **Logging** | A permanent record of events | Every tool call stored with status |
| **Real-time observability** | Live view of what is happening now | A dashboard shows tool errors rising in the last 10 minutes |
| **Replay** | Re-run or re-read a past conversation step by step | Re-run a failed conversation with the new prompt to confirm the fix |
| **Trace visualization** | A visual tree of one execution with timing | See that the agent looped 4 times between search and planning |

**How it works**
```mermaid
flowchart LR
    LG["Logging"]:::box --> RT["Real-time view"]:::box --> RP["Replay"]:::box --> TV["Trace visualization"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A customer complains about a conversation from last Friday. Replay shows exactly what the agent saw and did, so the fix can be tested against that same conversation.

**Where it's used**
Tracing platforms provide visualization and often replay ("open in playground" style features); you can build simple versions with stored events.

**Common mistake**
Replaying with different tools or data and concluding the bug is fixed. A fair replay uses the same inputs and the same tool results (or mocks of them).

**Interview questions**
1. **Q:** Four core observability capabilities? **A:** Logging, real-time monitoring, replay, trace visualization.
2. **Q:** What is replay useful for? **A:** Reproducing a past failure and testing a fix on it.
3. **Q:** What does trace visualization show? **A:** The step tree of one execution, with timing and inputs/outputs.
4. **Q:** Why real-time views? **A:** To catch incidents while they happen.
5. **Q:** What makes replay fair? **A:** Same inputs and the same tool results.

**In one line**
Record it, watch it live, replay it, and see it as a tree.

---

## 7. Tracing with LangSmith

**What it is**
LangSmith records traces automatically for LangChain and LangGraph, and for any Python function you decorate with `@traceable`. (The evaluation side of LangSmith is in [topic 11](../11-evals/README.md).)

**How it works**
```text
# .env
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your-api-key-here
LANGSMITH_PROJECT=support-agent-dev
```
```python
from langsmith import traceable
from langsmith.wrappers import wrap_openai
from openai import OpenAI

client = wrap_openai(OpenAI())                 # every OpenAI call becomes a traced run

@traceable(name="lookup_order", run_type="tool")
def lookup_order(order_id: str) -> dict:
    return orders_api.get(order_id)           # your own function

@traceable(name="support_agent", tags=["v3"], metadata={"channel": "whatsapp"})
def support_agent(question: str) -> str:
    order = lookup_order("A17")
    reply = client.responses.create(model="gpt-5-mini",
                                    input=f"Order: {order}\nQuestion: {question}")
    return reply.output_text
```
```mermaid
flowchart TB
    T["Trace: support_agent (tags: v3)"]:::hi --> R1["Run: lookup_order (tool)"]:::box
    T --> R2["Run: OpenAI call (llm)<br/>tokens, latency"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
What a trace gives you: the inputs and outputs of every step, timing, token usage, errors, and the ability to filter by tags and metadata.

**Example**
Filter traces by tag `v3` and metadata `channel=whatsapp` to compare WhatsApp conversations before and after a prompt change.

**Where it's used**
LangChain/LangGraph apps and plain Python apps. Similar tools: Langfuse, Arize Phoenix, Weights & Biases Weave.

**Common mistake**
Tracing everything with full personal data in production. Mask sensitive fields and set retention rules.

**Interview questions**
1. **Q:** How do you trace a plain Python function in LangSmith? **A:** Decorate it with `@traceable`.
2. **Q:** How do you trace OpenAI SDK calls? **A:** Wrap the client with `wrap_openai`.
3. **Q:** What are tags and metadata for? **A:** Filtering and grouping traces (version, channel, feature).
4. **Q:** What does a trace record? **A:** Step inputs, outputs, timing, tokens and errors.
5. **Q:** How is tracing enabled? **A:** Environment variables for tracing, API key and project.

**In one line**
Decorate and wrap, then every step shows up as a run in a trace.

---

## 8. Demo walkthrough (theory): event logs in a database, then analysis

**Goal:** show the difference between "no logging" and "structured event logging", then answer real questions from the logs.

```mermaid
flowchart LR
    S["Simulated agent requests<br/>(intents, tools, random failures)"]:::box --> L["Write one event per request<br/>to a cloud database (Firestore)"]:::hi --> D["Load into pandas"]:::box --> Q["Analyse: failures by intent,<br/>tool latency, success rate"]:::box --> C["Charts"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
1. **Set up the database.** Create a Firebase project, generate a service account key file, and keep it **out of the repo** (path in `.env`, file name in `.gitignore`). Connect with `firebase_admin` and get a Firestore client.
2. **Simulate requests.** For many fake requests pick an intent (order status, refund, product question), a tool, a latency and a success or failure.
3. **Log each event** as a document with the same fields every time (request id, intent, tool, status, latency, timestamp).
4. **Load and analyse** with pandas: success rate overall, failures per intent, average and p95 latency per tool.
5. **Visualize** with matplotlib bar charts.

```python
import firebase_admin
from firebase_admin import credentials, firestore

cred = credentials.Certificate(os.getenv("FIREBASE_KEY_PATH"))   # path from .env, file not in Git
firebase_admin.initialize_app(cred)
db = firestore.client()

db.collection("agent_events").add({
    "request_id": "r-1001", "intent": "refund", "tool": "refund_api",
    "status": "failed", "latency_ms": 4200, "timestamp": firestore.SERVER_TIMESTAMP,
})
```
**What you learn:** "which intents fail most?" and "which tool is slowest?" become one-line pandas queries once events are structured. That is observability built from basic parts.

---

## 9. Latency percentiles: why the average lies

**What it is**
**Percentiles** describe latency better than the average. **p50** (median) is the typical request; **p95** means 95% of requests are faster than this value; **p99** shows the worst 1%.

**How it works**
```mermaid
flowchart LR
    A["100 requests"]:::box --> P50["p50 = 1.2 s<br/>typical user"]:::box
    A --> P95["p95 = 6.8 s<br/>1 in 20 users waits this long"]:::hi
    A --> P99["p99 = 14 s<br/>worst cases"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
import numpy as np

latencies = np.array([1.1, 1.2, 0.9, 1.3, 1.0, 1.2, 7.5, 1.1, 1.4, 12.0])
print("average", latencies.mean())                 # pulled up by two slow calls
print("p50", np.percentile(latencies, 50))
print("p95", np.percentile(latencies, 95))
```
Agents often have **long tails**: most requests are fast, but a slow tool or a retry loop makes some very slow.

**Example**
An average of 2.8 s looks acceptable, but p95 is over 9 s. Those slow requests are where users give up.

**Where it's used**
Reliability targets (for example, "p95 under 5 seconds"), alerts and capacity planning.

**Common mistake**
Reporting only the average, which hides the slow tail.

**Interview questions**
1. **Q:** What is p95 latency? **A:** The value below which 95% of request latencies fall.
2. **Q:** Why is average latency misleading? **A:** A few very slow or very fast requests distort it and hide the tail.
3. **Q:** What does p99 show? **A:** The worst 1% of requests.
4. **Q:** Why do agents have long tails? **A:** Variable numbers of steps, slow tools, retries and loops.
5. **Q:** A good latency target format? **A:** A percentile and a limit, such as "p95 under 5 s".

**In one line**
Watch p95 and p99, because users feel the tail.

---

## 10. Same answer, different execution

**What it is**
Two agents can give the **same final answer** with very different costs and risks. Only traces reveal the difference.

**How it works**
| | Agent A | Agent B |
|---|---|---|
| Steps | Plan → 1 tool call → answer | Plan → search → search again → retry after error → planner loop → answer |
| LLM calls | 2 | 7 |
| Latency | 2.5 s | 11 s |
| Cost | Low | About 3 to 4 times higher |
| Final answer | Correct | Correct |

```mermaid
flowchart LR
    subgraph A["Agent A"]
    A1["Plan"]:::box --> A2["Tool"]:::box --> A3["Answer"]:::box
    end
    subgraph B["Agent B"]
    B1["Plan"]:::box --> B2["Search"]:::box --> B3["Search again"]:::hi --> B4["Retry"]:::hi --> B5["Plan again"]:::hi --> B6["Answer"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Questions to ask of Agent B's trace: Why did it search twice? Was the first result empty or ignored? What error caused the retry? Did the loop have a limit?

**Example**
A customer service agent passes all answer-correctness evals, but traces show it calls the knowledge base three times per question because its search tool description is vague.

**Where it's used**
Cost optimization, latency work, agent design reviews.

**Common mistake**
Evaluating only answers (see agent trajectory evals in [topic 11](../11-evals/README.md#12--evaluating-agents-final-answer-single-step-trajectory)).

**Interview questions**
1. **Q:** Can two agents with identical answers differ in quality? **A:** Yes, in cost, latency, risk and robustness.
2. **Q:** What reveals the difference? **A:** Traces of each execution.
3. **Q:** Signs of an inefficient agent? **A:** Repeated tool calls, retries, loops, many LLM calls.
4. **Q:** Typical fix for repeated searches? **A:** Better tool descriptions, better query rewriting, or a step limit.
5. **Q:** Why does this matter at scale? **A:** Small per-request waste multiplies into large cost and latency.

**In one line**
Same answer, different path: the trace shows the real cost.

---

## 11. Debugging an agent failure step by step

**What it is**
A repeatable loop for finding and fixing agent problems: **detect → investigate → fix → verify**.

**How it works**
```mermaid
flowchart LR
    D["Detect<br/>alert, metric, user report"]:::box --> I["Investigate<br/>open trace, find the first wrong step"]:::hi --> F["Fix<br/>prompt, tool, retrieval, guardrail, limit"]:::box --> V["Verify<br/>replay + eval set + metrics"]:::box --> D
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Scenario: an order was cancelled that the user only asked about.**

Possible path in the trace: user asked "Can I cancel order A17 if it is late?" → intent classified as `cancel_order` → `cancel_order` tool called without confirmation → order cancelled.

Investigation questions:
1. Was the **intent** wrong? (The user asked a question, not for an action.)
2. Did the system message say to confirm before cancelling?
3. Did the **tool** allow cancellation without an approval step?
4. Were there earlier similar cases?

Fixes, from strongest to weakest: require **human confirmation** in code for `cancel_order`; separate "ask about cancelling" from "cancel" intents; improve the intent prompt and add these examples to the eval set; alert on unusual cancellation volume.

| Common issue | Where it shows in a trace |
|---|---|
| Wrong tool chosen | Tool span name vs intent |
| Bad tool arguments | Tool input fields |
| Hallucinated answer | LLM output does not match tool result |
| Retrieval miss | Retrieved chunks do not contain the answer |
| Loop | Repeated spans with the same tool and input |
| Slow response | One span dominates the timeline |

**Example**
After adding an approval step, replay the original conversation: the agent now asks "Do you want me to cancel A17?" instead of cancelling.

**Where it's used**
Incident handling and routine quality work.

**Common mistake**
Fixing only the prompt for a risky action. Risky actions need a **code-level** control, because prompts can be ignored or manipulated.

**Interview questions**
1. **Q:** Four steps of the debugging loop? **A:** Detect, investigate, fix, verify.
2. **Q:** What do you look for first in a trace? **A:** The first step where the behavior went wrong.
3. **Q:** Best fix for an unwanted irreversible action? **A:** A code-enforced confirmation or approval step.
4. **Q:** How do you verify a fix? **A:** Replay the failing case, run the eval set, watch metrics.
5. **Q:** How do you stop the same bug returning? **A:** Add the case to the regression dataset.

**In one line**
Find the first wrong step, fix it in the right layer, prove it with replay and evals.

---

## 12. Feedback and tracking

**What it is**
A technically successful response is not always a successful interaction. **Feedback** tells you how users experienced it.

**How it works**
| Type | Examples |
|---|---|
| **Explicit feedback** | Thumbs up/down, star rating, "was this helpful?", written comments |
| **Behavioral feedback** | User rephrases the same question, abandons the chat, asks for a human, copies the answer, completes the purchase |
| **Operational signals** | Errors, timeouts, escalations, retries, cost spikes |

```mermaid
flowchart LR
    P["Production"]:::box --> F["Feedback + traces"]:::hi --> A["Analyse failures"]:::box --> D["New eval cases + fixes"]:::box --> P
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Production is not the end of development: it creates the data for the next development cycle.** Attach feedback to the trace (for example, as feedback on the run in LangSmith) so a thumbs-down leads straight to what happened.

**Example**
Users often ask the same question twice in a row about delivery dates. No error was logged, but the behavior signals the first answer was unclear.

**Where it's used**
Chat products, support bots, internal assistants.

**Common mistake**
Relying only on thumbs up/down. Most users never click; behavioral signals are often more informative.

**Interview questions**
1. **Q:** Three kinds of feedback signals? **A:** Explicit, behavioral and operational.
2. **Q:** Give a behavioral signal of a bad answer. **A:** The user rephrases or asks for a human right after.
3. **Q:** Why attach feedback to traces? **A:** To jump from a complaint to the exact execution.
4. **Q:** How does feedback improve the system? **A:** Failures become eval cases and drive fixes.
5. **Q:** Why is explicit feedback limited? **A:** Few users give it, and it is biased toward strong reactions.

**In one line**
Users tell you how it went, through clicks and through behavior.

---

## 13. 🔭 Observability at scale

**What it is**
With 10 requests a day you can read every trace. With 100,000 you need aggregation, sampling and alerts.

**How it works**
| Need | Practice |
|---|---|
| Aggregated metrics | Success rate, p95 latency, cost per request, tool error rate per service |
| Distributed traces | One trace id carried across services (API → agent service → MCP server) |
| Centralized logs | All services send logs to one searchable place |
| Alerts | Thresholds on key metrics (for example, error rate above 5% for 10 minutes) |
| Dashboards | Per feature, per model, per prompt version |
| Error tracking | Group similar exceptions |
| Sampling | Keep all failures, sample a share of successes |
| Standards | OpenTelemetry for vendor-neutral traces; it also has emerging conventions for generative AI spans |

```mermaid
flowchart LR
    S1["API"]:::box --> C[("Central traces,<br/>logs, metrics")]:::hi
    S2["Agent service"]:::box --> C
    S3["MCP server"]:::box --> C
    C --> AL["Alerts"]:::box
    C --> DB["Dashboards"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A trace id passed from the web API to the agent service and on to an MCP server shows that a slow database behind the MCP server causes the agent's p99 spikes.

**Where it's used**
Production systems with several services or many users.

**Common mistake**
Each service logging separately with its own ids, so one request cannot be followed end to end.

**Interview questions**
1. **Q:** What is distributed tracing? **A:** Following one request across several services with a shared trace id.
2. **Q:** Why sample traces? **A:** To control storage cost while keeping all failures.
3. **Q:** What is OpenTelemetry? **A:** An open standard and tooling for traces, metrics and logs.
4. **Q:** Example of a useful alert? **A:** Tool error rate above a threshold for a set time.
5. **Q:** Why centralize logs? **A:** To search and correlate events from all services in one place.

**In one line**
At scale: aggregate, correlate with trace ids, alert, and sample wisely.

---

## 14. Privacy and safety in logs

**What it is**
Traces contain prompts, documents and tool results, which can include personal and confidential data. Observability must not become a data leak.

**How it works**
| Practice | Why |
|---|---|
| Mask or drop personal data (phone, email, ID numbers) before logging | Logs are read by many people and kept long |
| Never log API keys, passwords or tokens | Logs are a common source of leaked secrets |
| Access control on the tracing platform | Not everyone needs to read raw conversations |
| Retention limits | Delete old traces you do not need |
| Region and compliance rules | Some data must stay in certain countries |

```mermaid
flowchart LR
    E["Raw event"]:::box --> M["Mask PII,<br/>drop secrets"]:::hi --> S[("Log store<br/>access control + retention")]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A trace from a banking bot stored full account numbers. Masking them to the last four digits keeps debugging possible and reduces risk.

**Where it's used**
Every production system with user data. See [topic 16](../16-ai-security/README.md).

**Common mistake**
Logging the full prompt including system instructions that contain secrets. Secrets should never be in prompts in the first place.

**Interview questions**
1. **Q:** Why can traces be risky? **A:** They store raw user inputs, documents and outputs that may contain personal data.
2. **Q:** Two privacy controls for logs? **A:** Masking personal data and retention limits (also access control).
3. **Q:** Should API keys appear in logs? **A:** Never.
4. **Q:** What is data retention? **A:** How long logs are kept before deletion.
5. **Q:** Who should see raw conversations? **A:** Only people who need them, through access control.

**In one line**
Observe the system, not people's secrets.

---

## 15. Cheat sheet

| Concept | Remember |
|---|---|
| Why | Agents take hidden, variable paths; the final answer is not enough |
| Metrics vs observability | What changed vs why it changed |
| Signals | Logs (events) · metrics (numbers) · traces (connected steps with timing) |
| What to observe | User · LLM (model, prompt version, tokens, latency, cost) · tools · decisions · business outcome |
| Structured logs | JSON events, one schema, request id in every event |
| Capabilities | Logging · real-time · replay · trace visualization |
| LangSmith | Env vars + `@traceable` + `wrap_openai`; tags and metadata for filtering |
| Percentiles | Report p50, p95, p99, not just the average |
| Same answer, different path | Traces reveal hidden cost and risk |
| Debug loop | Detect → investigate (first wrong step) → fix (right layer) → verify (replay + evals) |
| Feedback | Explicit · behavioral · operational; attach to traces |
| Scale | Aggregate, trace ids across services, alerts, sampling, OpenTelemetry |
| Privacy | Mask PII, no secrets, access control, retention |

[← Back to all topics](../README.md)
