# 05 · LLM APIs and Tool Calling

![LLM APIs and tool calling overview](../images/05-llm-apis-and-tool-calling.png)

How a Python program talks to an LLM, how to get **clean, structured answers** back, and how a model asks your code to **run a tool**. This is the bridge between "chatting with a model" and "building an agent".

> **Status:** 📘 Concepts learned · theory notes with short code illustrations (no runnable demo folder yet). SDK method names change often: always check the provider's current docs before you copy code.
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction. They are here so the page stays useful when I build real systems.

[← Back to all topics](../README.md)

## Contents
1. [What an LLM API call is](#1-what-an-llm-api-call-is)
2. [API keys and the `.env` file](#2-api-keys-and-the-env-file)
3. [Messages, roles and the request shape](#3-messages-roles-and-the-request-shape)
4. [Generation settings: temperature, max tokens and friends](#4-generation-settings-temperature-max-tokens-and-friends)
5. [Tokens, cost and latency](#5-tokens-cost-and-latency)
6. [Structured output: getting JSON you can trust](#6-structured-output-getting-json-you-can-trust)
7. [Tool calling (function calling)](#7-tool-calling-function-calling)
8. [The tool calling loop in code](#8-the-tool-calling-loop-in-code)
9. [Designing good tools](#9-designing-good-tools)
10. [Automatic vs manual tool execution](#10-automatic-vs-manual-tool-execution)
11. [🔭 Reliability: timeouts, retries, rate limits and fallbacks](#11--reliability-timeouts-retries-rate-limits-and-fallbacks)
12. [🔭 Streaming responses](#12--streaming-responses)
13. [Demo walkthrough (theory): a web search assistant](#13-demo-walkthrough-theory-a-web-search-assistant)
14. [Cheat sheet](#14-cheat-sheet)

---

## 1. What an LLM API call is

**What it is**
An **HTTP request** from your program to a model provider (OpenAI, Google Gemini, Anthropic, Azure OpenAI, Groq and others). You send text (and sometimes images), the provider runs the model on its servers, and you get text back.

**How it works**
```mermaid
flowchart LR
    A["Your Python code"]:::box -->|"request: model, messages, settings, key"| B["Provider API"]:::box --> C["LLM runs"]:::hi --> D["Response: text,<br/>tool calls, token usage"]:::box --> A
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
You rarely write raw HTTP. Providers give an **SDK** (a Python library) that builds the request for you:

```python
from openai import OpenAI

client = OpenAI()                      # reads OPENAI_API_KEY from the environment
response = client.responses.create(
    model="gpt-5-mini",                # example model name: check the current list
    input="Explain RAG in one sentence."
)
print(response.output_text)
```

**Example**
A WhatsApp support bot receives "Where is my order?", sends it to the model with instructions, and replies with the model's answer.

**Where it's used**
Every LLM product: chatbots, summarizers, classifiers, agents. Frameworks such as LangChain and CrewAI make these same calls underneath.

**Common mistake**
Thinking the model "remembers" you between calls. Each API call is **stateless**: if you want history, you must send it again (see [memory](../07-agent-frameworks/memory.md)).

**Interview questions**
1. **Q:** What is an LLM API? **A:** A web endpoint where you send a prompt and settings and receive the model's output.
2. **Q:** What is an SDK? **A:** A library that wraps the API so you call Python functions instead of building HTTP requests.
3. **Q:** Are LLM API calls stateful? **A:** No. Each call is independent unless the provider offers a stored conversation feature and you use it.
4. **Q:** What comes back besides text? **A:** Usually token usage, a finish reason, and possibly tool call requests.
5. **Q:** Why use an API instead of hosting a model? **A:** No GPUs to manage and access to the strongest models; the trade-off is cost per call and sending data to a provider.

**In one line**
An LLM API call is a stateless request: prompt in, answer out.

---

## 2. API keys and the `.env` file

**What it is**
An **API key** is a secret string that identifies you to the provider and is used for billing. Anyone with your key can spend your money.

**How it works**
```mermaid
flowchart LR
    A[".env file<br/>(never committed)"]:::hi --> B["load_dotenv()"]:::box --> C["os.getenv('OPENAI_API_KEY')"]:::box --> D["SDK client"]:::box
    E[".gitignore<br/>contains .env"]:::box -.-> A
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```text
# .env  (stays on your laptop)
OPENAI_API_KEY=your-api-key-here
GEMINI_API_KEY=your-api-key-here
```
```python
from dotenv import load_dotenv
import os

load_dotenv()                                   # reads .env into environment variables
api_key = os.getenv("OPENAI_API_KEY")
if not api_key:
    raise RuntimeError("OPENAI_API_KEY is missing. Add it to your .env file.")
```
In notebooks, `getpass("Enter key: ")` is a safe alternative: the key is typed at run time and never saved in the file.

**Example**
You share a notebook on GitHub. If the key was typed into a cell as a string, it is now public, and automated bots scan GitHub for exactly this.

**Where it's used**
Every project. In production, keys live in a **secrets manager** (cloud key vaults, GitHub Actions secrets), not in files.

**Common mistake**
Hardcoding a key "just for testing", then sharing the notebook. If a key ever leaks: **revoke or regenerate it first**, then clean the file and history.

**Interview questions**
1. **Q:** Where should API keys live during development? **A:** In environment variables, usually loaded from a `.env` file that is listed in `.gitignore`.
2. **Q:** What is `.env.example` for? **A:** It shows which variables are needed, with placeholder values, so others can set up the project.
3. **Q:** First thing to do if a key leaks? **A:** Revoke or rotate it at the provider, then remove it from code and history.
4. **Q:** Why is `getpass` useful in notebooks? **A:** The key is entered at run time and never stored in the notebook.
5. **Q:** Where do keys go in production? **A:** A secrets manager or the platform's secret settings, injected as environment variables.

**In one line**
Keys live in the environment, never in the code.

---

## 3. Messages, roles and the request shape

**What it is**
Most chat APIs take a **list of messages**, each with a **role**:

| Role | Who writes it | Purpose |
|---|---|---|
| `system` (or `developer`, or "instructions") | You, the developer | Rules, persona, format, limits |
| `user` | The end user | The question or task |
| `assistant` | The model | Previous replies (you send them back for history) |
| `tool` | Your code | The result of a tool the model asked for |

**How it works**
```mermaid
flowchart TB
    S["system: You are a polite support agent. Answer in 2 lines."]:::hi --> U1["user: Where is order 123?"]:::box --> A1["assistant: It ships tomorrow."]:::box --> U2["user: Can I change the address?"]:::box --> M["Model reads ALL of this<br/>to write the next reply"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A travel assistant's system message says: "Never claim a booking is done unless the booking tool returned a confirmation." That rule then applies to every turn.

**Where it's used**
Every chat app and agent. Frameworks build this list for you, but it is still a list of messages underneath.

**Common mistake**
Putting the rules in the user message. User text can be changed or attacked by the user; system instructions are the right place for rules (though they are still not a security boundary: see [topic 16](../16-ai-security/README.md)).

**Interview questions**
1. **Q:** What are the common message roles? **A:** System (or developer), user, assistant and tool.
2. **Q:** How does a chatbot "remember" earlier turns? **A:** The app sends the earlier messages again in each request.
3. **Q:** What is the system message for? **A:** Stable rules: role, tone, format, limits and safety instructions.
4. **Q:** What is a tool message? **A:** A message carrying the output of a tool call back to the model.
5. **Q:** Is the system prompt secret? **A:** No. Assume users can extract it; never put credentials in it.

**In one line**
A request is a conversation: rules, history and the new question.

---

## 4. Generation settings: temperature, max tokens and friends

**What it is**
Settings that control **how** the model writes.

| Setting | What it controls | Typical use |
|---|---|---|
| `temperature` | Randomness. Low = focused and repeatable, high = varied | 0 to 0.3 for extraction and classification, higher for creative writing |
| `top_p` | Picks from the smallest set of words whose probability adds up to p | Usually change temperature **or** top_p, not both |
| `max_output_tokens` / `max_tokens` | Hard cap on reply length | Control cost and latency |
| `stop` | Text that ends generation | Stop at a delimiter |
| `seed` (some providers) | Makes sampling more repeatable | Testing |

Some newer reasoning models ignore or restrict sampling settings like temperature. Check the model's documentation.

**How it works**
```mermaid
flowchart LR
    A["Same prompt"]:::box --> B{"temperature"}:::hi
    B -->|"0.1"| C["Same answer almost every time"]:::box
    B -->|"1.0"| D["Different wording each time"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A lead classifier (Hot, Warm, Cold) uses temperature 0.1 so the same lead gets the same label. A caption writer uses 0.8 for variety.

**Where it's used**
Every call. Low temperature is the default for agents, tools and extraction.

**Common mistake**
Expecting temperature 0 to make output **perfectly** identical. It reduces randomness but providers do not always guarantee bit-for-bit identical output.

**Interview questions**
1. **Q:** What does temperature do? **A:** Controls randomness of word choice; lower is more focused, higher is more varied.
2. **Q:** Which temperature for data extraction? **A:** Low, around 0 to 0.2.
3. **Q:** Why set a max token limit? **A:** To cap cost, latency and runaway answers.
4. **Q:** Does temperature 0 guarantee identical outputs? **A:** Not always; it makes them much more consistent.
5. **Q:** What is top_p? **A:** Nucleus sampling: choose only among the most likely words that together reach probability p.

**In one line**
Low temperature for facts and tools, higher for creativity, and always a length cap.

---

## 5. Tokens, cost and latency

**What it is**
Models read and write **tokens** (pieces of words). Providers charge per token, usually **per million tokens**, with **output tokens priced higher** than input tokens.

**How it works**
```mermaid
flowchart LR
    A["Input tokens<br/>system + history + docs + question"]:::box --> M["Model"]:::hi --> B["Output tokens<br/>the answer"]:::box
    A -.-> C["cost = input × input price<br/>+ output × output price"]:::box
    B -.-> C
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

| Latency term | Meaning |
|---|---|
| Time to first token (TTFT) | How long until the first word appears |
| Output speed | Tokens generated per second |
| End-to-end latency | Total time until the full answer is done |

**Example**
An agent loop that resends a 20-message history plus three large tool results on every step can use many times more tokens than the user's short question. This is why agents cost more than single calls.

**Where it's used**
Budgeting, choosing models, and designing prompts (see [topic 15](../15-metrics-and-roi/README.md) for cost per outcome).

**Common mistake**
Measuring only the final answer's tokens. In agents, the **hidden** steps (planning, tool results, retries) are often most of the cost.

**Interview questions**
1. **Q:** What is a token? **A:** A small piece of text the model processes; roughly 3 to 4 characters of English on average.
2. **Q:** Why are agents more expensive than single calls? **A:** They make several calls and resend growing context each time.
3. **Q:** Input or output tokens: which usually cost more? **A:** Output tokens.
4. **Q:** What is TTFT? **A:** Time to first token, the delay before streaming starts.
5. **Q:** Two ways to cut token cost? **A:** Shorter prompts and history (summarize or trim), and a smaller model for easy steps.

**In one line**
You pay for every token you send and receive, on every step.

---

## 6. Structured output: getting JSON you can trust

**What it is**
Asking the model to reply in a **fixed format** (a JSON object with known fields) so your code can use the answer directly.

There are three levels of strictness:

| Level | How | Reliability |
|---|---|---|
| 1. Ask nicely | "Return only JSON" in the prompt, then `json.loads()` | Weakest: extra text or a missing field breaks your code |
| 2. JSON mode | Provider setting that forces valid JSON | Valid JSON, but fields are not guaranteed |
| 3. Schema-constrained output | You give a **JSON Schema** (often built from a Pydantic model) and the provider constrains the output to it | Strongest: required fields and allowed values follow the schema |

**How it works**
```mermaid
flowchart LR
    A["Pydantic model<br/>TravelRequest"]:::box --> B["JSON Schema"]:::box --> C["LLM call with schema"]:::hi --> D["Parsed Python object"]:::box --> E["Business rule checks<br/>(dates, counts)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
from typing import Literal, Optional
from pydantic import BaseModel

class TravelRequest(BaseModel):
    departure_city: Optional[str]
    destination_city: Optional[str]
    departure_date: Optional[str]          # "YYYY-MM-DD" or None
    trip_type: Optional[Literal["one-way", "round-trip"]]
    passengers: Optional[int]

# OpenAI Python SDK: parse straight into the Pydantic model
response = client.responses.parse(
    model="gpt-5-mini",
    input="Two of us want to fly Delhi to Dubai on 2027-01-10, round trip.",
    text_format=TravelRequest,
)
request = response.output_parsed           # a TravelRequest object
```
LangChain offers the same idea through `model.with_structured_output(TravelRequest)`, and Gemini through a response schema in its config.

**Example**
A travel agent that does `json.loads(response.output_text)` crashes the day the model writes "Sure! Here is the JSON:" before the object. Schema-constrained output removes that whole class of failure.

**Where it's used**
Extraction (names, dates, amounts), classification labels, routing decisions in agents, evaluator scores, any step whose output feeds code.

**Common mistake**
Trusting the schema for **business rules**. A schema can say `passengers` is an integer; it cannot know that 0 passengers or a past date is invalid. Validate those in code. Also handle refusals and incomplete responses, which providers report separately.

**Interview questions**
1. **Q:** Why use structured output? **A:** So code can read the model's answer reliably without fragile text parsing.
2. **Q:** JSON mode vs schema-constrained output? **A:** JSON mode guarantees valid JSON; schema mode also enforces the fields and types you defined.
3. **Q:** How do Pydantic models help? **A:** They define the schema once and give you a typed, validated Python object.
4. **Q:** What does a schema not check? **A:** Business rules such as allowed date ranges or sensible quantities.
5. **Q:** What should happen when parsing fails? **A:** Catch the error, log it, and retry once or return a safe fallback, never crash the user flow.

**In one line**
Give the model a schema, then still validate the meaning in code.

---

## 7. Tool calling (function calling)

**What it is**
A way for the model to say **"please run this function with these arguments"** instead of answering directly. The model never runs code itself: **your program** runs the tool and sends the result back.

**How it works**
```mermaid
sequenceDiagram
    participant App as Your code
    participant LLM as Model
    participant Tool as Tool (Python function / API)
    App->>LLM: question + tool definitions (name, description, parameters)
    LLM-->>App: tool call: get_weather(city="Hyderabad")
    App->>Tool: run get_weather("Hyderabad")
    Tool-->>App: {"temp_c": 31, "sky": "clear"}
    App->>LLM: tool result
    LLM-->>App: "It is 31°C and clear in Hyderabad."
```
A tool definition has three parts the model can read:

| Part | Example |
|---|---|
| `name` | `search_flights` |
| `description` | "Search flights between two cities on a date. Use when the user asks for flight options." |
| `parameters` (JSON Schema) | `origin` (string, required), `destination` (string, required), `date` (string, YYYY-MM-DD) |

**Example**
"Is it raining in Hyderabad?" The model cannot know live weather, so it calls `get_weather`. "What is 2 + 2?" needs no tool, so a good model answers directly.

**Where it's used**
Every agent: search, databases, calculators, sending emails, booking. MCP (see [topic 10](../10-mcp/README.md)) is a standard way to **share** tools; tool calling is how the model **uses** them.

**Common mistake**
Believing the model "searched the web" because it said so. Check the response: if there is no tool call and no tool result, nothing was searched.

**Interview questions**
1. **Q:** What is tool calling? **A:** The model returns a structured request to run a named function with arguments; the application executes it.
2. **Q:** Who executes the tool? **A:** Your application, never the model.
3. **Q:** What does the model see about a tool? **A:** Its name, description and parameter schema.
4. **Q:** Why does the description matter so much? **A:** The model chooses tools mainly by reading descriptions.
5. **Q:** Can a model call several tools at once? **A:** Many providers support parallel tool calls in one response; your code must run each and return all results.

**In one line**
The model asks, your code acts, the model reads the result.

---

## 8. The tool calling loop in code

**What it is**
Real agents repeat **ask, run tool, return result** until the model gives a final answer, with a **maximum number of rounds**.

**How it works**
```mermaid
flowchart TB
    A["Send messages + tools"]:::box --> B{"Tool calls in reply?"}:::hi
    B -- "No" --> F["Final answer"]:::box
    B -- "Yes" --> C["Run each tool<br/>(with validation + timeout)"]:::box --> D["Append tool results"]:::box --> E{"Round limit reached?"}:::hi
    E -- "No" --> A
    E -- "Yes" --> G["Stop safely and say so"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
import json

TOOLS = {"get_weather": get_weather}          # name -> real Python function
MAX_ROUNDS = 5

for round_no in range(MAX_ROUNDS):
    reply = call_model(messages, tools=TOOL_DEFINITIONS)   # provider-specific call
    if not reply.tool_calls:
        print(reply.text)                                   # final answer
        break
    messages.append(reply.as_message())                     # keep the model's request
    for call in reply.tool_calls:
        func = TOOLS.get(call.name)
        if func is None:
            result = {"error": f"Unknown tool {call.name}"}
        else:
            args = json.loads(call.arguments)               # arguments arrive as JSON text
            result = func(**args)
        messages.append({"role": "tool", "tool_call_id": call.id,
                         "content": json.dumps(result)})
else:
    print("Stopped: too many tool rounds.")
```
`call_model`, `reply.tool_calls` and `as_message()` stand for your provider's real objects. The **shape** of the loop is the same everywhere.

**Example**
"Compare the weather in Delhi and Mumbai." Round 1: two tool calls. Round 2: the model writes the comparison. Done in 2 rounds.

**Where it's used**
This loop is the heart of LangChain's `create_agent`, LangGraph's tool node, CrewAI agents and n8n's AI Agent node.

**Common mistake**
No round limit. A confused model can call tools forever and burn money.

**Interview questions**
1. **Q:** When does the loop stop? **A:** When the model replies without tool calls, or a round, time or cost limit is hit.
2. **Q:** Why append the model's tool-call message before the results? **A:** The provider expects the result to match a previous call (by its id).
3. **Q:** What if the model names a tool that does not exist? **A:** Return an error result to the model instead of crashing.
4. **Q:** Why parse arguments carefully? **A:** They arrive as JSON text and can be invalid or missing fields.
5. **Q:** What is this loop often called? **A:** The agent loop or ReAct loop: reason, act, observe.

**In one line**
Loop until the model stops asking for tools, but never without a limit.

---

## 9. Designing good tools

**What it is**
Tools are an **interface for a model**. Good tool design matters as much as good prompts.

**How it works**
| Principle | Why | Example |
|---|---|---|
| One clear job per tool | Easier for the model to choose | `search_orders`, not `do_everything` |
| Clear name and description, with **when to use** | The model chooses by reading | "Use for current events; not for general knowledge" |
| Typed, minimal parameters | Fewer wrong arguments | `date: YYYY-MM-DD`, enums for fixed choices |
| Validate inputs in code | The model can send bad values | Clamp `max_results` to 1 to 5 |
| Return compact, structured results | Saves tokens, easier to read | Top 5 results with title, URL, snippet |
| Return errors as data | The model can recover | `{"error": "City not supported"}` |
| Separate **read** and **write** tools | Write tools need approval | `get_booking` vs `cancel_booking` |
| Timeouts on external calls | A slow API should not freeze the agent | `requests.post(..., timeout=30)` |

```mermaid
flowchart LR
    A["Model's arguments"]:::box --> B["Validate + clamp"]:::hi --> C["Call API with timeout"]:::box --> D["Trim result"]:::box --> E["Return JSON or error JSON"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A web search tool that checks the query is not empty, limits results to 5, sets a 30 second timeout, and returns `"Search API error: ..."` as text instead of raising, lets the agent tell the user "search is down" instead of crashing.

**Where it's used**
Every tool you write for LangChain, CrewAI, MCP servers or n8n.

**Common mistake**
Returning a huge raw API response (thousands of tokens of HTML or JSON). Trim it to what the model needs.

**Interview questions**
1. **Q:** What makes a tool description good? **A:** It says what the tool does, when to use it, and what the inputs mean.
2. **Q:** Why validate tool inputs in code? **A:** Model-generated arguments can be wrong, extreme or malicious.
3. **Q:** Why separate read and write tools? **A:** Write tools change the world and usually need stricter permissions or human approval.
4. **Q:** How should a tool report failure? **A:** Return a clear error message as data so the model can adapt.
5. **Q:** Why trim tool results? **A:** To save tokens and keep the model focused on relevant information.

**In one line**
Small, well-described, validated tools that fail politely.

---

## 10. Automatic vs manual tool execution

**What it is**
Some SDKs can run Python functions for you automatically when the model asks (for example, Gemini's Python SDK can do automatic function calling when you pass Python functions as tools). The alternative is **manual** execution: the model returns the request, and your code decides whether and how to run it.

**How it works**
| | Automatic | Manual |
|---|---|---|
| Code needed | Very little | More (the loop in section 8) |
| Control | Low: the SDK runs the tool | High: you can validate, log, ask approval |
| Good for | Quick prototypes, safe read-only tools | Production, write tools, MCP tools, observability |

```mermaid
flowchart LR
    subgraph Auto["Automatic"]
    A1["Model asks"]:::box --> A2["SDK runs tool"]:::box --> A3["Answer"]:::box
    end
    subgraph Manual["Manual"]
    M1["Model asks"]:::box --> M2["Your code checks,<br/>logs, may ask a human"]:::hi --> M3["Run tool"]:::box --> M4["Answer"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
When the tools live on an MCP server, automatic execution is usually turned off: the model picks the tool, then your code calls the MCP server and passes the result back.

**Where it's used**
Manual execution in any system that needs logging, approval or remote tools.

**Common mistake**
Using automatic execution for a `delete_record` or `send_email` tool. Any action that changes the world should go through your own checks.

**Interview questions**
1. **Q:** What is automatic function calling? **A:** The SDK executes the requested Python function and feeds the result back without your loop.
2. **Q:** Why disable it? **A:** To validate, log, rate limit, call remote tools or require approval.
3. **Q:** Which is better for production? **A:** Usually manual, for control and observability.
4. **Q:** Does manual mean more code? **A:** Yes, but it is the loop you need anyway for real agents.
5. **Q:** How does this relate to MCP? **A:** The model selects an MCP tool; your client code makes the MCP call and returns the result.

**In one line**
Let the SDK run tools for demos; run them yourself in production.

---

## 11. 🔭 Reliability: timeouts, retries, rate limits and fallbacks

**What it is**
LLM APIs fail in normal operation: slow responses, **429 Too Many Requests**, 5xx server errors, network drops. Reliable code expects this.

**How it works**
| Problem | Defence |
|---|---|
| Call hangs | **Timeout** on every request |
| 429 rate limit (requests or tokens per minute exceeded) | **Retry with exponential backoff** plus jitter; slow down or queue |
| 5xx or network error | Retry a few times, then fail clearly |
| Provider down for a long time | **Fallback** model or provider |
| Bad output format | Validate; one repair retry; then safe default |
| Same action retried twice | **Idempotency**: make write actions safe to repeat (for example, a unique booking request id) |

```mermaid
flowchart LR
    A["Call model"]:::box --> B{"Success?"}:::hi
    B -- "Yes" --> C["Use result"]:::box
    B -- "429 / 5xx / timeout" --> D["Wait 1s, 2s, 4s…<br/>(max 3 tries)"]:::box --> A
    D -. "still failing" .-> E["Fallback model<br/>or clear error"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
import time, random

def call_with_retry(fn, max_tries=3):
    for attempt in range(max_tries):
        try:
            return fn()
        except Exception as err:                 # narrow this to your SDK's rate-limit and server errors
            if attempt == max_tries - 1:
                raise
            wait = (2 ** attempt) + random.random()   # exponential backoff with jitter
            time.sleep(wait)
```
Many SDKs already retry some errors and accept a `timeout` and `max_retries` setting. Know what your SDK does before adding your own retries on top.

**Example**
A lead qualification flow on a free tier keeps hitting a tokens-per-minute limit. Pacing requests (one every few seconds) and backoff turn ten failures into zero.

**Where it's used**
Every production LLM call, batch jobs, and agents with many steps.

**Common mistake**
Retrying **everything**, including a 400 Bad Request caused by your own wrong input. Retry only errors that can succeed later (timeouts, 429, 5xx).

**Interview questions**
1. **Q:** What does HTTP 429 mean? **A:** Too many requests: a rate or token limit was exceeded.
2. **Q:** What is exponential backoff? **A:** Waiting longer after each failed attempt (1, 2, 4 seconds…), often with random jitter.
3. **Q:** Which errors should not be retried? **A:** Client errors like 400 or 401 that will fail the same way again.
4. **Q:** What is a fallback model? **A:** A second model or provider used when the main one fails.
5. **Q:** Why does idempotency matter for agents? **A:** A retried write action (payment, booking) must not happen twice.

**In one line**
Time out, back off, fall back, and never do a write action twice.

---

## 12. 🔭 Streaming responses

**What it is**
Receiving the answer **token by token** as it is generated instead of waiting for the full reply.

**How it works**
```mermaid
flowchart LR
    A["Request with stream=true"]:::box --> B["Server sends small chunks"]:::hi --> C["UI shows words as they arrive"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A chatbot answer that takes 6 seconds feels slow if the screen is blank, but fine if words start appearing after half a second.

**Where it's used**
Chat UIs (Streamlit's `st.write_stream`, web apps using server-sent events), long reports, agent progress messages.

**Common mistake**
Streaming output that must be validated first (for example, JSON for code). Stream to humans; validate before acting.

**Interview questions**
1. **Q:** Why stream? **A:** Better perceived speed: users see progress immediately.
2. **Q:** Does streaming reduce total generation time? **A:** No, it reduces the time to see the first words.
3. **Q:** Which latency metric does streaming improve for users? **A:** Perceived latency, through a fast time to first token.
4. **Q:** When is streaming a bad fit? **A:** When the output must be complete and validated before use.
5. **Q:** What protocol is common for streaming to browsers? **A:** Server-sent events (SSE) or WebSockets.

**In one line**
Streaming makes waiting visible, not shorter.

---

## 13. Demo walkthrough (theory): a web search assistant

A common first agent: the model can answer from its own knowledge **or** decide to search the web. Here is how it is built, step by step, in plain words.

```mermaid
flowchart LR
    Q["User question"]:::box --> M["LLM with tool list:<br/>web_search, news_search,<br/>extract_webpage"]:::hi
    M -->|"no tool needed"| A["Direct answer"]:::box
    M -->|"tool call + args"| C["Your code runs the tool<br/>(search API with timeout)"]:::box --> R["Compact results<br/>title, URL, snippet"]:::box --> M2["LLM writes answer<br/>with sources"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

1. **Test each API alone first.** Call the search API directly with one query and print the result. If this fails, the agent will fail too, and you will not know why.
2. **Write each tool as a small function** with input checks (empty query, result limit), a timeout, and an error string instead of an exception.
3. **Describe the tools** to the model: name, purpose, when to use, parameters.
4. **Turn off automatic execution** so your code sees the tool request, logs it, and runs it.
5. **Send the results back** and ask for an answer that cites the URLs it used.
6. **Add limits and logs:** maximum rounds, time per step, which tool was chosen and why.

Two lessons worth remembering:
- A model may search even when it does not need to (for a well-known definition, for example). That costs time and money. Tool descriptions that say **when** to search help.
- **Tools do not remove hallucinations.** A model can still misread or overstate a search result. Asking for sources and checking them (evaluation, [topic 11](../11-evals/README.md)) is still required.

---

## 14. Cheat sheet

| Concept | Remember |
|---|---|
| API call | Stateless request: model + messages + settings → answer + usage |
| API key | `.env` + `.gitignore` locally, secrets manager in production; leaked key → revoke first |
| Roles | system/developer (rules) · user · assistant · tool |
| Temperature | Low for extraction, tools, classification; higher for creative text |
| Cost | Pay per input and output token; output costs more; agents multiply tokens |
| Structured output | Prompt-only JSON < JSON mode < schema-constrained output; still validate business rules |
| Tool calling | Model proposes `name + args`; **your code executes**; result goes back as a tool message |
| Tool loop | Repeat until no tool calls; always a round limit |
| Good tool | One job, clear description with "when to use", typed params, validation, timeout, compact results, error as data |
| Automatic vs manual | Automatic for demos; manual for control, logging, approval, MCP |
| Reliability | Timeouts · retry 429/5xx with backoff · fallback model · idempotent writes |
| Streaming | Better perceived speed; validate before acting on output |

**Common errors**
| Error | Usual cause | Fix |
|---|---|---|
| `401 Unauthorized` | Missing or wrong key | Check `.env` and that `load_dotenv()` ran |
| `429 Too Many Requests` | Rate or token limit | Backoff, pace requests, smaller prompts |
| `json.JSONDecodeError` | Model added text around JSON | Use structured output |
| `NameError` / `ImportError` in a notebook | Cell order or missing import | Restart kernel, run cells top to bottom, import everything at the top |
| Model says "I searched" but nothing ran | No tool call happened | Inspect the response; log every tool call |

[← Back to all topics](../README.md)
