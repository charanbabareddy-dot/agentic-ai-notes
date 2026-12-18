# 15 · Metrics, ROI and Go-to-Market for AI Agents

![Metrics and ROI overview](../images/15-metrics-and-roi.png)

How to prove an AI agent is **worth it**: the right success metrics, cost per outcome, ROI and payback, A/B tests, pricing an AI product, and taking it to market. This is where engineering meets business decisions.

> **Status:** 📘 Concepts learned · theory notes with worked examples. **All money and token figures on this page are made-up teaching numbers**, not real prices or benchmarks; plug in your own.
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

[← Back to all topics](../README.md)

## Contents
1. [Is the agent really successful? Four questions](#1-is-the-agent-really-successful-four-questions)
2. [Agent OKRs: objectives and key results](#2-agent-okrs-objectives-and-key-results)
3. [From business goal to agent behavior to system design](#3-from-business-goal-to-agent-behavior-to-system-design)
4. [Value metrics and task success rate](#4-value-metrics-and-task-success-rate)
5. [Cost metrics: cost per interaction vs cost per successful outcome](#5-cost-metrics-cost-per-interaction-vs-cost-per-successful-outcome)
6. [Where the tokens go, and how to cut cost](#6-where-the-tokens-go-and-how-to-cut-cost)
7. [Reliability metrics](#7-reliability-metrics)
8. [ROI and payback period: a worked business case](#8-roi-and-payback-period-a-worked-business-case)
9. [A/B testing agents](#9-ab-testing-agents)
10. [Continuous evaluation routine](#10-continuous-evaluation-routine)
11. [Pricing AI products](#11-pricing-ai-products)
12. [Tiered pricing and token budgets](#12-tiered-pricing-and-token-budgets)
13. [Lean thinking and the Lean Canvas](#13-lean-thinking-and-the-lean-canvas)
14. [Go-to-market (GTM) for an AI agent](#14-go-to-market-gtm-for-an-ai-agent)
15. [🔭 Post-launch metrics and product readiness](#15--post-launch-metrics-and-product-readiness)
16. [Cheat sheet](#16-cheat-sheet)

---

## 1. Is the agent really successful? Four questions

**What it is**
"The agent works" is not a business answer. Ask four questions.

**How it works**
```mermaid
flowchart LR
    Q1["1. Value<br/>Does it solve the problem?"]:::box --> Q2["2. Cost<br/>What does each outcome cost?"]:::box --> Q3["3. Reliability<br/>Can we depend on it?"]:::box --> Q4["4. Business impact<br/>Is it worth more than it costs?"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**One metric is never enough.** A very accurate agent that costs ₹50 per answer, or a cheap one that fails a third of the time, can both be bad products.

**Example**
A support agent's answers are 92% correct, yet customer complaints rise: it is slow (p95 of 20 s) and escalates too late.

**Where it's used**
Launch decisions, quarterly reviews, investor and leadership updates.

**Common mistake**
Reporting only accuracy.

**Interview questions**
1. **Q:** Four questions for agent success? **A:** Value, cost, reliability and business impact.
2. **Q:** Why is accuracy alone not enough? **A:** Cost, speed and reliability also decide if the product works for users and the business.
3. **Q:** Who cares most about each? **A:** Users about value and speed, finance about cost, operations about reliability, leadership about impact.
4. **Q:** Can a highly accurate agent fail as a product? **A:** Yes, if it is too slow, costly or unreliable.
5. **Q:** What ties them together? **A:** Return on investment.

**In one line**
Successful means valuable, affordable, dependable and worth it.

---

## 2. Agent OKRs: objectives and key results

**What it is**
**OKRs** connect a goal to measurable results. The **objective** is qualitative ("what we want"); **key results** are numbers with targets ("how we know").

**How it works**
Three dimensions for agent key results:

| Dimension | Question | Example key result |
|---|---|---|
| **Value** | Is it creating business value? | Resolve 60% of order-status queries without a human |
| **Cost** | How expensive is it to run? | Cost per resolved query under ₹5 |
| **Reliability** | Can we depend on it? | p95 response time under 4 s; tool error rate under 1% |

```mermaid
flowchart TB
    O["Objective:<br/>Make order support faster and cheaper"]:::hi --> K1["KR1: 60% resolved without a human"]:::box
    O --> K2["KR2: cost per resolution < ₹5"]:::box
    O --> K3["KR3: p95 latency < 4 s"]:::box
    O --> K4["KR4: CSAT ≥ 4.2 / 5"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Metric ≠ OKR.** "Average latency" is a metric. "Reduce p95 latency to under 4 seconds by March" is a key result: it has a target and a deadline and serves an objective.

**Why agent OKRs are different:** agents are probabilistic, costs vary per request, and quality can drift with model or data changes, so key results must cover value, cost **and** reliability together.

**Example**
Practice: classify these. "Tokens per conversation" → cost metric. "Escalation rate below 15%" → value/reliability key result. "Use the newest model" → neither (it is a tactic, not an outcome).

**Where it's used**
Planning and reviewing AI projects.

**Common mistake**
Key results that measure activity ("deploy 3 agents") instead of outcomes ("cut handling time by 30%").

**Interview questions**
1. **Q:** What is an OKR? **A:** An objective (qualitative goal) with measurable key results.
2. **Q:** Metric vs key result? **A:** A metric is a measurement; a key result is a target for a metric that serves an objective.
3. **Q:** Three dimensions for agent OKRs? **A:** Value, cost and reliability.
4. **Q:** Why are agent OKRs different? **A:** Outputs vary, costs vary per request and quality can drift.
5. **Q:** Bad key result example? **A:** "Launch the chatbot" (activity, not outcome).

**In one line**
Objectives say where, key results say how far, across value, cost and reliability.

---

## 3. From business goal to agent behavior to system design

**What it is**
A chain that links what the business wants to how you build the agent.

**How it works**
```mermaid
flowchart LR
    G["Business goal"]:::box --> K["Key result"]:::box --> M["Metric"]:::box --> B["Expected agent behavior"]:::hi --> S["System design choices"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Step | Example |
|---|---|
| Business goal | Reduce support cost without hurting satisfaction |
| Key result | 50% of refund-status queries resolved automatically, CSAT ≥ 4.2 |
| Metric | Resolution rate, CSAT, escalation rate |
| Expected behavior | Looks up the real order status before answering; escalates angry or complex cases fast |
| System design | Order lookup tool (read-only), sentiment check, escalation rule, human queue, traces on every tool call |

**Accuracy does not equal business success.** An agent can answer every policy question correctly and still not reduce cost if customers ask for a human anyway.

**Example**
A goal of "fewer repeat contacts" changes design: the agent must confirm the issue is solved and send a summary, not just answer.

**Where it's used**
Turning stakeholder goals into engineering requirements.

**Common mistake**
Starting from the technology ("let's use multi-agent") instead of the goal.

**Interview questions**
1. **Q:** How do business goals shape agent design? **A:** Goals define key results and metrics, which define required behaviors and therefore components.
2. **Q:** Why can an accurate agent fail to deliver value? **A:** Users may still escalate, or it may not address the actual business problem.
3. **Q:** Example of behavior derived from a goal? **A:** "Escalate angry customers within 2 turns" from a satisfaction goal.
4. **Q:** What should come first: goal or architecture? **A:** The goal.
5. **Q:** What links technical metrics to business metrics? **A:** The key results chosen for the objective.

**In one line**
Goal → key result → metric → behavior → design.

---

## 4. Value metrics and task success rate

**What it is**
Metrics that show whether the agent produces a **valuable outcome**.

**How it works**
| AI metric | Business metric it supports |
|---|---|
| Task success rate | Cost per ticket, customer satisfaction |
| Resolution without human (deflection) | Support headcount needed |
| Escalation rate | Human workload, wait times |
| Time to resolution | Customer satisfaction, retention |
| Lead qualification accuracy | Sales conversion |

**Task success rate**
```text
Task success rate = successful tasks ÷ total tasks × 100
```

**Mini exercise (made-up numbers):** 1,000 conversations: 720 fully resolved by the agent, 180 correctly escalated to humans, 100 failed (wrong answer or abandoned).

| Metric | Calculation | Result |
|---|---|---|
| Task success (resolved by agent) | 720 ÷ 1,000 | 72% |
| Escalation rate | 180 ÷ 1,000 | 18% |
| Failure rate | 100 ÷ 1,000 | 10% |

```mermaid
flowchart LR
    T["1,000 conversations"]:::box --> S["720 resolved (72%)"]:::hi
    T --> E["180 escalated (18%)"]:::box
    T --> F["100 failed (10%)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Connect to the OKR: if the key result was "70% resolved without a human", it is met; but a 10% failure rate needs work, because failures hurt more than escalations.

**Example**
Two execution paths reach the same "resolved" outcome, one in 2 steps and one in 7. Task success is equal; cost and latency are not (see section 5 and [topic 12](../12-observability/README.md#10-same-answer-different-execution)).

**Where it's used**
Dashboards and reviews.

**Common mistake**
Counting an escalation as a failure. A **correct** escalation is good behavior; a failure is a wrong answer or a stuck user.

**Interview questions**
1. **Q:** How is task success rate calculated? **A:** Successful tasks divided by total tasks.
2. **Q:** Escalation vs failure? **A:** Escalation hands off correctly; failure is a wrong or incomplete outcome.
3. **Q:** What is deflection? **A:** Requests resolved by the agent without a human.
4. **Q:** Which value metric links to sales? **A:** Lead qualification accuracy or conversion.
5. **Q:** Why define "success" carefully? **A:** Different definitions give very different rates.

**In one line**
Define success clearly, then count it honestly.

---

## 5. Cost metrics: cost per interaction vs cost per successful outcome

**What it is**
Two key cost metrics.

```text
Cost per interaction       = total operating cost ÷ number of interactions
Cost per successful outcome = total operating cost ÷ number of successful outcomes
```

**How it works**
Example (made-up): monthly cost ₹90,000 for 30,000 interactions with 75% success.

| Metric | Calculation | Result |
|---|---|---|
| Cost per interaction | ₹90,000 ÷ 30,000 | ₹3.00 |
| Successful outcomes | 30,000 × 0.75 | 22,500 |
| Cost per successful outcome | ₹90,000 ÷ 22,500 | ₹4.00 |

**Success rate and cost are linked.** A cheaper agent is not always cheaper per result:

| | Agent A | Agent B |
|---|---|---|
| Cost per interaction | ₹2 | ₹3 |
| Success rate | 50% | 90% |
| Cost per successful outcome | ₹2 ÷ 0.50 = **₹4.00** | ₹3 ÷ 0.90 ≈ **₹3.33** |

```mermaid
flowchart LR
    A["Agent A: cheap per call,<br/>fails half the time"]:::box --> X["₹4.00 per success"]:::box
    B["Agent B: costlier per call,<br/>succeeds 90%"]:::hi --> Y["≈ ₹3.33 per success"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
And Agent A's failures also create human follow-up work and unhappy customers, which this table does not even count.

**Example**
A team picks a cheaper model to save money, then sees cost per resolved ticket go **up** because more tickets need a second try or a human.

**Where it's used**
Model selection, pricing, budgeting.

**Common mistake**
Optimizing cost per call instead of cost per successful outcome.

**Interview questions**
1. **Q:** Cost per interaction formula? **A:** Total operating cost divided by interactions.
2. **Q:** Cost per successful outcome formula? **A:** Total operating cost divided by successful outcomes.
3. **Q:** Why prefer cost per successful outcome? **A:** It captures both price and effectiveness.
4. **Q:** Can a cheaper model raise total cost? **A:** Yes, through more failures, retries and human work.
5. **Q:** What is included in operating cost? **A:** Model tokens, tools/APIs, hosting, monitoring, and often human review time.

**In one line**
Measure cost per result, not cost per call.

---

## 6. Where the tokens go, and how to cut cost

**What it is**
In agents, most tokens are spent in **hidden steps**, and context grows as the conversation and the agent loop continue.

**How it works**
```mermaid
flowchart LR
    U["User question<br/>~50 tokens"]:::box --> P["System prompt + tools<br/>~1,500"]:::box --> H["History + memory<br/>grows each turn"]:::box --> T["Tool results<br/>can be thousands"]:::hi --> R["Reasoning + retries"]:::box --> A["Answer<br/>~300"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Mini exercise: estimating token cost (made-up prices)**
Assume input costs $0.40 per million tokens and output costs $1.60 per million tokens. One conversation makes 6 LLM calls, each with about 2,000 input and 300 output tokens.

| Step | Calculation | Result |
|---|---|---|
| Input tokens per conversation | 6 × 2,000 | 12,000 |
| Output tokens per conversation | 6 × 300 | 1,800 |
| Input cost | 12,000 ÷ 1,000,000 × $0.40 | $0.0048 |
| Output cost | 1,800 ÷ 1,000,000 × $1.60 | $0.00288 |
| **Cost per conversation** | | **$0.00768** |
| 100,000 conversations a month | 100,000 × $0.00768 | **$768** |

Notice: the user's question was tiny; the repeated context on every call drove the cost.

**Ways to reduce operating cost**

| Strategy | How |
|---|---|
| Right-size the model | Small model for easy steps (routing, extraction), larger only where needed |
| Shorter prompts | Remove repetition; keep instructions tight |
| Trim context | Summarize history, drop used tool outputs ([memory](../07-agent-frameworks/memory.md#4-when-the-conversation-gets-too-long-keep-summarize-forget)) |
| Limit steps | Step and retry caps |
| Caching | Reuse answers or embeddings for repeated questions; provider prompt caching where available |
| Batch processing | Batch APIs for non-urgent work |
| Output limits | Cap max output tokens |

**Key principle:** reduce cost **without** hurting task success. Re-run evals after every cost change.

**Example**
Replacing the full chat history with a running summary cuts input tokens per call by more than half for long conversations.

**Where it's used**
Budgeting and optimization.

**Common mistake**
Cutting cost by switching models without checking success rate.

**Interview questions**
1. **Q:** Where do most agent tokens go? **A:** Repeated system prompts, history, tool results and extra steps.
2. **Q:** How do you estimate monthly token cost? **A:** Tokens per call × calls per conversation × conversations × price per token.
3. **Q:** Name three cost-reduction strategies. **A:** Smaller models for easy steps, context trimming, caching (also step limits, batching).
4. **Q:** What must you check after cutting cost? **A:** That task success and quality did not drop.
5. **Q:** Why do output tokens matter? **A:** They are usually priced higher than input tokens.

**In one line**
Cost hides in repeated context and extra steps; trim those, then re-check quality.

---

## 7. Reliability metrics

**What it is**
Metrics that show whether the agent can be **depended on**.

**How it works**
| Metric | Example target |
|---|---|
| Availability (uptime) | 99.5% per month |
| p95 latency | Under 4 seconds |
| Error rate | Under 1% of requests |
| Tool failure rate | Under 2% per tool |
| Timeout rate | Under 0.5% |
| Fallback rate | Tracked, with alerts on spikes |

```mermaid
flowchart LR
    A["Average latency 2 s<br/>looks fine"]:::box --> P["p95 = 9 s<br/>1 in 20 users waits 9 s+"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Why average latency is not enough:** agents have long tails (slow tools, retries), and the average hides them. Use percentiles (details in [topic 12](../12-observability/README.md#9-latency-percentiles-why-the-average-lies)).

**Example**
Discussion: an agent has p50 = 1.5 s and p99 = 25 s. Most users are happy; a few wait so long they leave. The fix is usually a timeout plus fallback on the slow tool.

**Where it's used**
SLAs, alerts, launch criteria.

**Common mistake**
Reliability targets with no alert attached, so nobody notices when they are missed.

**Interview questions**
1. **Q:** Name four reliability metrics. **A:** Availability, p95 latency, error rate, tool failure rate.
2. **Q:** Why use p95 instead of average? **A:** It shows the slow experiences the average hides.
3. **Q:** What is a fallback rate? **A:** How often the system used a backup path or model.
4. **Q:** How do you enforce reliability targets? **A:** Monitor them and alert when breached.
5. **Q:** Common fix for long-tail latency? **A:** Timeouts and fallbacks on slow steps.

**In one line**
Dependable means available, fast at p95, and rarely failing.

---

## 8. ROI and payback period: a worked business case

**What it is**
**ROI (return on investment)** compares the benefit of the agent with what it cost. **Payback period** says how long until the investment is earned back.

```text
ROI = (net benefit ÷ investment) × 100%
Payback period = investment ÷ net benefit per month
```

**How it works**
**Business case (made-up numbers): reducing customer support cost**

| Step | Item | Calculation | Value |
|---|---|---|---|
| 1 | Baseline: 20,000 tickets/month at ₹150 human cost each | 20,000 × ₹150 | ₹30 lakh/month |
| 2 | Agent fully resolves 40% | 20,000 × 0.40 | 8,000 tickets |
| 3 | Remaining human tickets | 20,000 − 8,000 = 12,000 × ₹150 | ₹18 lakh/month |
| 4 | Human cost saved | ₹30 lakh − ₹18 lakh | ₹12 lakh/month |
| 5 | AI operating cost: ₹4 per ticket for all 20,000 (₹80,000) + platform and monitoring ₹1.2 lakh | | ₹2 lakh/month |
| 6 | **Net monthly savings** | ₹12 lakh − ₹2 lakh | **₹10 lakh/month** |
| 7 | Annual benefit | ₹10 lakh × 12 | ₹1.2 crore |
| 8 | One-time build and launch cost (investment) | | ₹40 lakh |
| 9 | **First-year net benefit** | ₹1.2 crore − ₹40 lakh | **₹80 lakh** |
| 10 | **First-year ROI** | ₹80 lakh ÷ ₹40 lakh | **200%** |
| 11 | **Payback period** | ₹40 lakh ÷ ₹10 lakh per month | **4 months** |

```mermaid
flowchart LR
    B["Baseline<br/>₹30 lakh/month"]:::box --> A["After AI<br/>₹18 lakh humans + ₹2 lakh AI<br/>= ₹20 lakh/month"]:::box --> S["Saves ₹10 lakh/month"]:::hi --> P["Payback in 4 months"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Other things a real business case must consider:** quality risk (wrong answers cost money and trust), customer satisfaction change, staff retraining, maintenance and model price changes, compliance work, and the ramp-up time before the agent reaches 40%.

**Example**
If the agent only resolves 20% instead of 40%, savings drop to ₹6 lakh − ₹2 lakh = ₹4 lakh/month and payback becomes 10 months. Always test the **sensitivity** of the case to its key assumptions.

**Where it's used**
Getting budget approval, deciding to scale or stop a project.

**Common mistake**
Forgetting the AI's own operating cost, or assuming the target resolution rate from day one.

**Interview questions**
1. **Q:** ROI formula? **A:** Net benefit divided by investment, as a percentage.
2. **Q:** Payback period formula? **A:** Investment divided by net benefit per period.
3. **Q:** What goes into AI operating cost? **A:** Tokens, tools, hosting, monitoring, maintenance and human review.
4. **Q:** Why do a sensitivity check? **A:** Key assumptions (like resolution rate) may be wrong; see how results change.
5. **Q:** Non-financial factors in an AI business case? **A:** Satisfaction, risk, compliance, staff impact.

**In one line**
Savings minus AI cost, compared with the investment: then test the assumptions.

---

## 9. A/B testing agents

**What it is**
Comparing two versions (prompts, models, flows) on **real traffic** by randomly splitting users and measuring the same metrics.

**How it works**
```mermaid
flowchart LR
    Q["Incoming queries"]:::box --> R{"Random split"}:::hi
    R -->|"50%"| A["Version A<br/>(current prompt)"]:::box
    R -->|"50%"| B["Version B<br/>(new prompt)"]:::box
    A --> M["Same metrics:<br/>success, latency, cost, CSAT"]:::box
    B --> M
    M --> D["Decide with enough data"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Steps:
1. **Randomly divide** queries or users.
2. **Route** each group to one version.
3. **Collect the same metrics** for both.
4. **Compare** results.
5. **Check the difference is meaningful** (enough samples; not just noise).
6. **Document** the decision and why.

Where to A/B test in an agent: prompts, models, retrieval settings, tool descriptions, UI wording, autonomy level.

**Offline prompt comparison vs production A/B test:** before going live, you can compare prompt variants on the **same fixed test inputs** (with human or LLM-judge scores, for example 1 to 5). That is an offline experiment. A production A/B test uses **real users**, randomly split, and real outcome metrics.

**Example (made-up):** Prompt B raises task success from 71% to 76% but increases average cost per conversation by 20%. Whether B wins depends on cost per successful outcome and the business goal, not success alone.

**Decision principle:** pick the version that best serves the **key result**, considering quality, cost and risk together.

**Where it's used**
Product teams optimizing live agents.

**Common mistake**
Stopping the test after a day because B "looks better". Small samples mislead.

**Interview questions**
1. **Q:** What is an A/B test? **A:** Randomly splitting traffic between two versions and comparing the same metrics.
2. **Q:** Why randomize? **A:** So differences come from the version, not from different user groups.
3. **Q:** Offline comparison vs A/B test? **A:** Offline uses fixed test inputs; A/B uses real users and outcomes.
4. **Q:** What must you check before declaring a winner? **A:** Enough data and that the difference is not random noise.
5. **Q:** Can a version with higher success lose? **A:** Yes, if cost or risk rises more than the value gained.

**In one line**
Split randomly, measure the same things, decide on the goal, not on one number.

---

## 10. Continuous evaluation routine

**What it is**
A regular habit to keep quality from drifting after launch.

**How it works**
| Practice | Example |
|---|---|
| Keep eval data updated | Add new real failures every week |
| Combine automated and human review | LLM judge on all; humans on a weekly sample |
| Track core metrics | Success, cost per outcome, p95 latency, escalations |
| A review cadence | Daily alerts, weekly quality review, monthly business review |
| Document issues and fixes | A simple log: problem, cause, fix, result |
| Use evaluation and observability tools | Traces + experiments ([topics 11](../11-evals/README.md) and [12](../12-observability/README.md)) |

```mermaid
flowchart LR
    P["Production data"]:::box --> E["Evaluate"]:::hi --> F["Fix"]:::box --> T["Test on eval set"]:::box --> R["Release"]:::box --> P
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A monthly review shows a new product category causes most failures; documents for it were never indexed.

**Where it's used**
Any agent with ongoing users.

**Common mistake**
Evaluating once before launch and never again.

**Interview questions**
1. **Q:** Why evaluate continuously? **A:** Data, users and models change, so quality drifts.
2. **Q:** What should a review cadence include? **A:** Daily alerts, weekly quality review, monthly business review.
3. **Q:** Why combine automated and human review? **A:** Automation scales; humans catch what judges miss.
4. **Q:** Where do new eval cases come from? **A:** Production failures and new topics.
5. **Q:** Why document fixes? **A:** To learn, avoid repeats and explain changes.

**In one line**
Evaluate on a schedule, not just before launch.

---

## 11. Pricing AI products

**What it is**
AI products have **variable costs per use** (tokens, tools), unlike most software where serving one more user costs almost nothing. Pricing must respect that.

**How it works**
Two pricing principles:
1. **Usage-based variability:** a heavy user can cost 100 times more than a light user.
2. **Balance value and cost:** price for the value delivered, but never below the cost to serve.

Agentic AI makes this sharper, because one request may trigger many model calls.

| Pricing dimension | How it works | Good for | Risk |
|---|---|---|---|
| **Per request** | Pay per call or task | Simple APIs | Heavy tasks cost more than light ones |
| **Per token** | Pay for tokens used | Developer platforms | Hard for business users to predict |
| **Subscription** | Fixed monthly fee | Predictable revenue | Heavy users can be unprofitable |
| **Tiered / metered** | Plans with usage limits; overage charges | Most AI SaaS | Needs clear limits |
| **Outcome-based** | Pay per resolved ticket, qualified lead, etc. | Strong value alignment | Needs reliable outcome measurement |

```mermaid
flowchart LR
    C["Cost to serve<br/>(floor)"]:::box --> P["Price"]:::hi --> V["Value to customer<br/>(ceiling)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Pricing should match the agent's value.** An agent that saves a company ₹10 lakh a month can be priced on that value, not on its ₹2 lakh token bill.

**Example**
An unlimited ₹499/month plan for a research agent attracts a few power users whose token costs exceed ₹3,000 each: the plan loses money.

**Where it's used**
Launching AI products and internal chargeback.

**Common mistake**
"Unlimited" plans without usage limits or fair-use rules.

**Interview questions**
1. **Q:** Why is pricing AI different from normal SaaS? **A:** Each use has a real variable cost (tokens and tools).
2. **Q:** Name four pricing dimensions. **A:** Per request, per token, subscription, tiered/metered (also outcome-based).
3. **Q:** What is the price floor? **A:** The cost to serve.
4. **Q:** What is the price ceiling? **A:** The value the customer gets.
5. **Q:** Risk of unlimited subscriptions? **A:** Heavy users can cost more than they pay.

**In one line**
Price between cost to serve and value delivered, with limits for heavy use.

---

## 12. Tiered pricing and token budgets

**What it is**
**Tiered pricing** offers several plans with different limits and features. **Token budgets** enforce cost limits inside the product.

**How it works**
Example structure (made-up prices):

| Tier | Price | Who | Usage and features |
|---|---|---|---|
| Free | ₹0 | Trying it out | 20 tasks/month, small model |
| Basic | ₹499/month | Individuals | 300 tasks/month, standard model |
| Pro | ₹1,999/month | Power users | 2,000 tasks/month, best model, priority |
| Enterprise | Custom | Companies | Custom limits, SSO, data controls, support |

Why tiers help: they serve different customer segments, align price with usage and cost, and encourage upgrades. **Important:** each tier's price must cover its expected cost to serve plus margin.

**Token budget enforcement**

| Control | Example |
|---|---|
| Maximum output limits | Cap answer length per request |
| Usage monitoring | Track tokens per user, per feature |
| Role-based budgets | Interns get smaller budgets than analysts |
| Budgets per workflow | A research workflow may spend at most N tokens per run |

```mermaid
flowchart LR
    R["Request"]:::box --> B{"Within user's<br/>and workflow's budget?"}:::hi
    B -- "Yes" --> RUN["Run"]:::box
    B -- "No" --> L["Smaller model, shorter answer,<br/>or ask to upgrade"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A research agent stops after its per-run budget and returns "partial results; run a deeper search?" instead of silently spending more.

**Where it's used**
SaaS products, internal AI platforms with cost allocation.

**Common mistake**
Tiers based only on features while all tiers can use unlimited tokens.

**Interview questions**
1. **Q:** Why tiered pricing for AI? **A:** Serves different segments and links price to usage and cost.
2. **Q:** What should differ between tiers? **A:** Usage limits, model quality, features, support and controls.
3. **Q:** Name token budget controls. **A:** Output caps, usage monitoring, role-based and per-workflow budgets.
4. **Q:** What happens when a budget is reached? **A:** Degrade gracefully (smaller model, partial result) or ask to upgrade.
5. **Q:** What must each tier price cover? **A:** Its expected cost to serve plus margin.

**In one line**
Tiers align price with usage; budgets stop runaway cost.

---

## 13. Lean thinking and the Lean Canvas

**What it is**
**Lean thinking** means learning what customers value **before** scaling, and removing waste. For AI agents this matters because we often do not know at the start: which tasks users will trust the agent with, how often they will use it, what it will cost, or what they will pay.

**How it works**
Lean principles:

| Principle | Meaning | AI agent example |
|---|---|---|
| Value | Define value from the customer's view | "Fewer late replies" not "uses GPT" |
| Value stream | Map all steps that deliver it | Request → retrieve → answer → follow-up |
| Flow | Remove delays between steps | Cut slow tool calls |
| Pull | Build what customers actually ask for | Add features after real demand |
| Perfection | Improve continuously | Weekly eval-driven fixes |

**Muda** is the lean word for **waste**. In agents: unnecessary LLM calls, repeated searches, oversized context, features nobody uses.

**The Lean Canvas** (a one-page business model, popularized by Ash Maurya) has nine blocks:

```mermaid
flowchart TB
    P["1. Problem"]:::box --> CS["2. Customer segments"]:::box --> UVP["3. Unique value proposition"]:::hi --> SOL["4. Solution"]:::box
    SOL --> CH["5. Channels"]:::box --> RS["6. Revenue streams"]:::box --> CO["7. Cost structure"]:::box --> KM["8. Key metrics"]:::box --> UA["9. Unfair advantage"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Example canvas: a WhatsApp ordering assistant for small bakeries (made-up)**

| Block | Content |
|---|---|
| Problem | Owners miss orders in busy hours; manual replies are slow |
| Customer segments | Small bakeries and sweet shops taking WhatsApp orders |
| Unique value proposition | "Never miss a WhatsApp order: instant replies and a daily order sheet" |
| Solution | AI assistant that answers menu questions, takes orders, confirms with the owner |
| Channels | WhatsApp, local business groups, bakery supply distributors |
| Revenue streams | Monthly subscription per shop, tiered by orders per month |
| Cost structure | LLM tokens, WhatsApp messaging fees, hosting, support |
| Key metrics | Orders captured, response time, cost per order, churn |
| Unfair advantage | Local-language support and owner relationships (to be proven) |

**Validate before scaling:** talk to 10 owners, run a pilot with 3 shops, measure orders captured and willingness to pay. Treat every block as a hypothesis.

**Where it's used**
Startups, internal AI products, capstone and portfolio projects. Tools like online whiteboards (for example, Miro) have Lean Canvas templates for team collaboration.

**Common mistake**
Filling the canvas once and treating guesses as facts.

**Interview questions**
1. **Q:** What is a Lean Canvas? **A:** A one-page business model with nine blocks, from problem to unfair advantage.
2. **Q:** Why is lean thinking useful for AI agents? **A:** Usage, trust, cost and willingness to pay are unknown until tested.
3. **Q:** What is muda in an agent? **A:** Waste such as unnecessary calls, repeated searches or unused features.
4. **Q:** What is a unique value proposition? **A:** A clear statement of why the target customer should choose you.
5. **Q:** How do you validate a canvas? **A:** Customer interviews, pilots and measured key metrics.

**In one line**
Write the business on one page, then test every box with real customers.

---

## 14. Go-to-market (GTM) for an AI agent

**What it is**
A **GTM strategy** is the plan for moving an agent from development to adoption and growth: who it is for, why they should choose it, and in which phases to launch.

**How it works**
Three purposes: align product development with market goals, validate user needs and pricing early, and reduce risk through phased execution.

**Target market and value proposition**
- **Target market:** start narrow ("dental clinics in Hyderabad", not "healthcare").
- **Value proposition:** specific and measurable.

| Weak | Stronger |
|---|---|
| "An AI assistant for clinics" | "Answers patient WhatsApp questions and books appointments 24/7, cutting missed bookings in half" |

**Phased GTM timeline (example durations)**

```mermaid
flowchart LR
    D["1. Discover<br/>1 to 2 weeks:<br/>interviews, problem fit"]:::box --> V["2. Validate<br/>2 to 4 weeks:<br/>pilot with a few users"]:::box --> I["3. Improve<br/>evals, UX, reliability"]:::box --> M["4. Monetize<br/>pricing tests, first paid users"]:::hi --> S["5. Scale<br/>channels, automation, support"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Key insight:** GTM is a sequence of learning steps, not one launch event.

**Example**
A clinic assistant pilots with 3 clinics, learns patients ask mostly about timings and fees, improves those answers, then tests ₹1,500/month pricing before expanding.

**Where it's used**
Product launches, startup plans, internal rollouts.

**Common mistake**
Scaling marketing before the pilot shows users actually keep using the agent.

**Interview questions**
1. **Q:** What is a GTM strategy? **A:** A plan for taking a product to market: target customers, value proposition, channels, pricing and phases.
2. **Q:** Why start with a narrow target market? **A:** Easier to learn, deliver value and win references.
3. **Q:** What makes a value proposition strong? **A:** Specific customer, specific outcome, measurable benefit.
4. **Q:** Name the GTM phases. **A:** Discover, validate, improve, monetize, scale.
5. **Q:** Biggest GTM mistake? **A:** Scaling before validating real usage and willingness to pay.

**In one line**
Start narrow, prove value, then price and scale.

---

## 15. 🔭 Post-launch metrics and product readiness

**What it is**
After launch, technical performance alone is not enough: track **user behavior and business impact** too.

**How it works**
| Post-launch metric | What it tells you |
|---|---|
| Cost per successful output | Unit economics |
| Churn rate | Are customers leaving? |
| Tool invocation accuracy | Is the agent using tools correctly? |
| Upgrade conversion rate | Does the value justify higher tiers? |
| Retention / repeat usage | Is it part of users' routine? |

**Aligning technology with business strategy**

| Component | Technical layer | Business impact |
|---|---|---|
| Evals | Quality checks | Trust, fewer complaints |
| Observability | Traces, metrics | Faster fixes, lower downtime |
| Cost controls | Budgets, model routing | Healthy margins |
| UX | Transparency, control | Adoption and retention |
| Pricing | Tiers, limits | Revenue that covers cost |

```mermaid
flowchart LR
    T["Technical performance"]:::box --> U["User experience"]:::box --> B["Business value"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Product readiness checklist** (connecting this page with topics 11 to 14): observability in place · evaluation set and routine · cost per outcome known and within budget · UX checkpoints passed (clear inputs, visible actions, fallbacks, feedback, full-flow tests, UX metrics) · pricing covers cost · GTM phase defined.

**Final principle:** an agent creates business value only when performance, cost, trust and strategy line up.

**Example**
Upgrade conversion is low although usage is high: users love the free tier, but paid features do not add enough value. That is a product decision, not a model problem.

**Where it's used**
Monthly business reviews of AI products.

**Common mistake**
Celebrating usage numbers while unit economics are negative.

**Interview questions**
1. **Q:** Name four post-launch metrics. **A:** Cost per successful output, churn, tool invocation accuracy, upgrade conversion.
2. **Q:** Why track churn for an AI product? **A:** It shows whether users keep finding value.
3. **Q:** How does observability create business impact? **A:** Faster detection and fixes mean less downtime and fewer bad experiences.
4. **Q:** What does low upgrade conversion suggest? **A:** Paid tiers do not offer enough extra value.
5. **Q:** When does an agent create business value? **A:** When performance, cost, trust and strategy align.

**In one line**
After launch, watch users and money as closely as models.

---

## 16. Cheat sheet

| Concept | Remember |
|---|---|
| Success questions | Value · cost · reliability · business impact |
| OKR | Objective (qualitative) + key results (numbers with targets) |
| Metric vs KR | A measurement vs a target serving an objective |
| Chain | Goal → KR → metric → behavior → design |
| Task success | Successes ÷ total; escalation ≠ failure |
| Cost | Per interaction = cost ÷ interactions; **per successful outcome** = cost ÷ successes |
| Token cost | Tokens × calls × conversations × price; context repetition dominates |
| Cut cost | Smaller models for easy steps, trim context, caching, step limits, output caps; re-check quality |
| Reliability | Uptime, p95, error and tool failure rates |
| ROI | Net benefit ÷ investment × 100% |
| Payback | Investment ÷ net benefit per month |
| A/B test | Random split, same metrics, enough data, decide on the goal |
| Pricing | Between cost to serve and value; per request, per token, subscription, tiered, outcome-based |
| Token budgets | Output caps, monitoring, role and workflow budgets |
| Lean Canvas | Problem · segments · UVP · solution · channels · revenue · costs · metrics · unfair advantage |
| GTM phases | Discover · validate · improve · monetize · scale |
| Post-launch | Cost per output, churn, tool accuracy, upgrade conversion |

[← Back to all topics](../README.md)
