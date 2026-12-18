# 11 · Evaluating LLM Apps and Agents

![Evals overview](../images/11-evals.png)

How to **measure** whether an LLM application or agent is good, and whether version 2 is really better than version 1. Covers datasets, evaluators, LLM-as-a-judge, building test sets from real user logs, running experiments in LangSmith, and evaluating agents step by step.

> **Status:** 📘 Concepts learned · applied in my projects: a 20-case eval for a LangGraph agent (routing, tool choice, answer checks) and a 20-lead eval for an n8n agent. Code here uses the current LangSmith SDK pattern (`evaluate` with plain Python evaluators and `openevals` for LLM-as-a-judge); older tutorials use `LangChainStringEvaluator`, explained in section 10.
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

[← Back to all topics](../README.md)

## Contents
1. [Why evals matter](#1-why-evals-matter)
2. [Why evaluating LLMs is harder than testing normal code](#2-why-evaluating-llms-is-harder-than-testing-normal-code)
3. [Benchmarks are not your application's quality](#3-benchmarks-are-not-your-applications-quality)
4. [The three parts of every eval: dataset, task, evaluator](#4-the-three-parts-of-every-eval-dataset-task-evaluator)
5. [Evaluator families and evaluation modes](#5-evaluator-families-and-evaluation-modes)
6. [Building a dataset by hand](#6-building-a-dataset-by-hand)
7. [Building a dataset from user logs](#7-building-a-dataset-from-user-logs)
8. [LangSmith core ideas: run, trace, project, dataset, experiment](#8-langsmith-core-ideas-run-trace-project-dataset-experiment)
9. [Running an evaluation with `evaluate()`](#9-running-an-evaluation-with-evaluate)
10. [LLM-as-a-judge](#10-llm-as-a-judge)
11. [Reading results and auditing the judge](#11-reading-results-and-auditing-the-judge)
12. [🔭 Evaluating agents: final answer, single step, trajectory](#12--evaluating-agents-final-answer-single-step-trajectory)
13. [🔭 Evals in the development loop: regression tests, CI and online evals](#13--evals-in-the-development-loop-regression-tests-ci-and-online-evals)
14. [Common mistakes](#14-common-mistakes)
15. [Cheat sheet](#15-cheat-sheet)

---

## 1. Why evals matter

**What it is**
An **eval** runs your application on a fixed set of test inputs and **scores** the outputs. It turns "it looks better to me" into a number you can compare.

**How it works**
```mermaid
flowchart LR
    subgraph Without["Without evals"]
    W1["Change prompt"]:::box --> W2["Try 3 questions"]:::box --> W3["'Looks good'"]:::box --> W4["Ship"]:::box
    end
    subgraph With["With evals"]
    E1["Change prompt"]:::box --> E2["Run 50 test cases"]:::box --> E3["Score: 41/50 → 46/50"]:::hi --> E4["Check what broke"]:::box --> E5["Ship"]:::box
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
A good way to think about it: **evaluation is unit testing for AI applications.**

**Example**
A support bot's new prompt fixes refund answers but quietly breaks delivery answers. Only a test set that covers both topics shows the trade-off.

**Where it's used**
Before every release, when changing models or prompts, when comparing RAG settings, when deciding if an agent is ready for real users.

**Common mistake**
Testing on the same few examples you used while writing the prompt. The score looks great and means little.

**Interview questions**
1. **Q:** What is an LLM eval? **A:** Running an app on a fixed test set and scoring the outputs with defined evaluators.
2. **Q:** Why are evals needed? **A:** To compare versions objectively and catch regressions.
3. **Q:** What does "regression" mean here? **A:** Something that worked before stops working after a change.
4. **Q:** How are evals like unit tests? **A:** Fixed inputs, expected behavior, repeatable checks after every change.
5. **Q:** How are they different? **A:** Outputs vary and often need judgment, so scoring is softer than pass/fail asserts.

**In one line**
If you can't measure it, you can't safely improve it.

---

## 2. Why evaluating LLMs is harder than testing normal code

**What it is**
Normal code gives **one** correct output for an input. LLM apps can give **many acceptable** answers, and the same input can give different outputs.

**How it works**
| Traditional software | LLM application |
|---|---|
| `add(2, 3)` must return `5` | "Summarize this article" has many good summaries |
| Deterministic | Non-deterministic (sampling, model updates) |
| Exact match works | Exact match usually fails |
| Bugs are wrong values | Failures include hallucination, tone, missing steps, unsafe content |

```mermaid
flowchart LR
    Q["Same question"]:::box --> A1["Answer A: correct, short"]:::box
    Q --> A2["Answer B: correct, long"]:::box
    Q --> A3["Answer C: fluent but wrong"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Reference answer: "Employees must keep at least 80% monthly attendance." Model answer: "The minimum monthly attendance is 80 percent." Exact match says wrong; a human says right.

**Where it's used**
This is why LLM evals use semantic checks, rubrics and LLM judges, not only exact matches.

**Common mistake**
Treating fluent text as correct text. Fluency and correctness are separate.

**Interview questions**
1. **Q:** Why does exact match fail for LLMs? **A:** Correct answers can be worded in many ways.
2. **Q:** What is non-determinism? **A:** The same input can produce different outputs.
3. **Q:** Name failure types special to LLMs. **A:** Hallucination, unsupported claims, wrong tone, ignored instructions, unsafe output.
4. **Q:** How do you reduce run-to-run variation when testing? **A:** Low temperature, several runs, compare averages.
5. **Q:** Is a fluent answer a correct answer? **A:** Not necessarily.

**In one line**
Many right answers, some confident wrong ones: so scoring needs judgment.

---

## 3. Benchmarks are not your application's quality

**What it is**
**Benchmarks** are public, standardized tests for **models**. They tell you how a model does on general tasks, not how **your** app does on **your** users' questions.

**How it works**
| Benchmark style | How it scores | Example |
|---|---|---|
| Executable tests | Run the generated code against unit tests | HumanEval (code generation) |
| Human preference | People compare two anonymous answers and pick the better one | Chatbot Arena (now LMArena) |
| Knowledge and reasoning | Multiple-choice questions | MMLU |
| **Personalized eval** | Your own test set and criteria | "Our 50 support questions" |

```mermaid
flowchart LR
    B["Public benchmark<br/>helps choose a model"]:::box --> P["Your own eval set<br/>decides if your app is ready"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Model A beats model B on a famous benchmark, but on a company's HR-policy questions with their retrieval setup, model B answers more questions correctly and more cheaply.

**Where it's used**
Benchmarks to shortlist models; personalized evals to decide.

**Common mistake**
Choosing a model only by leaderboard rank.

**Interview questions**
1. **Q:** What is HumanEval? **A:** A code benchmark where generated functions are run against unit tests.
2. **Q:** How does Chatbot Arena (LMArena) rank models? **A:** By human votes between anonymous pairs of answers.
3. **Q:** Why are benchmarks not enough? **A:** They do not reflect your data, prompts, tools or users.
4. **Q:** What is a personalized eval? **A:** A test set and criteria built for your specific application.
5. **Q:** Can benchmarks be misleading? **A:** Yes, models can be tuned toward them, and they may not match your task.

**In one line**
Benchmarks pick candidates; your own eval picks the winner.

---

## 4. The three parts of every eval: dataset, task, evaluator

**What it is**
Every evaluation has three parts.

| Part | Question it answers | Example |
|---|---|---|
| **Dataset** | What do we test on? | 30 questions with reference answers |
| **Task** (target) | What are we testing? | The RAG app, the agent, one prompt |
| **Evaluator** | How do we score it? | Exact match, a rubric, an LLM judge, a human |

**How it works**
```mermaid
flowchart LR
    D[("Dataset<br/>inputs + reference outputs")]:::box -->|"inputs"| T["Task<br/>your app"]:::box -->|"outputs"| E["Evaluator"]:::hi
    D -->|"reference outputs"| E
    E --> S["Scores + comments"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Four questions to remember: **What are we testing? On which examples? Compared with what? Judged by whom?**

**Example**
Dataset: 18 verified handbook facts plus 2 "not in the handbook" questions. Task: an HR RAG bot. Evaluators: an LLM judge for correctness, and a code check that "not specified" questions get an honest "I don't know".

**Where it's used**
Every eval tool (LangSmith, Ragas, promptfoo, custom scripts) uses this structure.

**Common mistake**
A good evaluator on a weak dataset. If the dataset misses hard cases, the score is high and useless.

**Interview questions**
1. **Q:** Three components of an eval? **A:** Dataset, task (target) and evaluator.
2. **Q:** What does the task receive? **A:** The dataset inputs only.
3. **Q:** What does the evaluator receive? **A:** The task's outputs and, when available, the reference outputs (and sometimes the inputs).
4. **Q:** Why must the task not see reference answers? **A:** That would leak the answer and make the test meaningless.
5. **Q:** Which part most often limits eval quality? **A:** The dataset.

**In one line**
Dataset in, task runs, evaluator scores.

---

## 5. Evaluator families and evaluation modes

**What it is**
**Who** judges (evaluator family) and **against what** (evaluation mode).

**How it works**
| Evaluator family | How | Strengths | Weaknesses |
|---|---|---|---|
| **Code / heuristic** | Rules in code: exact match, regex, JSON valid, length, contains citation, numeric tolerance | Fast, cheap, repeatable | Only for checkable properties |
| **Human** | People rate or label | Best judgment for nuance | Slow, costly, inconsistent between people |
| **LLM-as-a-judge** | An LLM grades with a rubric | Scales, handles meaning | Costs tokens, can be biased or wrong |

| Evaluation mode | Needs a reference answer? | Example |
|---|---|---|
| **Reference-based** (ground truth) | Yes | "Is the answer correct compared with the reference?" |
| **Reference-free** | No | "Is it polite? Is it grounded in the given context? Any toxic content?" |
| **Comparison** (pairwise) | No, compares two outputs | "Is version A or version B better for this input?" |

```mermaid
flowchart TB
    E["Evaluator"]:::hi --> C["Code"]:::box
    E --> H["Human"]:::box
    E --> L["LLM judge"]:::box
    C --> M["Modes: reference-based · reference-free · pairwise"]:::box
    H --> M
    L --> M
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
For a lead classifier: exact match on the label (code). For a reply email: an LLM judge for tone and correctness. For a new prompt vs the old one: pairwise comparison on the same inputs.

**Where it's used**
Combine them: code checks first (cheap), LLM judge for meaning, humans to audit samples.

**Common mistake**
Using an LLM judge for something a simple code check can do (for example, "is it valid JSON?").

**Interview questions**
1. **Q:** Three evaluator families? **A:** Code/heuristic, human, LLM-as-a-judge.
2. **Q:** Reference-based vs reference-free? **A:** Reference-based compares with a correct answer; reference-free judges properties without one.
3. **Q:** What is pairwise evaluation? **A:** Comparing two outputs for the same input and choosing the better one.
4. **Q:** When prefer code evaluators? **A:** When the property is objectively checkable.
5. **Q:** Role of human evaluation in a mature setup? **A:** Auditing samples and calibrating automatic evaluators.

**In one line**
Code for facts you can check, LLM judges for meaning, humans for calibration.

---

## 6. Building a dataset by hand

**What it is**
A **manually curated dataset**: you write inputs and correct reference outputs from a trusted source.

**How it works**
| Source of examples | Good | Watch out |
|---|---|---|
| Developer-curated | High-quality references, covers known cases | Developers miss real user phrasing |
| User logs | Real questions and wording | Needs cleaning, privacy care, references must be added |
| LLM-generated (synthetic) | Fast, many variations | Can be unrealistic; must be reviewed |

Each **example** usually has:

```python
example = {
    "inputs":  {"question": "What is the minimum monthly attendance?"},
    "outputs": {"answer": "At least 80% monthly attendance."},     # reference
    "metadata": {"topic": "attendance", "type": "direct lookup", "source": "policy HR-02.3"},
}
```
A good dataset mixes test types:

```mermaid
flowchart LR
    D[("Good dataset")]:::hi --> A["Direct lookups"]:::box
    D --> B["Multi-part questions"]:::box
    D --> C["Rule + exception"]:::box
    D --> E["'Not covered' questions<br/>(expect honest abstention)"]:::box
    D --> F["Tricky wording, typos,<br/>other languages"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
In LangSmith, you can create a dataset with the SDK (`Client().create_dataset(...)` then add examples), or upload a CSV in the UI. Datasets are **versioned**: adding or editing examples creates a new version, so old experiments stay comparable.

**Example**
For an employee-handbook bot: 15 direct facts, 3 rule-plus-exception questions ("Can production support staff work from home with only manager approval?"), and 2 abstention questions ("What is the hotel reimbursement cap?" when the handbook does not say).

**Where it's used**
The first dataset for any new app; "golden sets" for regression testing.

**Common mistake**
Wrong reference answers. If the reference says 75% but the document says 80%, a correct system is scored wrong. **Check the answer key first** (see [topic 06](../06-rag/README.md#15-evaluating-with-ragas-and-the-wrong-answer-key-trap)).

**Interview questions**
1. **Q:** What is in a dataset example? **A:** Inputs, optional reference outputs, and metadata.
2. **Q:** Why add metadata? **A:** To slice results by topic or difficulty and find weak areas.
3. **Q:** Why include questions the source cannot answer? **A:** To test that the app abstains instead of inventing.
4. **Q:** Why version datasets? **A:** So experiments stay comparable after the dataset changes.
5. **Q:** How many examples to start? **A:** A few dozen well-chosen cases beat hundreds of random ones; grow it over time.

**In one line**
A small, varied, verified dataset is worth more than a big careless one.

---

## 7. Building a dataset from user logs

**What it is**
Using **real production traces** (what users actually asked) as eval inputs, then adding curated reference answers.

**How it works**
```mermaid
flowchart LR
    P["Production traces"]:::box --> F["Filter: failures, low ratings,<br/>new topics, edge cases"]:::box --> R["Remove personal data"]:::box --> A["Add verified reference answers"]:::hi --> D[("Eval dataset")]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The key idea: **real input, curated reference.** The user's question is real; the reference answer is written or verified by someone who knows the right answer. Never assume the app's logged answer was correct.

To make this easy, add **metadata and tags** when tracing (app version, feature, user tier), so you can later filter "all traces from version 1.3 with a thumbs-down".

```python
from langsmith import traceable

@traceable(name="hr_assistant", tags=["hr-bot", "v1.3"], metadata={"feature": "policy_qa"})
def answer(question: str) -> str:
    ...
```
In the LangSmith UI you can add selected runs to a dataset; with the SDK you can read runs and create examples from them.

**Data quality checklist:** clear, realistic inputs; verified references; coverage of common and rare cases; useful metadata; no secrets or personal data.

**Example**
Users keep asking "Can I carry forward leave?" and the bot gives confident answers, although the handbook does not define carry-forward rules. These traces become abstention test cases.

**Where it's used**
Mature products: the eval set grows from real failures every week.

**Common mistake**
Adding **every** trace automatically. You get duplicates, noise and personal data. Curate.

**Interview questions**
1. **Q:** Why build datasets from user logs? **A:** They contain real phrasing and real problems developers did not imagine.
2. **Q:** "Real input, curated reference" means? **A:** Keep the user's real question, but verify or write the correct answer.
3. **Q:** Why not use the logged output as the reference? **A:** It may be wrong; that is what you are testing.
4. **Q:** Which traces are most valuable? **A:** Failures, low ratings, new topics and edge cases.
5. **Q:** Privacy step before adding traces? **A:** Remove or mask personal and sensitive data.

**In one line**
Real questions, verified answers, no personal data.

---

## 8. LangSmith core ideas: run, trace, project, dataset, experiment

**What it is**
LangSmith (by LangChain) is a platform for **tracing** and **evaluating** LLM apps. It works with or without LangChain.

| Term | Meaning |
|---|---|
| **Run** | One unit of work: an LLM call, a tool call, a retrieval, a function |
| **Trace** | All runs for one request, as a tree (the full path from input to answer) |
| **Project** | A group of traces (for example, one app or environment) |
| **Dataset** | A versioned set of examples |
| **Experiment** | One evaluation: your app version run on a dataset, with scores |
| **Feedback** | A score or comment attached to a run (from an evaluator or a user) |

**How it works**
```mermaid
flowchart TB
    P["Project: hr-bot-prod"]:::box --> T["Trace: one question"]:::hi
    T --> R1["Run: retriever"]:::box
    T --> R2["Run: LLM call"]:::box
    T --> R3["Run: tool call"]:::box
    D[("Dataset v3")]:::box --> X["Experiment: prompt-v2 on dataset v3<br/>scores per example"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
**Tracing vs evaluation:**
- Tracing asks: *what happened inside this request?*
- Evaluation asks: *how good is the output, across many examples?*

Setup is through environment variables (never hardcode the key):

```text
LANGSMITH_TRACING=true
LANGSMITH_API_KEY=your-api-key-here
LANGSMITH_PROJECT=hr-bot-dev
```

**Example**
A wrong answer in production: the **trace** shows the retriever returned an outdated chunk. After fixing it, an **experiment** on the dataset shows the score went from 15/20 to 18/20.

**Where it's used**
LangChain and LangGraph apps (automatic tracing), and any Python app through `@traceable` and SDK wrappers. Alternatives exist (for example, Arize Phoenix, Langfuse); the ideas are the same. Observability is covered in [topic 12](../12-observability/README.md).

**Common mistake**
Thinking a trace is an evaluation. A trace shows what happened; it does not say whether it was good.

**Interview questions**
1. **Q:** Run vs trace? **A:** A run is one step; a trace is all the runs for one request.
2. **Q:** What is an experiment in LangSmith? **A:** The results of running a target on a dataset with evaluators.
3. **Q:** Dataset vs experiment? **A:** The dataset is the test cases; an experiment is one scored run over them.
4. **Q:** Tracing vs evaluation? **A:** Tracing explains a single execution; evaluation measures quality across examples.
5. **Q:** How do you enable LangSmith tracing? **A:** Set the tracing environment variables and API key (and use `@traceable` or wrappers outside LangChain).

**In one line**
Traces show what happened; experiments show how good it was.

---

## 9. Running an evaluation with `evaluate()`

**What it is**
`evaluate()` runs your **target** function on every dataset example, then runs each **evaluator** on the result, and records an experiment.

**How it works**
```mermaid
flowchart LR
    EX["Example<br/>inputs + reference outputs"]:::box -->|"inputs"| TG["target(inputs)"]:::box -->|"outputs"| EV["evaluator(inputs, outputs,<br/>reference_outputs)"]:::hi --> SC["score + comment"]:::box --> XP["Experiment in LangSmith"]:::box
    EX -->|"reference outputs"| EV
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
from langsmith import Client

client = Client()

def target(inputs: dict) -> dict:
    return {"answer": my_rag_app(inputs["question"])}       # your app; sees only inputs

def mentions_80_percent(outputs: dict, reference_outputs: dict) -> bool:
    # simple code evaluator: returns True/False (stored as a score)
    return "80" in outputs["answer"]

def has_no_apology(outputs: dict) -> bool:
    return "I'm sorry" not in outputs["answer"]

results = client.evaluate(
    target,
    data="hr-handbook-golden",              # dataset name in LangSmith
    evaluators=[mentions_80_percent, has_no_apology],
    experiment_prefix="prompt-v2",
)
```
Evaluator functions can ask for `inputs`, `outputs` and `reference_outputs` by argument name, and return a bool, a number, or a dict with a key, score and comment.

**Why the evaluator receives both outputs and references:** the judge must compare what the app said with what is correct. Evaluation is a **data flow problem**: make sure each piece of information reaches the right place.

**Example**
Two experiments, "prompt-v1" and "prompt-v2", on the same dataset version. LangSmith shows them side by side, with per-example differences.

**Where it's used**
Comparing prompts, models, retrieval settings and agent versions before shipping.

**Common mistake**
Changing the dataset and the app at the same time, then comparing scores. Change one thing.

**Interview questions**
1. **Q:** What does `evaluate()` need? **A:** A target function, a dataset, and evaluators.
2. **Q:** What does the target receive? **A:** Only the example's inputs.
3. **Q:** What can an evaluator receive? **A:** Inputs, the target's outputs and the reference outputs.
4. **Q:** What does an evaluator return? **A:** A score (bool or number), optionally with a key and comment.
5. **Q:** Why use an experiment prefix? **A:** To name and compare versions clearly.

**In one line**
Target answers the inputs, evaluators compare against references, experiments keep score.

---

## 10. LLM-as-a-judge

**What it is**
Using an LLM, with a clear **rubric**, to grade outputs on qualities that code cannot easily check: correctness of meaning, helpfulness, groundedness, tone.

**How it works**
```mermaid
flowchart LR
    I["Question"]:::box --> J["Judge LLM<br/>+ rubric prompt"]:::hi
    O["App answer"]:::box --> J
    R["Reference answer"]:::box --> J
    J --> S["Score (e.g. correct / incorrect)<br/>+ short reasoning"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Current approach with the `openevals` package:

```python
from openevals.llm import create_llm_as_judge
from openevals.prompts import CORRECTNESS_PROMPT

correctness = create_llm_as_judge(
    prompt=CORRECTNESS_PROMPT,
    feedback_key="correctness",
    model="openai:gpt-5-mini",            # example judge model
)

results = client.evaluate(target, data="hr-handbook-golden",
                          evaluators=[correctness], experiment_prefix="judge-v1")
```
Older tutorials use LangChain's built-in string evaluators through `LangChainStringEvaluator("qa")` or `("cot_qa")` (`cot_qa` asks the judge to reason step by step before grading). These came from LangChain's older evaluation module; current LangSmith docs recommend `openevals` or your own judge function. The idea is identical.

| Tips for a good judge |
|---|
| One criterion per judge (correctness **or** tone, not both) |
| A clear rubric with examples of pass and fail |
| Ask for a short reason as well as the score |
| Use a capable model as judge, often different from the app's model |
| Prefer binary or small scales (pass/fail, 1 to 3) over 1 to 10 |
| Check the judge against human labels on a sample |

**Example**
Reference: "Department head approval." App answer: "For production support, the department head must approve; the manager alone is not enough." String match fails; the judge marks it correct and explains why.

**Where it's used**
Answer correctness, faithfulness to context, helpfulness, safety checks, pairwise comparisons.

**Common mistake**
Treating the judge as perfect. Judges can be biased (for example, preferring longer answers or answers similar to their own style) and can simply be wrong.

**Interview questions**
1. **Q:** What is LLM-as-a-judge? **A:** Using an LLM with a rubric to score another model's outputs.
2. **Q:** Why not just string matching? **A:** Correct answers can use different words.
3. **Q:** What is `cot_qa`? **A:** A legacy LangChain QA evaluator where the judge reasons step by step before grading against the reference.
4. **Q:** Name a known judge bias. **A:** Preferring longer or more confident-sounding answers.
5. **Q:** How do you trust a judge? **A:** Compare its scores with human labels on a sample and refine the rubric.

**In one line**
An LLM judge scales judgment, but you must judge the judge.

---

## 11. Reading results and auditing the judge

**What it is**
After an experiment, look at three things for each example: the **application run** (what the app did), the **evaluator run** (how the judge decided), and the **feedback** (the score).

**How it works**
```mermaid
flowchart LR
    A["Application run<br/>inputs → answer"]:::box --> E["Evaluator run<br/>judge prompt + reasoning"]:::box --> F["Feedback<br/>score + comment"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Reading order:
1. **Overview:** the aggregate score per evaluator.
2. **Failed examples:** open each one.
3. **Open the app run:** was retrieval wrong, a tool wrong, or the wording wrong?
4. **Open the evaluator run:** did the judge misunderstand? Is the reference wrong?
5. **Decide:** fix the app, fix the reference, or fix the rubric.

**Example**
Score drops from 18/20 to 16/20. One failure is a real bug (wrong chunk retrieved); the other is a judge mistake (it penalized a correct answer that used different units). Only one needs an app fix.

**Where it's used**
Every eval review.

**Common mistake**
Looking only at the aggregate score. A stable average can hide new failures that cancel out old fixes.

**Interview questions**
1. **Q:** Three artifacts of an LLM-judged eval? **A:** The application run, the evaluator run and the feedback score.
2. **Q:** Why open evaluator runs? **A:** To check the judge's reasoning and catch judge or reference errors.
3. **Q:** A score dropped. First step? **A:** Open the newly failing examples and their traces.
4. **Q:** Three possible fixes after a failure? **A:** Fix the app, fix the reference, or fix the evaluator rubric.
5. **Q:** Why not trust the average alone? **A:** Different failures can cancel out and hide regressions.

**In one line**
Read failures one by one: app, judge, reference.

---

## 12. 🔭 Evaluating agents: final answer, single step, trajectory

**What it is**
Agents have **steps** (routing, tool choice, tool arguments, retries), so checking only the final answer misses how it got there.

**How it works**
| Level | Question | Example check |
|---|---|---|
| **Final response** | Is the end result right? | Answer correctness, task success |
| **Single step** | Was one decision right? | Did the router pick the correct agent? Was the right tool chosen with valid arguments? |
| **Trajectory** | Was the whole path sensible? | Expected sequence of tools; no unnecessary or repeated calls; stayed under the step limit |

```mermaid
flowchart LR
    Q["Input"]:::box --> R{"Router"}:::hi --> T1["search_policy"]:::box --> T2["create_ticket"]:::box --> A["Final answer"]:::box
    R -.-> E1["Single-step eval:<br/>correct route? correct tool?"]:::box
    T2 -.-> E2["Trajectory eval:<br/>expected tool order?"]:::box
    A -.-> E3["Final eval:<br/>correct answer?"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
For each test case, store the **expected route**, **expected tools** and **expected answer**, then score each separately. A code evaluator can compare the list of tool names in the trace with the expected list (exact order, or "contains these, in any order").

| Agent metric | Meaning |
|---|---|
| Task success rate | Percentage of cases fully completed correctly |
| Tool selection accuracy | Correct tool chosen when a tool was needed |
| Unnecessary tool calls | Tools used when not needed (cost, latency) |
| Steps per task | Efficiency; spikes show loops |
| Escalation rate | How often it correctly hands off to a human |

**Example**
A gym front-desk agent scores 20/20 on routing and answers, but 19/20 on tool choice: one diet question was answered without searching the knowledge base. The final answer happened to be fine; the step was still wrong and could fail on a harder question.

**Where it's used**
Multi-step agents, multi-agent systems, tool-heavy assistants.

**Common mistake**
"The answer was right, so the agent is right." A lucky answer with a wrong path is a hidden bug.

**Interview questions**
1. **Q:** Three levels of agent evaluation? **A:** Final response, single step and trajectory.
2. **Q:** What is trajectory evaluation? **A:** Checking the sequence of steps and tool calls the agent took.
3. **Q:** How can you evaluate tool choice with code? **A:** Compare tool names in the trace with expected tools for each test case.
4. **Q:** Why track unnecessary tool calls? **A:** They add cost and latency and show poor decision making.
5. **Q:** Why can a right answer hide a bug? **A:** The agent may have skipped a required step and been lucky.

**In one line**
For agents, grade the path as well as the destination.

---

## 13. 🔭 Evals in the development loop: regression tests, CI and online evals

**What it is**
Running evals **automatically** so quality is checked on every change and in production.

**How it works**
```mermaid
flowchart LR
    C["Code / prompt change"]:::box --> CI["CI pipeline runs<br/>offline eval on golden set"]:::hi --> G{"Score ≥ threshold<br/>and no critical failures?"}:::box
    G -- "Yes" --> D["Deploy"]:::box --> ON["Online evals on<br/>sampled production traffic"]:::box --> NEW["New failures →<br/>add to dataset"]:::box --> C
    G -- "No" --> B["Block merge, inspect"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Type | When | Data |
|---|---|---|
| **Offline eval** | Before release | Fixed dataset with references |
| **Regression test** | Every change | The golden set of cases that must keep passing |
| **CI gating** | On pull requests | Fail the build if scores drop below a threshold |
| **Online eval** | In production | Sampled real traffic; usually reference-free judges plus user feedback |

LangSmith also supports a pytest integration so evals can run like tests. A small, fast golden set (for example, 20 to 50 cases) is practical for every change; larger suites can run nightly.

**Example**
A pull request changes the system prompt. CI runs 30 golden cases; correctness drops from 29 to 25, so the merge is blocked until the 4 failures are understood.

**Where it's used**
Teams shipping LLM features regularly.

**Common mistake**
Thresholds so strict that normal run-to-run variation fails the build. Allow a small tolerance or run critical cases several times.

**Interview questions**
1. **Q:** Offline vs online evaluation? **A:** Offline uses a fixed dataset before release; online scores real production traffic.
2. **Q:** What is a golden set? **A:** A curated set of cases that must keep passing.
3. **Q:** How do evals fit into CI? **A:** Run them on each change and block merges when scores drop.
4. **Q:** Why are online evals usually reference-free? **A:** Real traffic has no prepared correct answers.
5. **Q:** How does the loop improve over time? **A:** Production failures become new dataset examples.

**In one line**
Test every change offline, watch production online, feed failures back.

---

## 14. Common mistakes

| Mistake | Why it hurts | Better |
|---|---|---|
| Treating the judge as perfect | Judge errors look like app errors | Audit judge runs, compare with human labels |
| Wrong evaluator for the job | Measures the wrong thing | Match evaluator to the question (code vs judge vs human) |
| Poor reference answers | Correct systems fail | Verify references against the source |
| Tiny dataset | Scores swing randomly | Grow it; include hard and rare cases |
| Only the aggregate score | Hides new failures | Read failed examples |
| Ignoring evaluator cost | LLM judges cost tokens on every run | Cheap code checks first; judge only what needs it |
| Not recording versions | Cannot tell what changed | Name experiments with prompt and model versions |
| Sensitive data in datasets | Privacy and compliance risk | Mask or remove personal data |
| Testing only the model, not the app | Misses retrieval, tools, prompts | Evaluate the full application |

---

## 15. Cheat sheet

| Concept | Remember |
|---|---|
| Eval | Fixed inputs + scoring = measurable quality |
| Parts | Dataset · task (target) · evaluator |
| Families | Code · human · LLM judge |
| Modes | Reference-based · reference-free · pairwise |
| Benchmarks | Choose models; your own eval decides readiness |
| Dataset sources | Developer-curated · user logs (real input, curated reference) · synthetic (review it) |
| Dataset mix | Direct, multi-part, rule + exception, abstention, tricky wording |
| LangSmith | Run · trace · project · dataset (versioned) · experiment · feedback |
| Tracing vs eval | What happened vs how good |
| `evaluate()` | `client.evaluate(target, data=..., evaluators=[...], experiment_prefix=...)` |
| Evaluator args | `inputs`, `outputs`, `reference_outputs` → bool / number / dict |
| LLM judge | `openevals.create_llm_as_judge(prompt=..., model=...)`; legacy `LangChainStringEvaluator("cot_qa")` |
| Audit | App run · evaluator run · feedback |
| Agent evals | Final answer · single step (route, tool) · trajectory (tool sequence) |
| In the loop | Golden set in CI · online evals · failures → dataset |

[← Back to all topics](../README.md)
