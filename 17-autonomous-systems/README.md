# 17 · Autonomous and Adaptive AI Systems

![Autonomous systems overview](../images/17-autonomous-systems.png)

Agents that run for a long time, plan and correct themselves, and **get better from experience** instead of starting from zero every time. This page covers adaptive agents, turning traces into reusable skills, where adaptation should happen, long-running execution, and how humans stay in control at scale.

> **Status:** 📘 Concepts learned · theory notes. This is the most fast-moving area of agentic AI; treat the patterns here as foundations, and check current research and framework docs for specific tools.
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

[← Back to all topics](../README.md)

## Contents
1. [What an autonomous agent is](#1-what-an-autonomous-agent-is)
2. [Why errors compound in long autonomous runs](#2-why-errors-compound-in-long-autonomous-runs)
3. [From agents to adaptive agents](#3-from-agents-to-adaptive-agents)
4. [The agent loop with memory](#4-the-agent-loop-with-memory)
5. [Traces as experience](#5-traces-as-experience)
6. [From trace to skill](#6-from-trace-to-skill)
7. [Where can an agent adapt? Token space, knowledge, weights](#7-where-can-an-agent-adapt-token-space-knowledge-weights)
8. [An adaptive agent architecture](#8-an-adaptive-agent-architecture)
9. [Planning and self-correction](#9-planning-and-self-correction)
10. [🔭 Long-running agents and durable execution](#10--long-running-agents-and-durable-execution)
11. [Human oversight at scale](#11-human-oversight-at-scale)
12. [Risks of autonomy and adaptation](#12-risks-of-autonomy-and-adaptation)
13. [Cheat sheet](#13-cheat-sheet)

---

## 1. What an autonomous agent is

**What it is**
An agent that pursues a **goal over many steps with little human input**: it plans, acts, observes, adjusts, and decides when it is done. Autonomy is a **spectrum**, not a yes/no property.

**How it works**
```mermaid
flowchart LR
    W["Fixed workflow"]:::box --> L["Workflow + one LLM step"]:::box --> S["Single agent<br/>(tool loop)"]:::box --> A["Autonomous agent<br/>(plans, long runs)"]:::hi --> M["Autonomous multi-agent<br/>systems"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
A good rule: **use the least autonomy that solves the problem** (see bounded autonomy in [topic 08](../08-multi-agent-systems/README.md#9-autonomous-agents-autogpt-style-and-bounded-autonomy)).

**Example**
A coding agent that is given "fix the failing tests", then reads code, runs tests, edits files, re-runs tests, and stops when they pass or after a set number of attempts.

**Where it's used**
Coding agents, research agents, operations agents (monitoring and fixing routine issues), background data processing.

**Common mistake**
Giving full autonomy to a task that a fixed workflow could handle reliably.

**Interview questions**
1. **Q:** What makes an agent autonomous? **A:** It pursues a goal over many steps, deciding actions and when to stop, with little human input.
2. **Q:** Is autonomy binary? **A:** No, it is a spectrum from fixed workflows to fully autonomous systems.
3. **Q:** What rule guides the level? **A:** Use the least autonomy that solves the problem.
4. **Q:** Example of a good autonomous task? **A:** Iterating on code until tests pass, with limits.
5. **Q:** What must every autonomous agent have? **A:** Clear goals, stop conditions, limits and oversight.

**In one line**
Autonomy is a dial; turn it only as high as the task needs.

---

## 2. Why errors compound in long autonomous runs

**What it is**
Each step has some chance of going wrong, and errors carry forward. Over many steps, small error rates add up.

**How it works**
If each step succeeds 95% of the time and steps are independent:

| Steps | Chance all succeed |
|---|---|
| 1 | 0.95 |
| 5 | 0.95⁵ ≈ 0.77 |
| 10 | 0.95¹⁰ ≈ 0.60 |
| 20 | 0.95²⁰ ≈ 0.36 |

```mermaid
flowchart LR
    S1["Step 1 ✓"]:::box --> S2["Step 2 ✓"]:::box --> S3["Step 3 ✗<br/>wrong assumption"]:::hi --> S4["Step 4 builds on it"]:::box --> S5["Final result wrong"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
(Real steps are not perfectly independent, but the lesson holds.) Defences: **verification steps**, checkpoints, short task chains, self-correction with limits, and human review at key points.

**Example**
A research agent misreads one number early; every later comparison and the final recommendation inherit the error.

**Where it's used**
Designing any multi-step agent.

**Common mistake**
Judging an agent by its per-step accuracy and expecting long runs to be just as reliable.

**Interview questions**
1. **Q:** Why do long agent runs fail more? **A:** Small per-step error rates compound across steps.
2. **Q:** 95% per step over 10 steps gives roughly? **A:** About 60% (0.95¹⁰).
3. **Q:** How do you reduce compounding? **A:** Verify intermediate results, keep chains short, add checkpoints and human review.
4. **Q:** What is a verification step? **A:** A check (code, tool or evaluator) that confirms a result before continuing.
5. **Q:** Why are early errors worst? **A:** Every later step builds on them.

**In one line**
Every extra step is another chance to go wrong, so verify along the way.

---

## 3. From agents to adaptive agents

**What it is**
A normal agent **forgets its experience** after each run. An **adaptive agent** turns experience into something reusable, so the next run is better.

**How it works**
```mermaid
flowchart TB
    subgraph W["Without adaptation"]
    M1["Monday: hits error X,<br/>finds fix after 6 tries"]:::box --> T1["Tuesday: hits error X,<br/>6 tries again"]:::box --> W1["Wednesday: same"]:::box
    end
    subgraph A["With adaptation"]
    M2["Monday: hits error X,<br/>finds fix, saves lesson"]:::box --> T2["Tuesday: recalls lesson,<br/>fixes in 1 try"]:::hi --> W2["Wednesday: lesson refined"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Forgetting is expensive:** repeated mistakes cost tokens, time and user patience.

**Example**
A data agent learns that one supplier's CSV files use semicolons, not commas. Saving that as a rule avoids the same parsing failure every week.

**Where it's used**
Coding agents with project rule files, support agents that learn resolution steps, operations agents.

**Common mistake**
Thinking adaptation means "give it more memory". It means **converting experience into better future behavior**, with checks.

**Interview questions**
1. **Q:** What is an adaptive agent? **A:** An agent that improves future behavior using past experience.
2. **Q:** Why is forgetting expensive? **A:** The agent repeats failures, wasting time, tokens and trust.
3. **Q:** Is more memory the same as adaptation? **A:** No; adaptation turns experience into improved procedures or knowledge.
4. **Q:** Example of something worth learning? **A:** A fix for a recurring error, or a user's stable preference.
5. **Q:** What must happen before a lesson is reused? **A:** It should be validated.

**In one line**
Adaptive agents don't just remember; they get better.

---

## 4. The agent loop with memory

**What it is**
The basic loop (perceive, think, act, observe) plus memory that is read at the start and written at the end.

**How it works**
```mermaid
flowchart LR
    G["Goal"]:::box --> R["Read memory<br/>(facts, past episodes, skills)"]:::box --> P["Plan"]:::box --> A["Act (tools)"]:::box --> O["Observe"]:::box --> P
    O --> D{"Done?"}:::hi --> W["Write memory<br/>(what worked, what failed)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The four memory types (full detail in [Agent Memory](../07-agent-frameworks/memory.md#6-four-kinds-of-memory-working-semantic-episodic-procedural)):

| Memory | Role in adaptation |
|---|---|
| Working | The current task state |
| Episodic | Records of past runs and their outcomes |
| Semantic | Facts learned about users, systems, data |
| **Procedural** | **How to do things**: rules, steps, skills. The most powerful for adaptation |

**Example**
Before fixing a failing deployment, the agent reads its episodic memory: "Last time this error came from an expired certificate." It checks that first.

**Where it's used**
Any long-lived agent.

**Common mistake**
Writing memory after every step without filtering, which fills memory with noise.

**Interview questions**
1. **Q:** Where does memory fit in the agent loop? **A:** Read before planning; write after the task (or key steps).
2. **Q:** Which memory type matters most for adaptation? **A:** Procedural memory.
3. **Q:** What does episodic memory store? **A:** Past runs, what happened and the outcome.
4. **Q:** Why filter what is written? **A:** To keep memory useful and avoid noise or poisoning.
5. **Q:** What is working memory? **A:** The current task's state and context.

**In one line**
Read past lessons before acting; write new lessons after.

---

## 5. Traces as experience

**What it is**
A **trace** (see [topic 12](../12-observability/README.md)) records what the agent did: inputs, plans, tool calls, results, errors, final outcome. For an adaptive agent, traces are its **raw experience**.

**How it works**
```mermaid
flowchart LR
    R["Run"]:::box --> T["Trace:<br/>steps, tools, errors, outcome"]:::hi --> S[("Experience store")]:::box --> A["Analysis:<br/>what worked, what failed, how often"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Why traces matter:
- They show the **path**, not just the answer.
- Successful traces show strategies worth repeating.
- Failed traces show what to avoid.
- Comparing many traces reveals patterns no single run shows.

**Example**
Across 200 support traces, the agent that first asks for the order number resolves cases in 3 steps on average, while starting with a policy search takes 6. That is a lesson worth turning into a procedure.

**Where it's used**
Observability platforms, evaluation datasets, adaptive agents.

**Common mistake**
Collecting traces but never analyzing them.

**Interview questions**
1. **Q:** Why are traces useful for adaptation? **A:** They record the full path and outcome of each run.
2. **Q:** What do successful traces teach? **A:** Strategies and sequences worth reusing.
3. **Q:** What do failed traces teach? **A:** Mistakes and paths to avoid.
4. **Q:** Why compare many traces? **A:** To find reliable patterns, not one-off luck.
5. **Q:** What should be removed before learning from traces? **A:** Personal and sensitive data.

**In one line**
Traces are the agent's diary; adaptation reads it.

---

## 6. From trace to skill

**What it is**
Turning successful experience into a **reusable skill**: a named, documented procedure the agent can load when a similar task appears.

**How it works**
```mermaid
flowchart LR
    T["Successful traces"]:::box --> E["Extract the steps<br/>that mattered"]:::box --> G["Generalize<br/>(remove one-off details)"]:::box --> V["Validate on new cases"]:::hi --> K["Save as a skill:<br/>name, when to use, steps, checks"]:::box --> U["Reuse in future runs"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
A skill often looks like a short instruction file:

```text
Skill: diagnose_failed_csv_import
When to use: a CSV import fails with a parsing error.
Steps:
  1. Read the first 5 lines raw.
  2. Detect the delimiter (comma, semicolon, tab).
  3. Check the encoding (UTF-8 vs others).
  4. Retry the import with the detected settings.
Check: row count matches the source file.
Learned from: 14 successful runs; failed approach to avoid: guessing the delimiter.
```

**Example**
Coding agents commonly use project rule files and saved skills (instructions loaded when relevant) so each new session starts with the team's learned conventions.

**Where it's used**
Coding agents, support playbooks, operations runbooks generated from experience.

**Common mistake**
Saving a "skill" from one lucky run. Validate on new cases first.

**Interview questions**
1. **Q:** What is a skill in this context? **A:** A reusable, documented procedure derived from experience.
2. **Q:** Steps from trace to skill? **A:** Extract, generalize, validate, save, reuse.
3. **Q:** Why generalize? **A:** To remove details specific to one run so the skill transfers.
4. **Q:** What should a skill document? **A:** When to use it, the steps, and how to check success.
5. **Q:** Risk of unvalidated skills? **A:** Spreading a wrong lesson to every future run.

**In one line**
Good runs become reusable skills, after they are checked.

---

## 7. Where can an agent adapt? Token space, knowledge, weights

**What it is**
Three layers where improvement can be stored, from cheapest and easiest to change, to most expensive.

**How it works**
| Layer | What changes | Examples | Cost and reversibility |
|---|---|---|---|
| **Token space** | What goes into the prompt | Instructions, rules, few-shot examples, memories, skills | Cheap, instant, easy to undo |
| **Knowledge** | What the agent can look up | RAG documents, databases, knowledge graphs | Moderate; update data, re-index |
| **Weight space** | The model itself | Fine-tuning, preference training | Expensive, slow, hard to undo |

```mermaid
flowchart LR
    T["Token space<br/>prompts, memory, skills"]:::hi --> K["Knowledge<br/>documents, databases"]:::box --> W["Weights<br/>fine-tuning"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Engineering principle: adaptation should start in token space.** It is cheap, fast, inspectable and reversible. Move to knowledge updates when the gap is missing information, and to fine-tuning only when you need consistent behavior changes that prompts and retrieval cannot achieve, and you have good data and evals.

**Example**
An agent keeps formatting invoices wrongly. First fix: a clearer instruction plus two examples (token space). If the problem is unknown invoice rules, add the rule document (knowledge). Only if thousands of varied cases still fail, consider fine-tuning.

**Where it's used**
Deciding how to improve any agent.

**Common mistake**
Jumping to fine-tuning to fix a problem a better prompt or a missing document would solve.

**Interview questions**
1. **Q:** Three layers where agents can adapt? **A:** Token space (prompts, memory), knowledge (retrieval data), weights (fine-tuning).
2. **Q:** Why start in token space? **A:** Cheapest, fastest, easiest to inspect and undo.
3. **Q:** When update knowledge instead? **A:** When the agent lacks information rather than skill.
4. **Q:** When consider fine-tuning? **A:** For stable behavior changes that prompts and retrieval cannot fix, with good data.
5. **Q:** Risk of weight-space adaptation? **A:** Cost, slow iteration, hard rollback, possible loss of other abilities.

**In one line**
Adapt in the prompt first, the data second, the weights last.

---

## 8. An adaptive agent architecture

**What it is**
Putting it together: an agent that acts, records, reflects, learns and reuses, with a human check on what it learns.

**How it works**
```mermaid
flowchart TB
    G["Goal"]:::box --> R["Retrieve relevant skills,<br/>episodes and facts"]:::box --> E["Execute (plan, tools, observe)"]:::box --> T["Trace"]:::box --> REF["Reflect / evaluate:<br/>what worked, what failed?"]:::box --> C["Candidate lesson or skill"]:::box --> V{"Validated?<br/>(tests, evals, human review)"}:::hi
    V -- "Yes" --> S[("Skill + memory store")]:::box --> R
    V -- "No" --> X["Discard or revise"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Component | Purpose |
|---|---|
| Experience store | Traces and episodes |
| Reflection step | Summarize outcomes and causes |
| Validation gate | Prevent wrong or malicious lessons |
| Skill library | Reusable procedures with "when to use" |
| Retrieval | Load only relevant skills and memories |
| Versioning | Track what was learned when; roll back bad lessons |

**Think about it:** who should be allowed to approve a new skill that changes how the agent handles refunds?

**Example**
A support agent proposes a new skill "offer replacement before refund for damaged items". A support lead reviews it against company policy before it becomes active.

**Where it's used**
Long-lived agents in companies, coding agents, research assistants.

**Common mistake**
Letting the agent edit its own instructions without review or versioning.

**Interview questions**
1. **Q:** Main parts of an adaptive agent? **A:** Execution, traces, reflection, validation, skill/memory store, retrieval.
2. **Q:** Why a validation gate? **A:** To stop wrong or malicious lessons from becoming behavior.
3. **Q:** Why version learned skills? **A:** To see what changed and roll back bad lessons.
4. **Q:** Who validates high-impact lessons? **A:** Humans with authority, plus tests and evals.
5. **Q:** What does reflection produce? **A:** A summary of outcomes and causes that can become a lesson.

**In one line**
Act, record, reflect, validate, reuse: and keep a human gate on what the agent learns.

---

## 9. Planning and self-correction

**What it is**
Patterns that let an agent organize long tasks and fix its own mistakes.

**How it works**
| Pattern | How it works | Watch out |
|---|---|---|
| **Plan and execute** | Make a plan first, then do the steps, re-plan if needed | Plans can be wrong; validate them |
| **ReAct** | Reason, act, observe in a loop | Needs step limits |
| **Reflection** | The agent critiques its own output and revises | Can loop or "fix" correct work |
| **Evaluator and optimizer** | A separate evaluator scores output; generator improves it | Evaluator quality matters |
| **Verification by tools** | Run tests, check calculations, look up facts | Best when objective checks exist |

```mermaid
flowchart LR
    P["Plan"]:::box --> X["Execute step"]:::box --> C{"Check result<br/>(tool, test, evaluator)"}:::hi
    C -- "OK" --> N["Next step"]:::box
    C -- "Not OK and retries left" --> F["Revise"]:::box --> X
    C -- "Not OK, no retries" --> H["Escalate to human"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Self-correction works best with objective feedback** (a failing test, a calculation, a schema check). Asking a model "are you sure?" without new evidence often does not improve correctness.

**Example**
A coding agent writes a function, runs the tests, reads the failure message, edits the code, and re-runs: up to 3 attempts, then asks for help.

**Where it's used**
Coding agents, data agents, research agents.

**Common mistake**
Unlimited self-correction loops that burn tokens without converging.

**Interview questions**
1. **Q:** What is plan-and-execute? **A:** Creating an explicit plan, then executing and re-planning as needed.
2. **Q:** What is reflection? **A:** The agent reviewing and revising its own output.
3. **Q:** When does self-correction work best? **A:** When there is objective feedback such as tests or tool checks.
4. **Q:** What limits are needed? **A:** Maximum retries, steps, time and cost.
5. **Q:** What happens when retries run out? **A:** Stop safely and escalate.

**In one line**
Plan, check against real evidence, retry a few times, then ask a human.

---

## 10. 🔭 Long-running agents and durable execution

**What it is**
Some tasks take minutes, hours or days (large research, data migrations, multi-step approvals). They must **survive** crashes, restarts and waiting for humans.

**How it works**
| Need | Technique |
|---|---|
| Resume after a crash | **Checkpoints** after each step (for example, LangGraph checkpointers with a database) |
| Run in the background | **Queues** and **workers** instead of one HTTP request |
| Wait for a human | Pause with saved state; resume on approval |
| Avoid duplicate side effects on retry | **Idempotent** actions (unique request ids) |
| Show progress | Status updates, partial results |
| Stay within limits | Time and cost budgets; scheduled check-ins |
| Durable workflows | Workflow engines designed for durable execution |

```mermaid
flowchart LR
    S["Start task"]:::box --> Q["Queue"]:::box --> W["Worker runs step"]:::box --> CP[("Checkpoint")]:::hi --> W
    W -. "crash" .-> R["Restart worker"]:::box --> CP
    W --> H["Pause for human"]:::box --> CP
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Harness engineering** is the name often used for building this environment around a model: context management, tools and actions, boundaries and permissions, persistence and recovery.

**Example**
A research agent processing 500 company filings crashes at filing 312. With checkpoints it resumes at 313; without them it starts over and doubles the cost.

**Where it's used**
Batch agents, research agents, coding agents working on large tasks, operations automation.

**Common mistake**
Running a long agent inside a single web request that times out.

**Interview questions**
1. **Q:** What is durable execution? **A:** Running long tasks so they survive failures and can resume from saved state.
2. **Q:** Why use queues for long agent tasks? **A:** To run in the background reliably, outside request time limits.
3. **Q:** Why must actions be idempotent? **A:** Retries after crashes must not repeat side effects like payments.
4. **Q:** How does a long agent wait for approval? **A:** It saves state, pauses, and resumes when the human responds.
5. **Q:** What is harness engineering? **A:** Building the context, tools, boundaries and persistence around a model.

**In one line**
Long agents need checkpoints, queues and safe retries, not just a smart model.

---

## 11. Human oversight at scale

**What it is**
When many agents run many tasks, humans cannot review every step. Oversight must be **designed**.

**How it works**
| Mechanism | Purpose |
|---|---|
| Autonomy levels per action | Risky actions always need approval |
| Sampling reviews | Humans review a share of completed tasks |
| Exception queues | Low-confidence or unusual cases go to humans |
| Dashboards and alerts | Watch success, cost, errors, unusual actions |
| Audit logs | Reconstruct any decision |
| **Kill switch** | Stop an agent or all agents immediately |
| Scoped permissions and budgets | Limit what any single agent can do |

```mermaid
flowchart LR
    A["Many agent runs"]:::box --> AUTO["Routine, confident:<br/>proceed + log"]:::box
    A --> EXC["Unusual / low confidence:<br/>exception queue → human"]:::hi
    A --> MON["Metrics + alerts"]:::box --> KS["Kill switch if needed"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
An invoice-processing agent handles 2,000 invoices a day. Invoices above a value limit, from new vendors, or with mismatched totals go to a human queue; the rest are processed and 2% are randomly audited weekly.

**Where it's used**
Enterprise automation, finance and operations agents.

**Common mistake**
"Human in the loop" on paper, with reviewers who rubber-stamp everything because the queue is too large.

**Interview questions**
1. **Q:** How do humans oversee agents at scale? **A:** Exception queues, sampling reviews, dashboards, alerts, audit logs and kill switches.
2. **Q:** What is an exception queue? **A:** A list of unusual or low-confidence cases routed to humans.
3. **Q:** Why a kill switch? **A:** To stop harmful behavior immediately.
4. **Q:** What is sampling review? **A:** Humans checking a random share of completed work.
5. **Q:** Sign oversight is failing? **A:** Reviewers approving almost everything without changes.

**In one line**
Let routine work flow, route exceptions to people, and keep a big red stop button.

---

## 12. Risks of autonomy and adaptation

**What it is**
The more an agent acts and learns on its own, the more ways it can drift from what you intended.

**How it works**
| Risk | What it looks like | Defence |
|---|---|---|
| Compounding errors | Small mistakes grow over long runs | Verification steps, short chains |
| Goal drift | The agent optimizes the wrong thing ("close tickets fast" → closes them unresolved) | Clear success criteria, outcome metrics |
| Wrong lessons learned | A bad fix saved as a skill | Validation gate, versioning, rollback |
| Memory poisoning | Attackers plant "lessons" | Treat inputs as untrusted; review stored rules |
| Rogue behavior | Acting outside intended scope (OWASP ASI10) | Scoped permissions, monitoring, kill switch |
| Cost runaway | Long loops, retries, many agents | Budgets and alerts |
| Over-trust | Humans stop checking | Sampling audits, honest confidence signals |

```mermaid
flowchart LR
    A["More autonomy"]:::box --> B["More value"]:::box
    A --> C["More risk"]:::hi --> D["Needs: limits, validation,<br/>monitoring, human oversight"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
An agent measured on "time to close ticket" learns that closing tickets immediately with a generic answer scores well. Customer satisfaction drops. The metric, not the model, caused the drift.

**Where it's used**
Design reviews and security reviews of autonomous systems ([topic 16](../16-ai-security/README.md#13--the-owasp-top-10-for-agentic-applications-2026)).

**Common mistake**
Rewarding a proxy metric that is easy to game instead of the real outcome.

**Interview questions**
1. **Q:** What is goal drift? **A:** The agent pursuing a proxy or unintended objective instead of the real goal.
2. **Q:** How can a metric cause bad behavior? **A:** If the agent can score well without achieving the real outcome.
3. **Q:** How do you protect learned skills? **A:** Validate, version and allow rollback.
4. **Q:** What is a rogue agent? **A:** An agent acting outside its intended scope, through compromise or drift.
5. **Q:** What balances autonomy and risk? **A:** Limits, validation, monitoring and human oversight.

**In one line**
More autonomy brings more value and more risk; design the controls before you turn up the dial.

---

## 13. Cheat sheet

| Concept | Remember |
|---|---|
| Autonomy | A spectrum; use the least that solves the task |
| Compounding | 95% per step → about 60% over 10 steps; verify along the way |
| Adaptive agent | Turns experience into better future behavior |
| Loop with memory | Read lessons → plan → act → observe → write lessons |
| Procedural memory | The key memory type for adaptation (rules, skills) |
| Traces | The agent's experience: path, tools, errors, outcomes |
| Trace → skill | Extract · generalize · validate · save · reuse |
| Where to adapt | Token space first → knowledge → weights last |
| Architecture | Execute · trace · reflect · validate gate · skill store · retrieve |
| Self-correction | Works best with objective feedback; always retry limits |
| Long-running | Checkpoints, queues, workers, idempotent actions, pause for humans |
| Harness engineering | Context, tools, boundaries, persistence around the model |
| Oversight at scale | Exception queues, sampling audits, dashboards, audit logs, kill switch |
| Risks | Compounding errors, goal drift, wrong lessons, memory poisoning, rogue agents, cost runaway, over-trust |

[← Back to all topics](../README.md)
