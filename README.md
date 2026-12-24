![Agentic AI Engineering Notes](images/banner.png)

# Agentic AI Engineering Notes

A structured, beginner-friendly set of notes on **agentic AI engineering**: from Python foundations to building, evaluating and deploying AI agents.

I'm writing these as I learn. Every concept follows the same format so it's easy to study and revise:

> **What it is → How it works → Example → Where it's used → Common mistake → Interview questions → In one line**

Diagrams are written in [Mermaid](https://mermaid.js.org/), so GitHub draws them directly on the page.

---

## Who this is for
- Beginners moving into AI engineering from another field
- Developers who want a clear map of the agentic AI landscape
- Anyone preparing for junior AI / AI agent engineering interviews

## How to use these notes
1. Follow the topics **in order**: each one builds on the previous.
2. Read the diagram first, then the explanation and example.
3. Use the **interview questions** to test yourself before moving on.
4. Try the code examples yourself (Google Colab is enough to start).

---

## The learning path

```mermaid
flowchart LR
    A["Foundations<br/>Python, AI basics"]:::box --> B["LLM Apps<br/>prompting, APIs, RAG"]:::box --> C["Agents<br/>frameworks, multi-agent, MCP"]:::hi --> D["Production<br/>evals, observability, deployment"]:::box --> E["Advanced<br/>security, reliability, autonomy"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

---

## Topics

**Status:** ✅ Learned · 📘 Concepts learned, hands-on next · 🔜 Coming next

Every topic page ends with a **cheat sheet** for quick revision.

### Stage 1 · Foundations
| # | Topic | What's inside | Status |
|---|---|---|---|
| 01 | [Python for AI](01-python-for-ai/README.md) | Data types, collections, logic, functions, files, JSON, errors, debugging, classes | ✅ |
| 02 | [AI Foundations](02-ai-foundations/README.md) | AI → ML → DL → GenAI → agentic AI, tokens, embeddings, attention, transformers, agent loop, CoT, ReAct | ✅ |
| 03 | [GenAI Tech Stack](03-genai-tech-stack/README.md) | 4-layer stack, system-level thinking, infrastructure, observability, security, data, guardrails, choosing and customizing models, benchmarks, bias, data governance | ✅ |

### Stage 2 · Building LLM Applications
| # | Topic | What's inside | Status |
|---|---|---|---|
| 04 | [Prompt Engineering](04-prompt-engineering/README.md) | Prompt anatomy, context window, zero/one/few-shot, prompt debugging, structured reasoning | ✅ |
| 05 | [LLM APIs and Tool Calling](05-llm-apis-and-tool-calling/README.md) | API calls, keys and `.env`, messages and roles, settings, tokens and cost, structured output, tool calling loop, tool design, retries and fallbacks, streaming | 📘 |
| 06 | [RAG](06-rag/README.md) | Loading, chunking, embeddings, vector databases, retrieval, grounding, query vs prompt, LCEL, RAG vs fine-tuning, **RAG evaluation** (Precision@k, Recall@k, MRR, faithfulness, Ragas), hybrid search and reranking, **multimodal RAG**, demos | 📘 |

### Stage 3 · Building Agents
| # | Topic | What's inside | Status |
|---|---|---|---|
| 07 | [Agent Frameworks](07-agent-frameworks/README.md) | LangChain, LangGraph, CrewAI, AutoGen, Agno: what each is and when to use it. Deep dives with demos: [LangChain](07-agent-frameworks/langchain.md), [LangGraph](07-agent-frameworks/langgraph.md), [CrewAI](07-agent-frameworks/crewai.md), [AutoGen](07-agent-frameworks/autogen.md), [Agent Memory](07-agent-frameworks/memory.md) | 📘 |
| 08 | [Multi-Agent Systems](08-multi-agent-systems/README.md) | Part I: agentic RAG, decision loop with retry limit, controller vs tool calling, agent harness, single vs multi-agent, supervisor pattern, AutoGPT, research pattern, runnable demos. Deep dive: [A2A protocol](08-multi-agent-systems/a2a.md) · [Part II](08-multi-agent-systems/part-2.md): serial, parallel and hybrid workflows, role-based research team, cross-framework A2A | 📘 |
| 09 | [Workflow Automation](09-workflow-automation/README.md) | n8n: triggers, items and expressions, AI Agent node, tools, memory, human in the loop, MCP nodes, production, n8n vs Zapier vs LangChain | 📘 |
| 10 | [Model Context Protocol (MCP)](10-mcp/README.md) | Host, client, server, JSON-RPC, transports, tools, resources, prompts, FastMCP, clients, LLM + MCP agents, security, 2026 spec changes | 📘 |

### Stage 4 · Production
| # | Topic | What's inside | Status |
|---|---|---|---|
| 11 | [Evaluating AI Agents](11-evals/README.md) | Datasets, evaluators, LLM-as-a-judge, datasets from user logs, LangSmith experiments, agent trajectory evals, evals in CI | 📘 |
| 12 | [Observability and AgentOps](12-observability/README.md) | Logs, metrics, traces, structured events, LangSmith tracing, p95 latency, debugging loop, feedback, privacy in logs | 📘 |
| 13 | [Agentic UX and Trust](13-agentic-ux/README.md) | Autonomy vs control, planned actions, confidence, decision factors, approve/edit/cancel/undo, error UX, ethics, design to code, travel agent walkthrough | 📘 |
| 14 | [Deployment and LLMOps](14-deployment/README.md) | Readiness, architecture, FastAPI, Docker, serverless, scaling, Ollama, IaC, CI/CD, rollouts, deployment patterns · [first deployment guide](14-deployment/first-deploy.md) | 📘 |
| 15 | [Metrics, ROI and Go-to-Market](15-metrics-and-roi/README.md) | Agent OKRs, task success, cost per outcome, token cost, ROI and payback, A/B tests, pricing, Lean Canvas, GTM | 📘 |

### Stage 5 · Advanced
| # | Topic | What's inside | Status |
|---|---|---|---|
| 16 | [AI Security and Reliability](16-ai-security/README.md) | Trust boundaries, prompt injection, least privilege, OWASP LLM Top 10 (2026), OWASP Agentic Top 10, guardrails, secrets, red teaming | 📘 |
| 17 | [Autonomous AI Systems](17-autonomous-systems/README.md) | Adaptive agents, traces to skills, where to adapt, self-correction, long-running agents, oversight at scale | 📘 |


---

## Projects

| Project | What it shows | Link |
|---|---|---|
| **MarketMind** (capstone project) | Four AI agents turn a short business brief into a go-to-market plan in Google Docs, with source links. Built twice, in n8n and in CrewAI, sharing one MCP server for web research | [Repo](https://github.com/charanbabareddy-dot/marketmind) · [Live demo video](https://youtu.be/WSJlt1nK6Co) |
| Analyzing Customer Orders | Python data analysis of customer orders and buying patterns | [Repo](https://github.com/charanbabareddy-dot/customer-orders-analysis.) |
| Text-Based Adventure Game | Python logic (variables, lists, loops, conditions, functions), built with GitHub Copilot | [Repo](https://github.com/charanbabareddy-dot/python-adventure-game) |

Learning demos: RAG evaluation in [06 · demos](06-rag/demos/README.md), LangChain, LangGraph and CrewAI in [07 · demos](07-agent-frameworks/demos/README.md), agentic RAG, tool calling and a supervisor team in [08 · demos](08-multi-agent-systems/demos/README.md).

Agent projects: [AI lead qualification agent (n8n)](https://github.com/charanbabareddy-dot/ai-lead-qualification-agent-n8n), [gym front desk agent (LangGraph)](https://github.com/charanbabareddy-dot/gym-front-desk-agent), [A2A protocol demo](https://github.com/charanbabareddy-dot/a2a-protocol-demo).

---

## Good to know
- These are **learner's notes**. I verify concepts carefully, but tools and APIs change fast: always check the official documentation before relying on code examples.
- Interview questions are **commonly asked** at junior level; they are not guaranteed to appear in any specific interview.
- Found a mistake? Feel free to open an issue.

---

**License:** notes and images are shared under [CC BY 4.0](LICENSE). You can reuse them with credit.

**Author:** D. Charan Baba Reddy · [LinkedIn](https://www.linkedin.com/in/charan-baba-reddy-4643842b1)
