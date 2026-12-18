# 09 · Workflow Automation with n8n

![Workflow automation overview](../images/09-workflow-automation.png)

How to connect AI agents to real business tools without writing all the plumbing yourself: triggers, nodes, data flow, AI Agent nodes, tools, memory, MCP, human approval, and running workflows safely in production. The examples use **n8n**, a popular workflow automation tool.

> **Status:** 📘 Concepts learned · hands-on project: [AI lead qualification agent in n8n](https://github.com/charanbabareddy-dot/ai-lead-qualification-agent-n8n). n8n adds and renames nodes often; node names here match the n8n docs at the time of writing.

[← Back to all topics](../README.md)

## Contents
1. [What workflow automation is](#1-what-workflow-automation-is)
2. [What n8n is](#2-what-n8n-is)
3. [The n8n mental model: trigger, node, connection](#3-the-n8n-mental-model-trigger-node-connection)
4. [How data flows: items and JSON](#4-how-data-flows-items-and-json)
5. [Expressions: using data from earlier nodes](#5-expressions-using-data-from-earlier-nodes)
6. [Demo walkthrough (theory) 1: a first workflow](#6-demo-walkthrough-theory-1-a-first-workflow)
7. [AI node vs AI Agent](#7-ai-node-vs-ai-agent)
8. [Demo walkthrough (theory) 2: an AI Agent that classifies support messages](#8-demo-walkthrough-theory-2-an-ai-agent-that-classifies-support-messages)
9. [Giving the agent tools](#9-giving-the-agent-tools)
10. [Demo walkthrough (theory) 3: an agent that logs tickets to Google Sheets](#10-demo-walkthrough-theory-3-an-agent-that-logs-tickets-to-google-sheets)
11. [Fixed workflow vs agentic workflow](#11-fixed-workflow-vs-agentic-workflow)
12. [Memory and context in n8n](#12-memory-and-context-in-n8n)
13. [Human in the loop](#13-human-in-the-loop)
14. [MCP in n8n](#14-mcp-in-n8n)
15. [Production: errors, testing, security, hosting, monitoring](#15-production-errors-testing-security-hosting-monitoring)
16. [n8n vs Zapier vs LangChain](#16-n8n-vs-zapier-vs-langchain)
17. [Cheat sheet](#17-cheat-sheet)

---

## 1. What workflow automation is

**What it is**
Turning a repeated manual process ("when X happens, do Y, then Z") into an automatic flow that runs by itself.

**How it works**
```mermaid
flowchart LR
    subgraph Before["Manual"]
    M1["Read form email"]:::box --> M2["Copy to sheet"]:::box --> M3["Reply to customer"]:::box --> M4["Tell the team"]:::box
    end
    subgraph After["Automated"]
    A1["Form submitted<br/>(trigger)"]:::hi --> A2["Add row to sheet"]:::box --> A3["Send reply"]:::box --> A4["Post to Slack"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Every new website lead is added to a CRM, scored, and the sales team is notified, without anyone copying data.

**Where it's used**
Sales, support, marketing, HR, finance operations: anywhere the same steps repeat.

**Common mistake**
Automating a broken process. If the manual process is unclear, the automation will be fast and wrong.

**Interview questions**
1. **Q:** What is workflow automation? **A:** Running a repeatable business process automatically, triggered by an event or schedule.
2. **Q:** What are its main benefits? **A:** Fewer manual errors, faster response, consistent steps and saved time.
3. **Q:** What starts an automated workflow? **A:** A trigger: an event, a schedule, a webhook or a manual click.
4. **Q:** Where does AI fit? **A:** In steps that need judgment: classifying, extracting, drafting, deciding.
5. **Q:** What should you do before automating? **A:** Map and simplify the manual process.

**In one line**
Automation does the repeated steps; people handle the exceptions.

---

## 2. What n8n is

**What it is**
A **visual workflow automation tool**. You build workflows by connecting nodes on a canvas. It has hundreds of integrations, AI nodes built on LangChain, and you can self-host it or use n8n's cloud. Its licence is "fair-code" (source-available, with conditions for commercial resale), not a standard open-source licence.

**How it works**
```mermaid
flowchart LR
    T["Trigger"]:::box --> N1["Node"]:::box --> N2["AI Agent"]:::hi --> N3["Node"]:::box --> O["Output / action"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Running it locally (one common way, with Node.js installed):

```bash
npx n8n            # or: npm install -g n8n  then  n8n
# open http://localhost:5678
```

**Example**
A small business runs n8n on a cheap server: website forms, WhatsApp messages and email all flow through it to a CRM, with an AI step to qualify leads.

**Where it's used**
Operations teams, agencies, startups, and AI engineers who need integrations fast. In a typical stack, n8n sits in the **orchestration layer** (see [topic 03](../03-genai-tech-stack/README.md)).

**Common mistake**
Treating n8n as only "Zapier with a different logo". It supports code nodes, branching, loops, sub-workflows, AI agents and self-hosting.

**Interview questions**
1. **Q:** What is n8n? **A:** A visual workflow automation tool with integrations and AI agent nodes, self-hostable or cloud.
2. **Q:** Why self-host n8n? **A:** Data control, cost, and access to internal systems.
3. **Q:** What is n8n's default local URL? **A:** `http://localhost:5678`.
4. **Q:** Can n8n run custom code? **A:** Yes, with Code nodes (JavaScript or Python).
5. **Q:** Where does n8n sit in an AI stack? **A:** Orchestration and integration around the model.

**In one line**
n8n connects apps and AI with a visual canvas you can host yourself.

---

## 3. The n8n mental model: trigger, node, connection

**What it is**
Every workflow has three building blocks.

| Block | Meaning | Examples |
|---|---|---|
| **Trigger** | What starts the workflow | Manual Trigger, Schedule Trigger, Webhook, Chat Trigger, Gmail trigger |
| **Node** | One step that does something | Edit Fields (Set), HTTP Request, IF, Google Sheets, AI Agent, Code |
| **Connection** | The line that passes data to the next node | Output of one node → input of the next |

**How it works**
```mermaid
flowchart LR
    T["Webhook<br/>(trigger)"]:::hi -->|"connection"| A["Edit Fields<br/>(node)"]:::box -->|"connection"| B["IF<br/>(node)"]:::box
    B -->|"true"| C["Send email"]:::box
    B -->|"false"| D["Add to sheet"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Schedule Trigger (every morning at 9) → HTTP Request (get yesterday's orders) → Code (sum revenue) → Slack (post the number).

**Where it's used**
Every n8n workflow, from two nodes to fifty.

**Common mistake**
Forgetting to **activate** (publish) a workflow. Test runs work in the editor, but production triggers (webhooks, schedules) only fire when the workflow is active.

**Interview questions**
1. **Q:** Three core concepts of n8n? **A:** Triggers, nodes and connections.
2. **Q:** What does a trigger do? **A:** Starts the workflow when an event, schedule or call happens.
3. **Q:** Can a workflow branch? **A:** Yes, using IF or Switch nodes.
4. **Q:** What does a connection carry? **A:** The output data (items) of one node into the next.
5. **Q:** Why might a webhook not fire in production? **A:** The workflow is not active, or the test URL is used instead of the production URL.

**In one line**
A trigger starts it, nodes do the work, connections carry the data.

---

## 4. How data flows: items and JSON

**What it is**
Data moves between nodes as a list of **items**. Each item holds a **JSON** object. A node usually runs **once per item**.

**How it works**
```mermaid
flowchart LR
    A["Node A output<br/>[{name: 'Asha', plan: 'Gold'},<br/>{name: 'Ravi', plan: 'Basic'}]"]:::box --> B["Node B runs<br/>once for each item"]:::hi --> C["2 output items"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```json
[
  { "json": { "customer_name": "Asha", "plan": "Gold" } },
  { "json": { "customer_name": "Ravi", "plan": "Basic" } }
]
```
Every node shows **Input**, **Parameters** and **Output** panels. Reading these three panels is the main debugging skill in n8n.

**Example**
A Google Sheets node returns 50 rows, so the next "send email" node runs 50 times, once per row.

**Where it's used**
Every workflow. Understanding items explains most "why did this run 50 times?" surprises.

**Common mistake**
Expecting a node to receive one combined list when it actually receives many items (or the reverse). Use Aggregate, Split Out or a Code node to reshape data.

**Interview questions**
1. **Q:** How does n8n pass data between nodes? **A:** As a list of items, each containing JSON.
2. **Q:** How many times does a node run for 10 input items? **A:** Usually 10 times, once per item (some nodes process all at once).
3. **Q:** Where do you check what a node received? **A:** Its Input panel.
4. **Q:** How do you combine items into one? **A:** With an Aggregate node or a Code node.
5. **Q:** Why learn JSON for n8n? **A:** All node data is JSON; expressions read JSON fields.

**In one line**
Data travels as JSON items, and nodes usually run once per item.

---

## 5. Expressions: using data from earlier nodes

**What it is**
**Expressions** are small formulas inside `{{ }}` that read data dynamically, instead of typing fixed values.

**How it works**
| Expression | Reads |
|---|---|
| `{{ $json.customer_name }}` | A field from the current input item |
| `{{ $('Edit Fields').item.json.plan }}` | A field from a specific earlier node |
| `{{ $now }}` | The current date and time |
| `{{ $json.email.toLowerCase() }}` | JavaScript methods work inside expressions |

```mermaid
flowchart LR
    A["Edit Fields 1<br/>customer_name = 'Asha'"]:::box --> B["Edit Fields 2<br/>greeting = 'Hello {{ $json.customer_name }}'"]:::hi --> C["Output<br/>'Hello Asha'"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Change the name in the first node from "Asha" to "Ravi" and run again: the greeting updates automatically. That is **dynamic data propagation**: downstream nodes follow upstream data.

**Where it's used**
Email bodies, AI prompts (`{{ $json.message }}` inside the agent's prompt), API URLs, conditions.

**Common mistake**
Typing a value that should be an expression. The workflow works once in testing, then sends the same name to every customer.

**Interview questions**
1. **Q:** What is an n8n expression? **A:** A `{{ }}` formula that computes a value from workflow data.
2. **Q:** How do you read a field from the current item? **A:** `{{ $json.field }}`.
3. **Q:** How do you read from a specific earlier node? **A:** `{{ $('Node Name').item.json.field }}`.
4. **Q:** Can expressions use JavaScript? **A:** Yes, simple JavaScript works inside them.
5. **Q:** Why are expressions important for AI nodes? **A:** They insert the real input (message, customer data) into the prompt.

**In one line**
Expressions make every node use live data instead of fixed text.

---

## 6. Demo walkthrough (theory) 1: a first workflow

**Goal:** understand triggers, nodes, data flow and expressions with no AI and no credentials.

```mermaid
flowchart LR
    T["Manual Trigger"]:::box --> E1["Edit Fields 1<br/>customer_name, plan"]:::box --> E2["Edit Fields 2<br/>message = 'Welcome {{ $json.customer_name }}'"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
1. Start n8n and create a new workflow.
2. Add a **Manual Trigger**.
3. Add **Edit Fields** and create two fields with fixed values, for example a customer name and a plan.
4. Execute that node and look at its Output panel.
5. Add a second **Edit Fields** node with a field whose value is an expression that reads the first node's data.
6. Execute the whole workflow; open each node and compare **Input, Parameters, Output**.
7. Change the value in the first node, run again, and watch the second node's output change.

**What you learn:** the canvas, items, the three panels, and that expressions pass data forward.

---

## 7. AI node vs AI Agent

**What it is**
n8n has two ways to use an LLM.

| | AI / LLM task node (for example, a "message a model" or chain node) | AI Agent node |
|---|---|---|
| What it does | One prompt in, one answer out | Reasons, chooses tools, may loop |
| Tools | No | Yes, attached as sub-nodes |
| Memory | Usually no | Optional memory sub-node |
| Predictability | High | Lower; needs limits and tests |
| Good for | Summarize, classify, extract, draft | Tasks needing lookups or actions |

**How it works**
```mermaid
flowchart TB
    subgraph Task["AI task node"]
    I1["Input"]:::box --> L1["LLM"]:::box --> O1["Output"]:::box
    end
    subgraph Agent["AI Agent node"]
    I2["Input"]:::box --> AG["Agent<br/>(chat model + system message)"]:::hi
    AG <--> TL["Tools"]:::box
    AG <--> MEM["Memory"]:::box
    AG --> O2["Output"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The AI Agent node is a **root node** with sub-node ports: **Chat Model** (required), **Memory** and **Tool** (optional).

**Example**
"Summarize this email" needs only a task node. "Check this customer's order status and reply" needs an agent with an order lookup tool.

**Where it's used**
Task nodes for simple text steps; agents when the model must decide which action to take.

**Common mistake**
Using an agent for a one-step job. It adds cost, latency and unpredictability for no benefit.

**Interview questions**
1. **Q:** Difference between an AI task node and an AI Agent node? **A:** A task node makes one LLM call; an agent can reason, use tools and loop.
2. **Q:** What sub-nodes can an AI Agent have? **A:** A chat model (required), memory and tools.
3. **Q:** When is a task node better? **A:** For single, well-defined text transformations.
4. **Q:** What makes an agent less predictable? **A:** It decides its own steps and tool calls.
5. **Q:** What is a root node in n8n? **A:** A main node (like AI Agent) that sub-nodes plug into.

**In one line**
One call for simple text work; an agent only when decisions and tools are needed.

---

## 8. Demo walkthrough (theory) 2: an AI Agent that classifies support messages

**Goal:** see an LLM interpret free text and return a decision.

```mermaid
flowchart LR
    T["Manual Trigger"]:::box --> D["Edit Fields<br/>customer message, order id"]:::box --> A["AI Agent<br/>system message: classify"]:::hi --> O["Output: category,<br/>urgency, suggested reply"]:::box
    M["Chat model"]:::box -.-> A
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
1. Add test data with **Edit Fields**: a customer message such as "My parcel shows delivered but I never got it" and an order id.
2. Add an **AI Agent** node; set the prompt to read the message with an expression.
3. Write a **system message**: categories allowed (delivery, refund, product, other), urgency levels, and "return JSON only with these fields".
4. Connect a **chat model** sub-node with your credentials (never paste keys into prompts).
5. Run, then change the message ("Can I change the colour of my order?") and run again. The category and urgency should change.

**What you learn:** the agent interprets meaning, not keywords. **Limitation:** at this stage it only **decides**; it does not **act**. The next demo adds a tool.

**Tip:** for reliable fields, attach a **Structured Output Parser** sub-node (or a "require specific output format" option) instead of hoping the model returns clean JSON.

---

## 9. Giving the agent tools

**What it is**
**Tools** let an n8n agent act: read or write a sheet, call an API, search, send a message. A tool is attached to the agent's Tool port, and the agent decides when to call it.

**How it works**
| Kind | Examples |
|---|---|
| App tools | Google Sheets, Gmail, Slack, Notion, CRM nodes used as tools |
| API tools | **HTTP Request Tool** for any REST API |
| Workflow tools | Call another n8n workflow as a tool |
| Code tools | A Code tool with your own logic |
| MCP tools | **MCP Client Tool** connects to tools on an MCP server |

**HTTP Request node vs HTTP Request Tool**

| | HTTP Request **node** | HTTP Request **Tool** |
|---|---|---|
| Who decides to call it | The workflow (always runs at that step) | The agent (only if it chooses) |
| Where it sits | In the main flow | On the agent's Tool port |
| Use when | The call is always needed | The call is needed only sometimes |

```mermaid
flowchart LR
    A["AI Agent"]:::hi -->|"decides"| T1["Google Sheets tool"]:::box
    A -->|"decides"| T2["HTTP Request Tool"]:::box
    A -->|"decides"| T3["MCP Client Tool"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Good tool practice is the same as in code (see [topic 05](../05-llm-apis-and-tool-calling/README.md#9-designing-good-tools)): a clear **tool description** that says when to use it, minimal inputs, and least-privilege credentials.

**Example**
A support agent has two tools: "look up order status" (HTTP Request Tool to the shop API) and "log ticket" (Google Sheets). For "where is my order?", it calls the first; for a complaint, it logs a ticket.

**Where it's used**
Any agent that must read live data or take an action.

**Common mistake**
Vague tool descriptions like "Google Sheets". The agent then guesses when to use it. Write "Append one support ticket row. Use only after classifying a complaint."

**Interview questions**
1. **Q:** How does an n8n agent use a tool? **A:** The tool is attached to its Tool port; the agent decides when to call it.
2. **Q:** HTTP Request node vs HTTP Request Tool? **A:** The node always runs in the flow; the tool runs only if the agent chooses it.
3. **Q:** Why do tool descriptions matter? **A:** The agent decides which tool to call by reading them.
4. **Q:** How do you connect an n8n agent to an MCP server? **A:** With the MCP Client Tool node.
5. **Q:** What security rule applies to tool credentials? **A:** Least privilege: only the access the tool needs.

**In one line**
Tools turn an n8n agent from a thinker into a doer.

---

## 10. Demo walkthrough (theory) 3: an agent that logs tickets to Google Sheets

**Goal:** the agent decides **and** acts by writing a row to a sheet.

```mermaid
flowchart LR
    T["Trigger"]:::box --> D["Customer data<br/>name, email, message"]:::box --> A["AI Agent<br/>classify + decide"]:::hi
    A -->|"tool call"| GS["Google Sheets tool<br/>append row"]:::box
    M["Chat model"]:::box -.-> A
    GS --> S[("Support tickets sheet")]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
1. **Credentials:** in Google Cloud Console create a project, enable the Google Sheets API, create OAuth credentials, and connect them in n8n. Keep the client secret only in n8n's credential store.
2. **Prepare the sheet** with headers: timestamp, customer, email, category, urgency, summary.
3. **Agent prompt and system message:** classify the message, write a one-line summary, then log exactly one row.
4. **Attach the Google Sheets tool** with the "append row" operation and map columns. Let the model fill values with n8n's "let the model define this parameter" option where suitable, or map fixed fields with expressions.
5. **Run and verify:** check the execution log (which tool was called, with what input) and the new row in the sheet.

**What you gain:** before, the agent only gave an answer; now it **changes something** in another system. That is also why write tools need care: think about duplicate rows, wrong columns and who can see the sheet.

---

## 11. Fixed workflow vs agentic workflow

**What it is**
A **fixed workflow** follows the same path every time. An **agentic workflow** lets an AI step decide the path, choose tools, or loop until done.

**How it works**
```mermaid
flowchart TB
    subgraph Fixed["Fixed"]
    F1["Trigger"]:::box --> F2["Step A"]:::box --> F3["Step B"]:::box --> F4["Done"]:::box
    end
    subgraph Agentic["Agentic"]
    G1["Trigger"]:::box --> G2["Agent decides"]:::hi
    G2 --> G3["Search docs"]:::box --> G2
    G2 --> G4["Call API"]:::box --> G2
    G2 --> G5["Ask a human"]:::box
    G2 --> G6["Answer"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Fixed | Agentic |
|---|---|
| Same path every run | Path depends on the input |
| Easy to test and audit | Needs evals, limits and logs |
| Rules decide | An LLM decides (within limits) |

**Agentic RAG in n8n:** instead of always searching a vector store once, an agent with a vector store **tool** decides whether to search, what to search for, and whether to search again (see [topic 08](../08-multi-agent-systems/README.md#3-agentic-rag)).

**Example**
Lead routing with clear rules (budget > X → sales) is better as a fixed IF branch. Reading free-text emails and deciding between "refund", "track order" or "escalate" benefits from an agent.

**Where it's used**
Most good systems are **mostly fixed with one or two agentic steps**.

**Common mistake**
Making the whole workflow agentic when only one step needs judgment.

**Interview questions**
1. **Q:** What makes a workflow agentic? **A:** An AI step that chooses actions or paths at run time.
2. **Q:** When prefer a fixed workflow? **A:** When rules are clear and auditability matters.
3. **Q:** What does agentic RAG add in n8n? **A:** The agent decides when and how to search the knowledge base.
4. **Q:** Main risk of agentic workflows? **A:** Unpredictable paths, cost and wrong actions without limits.
5. **Q:** A good default design? **A:** Fixed structure with agentic steps only where judgment is needed.

**In one line**
Use rules where you can, agents where you must.

---

## 12. Memory and context in n8n

**What it is**
**Context** is what the agent sees in this run (input data, system message, tool results). **Memory** keeps conversation history across messages. In n8n, memory is a sub-node on the agent's Memory port.

**How it works**
```mermaid
flowchart LR
    CT["Chat Trigger<br/>(session id)"]:::box --> AG["AI Agent"]:::hi
    MEM["Simple Memory<br/>session key + window length"]:::box -.-> AG
    AG --> R["Reply"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Setting | Meaning |
|---|---|
| Session key (session id) | Which conversation to load; with a Chat Trigger it can come from the trigger |
| Context window length | How many recent exchanges to keep |
| Storage | Simple Memory keeps history inside n8n; database-backed memory nodes (for example, Postgres or Redis chat memory) survive restarts and scale better |

**Example**
A WhatsApp bot uses the customer's phone number as the session key, so each customer has their own history.

**Where it's used**
Chatbots and multi-turn assistants built in n8n. For the general theory, see [Agent Memory](../07-agent-frameworks/memory.md).

**Common mistake**
A fixed or empty session key. Every user then shares one memory (a privacy problem), or the node fails with a "no session ID" error. Also, the n8n docs note that Simple Memory does not work in an active production workflow when n8n runs in queue mode; use a database-backed memory there.

**Interview questions**
1. **Q:** How do you add memory to an n8n agent? **A:** Attach a memory sub-node such as Simple Memory.
2. **Q:** What is the session key? **A:** The id that separates one conversation's history from another's.
3. **Q:** What happens if all users share a session key? **A:** Their histories mix, which is wrong and a privacy risk.
4. **Q:** When use a database-backed memory? **A:** For persistence across restarts and for scaled (queue mode) deployments.
5. **Q:** Context vs memory? **A:** Context is what the agent sees now; memory is stored history brought into context.

**In one line**
One session key per conversation, and real storage for production.

---

## 13. Human in the loop

**What it is**
Pausing a workflow so a person can **approve, reject or edit** before a risky step runs.

**How it works**
```mermaid
flowchart LR
    A["Agent drafts action<br/>(refund ₹2,000)"]:::box --> W["Send and wait for response<br/>(Slack, Gmail, Chat…)"]:::hi
    W -->|"Approve"| X["Execute action"]:::box
    W -->|"Reject"| Y["Stop and log"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
n8n supports this in several ways: messaging nodes with a **"send and wait for response"** operation (the execution pauses until someone answers), the **Wait** node, and human review steps for AI Agent **tool calls**, so the agent must get approval before running a chosen tool.

**Example**
An agent qualifies a "Hot" lead and drafts a personal email. A sales manager gets a Slack message with Approve and Reject buttons; only after approval is the email sent.

**Where it's used**
Payments, refunds, outbound emails, social posts, data deletion: anything costly or public.

**Common mistake**
Asking approval for everything. People start clicking "approve" without reading. Match approval to risk (see [topic 13](../13-agentic-ux/README.md)).

**Interview questions**
1. **Q:** What is human in the loop? **A:** A step where a person must approve or adjust before the workflow continues.
2. **Q:** How does n8n pause for a human? **A:** With "send and wait for response" operations, the Wait node, or human review for tool calls.
3. **Q:** Which actions need approval? **A:** Irreversible, costly, public or sensitive ones.
4. **Q:** What is approval fatigue? **A:** Too many approval requests, so people approve without checking.
5. **Q:** What should be logged? **A:** Who approved, what was approved, and when.

**In one line**
Pause before the risky step, not before every step.

---

## 14. MCP in n8n

**What it is**
n8n can be **both sides** of the Model Context Protocol (see [topic 10](../10-mcp/README.md)).

| Node | Direction | Use |
|---|---|---|
| **MCP Client Tool** | n8n agent → external MCP server | Give an n8n AI Agent the tools from an MCP server |
| **MCP Client** | Workflow → external MCP server | Call an MCP tool as a normal workflow step (no agent) |
| **MCP Server Trigger** | External AI client → n8n | Expose n8n tools and workflows as an MCP server |

**How it works**
```mermaid
flowchart LR
    subgraph N["n8n workflow"]
    AG["Research Agent"]:::hi --> MCT["MCP Client Tool"]:::box
    end
    MCT -->|"Streamable HTTP"| S["MCP server<br/>(search tools)"]:::box --> API["Search API"]:::box
    EXT["External AI app"]:::box -->|"MCP"| TRG["MCP Server Trigger<br/>(n8n exposes tools)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Demo walkthrough (theory): a multi-agent market research workflow**
1. Run a small MCP server (for example, a Node.js or Python server with one `research_query` tool that calls a search API, with the API key read from an environment variable).
2. In n8n: **Manual Trigger → Edit Fields** (company, market, question).
3. **Head Planner agent** turns the goal into research questions.
4. **Research agent** uses the **MCP Client Tool** pointed at the server URL to search.
5. **Analyst agent** and **Strategy agent** work from the findings.
6. **Docs writer** creates a Google Doc with the final report.

This is the same role-based team described in [topic 08 Part II](../08-multi-agent-systems/part-2.md#6-a-role-based-research-team-planner-researcher-analyst-strategist-writer), built visually.

**Common mistake**
Pointing the MCP Client Tool at a server that is only reachable on your laptop while n8n runs in the cloud (or inside Docker). The URL must be reachable **from where n8n runs**.

**Interview questions**
1. **Q:** How does an n8n agent use an MCP server's tools? **A:** Through the MCP Client Tool node.
2. **Q:** How can n8n act as an MCP server? **A:** With the MCP Server Trigger node.
3. **Q:** Why use MCP instead of an HTTP Request Tool? **A:** The agent discovers the server's tools and schemas through a standard protocol.
4. **Q:** What is a common networking mistake? **A:** Using a URL that n8n's environment cannot reach.
5. **Q:** Where should the search API key live? **A:** In the MCP server's environment variables, not in prompts or workflow text.

**In one line**
MCP Client Tool to use tools, MCP Server Trigger to share them.

---

## 15. Production: errors, testing, security, hosting, monitoring

**What it is**
A workflow that worked once in the editor is not production-ready. Production needs error handling, tests, secure credentials, proper hosting and monitoring.

**How it works**
```mermaid
flowchart LR
    B["Build"]:::box --> T["Test with good,<br/>bad and edge inputs"]:::box --> D["Deploy<br/>(Docker / cloud)"]:::box --> M["Monitor executions"]:::hi --> O["Optimize"]:::box --> B
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Area | Practice in n8n |
|---|---|
| **Errors** | "Retry on fail" in node settings for flaky APIs; an **Error Trigger** workflow that alerts you (Slack or email) when any workflow fails; fallback branches |
| **Testing** | Test each node alone, then the whole flow; use pinned test data; try empty, very long, wrong-language and malicious inputs; keep a small test set with expected outputs |
| **Security** | Credentials only in n8n's credential store; least-privilege API scopes; protect webhooks (authentication); do not send personal data to models unnecessarily |
| **Hosting** | n8n cloud, or self-host with Docker; production setups use a real database (Postgres) and, at higher volume, queue mode with workers |
| **Monitoring** | Execution history, failure rate, duration per run, LLM token usage |
| **Optimization** | Smaller models for simple steps, shorter prompts, batching, rate limiting (Loop Over Items plus Wait), caching repeated lookups |

Self-hosting with Docker (based on the official image):

```bash
docker volume create n8n_data
docker run -it --rm --name n8n -p 5678:5678 \
  -v n8n_data:/home/node/.n8n \
  docker.n8n.io/n8nio/n8n
```
The volume keeps workflows and credentials when the container restarts. For a public server also set the correct host, protocol and webhook URL environment variables, and put HTTPS in front.

**Example**
A lead workflow hits an LLM provider's tokens-per-minute limit when 20 leads arrive at once. Processing in batches with a short Wait between them, plus "retry on fail", removes the failures.

**Where it's used**
Every workflow that real users or customers depend on.

**Common mistake**
No error workflow: failures happen silently, and nobody notices for days.

**Interview questions**
1. **Q:** How do you get alerted when an n8n workflow fails? **A:** Create an error workflow starting with an Error Trigger node and set it on your workflows.
2. **Q:** How do you handle flaky APIs? **A:** Node-level retries, timeouts and fallback branches.
3. **Q:** How do you deploy n8n yourself? **A:** Usually with Docker, a persistent volume, a production database and HTTPS.
4. **Q:** What is queue mode? **A:** A scaling setup where a main instance queues executions for separate worker processes (using Redis).
5. **Q:** Three metrics to monitor? **A:** Failure rate, execution duration and token cost.

**In one line**
Retries, alerts, tests, safe credentials and monitoring turn a demo into a service.

---

## 16. n8n vs Zapier vs LangChain

**What it is**
Three tools that are often compared but solve different problems.

| | n8n | Zapier | LangChain / LangGraph |
|---|---|---|---|
| Type | Visual workflow automation, self-hostable | Hosted no-code automation | Python/JS code frameworks for LLM apps and agents |
| Users | Technical teams, ops, AI engineers | Business users | Developers |
| AI agents | AI Agent nodes, tools, memory, MCP | AI steps and agents (hosted) | Full control over agent logic |
| Hosting | Cloud or self-host | Cloud only | Wherever you run your code |
| Best for | Integrations + AI steps, data control | Quick simple automations | Custom agent logic, evals, complex state |

```mermaid
flowchart LR
    Z["Zapier<br/>simplest"]:::box --> N["n8n<br/>flexible + self-host"]:::hi --> L["LangGraph<br/>full code control"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A marketing team's "new form → sheet → email" is perfect for Zapier or n8n. A multi-step insurance claims agent with custom evaluation and approval logic is better in LangGraph, possibly triggered by n8n.

**Where it's used**
Choosing the right tool for each part of a system.

**Common mistake**
Treating them as competitors only. They combine well: n8n for triggers and integrations, code for the agent.

**Interview questions**
1. **Q:** Main difference between n8n and LangChain? **A:** n8n is a visual automation platform; LangChain is a code library for building LLM logic.
2. **Q:** Why might a company choose n8n over Zapier? **A:** Self-hosting, data control, code nodes and cost at scale.
3. **Q:** When is LangGraph the better choice? **A:** For complex, stateful agent logic that needs code-level control and testing.
4. **Q:** Can n8n and LangGraph work together? **A:** Yes, through HTTP or MCP.
5. **Q:** Which is easiest for non-technical users? **A:** Zapier.

**In one line**
Zapier for simple, n8n for flexible automation, LangGraph for custom agent logic.

---

## 17. Cheat sheet

| Concept | Remember |
|---|---|
| Workflow | Trigger → nodes → connections |
| Data | List of items, each JSON; nodes run per item |
| Debug | Input · Parameters · Output panels of each node |
| Expressions | `{{ $json.field }}` · `{{ $('Node').item.json.field }}` · `{{ $now }}` |
| AI task vs agent | One call vs reasoning + tools + memory |
| Agent sub-nodes | Chat Model (required) · Memory · Tools |
| HTTP node vs tool | Always runs vs agent decides |
| Structured output | Use an output parser for reliable fields |
| Fixed vs agentic | Rules where possible, agent where judgment is needed |
| Memory | Simple Memory + correct session key; database memory for production/queue mode |
| Human in the loop | "Send and wait for response", Wait node, human review of tool calls |
| MCP | MCP Client Tool (agent uses) · MCP Client (step) · MCP Server Trigger (n8n serves) |
| Production | Retry on fail · Error Trigger workflow · tests · credentials store · Docker + volume · monitoring |
| Optimization | Smaller models, shorter prompts, batching, rate limiting, caching |
| Context engineering | Right information, right time, right format |

[← Back to all topics](../README.md)
