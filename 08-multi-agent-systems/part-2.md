# 08 · Multi-Agent Systems (Part II): Workflow Patterns and Teams

![Multi-agent workflow patterns](../images/08-multi-agent-part-2.png)

Part I explained **why** and **when** to use more than one agent. Part II is about **how the work flows**: which agents run one after another, which run at the same time, how a role-based team produces a report, and how agents built in **different frameworks** can still work together.

> **Status:** 📘 Concepts learned · theory notes with short code illustrations (no runnable demo folder for this part yet). CrewAI and the A2A SDK change often; check the docs for your installed version.

[← Part I](README.md) · [← All topics](../README.md)

## Contents
1. [The one rule: dependency decides the structure](#1-the-one-rule-dependency-decides-the-structure)
2. [Serial workflow](#2-serial-workflow)
3. [Parallel workflow](#3-parallel-workflow)
4. [Hybrid workflow](#4-hybrid-workflow)
5. [Measuring the patterns, and why parallel is not always faster](#5-measuring-the-patterns-and-why-parallel-is-not-always-faster)
6. [A role-based research team (planner, researcher, analyst, strategist, writer)](#6-a-role-based-research-team-planner-researcher-analyst-strategist-writer)
7. [Agents across frameworks with A2A](#7-agents-across-frameworks-with-a2a)
8. [Wrapping a LangGraph agent as an A2A server](#8-wrapping-a-langgraph-agent-as-an-a2a-server)
9. [Code-first vs workflow-tool multi-agent systems](#9-code-first-vs-workflow-tool-multi-agent-systems)
10. [Common errors in multi-agent code](#10-common-errors-in-multi-agent-code)
11. [Cheat sheet](#11-cheat-sheet)

---

## 1. The one rule: dependency decides the structure

**What it is**
Before choosing a pattern, ask of every pair of tasks: **"Does B need A's output?"**

**How it works**
```mermaid
flowchart TB
    Q{"Does Task B need<br/>Task A's output?"}:::hi
    Q -- "Yes" --> S["Serial: A → B"]:::box
    Q -- "No" --> P["Parallel: A and B together"]:::box
    S --> H["Real systems mix both: Hybrid"]:::box
    P --> H
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Pattern | Shape | Use when |
|---|---|---|
| Serial | A → B → C | Each step needs the previous result |
| Parallel | A + B → C | Steps are independent; a later step combines them |
| Hybrid | (A + B) → C → D | Some steps are independent, later ones depend on them |

**Example**
"Research AI trends in packaged foods, analyse the business impact, write a briefing." Analysis needs research, and the briefing needs the analysis: serial. "Research product innovation **and** supply chain separately" has two independent parts: parallel.

**Where it's used**
CrewAI tasks, LangGraph edges, n8n branches, any orchestration.

**Common mistake**
Making everything serial "to be safe". It works, but it is slower than needed.

**Interview questions**
1. **Q:** What decides serial vs parallel? **A:** Whether one task needs another task's output.
2. **Q:** What is a hybrid workflow? **A:** A mix: independent steps run in parallel, then dependent steps run in order.
3. **Q:** Why not run everything in parallel? **A:** Dependent tasks would start without the input they need.
4. **Q:** Why not run everything serially? **A:** It wastes time when tasks are independent.
5. **Q:** What does the final combining step need? **A:** The outputs of all parallel branches as its context.

**In one line**
Draw the dependencies first; the workflow shape follows.

---

## 2. Serial workflow

**What it is**
Tasks run **one after another**; each later task receives earlier results.

**How it works**
```mermaid
flowchart LR
    R["Researcher<br/>3 recent developments"]:::box --> A["Analyst<br/>business impact"]:::box --> W["Writer<br/>300-word briefing"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
In CrewAI, the order of tasks in a sequential crew sets the order, and `context=[...]` says exactly which earlier outputs a task receives:

```python
from crewai import Agent, Task, Crew, Process

research = Task(description="Find 3 recent AI developments in packaged foods, with sources.",
                expected_output="3 bullets with a source link each", agent=researcher)
analysis = Task(description="Explain the business impact of each development.",
                expected_output="Short analysis per development", agent=analyst,
                context=[research])
briefing = Task(description="Write an executive briefing from the research and analysis.",
                expected_output="About 300 words", agent=writer,
                context=[research, analysis])

crew = Crew(agents=[researcher, analyst, writer],
            tasks=[research, analysis, briefing],
            process=Process.sequential)
result = crew.kickoff()
print(result.raw)
```

**Example**
A content pipeline: trend research → post draft → brand review. The reviewer cannot start before the draft exists.

**Where it's used**
Report generation, content pipelines, any "research, then decide, then write" flow.

**Common mistake**
Not giving the writer the **research** as well as the analysis. Without the sources in its context, the writer may invent details.

**Interview questions**
1. **Q:** What is a serial workflow? **A:** Tasks executed in a fixed order, each using earlier outputs.
2. **Q:** How does a CrewAI task receive earlier outputs? **A:** Through its `context` list (and the sequential order).
3. **Q:** Main advantage? **A:** Simple and predictable, easy to debug.
4. **Q:** Main disadvantage? **A:** Total time is the sum of all steps.
5. **Q:** Why pass both research and analysis to the writer? **A:** So the final text is grounded in the original evidence, not only a summary of it.

**In one line**
Serial: one step's output is the next step's input.

---

## 3. Parallel workflow

**What it is**
Independent tasks run **at the same time**, and a later task waits for all of them.

**How it works**
```mermaid
flowchart LR
    U["Request"]:::box --> P1["Product innovation research<br/>async"]:::box
    U --> P2["Supply chain research<br/>async"]:::box
    P1 --> F["Combined report<br/>context = both"]:::hi
    P2 --> F
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
innovation = Task(description="How is AI used for product innovation in packaged foods?",
                  expected_output="Short briefing with sources", agent=researcher,
                  async_execution=True)
supply = Task(description="How is AI used in packaged-food supply chains?",
              expected_output="Short briefing with sources", agent=researcher,
              async_execution=True)
report = Task(description="Combine both briefings into one executive report.",
              expected_output="About 300 words with recommendations", agent=writer,
              context=[innovation, supply])          # waits for both

crew = Crew(agents=[researcher, writer], tasks=[innovation, supply, report],
            process=Process.sequential)
```
Rules to remember (CrewAI): a task marked `async_execution=True` starts without waiting; a later task that lists it in `context` waits for it; and a crew must **end with at most one asynchronous task**, so finish with a normal (synchronous) combining task.

More on CrewAI parallel tasks: [CrewAI deep dive, section 7](../07-agent-frameworks/crewai.md#7-parallel-tasks).

**Example**
Checking a supplier's price, delivery time and reviews: three independent lookups, then one decision.

**Where it's used**
Research fan-out, multi-source data collection, checking several tools at once.

**Common mistake**
Assuming the work ran in parallel because the code says `async_execution=True`. Measure time or check the logs (next section).

**Interview questions**
1. **Q:** How do you mark a CrewAI task to run in parallel? **A:** `async_execution=True`.
2. **Q:** How does the combining task wait? **A:** It lists the parallel tasks in `context`.
3. **Q:** What validation error appears if a crew ends with several async tasks? **A:** "The crew must end with at most one asynchronous task".
4. **Q:** When is parallel a good idea? **A:** When tasks are independent and each takes meaningful time.
5. **Q:** What extra work does parallel need? **A:** Combining results and handling failure in any branch.

**In one line**
Parallel: independent branches together, then one step that waits for all.

---

## 4. Hybrid workflow

**What it is**
Parallel research first, then serial analysis and writing.

**How it works**
```mermaid
flowchart LR
    U["Request"]:::box --> A["Research: product innovation<br/>async"]:::box
    U --> B["Research: consumer engagement<br/>async"]:::box
    A --> C["Analyst: compare and pick<br/>top opportunities"]:::box
    B --> C
    C --> D["Writer: executive briefing"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
In CrewAI: two tasks with `async_execution=True`, an analysis task with `context=[both]`, and a writing task with `context=[analysis]`.

**Example**
A product team asks: "Where should we use AI first: new products or customer engagement?" Two researchers work at the same time, an analyst compares, a writer recommends.

**Where it's used**
Most real research and planning agents. Pure serial or pure parallel is rare in practice.

**Common mistake**
Giving the final writer only the analysis, then asking it to cite sources it never saw.

**Interview questions**
1. **Q:** Describe a hybrid workflow. **A:** Independent tasks run in parallel; dependent tasks run afterwards in order.
2. **Q:** Why is hybrid common? **A:** Real tasks usually have both independent and dependent parts.
3. **Q:** What is the "join" point? **A:** The first task that needs all parallel outputs.
4. **Q:** How do you express it in LangGraph? **A:** Fan-out edges from one node to several, then edges from all of them into one node.
5. **Q:** What should the final step receive? **A:** Everything it needs to be grounded, including sources.

**In one line**
Fan out where you can, line up where you must.

---

## 5. Measuring the patterns, and why parallel is not always faster

**What it is**
Timing each pattern with `time.perf_counter()` to check the design actually helped.

**How it works**
```python
import time

start = time.perf_counter()
result = crew.kickoff()
elapsed = time.perf_counter() - start
print(f"Took {elapsed:.1f} s")
```
| Why parallel may not be faster | What is happening |
|---|---|
| Rate limits | Two calls at once hit a requests-per-minute or tokens-per-minute limit and wait |
| Same agent, same tool | Both branches compete for one slow search API |
| Short tasks | Coordination overhead is bigger than the time saved |
| Network variation | One slow web search dominates the total |
| Different prompts | Each run has a different amount of text, so timings vary |

```mermaid
flowchart LR
    S["Serial ≈ A + B + C"]:::box
    P["Parallel ≈ max(A, B) + C"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Two web research tasks take 40 s and 35 s. Serially about 75 s plus writing; in parallel about 40 s plus writing, **if** the search API and model allow two calls at once.

**Where it's used**
Performance tuning and cost/latency reports (see [topic 15](../15-metrics-and-roi/README.md)).

**Common mistake**
Comparing one run of each pattern. LLM and web latency vary a lot; compare several runs.

**Interview questions**
1. **Q:** Ideal parallel time? **A:** Roughly the slowest branch plus the combining step.
2. **Q:** Why might parallel be no faster? **A:** Rate limits, shared slow tools, overhead or variation.
3. **Q:** How do you measure fairly? **A:** Several runs per pattern, same inputs, report median.
4. **Q:** Does parallel reduce cost? **A:** Not by itself; the same number of calls happen. It reduces waiting time.
5. **Q:** Which Python timer is suitable? **A:** `time.perf_counter()`.

**In one line**
Parallel saves waiting time only when the branches can truly run together.

---

## 6. A role-based research team (planner, researcher, analyst, strategist, writer)

**What it is**
A common multi-agent design for market research: each agent has one role and a clear input and output.

**How it works**
```mermaid
flowchart LR
    I["Input<br/>company, market, question"]:::box --> PL["Head planner<br/>splits into research questions"]:::hi
    PL --> RS["Research agent<br/>calls search tools (MCP)"]:::box
    RS --> AN["Analyst<br/>competitors, trends, gaps"]:::box
    AN --> ST["Strategist<br/>positioning, pricing, GTM ideas"]:::box
    ST --> WR["Writer<br/>formats the final document"]:::box --> OUT["Report saved<br/>(for example, a Google Doc)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Agent | Input | Output | Tools |
|---|---|---|---|
| Planner | The user's goal | A list of research questions | None |
| Researcher | Research questions | Findings with sources | Web or news search (often through an MCP server) |
| Analyst | Findings | Structured analysis | None or a calculator |
| Strategist | Analysis | Recommendations | None |
| Writer | Everything above | Final report | Document tool |

This can be built in code (CrewAI, LangGraph) or in a workflow tool like n8n, where each agent is an AI Agent node and the research tools come from an MCP Client node (see [topic 09](../09-workflow-automation/README.md) and [topic 10](../10-mcp/README.md)).

**Example**
"Should a small skincare brand launch a men's range in India?" The planner asks about market size, competitors and pricing; the researcher searches; the analyst compares; the strategist suggests a launch plan; the writer produces a two-page brief.

**Where it's used**
Market research, competitor monitoring, go-to-market planning, due diligence.

**Common mistake**
Letting the strategist or writer add facts that the researcher never found. Only the researcher should introduce new facts; later agents should cite them.

**Interview questions**
1. **Q:** Why split research into roles? **A:** Each agent gets a focused prompt and a clear output, which is easier to test and improve.
2. **Q:** Which agent should use search tools? **A:** The researcher; others work from its findings.
3. **Q:** How do you stop later agents from inventing facts? **A:** Instruct them to use only provided findings, and check claims against sources.
4. **Q:** What is the planner's job? **A:** Turning a broad goal into specific, answerable research questions.
5. **Q:** Main cost risk? **A:** Many LLM calls per run; long contexts passed down the chain.

**In one line**
Plan, research, analyse, recommend, write: one role per agent, facts only from the researcher.

---

## 7. Agents across frameworks with A2A

**What it is**
A2A (see the [A2A deep dive](a2a.md)) lets an agent built with **one framework** call an agent built with **another**, because both speak the same protocol.

**How it works**
```mermaid
flowchart LR
    U["User"]:::box --> R["Research agent<br/>(CrewAI, Gemini)"]:::box
    R -->|"1. GET /.well-known/agent-card.json"| C["Agent Card"]:::box
    R -->|"2. SendMessage (JSON-RPC)<br/>research notes"| S["Summarizer agent<br/>(LangGraph, OpenAI)"]:::hi
    S -->|"3. Task COMPLETED<br/>+ artifact: summary"| R
    R --> U
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The research agent does not know or care that the summarizer uses LangGraph. It only needs the summarizer's **Agent Card** (what it can do, where to send messages) and the A2A message format.

**Example**
A company's legal team runs a contract-review agent in one framework; the sales team's proposal agent, built elsewhere, sends it drafts over A2A instead of rebuilding contract review.

**Where it's used**
Teams or vendors sharing agents across frameworks, languages and machines.

**Common mistake**
Using A2A inside one small program where a function call would do. A2A adds network calls, servers and failure points; use it when agents are truly independent services.

**Interview questions**
1. **Q:** Why does A2A enable cross-framework work? **A:** It standardizes discovery and messaging, not the agent's internals.
2. **Q:** What does the client need to know about the remote agent? **A:** Its Agent Card: skills, endpoint and supported features.
3. **Q:** What does the remote agent return? **A:** A task with a status and artifacts (results).
4. **Q:** Does A2A replace LangGraph or CrewAI? **A:** No; frameworks build agents, A2A connects them.
5. **Q:** When is A2A overkill? **A:** When both agents live in the same codebase and process.

**In one line**
A2A lets agents from different frameworks talk as if they were services.

---

## 8. Wrapping a LangGraph agent as an A2A server

**What it is**
The steps to expose any existing agent (here a one-node LangGraph summarizer) through A2A, so other agents can call it.

**How it works**
```mermaid
flowchart TB
    G["1. Build the agent<br/>(LangGraph summarizer graph)"]:::box --> E["2. AgentExecutor<br/>runs the graph, reports task states"]:::hi
    E --> K["3. Agent Card + skill<br/>name, description, URL"]:::box
    K --> H["4. Request handler + task store"]:::box
    H --> RT["5. Routes: agent card + JSON-RPC"]:::box
    RT --> SV["6. Serve with Uvicorn<br/>(for example, port 10001)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The executor is the bridge between A2A and your agent. In outline (class names as in the A2A Python SDK 1.x; check your version):

```python
class SummarizerExecutor(AgentExecutor):
    async def execute(self, context: RequestContext, event_queue: EventQueue):
        text = context.get_user_input()
        # 1. report SUBMITTED, then WORKING
        # 2. run the LangGraph graph
        #       summary = summarizer_graph.invoke({"research_text": text})["summary"]
        # 3. on error: report FAILED with a message, then return
        # 4. send the summary as an artifact (TaskArtifactUpdateEvent)
        # 5. report COMPLETED

    async def cancel(self, context, event_queue):
        raise Exception("Cancellation not supported")
```
Then build an `AgentCard` (name, description, version, interface URL and protocol, skills), a `DefaultRequestHandler` with an `InMemoryTaskStore`, the agent-card and JSON-RPC routes, and run the app with Uvicorn. Test it in two ways:

1. `GET http://127.0.0.1:10001/.well-known/agent-card.json` should return the card.
2. A JSON-RPC `SendMessage` request (with the `A2A-Version` header) should return a task whose state is completed and whose artifact holds the summary.

**Example**
The same summarizer can now be called by a CrewAI research agent, an n8n workflow (HTTP request) or a plain Python script.

**Where it's used**
Turning internal agents into reusable services.

**Common mistake**
Copying an example agent card and forgetting to change the **name, skill and URL**. Clients then discover the wrong skill or call the wrong port.

**Interview questions**
1. **Q:** What does the AgentExecutor do? **A:** Receives A2A requests, runs the agent, and publishes task status and artifacts.
2. **Q:** Which task states does a simple executor report? **A:** Submitted, working, then completed (or failed).
3. **Q:** Where is the Agent Card served? **A:** At `/.well-known/agent-card.json`.
4. **Q:** How is the result returned? **A:** As an artifact attached to the task.
5. **Q:** Two quick checks after starting the server? **A:** Fetch the Agent Card, then send one `SendMessage` request.

**In one line**
Executor runs the agent, card advertises it, routes and Uvicorn serve it.

---

## 9. Code-first vs workflow-tool multi-agent systems

**What it is**
The same multi-agent idea can be built in **code** (CrewAI, LangGraph, AutoGen) or in a **visual workflow tool** (n8n).

**How it works**
| | Code-first (CrewAI, LangGraph) | Workflow tool (n8n) |
|---|---|---|
| Build speed | Slower at first | Fast for integrations |
| Control over loops, state, tests | Highest | Limited to what nodes allow |
| Integrations (Gmail, Sheets, CRM) | You write or install them | Hundreds of ready nodes |
| Version control and code review | Natural (Git) | Export JSON; harder to review |
| Best for | Complex agent logic, custom evals | Business automation around agents |

```mermaid
flowchart LR
    T["Trigger + integrations<br/>(n8n)"]:::box --> A["Agent logic<br/>(code service)"]:::hi --> O["Actions + notifications<br/>(n8n)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A hybrid setup: n8n receives a form submission, calls a Python agent service (built with LangGraph) through an HTTP request, then writes the result to a CRM and posts to Slack.

**Where it's used**
Startups and operations teams often combine both.

**Common mistake**
Forcing complex looping logic into a visual tool, or writing integration plumbing by hand that a workflow tool already provides.

**Interview questions**
1. **Q:** When choose n8n over code? **A:** When the work is mostly integrations and simple agent steps.
2. **Q:** When choose code? **A:** For complex loops, state, testing and custom logic.
3. **Q:** Can they be combined? **A:** Yes, n8n can call a code-based agent through an HTTP API, and vice versa.
4. **Q:** Version control difference? **A:** Code lives naturally in Git; workflow JSON is harder to review.
5. **Q:** Which gives faster integrations? **A:** A workflow tool with ready-made nodes.

**In one line**
Code for the brain, workflow tools for the plumbing.

---

## 10. Common errors in multi-agent code

| Error | Cause | Fix |
|---|---|---|
| `NameError: name 'Process' is not defined` | Used `Process.sequential` without importing it | `from crewai import Process` |
| `NameError: name 'time' is not defined` | Timing code without `import time` | Import at the top of the notebook |
| "The crew must end with at most one asynchronous task" | Last tasks are all `async_execution=True` | End with a synchronous combining task |
| Writer invents sources | Final task's `context` lacks the research | Pass research outputs, ask for citations |
| Parallel run is not faster | Rate limits or a shared slow tool | Measure; pace or use separate resources |
| A2A client finds the wrong skill | Agent Card copied and not updated | Update name, skill and URL |
| Protobuf version warning on import | Library versions slightly out of step | Usually harmless; update packages when convenient |
| API key visible in a notebook | Key typed into a cell | Use `.env` or `getpass`; if shared, the key owner should rotate it |

---

## 11. Cheat sheet

| Concept | Remember |
|---|---|
| Rule | Dependency decides the structure |
| Serial | A → B → C; `context=[previous]` |
| Parallel | `async_execution=True`; combine with a task whose `context` lists them |
| CrewAI async rule | Crew ends with at most one async task |
| Hybrid | (A + B) → C → D |
| Parallel time | ≈ slowest branch + combine (if resources allow) |
| Role-based team | Planner · researcher (tools) · analyst · strategist · writer |
| Facts rule | Only the researcher adds facts; others cite them |
| A2A across frameworks | Agent Card + JSON-RPC; internals do not matter |
| A2A server steps | Graph → executor → card → handler + task store → routes → Uvicorn |
| Code vs n8n | Code for complex logic; n8n for integrations; combine via HTTP |

[← Part I](README.md) · [A2A deep dive](a2a.md) · [← All topics](../README.md)
