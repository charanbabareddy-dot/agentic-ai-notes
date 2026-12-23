# 14 · Deployment and LLMOps

![Deployment overview](../images/14-deployment.png)

How an agent goes from "it works in my notebook" to a **service real users can depend on**: readiness checks, ways to expose an agent, APIs and containers, serverless and scaling, running your own models, infrastructure as code and CI/CD.

> **Status:** 📘 Concepts learned · applied in a project: FastAPI + Streamlit around a LangGraph agent. Theory notes with short code and config illustrations. Cloud services and limits change often; check current provider docs before deploying.
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

**Hands-on first step:** [From Laptop to Live Link: Your First Deployment](first-deploy.md) covers Git, `.gitignore`, secrets, deploying a Streamlit app on a free host, smoke tests, logs and basic CI with GitHub Actions.

[← Back to all topics](../README.md)

## Contents
1. ["My agent works" is not the finish line](#1-my-agent-works-is-not-the-finish-line)
2. [Five parts of deployment readiness](#2-five-parts-of-deployment-readiness)
3. [A production readiness checklist](#3-a-production-readiness-checklist)
4. [Traditional deployment vs agent deployment](#4-traditional-deployment-vs-agent-deployment)
5. [Hosting vs deployment](#5-hosting-vs-deployment)
6. [A basic production agent architecture](#6-a-basic-production-agent-architecture)
7. [Three ways to expose an agent](#7-three-ways-to-expose-an-agent)
8. [🔭 Wrapping an agent in an API with FastAPI](#8--wrapping-an-agent-in-an-api-with-fastapi)
9. [🔭 Packaging with Docker](#9--packaging-with-docker)
10. [Serverless deployment](#10-serverless-deployment)
11. [Scaling an agent](#11-scaling-an-agent)
12. [Running your own model with Ollama](#12-running-your-own-model-with-ollama)
13. [Cloud API vs self-hosted model](#13-cloud-api-vs-self-hosted-model)
14. [Infrastructure as Code](#14-infrastructure-as-code)
15. [The deployment pipeline: CI/CD, safe rollouts and rollback](#15-the-deployment-pipeline-cicd-safe-rollouts-and-rollback)
16. [Deployment patterns for AI features](#16-deployment-patterns-for-ai-features)
17. [Practice: design a production architecture](#17-practice-design-a-production-architecture)
18. [Cheat sheet](#18-cheat-sheet)

---

## 1. "My agent works" is not the finish line

**What it is**
A prototype proves an idea. Production means the agent works **for many users, every day, safely, at a known cost**, and you can see and fix problems.

**How it works**
```mermaid
flowchart LR
    B["Build"]:::box --> V["Validate"]:::box --> D["Deploy"]:::box --> M["Monitor"]:::hi --> I["Improve"]:::box --> V
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Deployment is a **lifecycle**, not a single event.

A scenario: a support agent tested with 50 users works well. The product manager says "launch it to 50,000 customers next week." Now ask:

| What happens if… | Needed |
|---|---|
| 1,000 users arrive at once? | Scaling, rate limits, queues |
| The LLM provider is down? | Timeouts, retries, fallback |
| It gives a wrong refund promise? | Guardrails, approval, monitoring |
| Costs triple? | Cost tracking, budgets, alerts |
| A user tries to extract other users' data? | Security, access control |
| Something breaks at 2 AM? | Logs, alerts, rollback |

**Example**
The 50-user pilot never hit the provider's rate limit. At launch traffic it did, and half the requests failed with 429 errors.

**Where it's used**
Every move from demo to product.

**Common mistake**
Treating deployment as "upload the code somewhere".

**Interview questions**
1. **Q:** Why is a working prototype not production-ready? **A:** It has not been tested for scale, failures, security, cost or monitoring.
2. **Q:** Why call deployment a lifecycle? **A:** After release you monitor, learn and redeploy continuously.
3. **Q:** First production risks for an LLM app? **A:** Rate limits, provider outages, wrong outputs, cost spikes, security abuse.
4. **Q:** What turns a pilot into a product? **A:** Readiness checks, observability, controls and operational ownership.
5. **Q:** Who owns an agent after launch? **A:** A named team that monitors and maintains it.

**In one line**
Shipping is the start of operating the agent, not the end of building it.

---

## 2. Five parts of deployment readiness

**What it is**
A **deployment-ready** agent has passed checks in five areas.

**How it works**
```mermaid
flowchart TB
    R["Deployment ready"]:::hi --> V["1. Validation and testing"]:::box
    R --> C["2. Control mechanisms"]:::box
    R --> M["3. Monitoring"]:::box
    R --> S["4. Security and compliance"]:::box
    R --> H["5. Human in the loop"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Part | Why | Examples |
|---|---|---|
| **1. Validation and testing** | An agent can fail at many points (input, retrieval, model, tools, output) | Unit tests for tools, eval sets ([topic 11](../11-evals/README.md)), adversarial inputs, load tests |
| **2. Control mechanisms** | Agents can loop, overspend or take wrong actions | Step limits, timeouts, budgets, allow-listed tools, output validation, kill switch |
| **3. Monitoring** | Production brings new users, data and failure modes | Traces, metrics, alerts on agent, system and user behavior ([topic 12](../12-observability/README.md)) |
| **4. Security and compliance** | Agents touch data and systems | Least-privilege access, secrets management, audit logs, data residency, PII handling ([topic 16](../16-ai-security/README.md)) |
| **5. Human in the loop** | Some actions need human judgment | Approval for refunds, payments, external messages ([topic 13](../13-agentic-ux/README.md)) |

**Example**
"A support agent passed 95% of eval cases, has no step limit, logs only final answers, and can issue refunds of any size." Is it ready? No: no control on loops, weak observability, and an unbounded high-risk action without approval.

**Where it's used**
Go/no-go reviews before launch.

**Common mistake**
Passing evals and calling it ready. Evals cover only part 1.

**Interview questions**
1. **Q:** Five components of agent deployment readiness? **A:** Validation/testing, controls, monitoring, security/compliance, human in the loop.
2. **Q:** Example control mechanisms? **A:** Step limits, timeouts, cost budgets, tool allow-lists, output validation.
3. **Q:** Why monitor if tests pass? **A:** Production inputs and conditions differ from tests.
4. **Q:** What compliance questions matter? **A:** What data is used, where it is stored, who can access it, can actions be audited.
5. **Q:** Good candidates for human approval? **A:** Irreversible, high-cost, external or sensitive actions.

**In one line**
Tested, controlled, observed, secured, and supervised where it matters.

---

## 3. A production readiness checklist

**What it is**
A practical checklist to review before launch.

**How it works**
| Area | Check |
|---|---|
| **Functional** | Eval set passes agreed thresholds · edge cases and abstention tested · tools tested alone |
| **Operational** | Timeouts and retries · rate-limit handling · fallback model · load tested · rollback plan · on-call owner |
| **User and product** | Clear scope shown to users · error messages · human handoff · feedback buttons |
| **Safety and control** | Step and cost limits · guardrails · approval for risky actions · prompt injection tests |
| **Organizational** | Data privacy review · legal/compliance sign-off · cost budget approved · support team briefed |

```mermaid
flowchart LR
    C["Checklist"]:::box --> G{"All critical items pass?"}:::hi
    G -- "Yes" --> L["Launch (gradually)"]:::box
    G -- "No" --> F["Fix first"]:::box --> C
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Final question before launch:** "If this agent fails at 2 AM, will we know, can we limit the damage, and can we roll back?"

**Example**
A team finds it has no owner for overnight alerts. Launch moves to business hours only until on-call is arranged.

**Where it's used**
Release reviews.

**Common mistake**
A checklist that nobody is responsible for. Each item needs an owner.

**Interview questions**
1. **Q:** Five areas of a readiness checklist? **A:** Functional, operational, user/product, safety/control, organizational.
2. **Q:** Name an operational check. **A:** Rollback plan, load test, rate-limit handling, on-call owner.
3. **Q:** Name an organizational check. **A:** Privacy review or approved cost budget.
4. **Q:** Why launch gradually? **A:** To limit the impact of unknown problems.
5. **Q:** Key 2 AM question? **A:** Will we know, can we limit damage, can we roll back?

**In one line**
A checklist with owners turns "I think it's ready" into "we checked it's ready".

---

## 4. Traditional deployment vs agent deployment

**What it is**
Agents add new problems on top of normal software deployment.

**How it works**
| Traditional software | Agentic AI |
|---|---|
| Same input → same output | Same input can give different outputs |
| Logic is in code | Behavior also depends on prompts, models and data |
| Versions: code | Versions: code **and** prompts, models, tools, knowledge base |
| Cost per request roughly fixed | Cost varies by tokens and steps |
| Fails loudly (errors) | Can fail quietly (fluent wrong answers) |
| Tests: pass/fail | Tests: evals with scores and judgment |
| Provider updates rarely matter | A model update can change behavior |

```mermaid
flowchart LR
    C["Code"]:::box --> A["Agent behavior"]:::hi
    P["Prompts"]:::box --> A
    M["Model + version"]:::box --> A
    T["Tools"]:::box --> A
    K["Knowledge base"]:::box --> A
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
No code changed, but the agent's answers got worse: the knowledge base was re-indexed with a different chunk size. Versioning only code would never show why.

**Where it's used**
Release management for LLM apps (often called LLMOps).

**Common mistake**
Changing prompts directly in production without versioning or testing.

**Interview questions**
1. **Q:** What must be versioned for an agent? **A:** Code, prompts, model and its version, tools, and knowledge-base data.
2. **Q:** Why can agents fail quietly? **A:** They can return fluent but wrong answers without errors.
3. **Q:** Why does cost vary per request? **A:** Different token counts and numbers of steps.
4. **Q:** What is LLMOps? **A:** Practices for deploying, monitoring and improving LLM applications.
5. **Q:** How can behavior change without a code change? **A:** Model updates, prompt edits or knowledge-base changes.

**In one line**
For agents, the "version" is code + prompt + model + tools + data.

---

## 5. Hosting vs deployment

**What it is**
**Hosting** is where something runs. **Deployment** is the whole process of releasing it safely and making it usable.

**How it works**
| Hosting | Deployment |
|---|---|
| A server, container platform or serverless function | Packaging, configuration, secrets, release, exposure, monitoring, rollback |
| "It runs somewhere" | "Users can rely on it" |

Think in two dimensions: **where it runs** (laptop, VM, container platform, serverless, on-premises) and **how it is released** (manual, CI/CD, gradual rollout).

```mermaid
flowchart LR
    H["Hosting:<br/>where it runs"]:::box --> D["Deployment:<br/>release + config + exposure<br/>+ monitoring + rollback"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Putting a Streamlit app on a free hosting service is hosting. Adding a secrets setting for the API key, a health check, logging and a way to roll back makes it a deployment.

**Where it's used**
Every release discussion.

**Common mistake**
Saying "it's deployed" when it only runs, with no monitoring or rollback.

**Interview questions**
1. **Q:** Hosting vs deployment? **A:** Hosting is where it runs; deployment is the full release process around it.
2. **Q:** Give hosting options. **A:** Virtual machines, container platforms, serverless functions, managed app platforms.
3. **Q:** What does deployment add beyond hosting? **A:** Configuration, secrets, exposure, monitoring and rollback.
4. **Q:** Where should production API keys go? **A:** The platform's secret store, injected as environment variables.
5. **Q:** Why care about rollback? **A:** To recover quickly from a bad release.

**In one line**
Hosting is a place; deployment is a process.

---

## 6. A basic production agent architecture

**What it is**
What surrounds the agent in a real system.

**How it works**
```mermaid
flowchart LR
    U["Users"]:::box --> UI["UI<br/>(web, chat, WhatsApp)"]:::box --> GW["API layer<br/>auth, rate limits, validation"]:::box --> AG["Agent service<br/>(orchestration)"]:::hi
    AG --> LLM["LLM provider<br/>or self-hosted model"]:::box
    AG --> TL["Tools / MCP servers"]:::box
    AG --> DB[("Databases:<br/>app data, vector store,<br/>memory, checkpoints")]:::box
    AG --> OB["Observability:<br/>logs, traces, metrics"]:::box
    AG --> HQ["Human review queue"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Prototype: `User → LLM → Response`. Production: everything in the diagram. **Productionization means building the system around the model, not just deploying the model.**

**Example**
A WhatsApp order bot: WhatsApp → webhook API (checks signature, rate-limits) → agent service (LangGraph) → order database tool + LLM → reply; traces to a tracing tool; refunds above a limit go to a human queue.

**Where it's used**
System design interviews and real builds (see the [AI system design checklist](../03-genai-tech-stack/README.md)).

**Common mistake**
Letting the front end call the LLM provider directly with the API key in the browser. The key leaks. Always go through your own backend.

**Interview questions**
1. **Q:** Main components around a production agent? **A:** UI, API layer, agent service, model, tools, databases, observability, human review.
2. **Q:** What does the API layer do? **A:** Authentication, rate limiting, input validation, routing.
3. **Q:** Why not call the LLM from the browser? **A:** It exposes the API key and bypasses your controls.
4. **Q:** What does the agent need to store? **A:** App data, embeddings, memory, checkpoints and logs.
5. **Q:** What is productionization? **A:** Building reliability, security and operations around the model.

**In one line**
The model is one box; production is everything around it.

---

## 7. Three ways to expose an agent

**What it is**
How users or other systems reach the agent.

**How it works**
| Way | What it is | Good when |
|---|---|---|
| **Static / web UI** | A chat page or app (Streamlit, React) | The agent is a user-facing product |
| **API endpoint** | An HTTP endpoint other apps call | Many apps or channels need the same agent |
| **Backend integration** | Agent runs inside existing systems (CRM, ticketing, workflows) | Deep integration with business processes |

```mermaid
flowchart TB
    A["Agent"]:::hi --> W["Web UI"]:::box
    A --> P["REST API<br/>/chat"]:::box
    A --> B["Inside CRM / n8n workflow"]:::box
    P --> M1["Mobile app"]:::box
    P --> M2["WhatsApp bot"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
One `/chat` API serves the website widget, the mobile app and a WhatsApp bot, so the agent logic lives in one place.

**Where it's used**
Choosing an architecture early.

**Common mistake**
Building the agent logic inside the UI code, so every new channel needs a copy.

**Interview questions**
1. **Q:** Three ways to expose an agent? **A:** A UI, an API endpoint, or integration into backend systems.
2. **Q:** Why expose an agent as an API? **A:** So many clients and channels reuse one agent.
3. **Q:** When is backend integration best? **A:** When the agent must act inside existing business workflows.
4. **Q:** Risk of putting agent logic in the UI? **A:** Duplication and inconsistent behavior across channels.
5. **Q:** Can you combine them? **A:** Yes, usually an API with several front ends.

**In one line**
Put the agent behind an API, then add as many front ends as you need.

---

## 8. 🔭 Wrapping an agent in an API with FastAPI

**What it is**
**FastAPI** is a Python web framework for building APIs quickly, with request validation through Pydantic and automatic interactive docs.

**How it works**
```python
# app.py
from fastapi import FastAPI, HTTPException
from pydantic import BaseModel, Field

app = FastAPI(title="Support Agent API")

class ChatRequest(BaseModel):
    thread_id: str = Field(min_length=1)
    message: str = Field(min_length=1, max_length=2000)    # input limits

class ChatResponse(BaseModel):
    reply: str

@app.get("/health")
def health():
    return {"status": "ok"}                                 # for load balancers and uptime checks

@app.post("/chat", response_model=ChatResponse)
def chat(req: ChatRequest):
    try:
        result = agent.invoke(                              # your agent (e.g. a LangGraph graph)
            {"messages": [{"role": "user", "content": req.message}]},
            {"configurable": {"thread_id": req.thread_id}},
        )
        return ChatResponse(reply=result["messages"][-1].content)
    except Exception:
        raise HTTPException(status_code=503, detail="Agent temporarily unavailable")
```
```bash
uvicorn app:app --host 0.0.0.0 --port 8000
# interactive docs at http://localhost:8000/docs
```
```mermaid
flowchart LR
    C["Client"]:::box -->|"POST /chat {thread_id, message}"| F["FastAPI<br/>validates with Pydantic"]:::hi --> A["Agent"]:::box --> F -->|"{reply}"| C
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A Streamlit front end and an n8n workflow both call `POST /chat`; the agent code exists once.

**Where it's used**
Most Python AI services.

**Common mistake**
Returning raw exception messages (stack traces, internal paths) to users. Log details; return a safe message.

**Interview questions**
1. **Q:** Why FastAPI for AI services? **A:** Fast to build, Pydantic validation, async support, automatic docs.
2. **Q:** What runs a FastAPI app? **A:** An ASGI server such as Uvicorn.
3. **Q:** Why a `/health` endpoint? **A:** So platforms can check the service is alive.
4. **Q:** Why validate request size? **A:** To block abuse and control token cost.
5. **Q:** Where are the auto-generated docs? **A:** At `/docs`.

**In one line**
FastAPI turns your agent into a validated HTTP service.

---

## 9. 🔭 Packaging with Docker

**What it is**
**Docker** packages your app with its Python version and dependencies into an **image**. A running image is a **container**. It runs the same on your laptop and on a server.

**How it works**
```dockerfile
# Dockerfile
FROM python:3.12-slim
WORKDIR /app
COPY requirements.txt .
RUN pip install --no-cache-dir -r requirements.txt
COPY . .
EXPOSE 8000
CMD ["uvicorn", "app:app", "--host", "0.0.0.0", "--port", "8000"]
```
```text
# .dockerignore  (keep secrets and junk out of the image)
.env
.venv
__pycache__
.git
```
```bash
docker build -t support-agent:1.0 .
docker run -p 8000:8000 --env-file .env support-agent:1.0    # secrets passed at run time
```
```mermaid
flowchart LR
    D["Dockerfile"]:::box -->|"docker build"| I["Image<br/>support-agent:1.0"]:::hi -->|"docker run"| C["Container"]:::box --> P["Any server or<br/>container platform"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Term | Meaning |
|---|---|
| Image | A packaged, read-only template |
| Container | A running instance of an image |
| Registry | Where images are stored and shared |
| Volume | Storage that survives container restarts |
| Tag | A version label like `:1.0` |

**Example**
"It works on my machine" disappears: the same image runs in CI tests and in production.

**Where it's used**
Almost all modern deployments; container platforms and many PaaS services run Docker images.

**Common mistake**
Copying `.env` into the image. Anyone with the image gets your keys. Use `.dockerignore` and pass secrets at run time.

**Interview questions**
1. **Q:** Image vs container? **A:** An image is the package; a container is a running instance of it.
2. **Q:** Why use Docker for AI apps? **A:** Reproducible environments and easy deployment anywhere.
3. **Q:** How should secrets reach a container? **A:** Environment variables or a secret store at run time, never baked into the image.
4. **Q:** What is `.dockerignore` for? **A:** Excluding files like `.env` and virtual environments from the build.
5. **Q:** How do you keep data when a container restarts? **A:** Use a volume or an external database.

**In one line**
Docker ships the same working environment everywhere, minus the secrets.

---

## 10. Serverless deployment

**What it is**
**Serverless** platforms run your code on demand; you do not manage servers, and you usually pay per request or execution time.

**How it works**
| Advantages | Things to consider |
|---|---|
| No servers to manage | **Execution time limits** (long agent runs can exceed them) |
| Scales automatically with traffic | **Cold starts** (first request after idle is slower) |
| Pay for use | **Stateless**: memory and checkpoints must live in an external store |
| Good for bursty traffic | Large dependencies or models may not fit |
| | Streaming and long connections may be limited |

```mermaid
flowchart LR
    R["Request"]:::box --> F["Function starts<br/>(maybe cold start)"]:::hi --> L["Calls LLM API + tools"]:::box --> S[("External state store")]:::box
    F --> X["Response, then function stops"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Can every AI workload move to serverless? No.** It depends on run time, state, model size, latency needs and cost at steady high traffic.

**Example**
A short "classify this ticket" call fits serverless well. A 10-minute research agent with many tool calls is better as a container service or a background job with a queue.

**Where it's used**
Lightweight LLM endpoints, webhooks, scheduled jobs.

**Common mistake**
Keeping conversation memory in a variable inside a serverless function. It disappears between invocations.

**Interview questions**
1. **Q:** What is serverless? **A:** Running code on demand without managing servers, often billed per use.
2. **Q:** Two limits for agents on serverless? **A:** Execution time limits and statelessness (also cold starts).
3. **Q:** What is a cold start? **A:** Extra delay when a function instance starts after being idle.
4. **Q:** Where must agent state live on serverless? **A:** In an external database or store.
5. **Q:** When is serverless a poor fit? **A:** Long-running agents, large local models, steady high traffic.

**In one line**
Serverless is great for short, stateless calls; long agents need other homes.

---

## 11. Scaling an agent

**What it is**
Handling more users without slowing down or failing.

**How it works**
| Approach | Meaning |
|---|---|
| **Vertical scaling** | A bigger machine (more CPU, RAM, GPU) |
| **Horizontal scaling** | More copies of the service behind a **load balancer** |
| **Stateless services** | Any copy can serve any request because state lives in shared storage |
| **Queues and workers** | Long tasks go into a queue; workers process them in the background |
| **Rate limiting and quotas** | Protect your service and your LLM budget |
| **Caching** | Reuse answers or embeddings for repeated requests |

```mermaid
flowchart LR
    U["Users"]:::box --> LB["Load balancer"]:::hi
    LB --> A1["Agent service copy 1"]:::box
    LB --> A2["Agent service copy 2"]:::box
    LB --> A3["Agent service copy 3"]:::box
    A1 --> DB[("Shared state:<br/>checkpoints, memory")]:::box
    A2 --> DB
    A3 --> DB
    A1 --> Q["Queue → workers<br/>(long tasks)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
For large distributed systems, **horizontal scaling** is usually central. But scaling creates a new problem: with 10 requests you can read every log; with 100,000 you need aggregated metrics, distributed traces, centralized logs, alerts and dashboards ([topic 12](../12-observability/README.md#13--observability-at-scale)).

Also remember: your **LLM provider's rate limits** are often the real ceiling, not your servers.

**Example**
Three service copies handle web traffic, but they all share one provider account with a tokens-per-minute limit. A queue smooths bursts so requests wait instead of failing.

**Where it's used**
Any agent with growing traffic.

**Common mistake**
Storing conversation state in one server's memory. With a load balancer, the next message may go to a different copy that does not know the conversation.

**Interview questions**
1. **Q:** Vertical vs horizontal scaling? **A:** Bigger machine vs more machines.
2. **Q:** Why must scaled services be stateless? **A:** So any instance can handle any request.
3. **Q:** When use a queue? **A:** For long or bursty tasks, to process them reliably in the background.
4. **Q:** What often limits LLM app scaling? **A:** Provider rate limits and cost, not only your servers.
5. **Q:** What observability changes at scale? **A:** You rely on aggregation, distributed tracing and alerts.

**In one line**
Scale out with stateless copies, queue the long work, and watch the provider limits.

---

## 12. Running your own model with Ollama

**What it is**
Cloud APIs are not the only option. **Ollama** is a tool that downloads and runs open-weight models on your own machine or server and exposes them through a local HTTP API.

**How it works**
```mermaid
flowchart LR
    A["Application"]:::box -->|"HTTP"| O["Ollama<br/>localhost:11434"]:::hi --> M["Local model<br/>(e.g. a small Llama)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Demo walkthrough (theory):
1. Install Ollama from its official site.
2. Run a small model in a terminal: `ollama run llama3.2:1b` (bigger models need much more RAM or GPU memory; a small one avoids memory problems on a laptop).
3. Chat in the terminal to confirm it works; exit with Ctrl + D.
4. While Ollama is running, call its API from another terminal or from Python:

```python
import requests

resp = requests.post("http://localhost:11434/api/generate",
                     json={"model": "llama3.2:1b",
                           "prompt": "What is artificial intelligence? Explain in three sentences.",
                           "stream": False},
                     timeout=120)
print(resp.json()["response"])
```
Now the model is a **local service** that an application or agent can call, like a cloud API, but running on infrastructure you control. Ollama also offers an OpenAI-compatible endpoint, so many SDKs and frameworks can point to it with a different base URL.

**Example**
A hospital prototype keeps patient notes on-premises by using a local model for summarization.

**Where it's used**
Privacy-sensitive work, offline use, experimentation, cost control at high volume.

**Common mistake**
Expecting a small local model to match a large cloud model's quality. Test on your own eval set before switching.

**Interview questions**
1. **Q:** What is Ollama? **A:** A tool to run open-weight LLMs locally with a simple HTTP API.
2. **Q:** Default Ollama API address? **A:** `http://localhost:11434`.
3. **Q:** Why run a model yourself? **A:** Data control, privacy, offline use, cost at scale, customization.
4. **Q:** Main trade-off? **A:** You manage hardware, scaling, updates and security, and quality may be lower.
5. **Q:** How can existing code use a local model? **A:** Through Ollama's API or its OpenAI-compatible endpoint.

**In one line**
Ollama makes a local model look like an API you own.

---

## 13. Cloud API vs self-hosted model

**What it is**
Choosing where the model runs.

**How it works**
| Consideration | Cloud API | Self-hosted |
|---|---|---|
| Infrastructure | Provider manages it | You manage it |
| Setup speed | Minutes | Days to weeks for production |
| Model quality | Access to the strongest models | Open-weight models (some very strong) |
| Data control | Data goes to the provider (check terms) | Data stays with you |
| Cost | Per token; easy to start | Hardware and staff; can be cheaper at steady high volume |
| Scaling | Provider handles it (within rate limits) | You handle it |
| Updates | Provider may update or retire models | You control versions |

```mermaid
flowchart LR
    Q{"Strict data rules or<br/>very high steady volume?"}:::hi -- "Yes" --> S["Consider self-hosted"]:::box
    Q -- "No" --> C["Start with a cloud API"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Many teams use **both**: a cloud model for hard reasoning, a self-hosted small model for cheap, high-volume or private steps.

**Example**
A startup begins with a cloud API to move fast. A year later, classification at millions of requests per day moves to a self-hosted small model to cut cost.

**Where it's used**
Architecture and cost decisions.

**Common mistake**
Comparing only token prices and forgetting GPU, engineering and on-call costs of self-hosting.

**Interview questions**
1. **Q:** When prefer self-hosting? **A:** Strict data control, offline needs, or steady very high volume.
2. **Q:** Hidden costs of self-hosting? **A:** Hardware, engineering time, monitoring, security, upgrades.
3. **Q:** Main risk of cloud APIs? **A:** Data leaves your system; provider changes, outages and rate limits.
4. **Q:** Can you mix both? **A:** Yes, by routing different tasks to different models.
5. **Q:** What decides quality fit? **A:** Your own eval results, not general claims.

**In one line**
Cloud to start fast; self-host when control or scale demands it.

---

## 14. Infrastructure as Code

**What it is**
Describing servers, databases, networks and permissions in **code files** instead of clicking in a console. Tools include Terraform, Pulumi and cloud-specific template languages.

**How it works**
```mermaid
flowchart LR
    F["IaC files<br/>(in Git)"]:::box --> R["Review + apply"]:::hi --> I["Real infrastructure:<br/>compute, database, network, permissions"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Benefit | Why it matters |
|---|---|
| Reproducibility | Create the same environment again |
| Consistency | Dev, staging and production match |
| Version control | See who changed what and when |
| Review | Infrastructure changes get code review |
| Recovery | Rebuild after a disaster from files |

**Example**
Imagine you manually created compute instances, a database, networks and permissions. Months later nobody remembers the settings, and staging differs from production. With IaC, the files are the record.

**Where it's used**
Any team with more than one environment.

**Common mistake**
Putting secrets in IaC files. Reference a secret store instead.

**Interview questions**
1. **Q:** What is Infrastructure as Code? **A:** Defining infrastructure in version-controlled code files.
2. **Q:** Main benefits? **A:** Reproducibility, consistency, version control, review and recovery.
3. **Q:** Name IaC tools. **A:** Terraform, Pulumi, cloud provider template languages.
4. **Q:** Where do secrets go? **A:** A secrets manager referenced by the IaC, not the files.
5. **Q:** Why does IaC help AI teams? **A:** Agents need many resources (databases, vector stores, queues); IaC keeps them consistent.

**In one line**
If infrastructure is code, it can be reviewed, repeated and rebuilt.

---

## 15. The deployment pipeline: CI/CD, safe rollouts and rollback

**What it is**
**CI/CD** (continuous integration / continuous delivery) automates testing and releasing every change.

**How it works**
```mermaid
flowchart LR
    C["Code + prompt change"]:::box --> G["Git (version control)"]:::box --> CI["CI: tests + eval set<br/>+ security scan"]:::hi --> B["Build Docker image"]:::box --> IAC["IaC applies infra changes"]:::box --> D["Deploy to staging,<br/>then production gradually"]:::box --> M["Monitor"]:::box
    M -. "problem" .-> RB["Rollback to last good version"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Practice | Meaning |
|---|---|
| Staging environment | A copy of production for final checks |
| **Canary release** | Send a small share of traffic (for example 5%) to the new version first |
| **Feature flag** | Turn a feature on or off without redeploying |
| **A/B test** | Compare two versions on real traffic with metrics ([topic 15](../15-metrics-and-roi/README.md)) |
| **Rollback** | Return quickly to the previous version |
| Eval gate | Block releases when eval scores drop ([topic 11](../11-evals/README.md#13--evals-in-the-development-loop-regression-tests-ci-and-online-evals)) |

**Example**
A new prompt goes to 5% of users behind a feature flag. Task success drops, so the flag is turned off in seconds: no redeploy needed.

**Where it's used**
Teams that release often.

**Common mistake**
No rollback plan, or rolling back only code while the prompt or model change stays live.

**Interview questions**
1. **Q:** What is CI/CD? **A:** Automated testing and delivery of every change.
2. **Q:** What is a canary release? **A:** Releasing to a small share of traffic first to catch problems.
3. **Q:** What is a feature flag? **A:** A switch that enables or disables a feature without redeploying.
4. **Q:** What should a CI pipeline for an agent include? **A:** Unit tests, an eval set, and security checks (also image build).
5. **Q:** What must a rollback cover for agents? **A:** Code, prompts, model versions and configuration.

**In one line**
Automate tests and releases, roll out gradually, and keep a fast way back.

---

## 16. Deployment patterns for AI features

**What it is**
Common ways to add an AI feature to an existing product.

**How it works**
| Pattern | What it is | Example |
|---|---|---|
| **Feature flags** | Ship the AI feature switched off; enable for some users | AI summaries only for beta users |
| **Direct integration** | The app calls the model API from its backend | A "rewrite" button calls an LLM endpoint |
| **Gateway / middleware** | A central AI gateway handles routing, keys, rate limits, logging and fallbacks for all apps | One gateway for every team's LLM calls |
| **Micro-frontend** | The AI UI is a separate, independently deployed piece of the front end | An assistant panel added to an existing web app |
| **Offline-first** | Works without network using local models or cached results, syncs later | Field-sales app with on-device suggestions |
| **Continuous delivery** | Small, frequent, automated releases | Weekly prompt improvements behind evals |

```mermaid
flowchart LR
    A1["App 1"]:::box --> GW["AI gateway<br/>keys · routing · limits · logs · fallback"]:::hi
    A2["App 2"]:::box --> GW
    GW --> M1["Model A"]:::box
    GW --> M2["Model B (fallback)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A company with five teams calling LLMs adds a gateway: keys live in one place, spending is tracked per team, and a provider outage switches traffic to a fallback model automatically.

**Where it's used**
Medium and large organizations adding AI to existing products.

**Common mistake**
Every team calling providers directly with their own keys and no shared logging or budgets.

**Interview questions**
1. **Q:** What does an AI gateway do? **A:** Centralizes model access: keys, routing, rate limits, logging, cost tracking and fallbacks.
2. **Q:** Why ship AI behind a feature flag? **A:** To enable it gradually and switch it off instantly.
3. **Q:** What is a micro-frontend? **A:** A separately deployed part of the UI, such as an AI panel.
4. **Q:** When is offline-first useful? **A:** For users with poor connectivity or strict data locality.
5. **Q:** Benefit of continuous delivery for prompts? **A:** Small, tested, reversible improvements.

**In one line**
Flags to control, gateways to centralize, small releases to stay safe.

---

## 17. Practice: design a production architecture

**Scenario:** you built an AI customer-support agent prototype (LLM + order lookup tool + FAQ retrieval). Now design it for production.

**Step 1: draw the architecture** with: 1) user interface, 2) API layer, 3) agent, 4) LLM, 5) tools, 6) databases, 7) observability, 8) human review, 9) deployment pipeline.

```mermaid
flowchart TB
    U["Customers"]:::box --> UI["Web chat + WhatsApp"]:::box --> API["FastAPI: auth, validation,<br/>rate limits"]:::box --> AG["Agent service (Docker,<br/>2+ copies, load balanced)"]:::hi
    AG --> LLM["LLM API + fallback model"]:::box
    AG --> T["Tools: orders API (read),<br/>refund API (write, needs approval)"]:::box
    AG --> V[("Vector store: FAQ")]:::box
    AG --> S[("Postgres: checkpoints,<br/>memory, tickets")]:::box
    AG --> HR["Human review queue"]:::box
    AG --> O["Tracing + metrics + alerts"]:::box
    CI["Git → CI (tests + evals) → image → staging → canary → prod"]:::box -.-> AG
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Step 2: answer the readiness questions**
- Has it been **validated**? (eval set, adversarial tests, load test)
- Are there **control mechanisms**? (step limit, timeouts, budgets, approval on refunds)
- Is it **observable**? (traces with request ids, p95 latency, cost per conversation, alerts)
- Is it **secure and compliant**? (least privilege, secrets manager, PII masking, audit log)
- Can it **roll back**? (previous image, prompt version, feature flag)

**A production agent is not just a model that gives good answers. It is a system that can be deployed, observed, controlled and improved.**

---

## 18. Cheat sheet

| Concept | Remember |
|---|---|
| Lifecycle | Build → validate → deploy → monitor → improve |
| Readiness (5) | Validation · controls · monitoring · security/compliance · human in the loop |
| Checklist areas | Functional · operational · user/product · safety/control · organizational |
| Agent vs traditional | Version code + prompts + model + tools + data; quiet failures; variable cost |
| Hosting vs deployment | Where it runs vs the whole safe release process |
| Architecture | UI → API layer → agent → LLM/tools/DB + observability + human review |
| Expose | UI · API endpoint · backend integration |
| FastAPI | Pydantic validation, `/health`, `/docs`, run with Uvicorn |
| Docker | Image vs container; `.dockerignore` `.env`; secrets at run time |
| Serverless | Pay per use, auto-scale; time limits, cold starts, stateless |
| Scaling | Horizontal + stateless + load balancer + queues; provider limits |
| Ollama | Local model at `localhost:11434`; `/api/generate` |
| Cloud vs self-hosted | Speed and quality vs control and steady-volume cost |
| IaC | Infrastructure in Git: reproducible, reviewable |
| CI/CD | Tests + evals → image → staging → canary → prod → rollback |
| Patterns | Feature flags · direct integration · AI gateway · micro-frontend · offline-first · continuous delivery |

[← Back to all topics](../README.md)
