# 13 · Agentic UX and Trust

![Agentic UX overview](../images/13-agentic-ux.png)

When software can **act on its own**, the interface becomes part of the safety system. Agentic UX is about showing users **what the agent plans to do, why, how sure it is, and how to stop or change it**, so people can trust it for the right reasons.

> **Status:** 📘 Concepts learned · theory notes with short code illustrations, including a full travel-booking agent walkthrough (LangGraph backend + Streamlit front end).
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

[← Back to all topics](../README.md)

## Contents
1. [What agentic UX is](#1-what-agentic-ux-is)
2. [Traditional apps vs proactive agents](#2-traditional-apps-vs-proactive-agents)
3. [The autonomy and control balance](#3-the-autonomy-and-control-balance)
4. [From autonomous action to transparent action](#4-from-autonomous-action-to-transparent-action)
5. [Showing the next action and confidence](#5-showing-the-next-action-and-confidence)
6. [Explaining decisions without exposing raw reasoning](#6-explaining-decisions-without-exposing-raw-reasoning)
7. [User control: approve, edit, cancel, undo](#7-user-control-approve-edit-cancel-undo)
8. [Human in the loop: match confirmation to risk](#8-human-in-the-loop-match-confirmation-to-risk)
9. [Gradual autonomy and adaptive feedback](#9-gradual-autonomy-and-adaptive-feedback)
10. [Error handling and edge cases](#10-error-handling-and-edge-cases)
11. [Ethical safeguards](#11-ethical-safeguards)
12. [Measuring agent UX](#12-measuring-agent-ux)
13. [From a design tool to working code](#13-from-a-design-tool-to-working-code)
14. [Worked example (theory): a travel-booking agent with approval](#14-worked-example-theory-a-travel-booking-agent-with-approval)
15. [A design challenge you can reuse](#15-a-design-challenge-you-can-reuse)
16. [Cheat sheet](#16-cheat-sheet)

---

## 1. What agentic UX is

**What it is**
**User experience design for systems where an AI agent can plan, decide and take actions.** UX here means the whole interaction: what the user sees, understands, controls and feels, not only screens.

**How it works**
```mermaid
flowchart LR
    I["Intent<br/>what will it do?"]:::box --> C["Confidence<br/>how sure is it?"]:::box --> W["Why<br/>which factors?"]:::box --> A["Action preview<br/>exactly what happens"]:::hi --> U["User control<br/>approve, edit, stop"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A music assistant that silently replaces your playlist feels creepy. One that says "I'll add 10 calm songs for your evening, based on what you skipped today. Add them?" feels helpful.

**Where it's used**
Booking agents, email assistants, coding agents, finance and HR assistants, any agent that changes something.

**Common mistake**
Treating UX as decoration added at the end. For agents, UX decides whether users catch mistakes before they cause harm.

**Interview questions**
1. **Q:** What is agentic UX? **A:** Designing interactions for AI systems that can decide and act, with transparency and control.
2. **Q:** Why does UX matter more for agents? **A:** Agents act; the interface is where users see, check and stop those actions.
3. **Q:** Four things an agent UI should communicate? **A:** Intended action, confidence, reasons, and how to intervene.
4. **Q:** Is UX only the screen? **A:** No, it is the whole interaction: language, timing, control and feedback.
5. **Q:** What is the main goal? **A:** Calibrated trust: users trust the agent when it is right and can catch it when it is wrong.

**In one line**
When AI acts, the interface becomes part of the control system.

---

## 2. Traditional apps vs proactive agents

**What it is**
Traditional apps **wait** for the user. Agents can **work toward a goal** and take steps without a new prompt each time.

**How it works**
| Traditional application | Agentic system |
|---|---|
| User starts every interaction | Agent may act proactively toward a goal |
| Shows results, user decides | Proposes or performs actions |
| Predictable fixed screens | Variable steps and outcomes |
| Mistakes are visible immediately | Mistakes can happen out of sight |

```mermaid
flowchart TB
    subgraph T["Traditional"]
    T1["User searches"]:::box --> T2["App shows results"]:::box --> T3["User acts"]:::box
    end
    subgraph G["Agentic"]
    G1["User sets a goal"]:::box --> G2["Agent searches, compares,<br/>decides, maybe acts"]:::hi --> G3["User is informed or asked"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Because the agent participates in the workflow, users want: to know what it is doing, to understand why, to stay in control, and to correct it.

**Example**
A flight search site lists flights. A travel agent notices a cheaper flight and **wants to change your booking**. That second case needs very different UX rules.

**Where it's used**
Any move from "tool" to "assistant that acts".

**Common mistake**
Reusing traditional UI patterns (a result list) for an agent that is about to take an action.

**Interview questions**
1. **Q:** Key difference between traditional apps and agents? **A:** Agents can act proactively toward goals, not only respond.
2. **Q:** Why do proactive agents need new UX rules? **A:** Actions can happen without the user's step-by-step involvement.
3. **Q:** What do users want from an acting agent? **A:** Visibility, reasons, control and the ability to correct.
4. **Q:** Where can agent mistakes hide? **A:** In background steps the user did not see.
5. **Q:** Example of proactive behavior? **A:** Rebooking a cheaper flight or rescheduling a meeting on its own.

**In one line**
Agents work alongside users, so users need a window into the work.

---

## 3. The autonomy and control balance

**What it is**
Agentic UX is **not** about giving the AI unlimited autonomy. The right level depends on the situation.

**How it works**
| Level | Agent behavior | Fits |
|---|---|---|
| 1. Suggest | Shows options, user does everything | New or high-risk tasks |
| 2. Prepare | Drafts the action, user approves | Emails, bookings, payments |
| 3. Act and notify | Acts, then tells the user, with undo | Low-risk, reversible tasks |
| 4. Act silently | Acts and logs only | Trivial, internal, well-tested tasks |

What decides the level:

```mermaid
flowchart LR
    R["Risk and cost"]:::box --> L{"Autonomy level"}:::hi
    V["Reversibility"]:::box --> L
    C["Agent confidence<br/>+ track record"]:::box --> L
    P["User preference<br/>and experience"]:::box --> L
    G["Rules and regulation"]:::box --> L
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A travel agent may **search** flights freely (level 4), **hold** a seat with notification (level 3), but must **ask before paying** (level 2).

**Where it's used**
Designing every agent action.

**Common mistake**
One autonomy level for everything: either annoying (asks about everything) or dangerous (asks about nothing).

**Interview questions**
1. **Q:** Name autonomy levels for an agent. **A:** Suggest, prepare for approval, act and notify, act silently.
2. **Q:** What factors decide autonomy? **A:** Risk, reversibility, confidence, user preference and regulation.
3. **Q:** Which actions should almost always need approval? **A:** Irreversible or costly ones such as payments and deletions.
4. **Q:** Why not maximum autonomy? **A:** Errors become costly and users lose trust.
5. **Q:** Why not minimum autonomy? **A:** The agent becomes slow and annoying, and users stop using it.

**In one line**
Autonomy is a dial set per action, not a switch for the whole agent.

---

## 4. From autonomous action to transparent action

**What it is**
A thought experiment: an agent says **"I found a cheaper flight and changed your booking."** It achieved a useful goal, but the user immediately has questions.

**How it works**
| User question | UX mechanism that answers it |
|---|---|
| What exactly changed? | Action summary: old vs new |
| Why did you do that? | Decision factors |
| Did I lose anything (seat, baggage, refund rules)? | Trade-offs shown |
| Can I undo it? | Undo or cancellation path |
| Why didn't you ask me? | Autonomy settings and disclosure |
| How sure were you? | Confidence and evidence |

```mermaid
flowchart LR
    A["Autonomous action:<br/>'I changed your booking.'"]:::box --> T["Transparent action:<br/>'I can switch you to AI-101 (₹9,000 cheaper).<br/>Same date, non-stop, same baggage.<br/>Approve?'"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
The transparent version answers most questions **before** they are asked, and leaves the final decision to the user.

**Where it's used**
Any agent action with consequences.

**Common mistake**
Explaining after the fact only. For risky actions, explanation must come **before** the action.

**Interview questions**
1. **Q:** What questions does an autonomous action raise? **A:** What changed, why, trade-offs, reversibility, why not asked, how sure.
2. **Q:** What is "transparent action"? **A:** Presenting the action, reasons and consequences at the right time, usually before acting.
3. **Q:** Why show trade-offs? **A:** A "better" choice on one factor may be worse on another the user cares about.
4. **Q:** When is after-the-fact explanation acceptable? **A:** For low-risk, easily undone actions.
5. **Q:** What builds trust fastest? **A:** No surprises: users are never shocked by what the agent did.

**In one line**
Good agents answer "what, why, and can I undo it" before the user has to ask.

---

## 5. Showing the next action and confidence

**What it is**
Two interface elements: the **planned next action** ("If you approve, I will book AI-101 for ₹72,000 departing 09:00") and a **confidence** indicator.

**How it works**
```mermaid
flowchart TB
    S["Agent state"]:::box --> M["Message: 'I found 3 flights under ₹1,00,000.'"]:::box
    S --> R["Recommended option card"]:::box
    S --> N["Planned action:<br/>'If you approve, I will book AI-101…'"]:::hi
    S --> C["Confidence badge: High / Medium / Low"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
A clean pattern: the backend returns a **UI state** object, and the front end only displays it.

```python
ui_state = {
    "message": "I found 3 flight options to London under ₹1,00,000.",
    "recommended": {"flight": "AI-101", "price": 72000, "stops": 0, "departure": "09:00"},
    "planned_action": "If you approve, I will book AI-101 for ₹72,000, departing 09:00.",
    "confidence": "High",
    "confidence_reason": "All 3 options matched your budget and date.",
}
```
**Where should confidence come from?** Prefer **measurable signals**: did all required details exist, did the tool return results, how many options matched, did validation pass. An LLM's self-reported "I am 95% sure" is often poorly calibrated.

**Example**
"Confidence: Medium. Only one flight matched, and it has one stop." The reason makes the badge useful.

**Where it's used**
Recommendation cards, assistants that propose actions, decision support tools.

**Common mistake**
A confidence badge with no basis, or "High" on everything. Users learn to ignore it.

**Interview questions**
1. **Q:** What is a planned action preview? **A:** A clear statement of exactly what will happen if the user approves.
2. **Q:** Why separate UI state from the UI? **A:** The agent logic stays testable and any front end can display it.
3. **Q:** Where should confidence come from? **A:** Observable signals (validation, evidence, matches), not only the model's own claim.
4. **Q:** Why add a reason to the confidence? **A:** So the user knows what the level is based on.
5. **Q:** Risk of always-high confidence? **A:** Users stop trusting the indicator.

**In one line**
Say exactly what will happen next, and how sure you are, with a reason.

---

## 6. Explaining decisions without exposing raw reasoning

**What it is**
Users deserve to know **why** a recommendation was made. Give them the **decision factors**, not the model's private chain of thought.

**How it works**
```mermaid
flowchart LR
    D["Agent decision:<br/>recommend AI-101"]:::box --> F["Decision factors:<br/>within budget · non-stop ·<br/>lowest price"]:::hi --> E["User-facing explanation<br/>(expandable: 'Why this?')"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
def decision_factors(flight, all_flights, budget):
    factors = []
    if flight["price"] <= budget:
        factors.append("within your budget")
    if flight["stops"] == 0:
        factors.append("non-stop")
    if flight["price"] == min(f["price"] for f in all_flights):
        factors.append("lowest price among the options")
    return factors
```
Make the explanation **expandable** ("Why this recommendation? ▶"), so it is there when wanted but does not crowd the screen. In HTML that can be a `<details>` element; in Streamlit, `st.expander`.

Three transparency layers together:

| Layer | Question | Example |
|---|---|---|
| Decision factors | **Why?** | Within budget, non-stop, cheapest |
| Planned action | **What next?** | "If you approve, I will book AI-101 for ₹72,000." |
| User control | **Who decides?** | Approve / Cancel |

**Example**
A loan pre-check agent says "Not eligible" with no reason: frustrating and possibly unfair. "Not eligible yet: income proof missing, credit history under 6 months" tells the user what to do.

**Where it's used**
Recommendations, approvals and rejections, ranking and scoring.

**Common mistake**
Generating a nice-sounding explanation **after** the decision that does not reflect the real factors. Explanations should come from the same data the decision used.

**Interview questions**
1. **Q:** What should an agent explain to users? **A:** The decision factors relevant to them, not raw internal reasoning.
2. **Q:** Why make explanations expandable? **A:** Available on demand without cluttering the main view.
3. **Q:** Three transparency layers? **A:** Why (factors), what (planned action), who decides (control).
4. **Q:** Risk of post-hoc explanations? **A:** They can sound right but not match the actual decision logic.
5. **Q:** Why are reasons important for rejections? **A:** They help users act and help detect unfair decisions.

**In one line**
Show the factors behind the decision, from the same data that made it.

---

## 7. User control: approve, edit, cancel, undo

**What it is**
Controls that keep the user in charge.

**How it works**
| Control | When | Example |
|---|---|---|
| **Approve** | Before a consequential action | "Book this flight" |
| **Edit / override** | The plan is mostly right | Change the date, pick another option |
| **Cancel** | The plan is wrong | Stop, no tool runs |
| **Undo** | After a reversible action | Restore the old booking within 10 minutes |
| **Pause / stop** | During long tasks | Stop a background research agent |

```mermaid
flowchart LR
    P["Agent proposes action"]:::box --> U{"User"}:::hi
    U -- "Approve" --> X["Run tool → confirmation"]:::box
    U -- "Edit" --> E["Change details → new proposal"]:::box --> P
    U -- "Cancel" --> C["Stop · no tool call"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The **booking tool is called only after approval**, enforced in code:

```python
def execute_next_step(user_decision, decision):
    if user_decision == "approve":
        return {"status": "completed", "booking": book_flight(decision["recommended"])}
    if user_decision == "cancel":
        return {"status": "stopped", "booking": None}          # tool never runs
    return {"status": "waiting", "booking": None}              # unknown input: do nothing
```

**Example**
In a notebook UI, two buttons (Approve, Cancel) call these branches; the result panel shows either a booking reference or "Cancelled: no booking made."

**Where it's used**
Every agent that takes actions.

**Common mistake**
Only Approve and Cancel. Without **Edit**, users who want a small change must cancel and start over.

**Interview questions**
1. **Q:** Five user controls for agents? **A:** Approve, edit, cancel, undo, pause/stop.
2. **Q:** Where must "only after approval" be enforced? **A:** In code, not only in the prompt.
3. **Q:** What should happen with an unclear user reply? **A:** Nothing irreversible; keep waiting or ask again.
4. **Q:** Why offer edit? **A:** Most plans need small changes, not a full restart.
5. **Q:** When is undo enough instead of approval? **A:** For low-risk actions that can be fully reversed.

**In one line**
The user can always say yes, change it, no, or take it back.

---

## 8. Human in the loop: match confirmation to risk

**What it is**
Putting a human decision point where it matters, and only there.

**How it works**
| Risk | Example action | UX |
|---|---|---|
| Low, reversible | Add a song to a playlist | Act and notify |
| Medium | Send a draft email to a customer | Preview + one-click approve |
| High, irreversible | Payment, deletion, legal message | Full summary + explicit confirm (maybe typed) |

```mermaid
flowchart LR
    A["Proposed action"]:::box --> R{"Risk level?"}:::hi
    R -- "Low" --> N["Act + notify + undo"]:::box
    R -- "Medium" --> P["Preview + approve"]:::box
    R -- "High" --> F["Detailed confirmation<br/>+ audit log"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Technically, human in the loop means the agent **pauses** and waits. In LangGraph this is done with interrupts and checkpointers (see [LangGraph, section 9](../07-agent-frameworks/langgraph.md#9-human-in-the-loop-interrupt-and-resume)); in n8n with "send and wait for response" steps (see [topic 09](../09-workflow-automation/README.md#13-human-in-the-loop)).

**Example**
A refund agent auto-approves refunds under ₹500 with notification, but asks a human for anything larger.

**Where it's used**
Finance, healthcare, HR, customer communication, deployments.

**Common mistake**
**Approval fatigue**: asking for confirmation on everything, so people click approve without reading.

**Interview questions**
1. **Q:** What does "match confirmation to risk" mean? **A:** Stronger confirmation for riskier, less reversible actions.
2. **Q:** What is approval fatigue? **A:** Users approving automatically because they are asked too often.
3. **Q:** How is pausing implemented in LangGraph? **A:** Interrupts with a checkpointer, resumed with the user's decision.
4. **Q:** What should a high-risk confirmation show? **A:** A complete summary of what will happen, cost and irreversibility.
5. **Q:** Why log approvals? **A:** For accountability and audits.

**In one line**
Ask when it matters, and make the asking clear.

---

## 9. Gradual autonomy and adaptive feedback

**What it is**
Trust is **earned over time**. Start with low autonomy, then increase it as the agent proves reliable, and let the agent **learn preferences** from user corrections.

**How it works**
```mermaid
flowchart LR
    S1["Week 1:<br/>suggest only"]:::box --> S2["After good results:<br/>prepare + approve"]:::box --> S3["User opts in:<br/>act + notify for low-risk"]:::hi
    F["User corrections<br/>('too expensive')"]:::box -.-> P["Saved preference:<br/>hotel budget ≤ ₹5,000"]:::box -.-> S2
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Adaptive feedback** example: a travel agent keeps suggesting hotels above the user's budget; each time the user picks a cheaper one. Saving "prefers hotels under ₹5,000" as long-term memory (see [Agent Memory](../07-agent-frameworks/memory.md)) improves future suggestions.

UX principle: **show** what was learned ("I'll prioritise hotels under ₹5,000. Change?") so the user can correct a wrong lesson.

**Example**
An email assistant: first it only drafts; after a month the user lets it send routine meeting confirmations automatically, but never anything to clients.

**Where it's used**
Personal assistants, enterprise copilots, any long-lived agent.

**Common mistake**
Learning silently. A wrongly learned preference keeps causing bad results and the user cannot see why.

**Interview questions**
1. **Q:** What is gradual autonomy? **A:** Increasing an agent's independence as it proves reliable and users opt in.
2. **Q:** What is adaptive feedback? **A:** Using user corrections and choices to improve future behavior.
3. **Q:** Why show learned preferences? **A:** So users can confirm or correct them.
4. **Q:** Where are learned preferences stored? **A:** In long-term memory.
5. **Q:** Who should control the autonomy level? **A:** The user (within limits set by the product and policy).

**In one line**
Earn autonomy step by step, and learn out loud.

---

## 10. Error handling and edge cases

**What it is**
Designing what the agent says and does when things go wrong.

**How it works**
| Situation | Good UX |
|---|---|
| Missing information | Ask one clear follow-up question, only for what is missing |
| No results | Say so honestly, suggest changing criteria |
| Internet or API down | "I can't reach the booking service right now. Your details are saved; try again or I can notify you." |
| Conflicting instructions ("cheapest" and "business class") | Point out the conflict and ask which matters more |
| Low confidence | Show options instead of one answer; offer a human |
| Request outside scope | Say what the agent can do instead |
| Tool partly succeeded | Report exactly what happened and what did not |

```mermaid
flowchart LR
    E["Error or edge case"]:::box --> H["Honest message<br/>+ what is saved<br/>+ next step"]:::hi --> O["Retry · change · human handoff"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Never say "Your booking is confirmed" when the booking tool timed out. Say "The booking did not complete. No payment was taken. Try again?"

**Where it's used**
Every production agent.

**Common mistake**
Generic "Something went wrong" messages, or worse, the model inventing a success message.

**Interview questions**
1. **Q:** How should an agent handle missing details? **A:** Ask only for the missing information, clearly.
2. **Q:** What should happen if a tool fails mid-task? **A:** Report exactly what succeeded and what did not, and offer next steps.
3. **Q:** How to handle conflicting instructions? **A:** Surface the conflict and ask the user to prioritize.
4. **Q:** What is a graceful handoff? **A:** Passing the case to a human with context so the user does not repeat everything.
5. **Q:** Biggest error-handling sin for agents? **A:** Claiming an action succeeded when it did not.

**In one line**
When it fails, say exactly what happened and what the user can do next.

---

## 11. Ethical safeguards

**What it is**
Design principles that keep autonomous agents honest and fair.

**How it works**
| Principle | In practice |
|---|---|
| **Disclose autonomous actions** | Users always know when the agent acted on its own |
| **Use clear language** | No jargon, no vague "processing your request" |
| **Provide control** | Approve, edit, cancel, undo, opt out |
| **Match confirmation to risk** | Stronger checks for higher stakes |
| **Disclose that it is AI** | Users know they are talking to an AI |
| **Avoid manipulation** | No dark patterns pushing users to approve |
| **Fairness** | Check outcomes across user groups |

```mermaid
flowchart LR
    D["Disclose"]:::box --> L["Clear language"]:::box --> C["Control"]:::box --> R["Risk-matched confirmation"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A sales agent that makes the "Approve purchase" button big and bright and hides "Cancel" in grey small text is using a dark pattern.

**Where it's used**
Product reviews, compliance checks, design guidelines.

**Common mistake**
Thinking ethics is someone else's job. Engineers decide defaults, and defaults shape behavior.

**Interview questions**
1. **Q:** Name four ethical safeguards for agent UX. **A:** Disclose actions, clear language, user control, risk-matched confirmation.
2. **Q:** What is a dark pattern? **A:** A design that pushes users into choices they might not want.
3. **Q:** Why disclose that users are talking to an AI? **A:** Honesty and informed trust; sometimes legally required.
4. **Q:** How can agent UX be unfair? **A:** If outcomes or explanations differ unjustly across user groups.
5. **Q:** Who is responsible for safe defaults? **A:** The whole team, including engineers.

**In one line**
Be open about what the agent does, and never trick users into saying yes.

---

## 12. Measuring agent UX

**What it is**
Checking whether the experience is actually improving, with numbers.

**How it works**
A good agent is **fast + accurate + trusted + useful + easy**.

| Dimension | Example metrics |
|---|---|
| Performance | Latency (p95), task completion time |
| Accuracy | Task success rate, error rate |
| Trust | Approval rate after previews, override rate, undo rate |
| Control | How often users edit or cancel; time to stop an action |
| Satisfaction | Ratings, repeat usage, churn |
| Error handling | Recovery rate, human handoff rate |

**Six UX checkpoints before launch:**
1. Clarify input expectations (what can the agent do, what should users type?).
2. Show agent actions (what it is doing and has done).
3. Ensure smooth fallbacks and handoffs.
4. Add feedback options.
5. Test complete user flows, not single answers.
6. Track UX metrics.

```mermaid
flowchart LR
    M["UX metrics"]:::hi --> D["Dashboard"]:::box --> I["Improve design"]:::box --> M
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A high override rate on hotel suggestions shows recommendations miss user preferences, even though "accuracy" looks fine.

**Where it's used**
Product dashboards (see [topic 15](../15-metrics-and-roi/README.md)).

**Common mistake**
Measuring only model accuracy and ignoring whether people trust and use the agent.

**Interview questions**
1. **Q:** Five qualities of a good agent experience? **A:** Fast, accurate, trusted, useful, easy.
2. **Q:** What does a high override rate suggest? **A:** The agent's proposals often do not match what users want.
3. **Q:** Why test full user flows? **A:** Problems appear between steps, not only in single answers.
4. **Q:** What is a handoff rate? **A:** How often the agent passes the user to a human.
5. **Q:** Give a trust metric. **A:** Approval rate of previews, or undo rate.

**In one line**
Measure trust and control, not only accuracy.

---

## 13. From a design tool to working code

**What it is**
Designers often mock agent screens in a design tool (for example Figma). Engineers then turn the design's **properties** (colors, sizes, spacing, components) into code, and connect each component to **agent state**.

**How it works**
```mermaid
flowchart LR
    F["Design<br/>chat bubbles, next-action card,<br/>confidence badge"]:::box --> P["Properties<br/>colors, font sizes, radius, padding"]:::box --> C["Reusable code components<br/>chat_bubble(), badge()"]:::hi --> S["Bound to agent state<br/>ui_state['confidence']"]:::box --> A["Working app<br/>(HTML, Streamlit)"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
DESIGN = {"user_bg": "#E3EAF5", "agent_bg": "#FFFFFF", "radius": "12px", "font": "Arial"}

def chat_bubble(text, role):
    bg = DESIGN["user_bg"] if role == "user" else DESIGN["agent_bg"]
    return f'<div style="background:{bg};border-radius:{DESIGN["radius"]};padding:10px">{text}</div>'

def confidence_badge(level):
    color = {"High": "#1E7F4F", "Medium": "#B7791F", "Low": "#B42318"}[level]
    return f'<span style="color:{color};font-weight:bold">Confidence: {level}</span>'
```
In Streamlit the same ideas use built-in pieces: `st.chat_message`, `st.chat_input`, `st.container(border=True)`, `st.metric`, `st.expander`, buttons, and `st.session_state` to keep data across reruns (Streamlit reruns the script on every interaction).

**Example**
The design shows a green "High" badge; in code it is `confidence_badge(ui_state["confidence"])`, so it changes automatically when the agent's state changes.

**Where it's used**
Prototypes, internal tools, demos for stakeholders.

**Common mistake**
Hardcoding the mockup's sample text into the code. Every visible value should come from agent state.

**Interview questions**
1. **Q:** How do you turn a design into code? **A:** Extract properties into constants, build reusable components, bind them to state.
2. **Q:** Why bind components to agent state? **A:** So the UI always reflects what the agent actually did and plans.
3. **Q:** Why does Streamlit need `session_state`? **A:** It reruns the script on each interaction; session state keeps values between reruns.
4. **Q:** Which Streamlit elements build a chat UI? **A:** `st.chat_message` and `st.chat_input`.
5. **Q:** What should never be hardcoded from a mockup? **A:** Data values that come from the agent.

**In one line**
Design gives the look; agent state gives the content.

---

## 14. Worked example (theory): a travel-booking agent with approval

A full agent that applies everything on this page: it collects trip details through conversation, validates them, searches (simulated) flights, recommends one, lets the user select, asks for approval, and only then books.

**Backend: LangGraph state and nodes**

```mermaid
flowchart TB
    ST(("Start")):::box --> EX["extract_travel<br/>LLM → structured details"]:::box
    EX -->|"approval pending + decision"| BD["booking_decision"]:::box
    EX -->|"flight id chosen"| SEL["flight_selection"]:::box
    EX -->|"otherwise"| CM["check_missing<br/>+ validate dates, passengers"]:::box
    CM -->|"missing"| FU["generate follow-up question"]:::box --> E1(("End: wait for user")):::box
    CM -->|"complete"| FS["flight_search"]:::box --> REC["recommend<br/>cheapest + fastest"]:::box --> E2(("End: show options")):::box
    SEL --> RA["request_approval<br/>full summary"]:::hi --> E3(("End: wait for approve/reject")):::box
    BD -->|"approved"| BK["execute_booking<br/>(only if approved)"]:::box --> E4(("End: confirmation")):::box
    BD -->|"rejected"| E5(("End: no booking")):::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Key design choices:
- **One state object** (a `TypedDict`) holds trip details, missing fields, flight options, selection, approval status, booking status and the agent's reply.
- **Clear instructions:** ask only for missing details; never claim a search or booking happened unless the tool ran; never book without explicit approval.
- **Validation in code:** required fields, passengers must be a positive integer, departure not in the past, return after departure for round trips.
- **Multi-turn memory:** the graph is compiled with a checkpointer, and each chat uses a `thread_id`, so "2 passengers" in message 3 joins "Delhi to Dubai" from message 1.
- **Approval enforced twice:** the routing only reaches booking after an "approve" decision, and the booking node itself refuses to run unless `approval_status == "approved"` (defence in depth). It also refuses to book twice.

**Front end: Streamlit**

```mermaid
flowchart LR
    CH["Chat input"]:::box --> G["graph.invoke(…, thread_id)"]:::box --> SS["st.session_state.travel_state"]:::box
    SS --> TS["Trip summary panel"]:::box
    SS --> FL["Flight cards + 'Select' buttons<br/>(recommended badge)"]:::box
    SS --> AP["Approval panel<br/>Approve / Reject"]:::hi
    SS --> CF["Confirmation + PDF receipt"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
- "New trip" creates a new random `thread_id` and clears messages.
- The API key is read from an environment variable, or typed into a password field; it is never in the code.
- Buttons send fixed messages (for example, "APPROVE") into the same graph and thread.
- Every confirmation and receipt clearly says the booking is **simulated**.

**Lessons and pitfalls**

| Pitfall | Better |
|---|---|
| Parsing the LLM's JSON with `json.loads` on raw text | Structured output with a schema ([topic 05](../05-llm-apis-and-tool-calling/README.md#6-structured-output-getting-json-you-can-trust)) |
| A search helper imported from a module that is not part of the project | Keep tool code in the repo or install it; test each tool alone |
| The same routing function defined twice in a notebook | One definition; the later one silently replaces the earlier |
| "Recommended" always means cheapest | Explain the factor, and consider user preferences (fastest, fewer stops) |
| Generated file says "do not edit manually" | Edit the source notebook or, better, keep real code in `.py` modules |

---

## 15. A design challenge you can reuse

Use these six steps to design UX for any agent action.

1. **Define the goal.** What is the user trying to achieve?
2. **Identify the agent action.** What exactly will the agent do (search, draft, send, pay, delete)?
3. **Identify the risk.** Cost, reversibility, who is affected, legal or privacy impact.
4. **Decide the level of autonomy.** Suggest, prepare and approve, act and notify, or act silently.
5. **Add UX mechanisms.** Preview, decision factors, confidence with reason, approve/edit/cancel/undo, error messages, handoff.
6. **Explain your design.** Why this level of autonomy and these controls fit the risk.

**Final question to ask yourself:** "If this agent makes its worst likely mistake, will the user notice before it causes harm, and can they fix it?"

---

## 16. Cheat sheet

| Concept | Remember |
|---|---|
| Agentic UX | Interaction design for AI that decides and acts |
| Core info to show | What it will do · why · how sure · how to intervene |
| Autonomy levels | Suggest · prepare + approve · act + notify (undo) · act silently |
| Autonomy depends on | Risk · reversibility · confidence · user preference · rules |
| Transparent action | Explain before acting when it matters |
| Confidence | From measurable signals, with a reason |
| Explanations | Decision factors from the same data; expandable |
| Controls | Approve · edit · cancel · undo · pause |
| Enforcement | "Only after approval" in code, not just the prompt |
| HITL | Match confirmation to risk; avoid approval fatigue |
| Gradual autonomy | Earn trust; show learned preferences |
| Errors | Honest status, what is saved, next step, human handoff |
| Ethics | Disclose actions and AI use, clear language, no dark patterns |
| UX metrics | Latency, success, approval/override/undo rates, satisfaction, handoffs |
| Design → code | Properties → components → bound to agent state |

[← Back to all topics](../README.md)
