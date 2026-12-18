# 07 · Agent Memory and Context

![Agent memory overview](../images/07-memory.png)

An LLM forgets everything between calls. **Memory** is how an agent keeps track of the current conversation, remembers a user across sessions, and learns from past runs, while still fitting what matters into a limited **context window**.

> **Status:** 📘 Concepts learned · theory notes with short code illustrations. Code uses current LangGraph patterns (checkpointer and store). LangChain's old memory classes were moved out of the main package in LangChain 1.0, so older tutorials may not run (see section 12).
>
> Sections marked **🔭 Beyond the basics** go further than a first introduction.

[← Back to Agent Frameworks](README.md) · [← All topics](../README.md)

## Contents
1. [Why agents need memory](#1-why-agents-need-memory)
2. [Context window, memory, state and context: four different things](#2-context-window-memory-state-and-context-four-different-things)
3. [Short-term memory (thread memory)](#3-short-term-memory-thread-memory)
4. [When the conversation gets too long: keep, summarize, forget](#4-when-the-conversation-gets-too-long-keep-summarize-forget)
5. [Long-term memory](#5-long-term-memory)
6. [Four kinds of memory: working, semantic, episodic, procedural](#6-four-kinds-of-memory-working-semantic-episodic-procedural)
7. [Finding the right memory: keyword vs vector retrieval](#7-finding-the-right-memory-keyword-vs-vector-retrieval)
8. [Memory is not RAG](#8-memory-is-not-rag)
9. [Short-term memory in LangGraph: checkpointer and thread_id](#9-short-term-memory-in-langgraph-checkpointer-and-thread_id)
10. [Long-term memory in LangGraph: the store](#10-long-term-memory-in-langgraph-the-store)
11. [🔭 The memory lifecycle: store, retrieve, update, forget](#11--the-memory-lifecycle-store-retrieve-update-forget)
12. [Old vs new LangChain memory (a common error)](#12-old-vs-new-langchain-memory-a-common-error)
13. [Cheat sheet](#13-cheat-sheet)

---

## 1. Why agents need memory

**What it is**
Each LLM API call is **stateless**: the model only knows what is inside the current request. Memory is the **application's** job: saving information and putting the right parts back into the next request.

**How it works**
```mermaid
flowchart LR
    T1["Call 1: 'My name is Rahul'"]:::box --> X["Model replies, then forgets"]:::box
    T2["Call 2: 'What is my name?'"]:::box --> Y{"Did the app resend<br/>call 1?"}:::hi
    Y -- "No" --> N["'I don't know.'"]:::box
    Y -- "Yes" --> Z["'Your name is Rahul.'"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
An easy picture:

| Part of the agent | Human comparison |
|---|---|
| LLM | A brain that can only think about what is on the desk right now |
| Context window | The desk: limited space |
| Memory | A notebook and filing cabinet: can hold a lot |
| Retriever | A librarian who brings the right notes to the desk |
| Memory manager | Someone who decides what to keep, summarize or throw away |

**Example**
A gym assistant that forgets a member said "I have a knee injury" two messages ago will suggest squats. Short-term memory fixes that. Remembering the injury **next week** needs long-term memory.

**Where it's used**
Chatbots, support agents, personal assistants, coding agents, any multi-step task.

**Common mistake**
Thinking a bigger context window removes the need for memory design. Bigger windows cost more, get slower, and models can still miss details buried in long contexts.

**Interview questions**
1. **Q:** Why does an LLM need external memory? **A:** API calls are stateless; the app must store and resend relevant information.
2. **Q:** Who is responsible for memory: the model or the application? **A:** The application (or framework).
3. **Q:** What are the two broad memory scopes? **A:** Short-term (within one conversation or task) and long-term (across sessions).
4. **Q:** Does a large context window replace memory? **A:** No. It raises cost and latency, and relevance still matters.
5. **Q:** What does a memory manager decide? **A:** What to keep, summarize, retrieve or forget before each call.

**In one line**
The model forgets; the agent remembers on its behalf.

---

## 2. Context window, memory, state and context: four different things

**What it is**
These words are often mixed up. They are different:

| Term | Meaning | Lives where |
|---|---|---|
| **Context window** | The maximum tokens the model can read in **one** call | A property of the model |
| **Memory** | Information **stored** for later (history, facts, past events) | Your database, files, store |
| **State** | What is happening **now** in this task (step, results so far, flags) | The agent's runtime (for example, LangGraph state) |
| **Context** | The **selected** subset of memory + state + documents actually sent in this call | Inside the request |

**How it works**
```mermaid
flowchart LR
    M[("Memory<br/>everything stored")]:::box --> S["Select + summarize<br/>+ compress"]:::hi
    ST["State<br/>current task"]:::box --> S
    D["Retrieved docs,<br/>tool results"]:::box --> S
    S --> C["Context<br/>(fits the window)"]:::box --> L["LLM"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Inside one call, the context window holds: **system instructions + conversation history + relevant memory + tool results + retrieved documents + the current question**. All of it together must fit.

**Example**
A flight-booking agent's memory knows 200 facts about a user. For "book my next flight", it retrieves only 4: aisle seat, flies from Delhi, prefers one airline, has a company account. Maybe 300 tokens enter the context, not the whole profile.

**Where it's used**
This split is the core idea of **context engineering**: giving the model the right information, at the right time, in the right format.

**Common mistake**
Putting the entire state (every tool output, every intermediate JSON) into every prompt. The state can be much larger than what the model needs to see.

**Interview questions**
1. **Q:** Context window vs memory? **A:** The window is the model's per-call limit; memory is what the app stores outside the model.
2. **Q:** What is agent state? **A:** The live data of the current task: messages, results, progress flags.
3. **Q:** What is context engineering? **A:** Choosing and shaping what goes into each model call.
4. **Q:** Does the LLM read all memories? **A:** No, only the ones retrieved into the current context.
5. **Q:** Why separate state from context? **A:** State can be large; each call should only see what that step needs.

**In one line**
Memory stores everything, state tracks now, context is the small slice the model sees.

---

## 3. Short-term memory (thread memory)

**What it is**
Information kept **within one conversation or task** (often called a **thread**): the message history and task progress. It disappears or is ignored when a new thread starts.

**How it works**
```mermaid
flowchart TB
    subgraph A["Thread A"]
    A1["User: My name is Rahul."]:::box --> A2["Agent: Nice to meet you."]:::box
    end
    subgraph B["Thread B (new)"]
    B1["User: What is my name?"]:::box --> B2["Agent: I don't know yet."]:::hi
    end
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The simplest version is just a Python list that you resend each time:

```python
history = []

def chat(user_message):
    history.append({"role": "user", "content": user_message})
    reply = call_model(history)                     # the whole history goes in
    history.append({"role": "assistant", "content": reply})
    return reply
```

**Example**
In a travel chat, the user says "Delhi to Dubai" in message 1 and "2 people" in message 3. Short-term memory lets the agent combine both instead of asking again.

**Where it's used**
Every chat interface: Streamlit's `st.session_state.messages`, LangGraph checkpointers, n8n's chat memory nodes.

**Common mistake**
Letting the list grow forever. After hundreds of messages, cost and latency rise and irrelevant old messages confuse the model.

**Interview questions**
1. **Q:** What is short-term memory? **A:** Information kept within a single conversation or task thread.
2. **Q:** What is a thread? **A:** One conversation or task session with its own history.
3. **Q:** Simplest implementation? **A:** A list of messages resent on every call.
4. **Q:** What happens in a new thread? **A:** It starts without the previous thread's history.
5. **Q:** Main risk of naive history? **A:** Unbounded growth in tokens, cost and noise.

**In one line**
Short-term memory is the conversation so far, for this thread only.

---

## 4. When the conversation gets too long: keep, summarize, forget

**What it is**
Techniques that keep the context small as conversations and agent loops grow. Each agent step adds tokens (thoughts, tool calls, tool results), so this matters even more for agents than for chat.

**How it works**
```mermaid
flowchart TB
    MM["Memory manager"]:::hi --> K["Keep<br/>recent turns, key facts"]:::box
    MM --> S["Summarize<br/>old turns into a short note"]:::box
    MM --> F["Forget / prune<br/>temporary tool output, logs"]:::box
    MM --> R["Retrieve on demand<br/>from a store"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Technique | How it works | Trade-off |
|---|---|---|
| Sliding window | Keep only the last N messages (or N tokens) | Simple, but loses early facts |
| Summarization | Replace old messages with a running summary | Keeps meaning, costs an extra LLM call, can lose details |
| Retrieval-based memory | Store everything; fetch only relevant items each turn | Scales well, depends on good retrieval |
| Selective episodes | Save only meaningful events ("user changed job") | Small and useful, needs rules for what counts |
| Compression | Turn 1,000 tokens of notes into a 100-token summary | Cheaper context, some detail lost |
| State pruning | Delete large intermediate tool outputs once used | Smaller prompts, keep the useful result |

**Example**
A research agent fetched a 5,000-token web page, extracted three facts, then moved on. Keeping the three facts and dropping the page saves those 5,000 tokens on every later step.

**Where it's used**
Long chats, coding agents, research agents. Frameworks offer helpers (for example, message trimming and summarization utilities in the LangChain ecosystem).

**Common mistake**
Trimming in a way that breaks message pairs, for example keeping a tool result but dropping the tool call it answers. Many APIs reject that.

**Interview questions**
1. **Q:** Name three ways to control context growth. **A:** Sliding window, summarization, retrieval of relevant memories (also pruning tool outputs).
2. **Q:** Downside of a sliding window? **A:** Important early information is lost.
3. **Q:** Downside of summarization? **A:** Extra calls and possible loss of details.
4. **Q:** What is state pruning? **A:** Removing temporary data (raw tool outputs, logs) once its useful result is saved.
5. **Q:** Why is this harder for agents than chatbots? **A:** Every step adds tool calls and results, so context grows much faster.

**In one line**
Keep what matters, summarize what is old, drop what is temporary.

---

## 5. Long-term memory

**What it is**
Information that should **survive beyond one conversation**: user preferences, facts, past events, learned procedures. Stored outside the model, in a database, file or store, and retrieved when needed.

**How it works**
```mermaid
flowchart LR
    U["User: I prefer Python examples."]:::box --> W["Write to long-term store<br/>user_123 → preference: Python"]:::hi
    W --> DB[("Store / database")]:::box
    DB --> R["Next week, new thread:<br/>retrieve user_123 facts"]:::box --> L["Agent answers with Python"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
The simplest version is a JSON file keyed by user:

```python
import json
from pathlib import Path

MEMORY_FILE = Path("long_term_memory.json")

def load_memory():
    return json.loads(MEMORY_FILE.read_text()) if MEMORY_FILE.exists() else {}

def save_memory(memory):
    MEMORY_FILE.write_text(json.dumps(memory, indent=2))

memory = load_memory()
memory["user_123"] = {"name": "Rahul", "preference": "Python examples"}
save_memory(memory)          # survives a kernel restart
```

| | Short-term | Long-term |
|---|---|---|
| Scope | One thread | Across threads and sessions |
| Example | The current chat | "Prefers Python" |
| Lifetime | Temporary | Persistent |
| Storage | Agent state / checkpoint | Store, database, file |
| Retrieval | Already in context | Explicitly fetched |

**Example**
A learning assistant remembers "Charan is preparing for AI engineer interviews" and tailors examples in every new chat.

**Where it's used**
Personal assistants, support agents that know customer history, coding assistants that remember project rules.

**Common mistake**
Saving everything a user ever says. Store **useful, confirmed** facts, and respect privacy (see section 11).

**Interview questions**
1. **Q:** What is long-term memory? **A:** Information persisted outside the model and reused across sessions.
2. **Q:** Where is it stored? **A:** A database, key-value store, vector store or file.
3. **Q:** How does it reach the model? **A:** The app retrieves relevant items and adds them to the context.
4. **Q:** Give an example of long-term memory. **A:** A user's language or formatting preference.
5. **Q:** What must you consider before storing user facts? **A:** Usefulness, accuracy, consent, privacy and deletion.

**In one line**
Long-term memory is what the agent should still know next week.

---

## 6. Four kinds of memory: working, semantic, episodic, procedural

**What it is**
A useful way (borrowed from human psychology) to organize what an agent remembers:

| Type | Question it answers | Agent example |
|---|---|---|
| **Working** (short-term) | "What are we doing right now?" | Current messages and task state |
| **Semantic** | "What do I know?" (facts) | "User prefers Python." "Refunds are allowed within 30 days." |
| **Episodic** | "What happened before?" (experiences) | "Last Tuesday the FAISS setup failed, so we switched embedding settings." |
| **Procedural** | "How should I do this?" (rules, steps, skills) | "When explaining a concept: define, analogy, example, code, use case." |

**How it works**
```mermaid
flowchart TB
    Q["New task"]:::box --> W["Working memory<br/>current state"]:::box
    W --> SE["Semantic<br/>facts"]:::box
    W --> EP["Episodic<br/>past events"]:::box
    W --> PR["Procedural<br/>how-to rules"]:::hi
    SE --> C["Context for this step"]:::box
    EP --> C
    PR --> C
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
Procedural memory is often stored as **instructions**: a system prompt section, a rules file, or a saved "skill". When an agent updates its own instructions from feedback, it is updating procedural memory (see [topic 17](../17-autonomous-systems/README.md)).

**Example**
User: "Why did we change our RAG approach yesterday?" An agent with episodic memory answers: "Yesterday the embedding configuration failed, so we changed it." Without it, the agent cannot know.

**Where it's used**
Assistants that personalize (semantic), agents that avoid repeating mistakes (episodic), agents that follow evolving playbooks (procedural).

**Common mistake**
Storing all three in one undifferentiated pile. Separate them (different namespaces or tables) so retrieval can ask for the right kind.

**Interview questions**
1. **Q:** Semantic vs episodic memory? **A:** Semantic stores facts; episodic stores specific past events and their outcomes.
2. **Q:** What is procedural memory? **A:** Knowledge of how to do things: rules, steps, workflows, skills.
3. **Q:** Where is procedural memory often kept? **A:** In instructions or prompts that the agent loads (and may update).
4. **Q:** Why separate memory types? **A:** So each step retrieves the right kind of memory with less noise.
5. **Q:** Example of episodic memory helping? **A:** Avoiding a fix that already failed last time.

**In one line**
Facts, events and procedures: what I know, what happened, how to do it.

---

## 7. Finding the right memory: keyword vs vector retrieval

**What it is**
With 10 memories you can check them all. With 100,000 you need **retrieval**: finding only the relevant ones.

**How it works**
| Approach | How | Good for | Weakness |
|---|---|---|---|
| Rule / keyword based | If the task mentions "preference", load semantic memory; if "yesterday", load episodic | Small, predictable systems | Misses different wording |
| Exact key lookup | `memory["user_123"]["preference"]` | Profiles and settings | Needs a known key |
| Vector (semantic) search | Embed memories and the query; return the most similar | Large, free-text memories | Can return similar but wrong items |

```mermaid
flowchart LR
    M["Memories"]:::box --> E["Embed"]:::box --> V[("Vector store")]:::box
    Q["Current question"]:::box --> E2["Embed"]:::box --> S["Similarity search"]:::hi
    V --> S --> T["Top matching memories"]:::box --> L["LLM context"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A keyword router finds "previous RAG attempt" because it contains "previous", but misses "what went wrong last time with retrieval?" Vector search finds both because the meaning is similar.

**Where it's used**
Long-term memory stores often support both key lookup and semantic search (for example, LangGraph's store can be configured with an embedding index).

**Common mistake**
Retrieving too many memories "just in case". Irrelevant memories distract the model and cost tokens.

**Interview questions**
1. **Q:** Why do agents need memory retrieval? **A:** Too many memories to send all; only relevant ones should enter the context.
2. **Q:** Keyword routing weakness? **A:** It fails when the user uses different words.
3. **Q:** How does vector memory search work? **A:** Memories and the query are embedded; the most similar memories are returned.
4. **Q:** When is exact key lookup best? **A:** For structured profile data with known keys.
5. **Q:** Risk of over-retrieval? **A:** Noise, higher cost and wrong answers.

**In one line**
Retrieve a few right memories, not many possible ones.

---

## 8. Memory is not RAG

**What it is**
Both use storage and retrieval, but they hold **different kinds of information**.

| | RAG | Memory |
|---|---|---|
| Holds | External knowledge: documents, policies, manuals | The agent's own experience: user facts, past interactions, task history, learned procedures |
| Written by | Content owners, ingestion pipelines | The agent and its users, during use |
| Changes | When documents are updated | After interactions |
| Typical question | "What is the refund policy?" | "What did this user prefer last time?" |

**How it works**
```mermaid
flowchart LR
    Q["Question"]:::box --> R["RAG: search company documents"]:::box
    Q --> M["Memory: search this user's history"]:::box
    R --> C["Context"]:::hi
    M --> C
    C --> L["LLM"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
Putting company PDFs in a vector database is **RAG** (knowledge). Saving "this customer already received a replacement in March" is **memory** (experience). A good support agent uses both.

**Where it's used**
Most production assistants combine them.

**Common mistake**
Mixing user memories into the same index as company documents, so one user's private facts can be retrieved for another user. Keep them separate and filtered by user.

**Interview questions**
1. **Q:** Memory vs RAG in one line? **A:** RAG retrieves external knowledge; memory retrieves the agent's and user's own history and facts.
2. **Q:** Is a vector database of company PDFs memory? **A:** It is a knowledge base for RAG, not personal memory.
3. **Q:** Can one system use both? **A:** Yes; most real assistants do.
4. **Q:** Why separate the storage? **A:** Different update patterns and access control; user data must not leak across users.
5. **Q:** Who writes memory? **A:** The running agent and its interactions.

**In one line**
RAG knows the documents; memory knows the user and the past.

---

## 9. Short-term memory in LangGraph: checkpointer and thread_id

**What it is**
In LangGraph (and LangChain's `create_agent`, which runs on LangGraph), short-term memory is **saved graph state**. A **checkpointer** saves the state after each step; a **thread_id** says which conversation to load.

**How it works**
```mermaid
flowchart LR
    I["invoke(input, thread_id='user-1')"]:::box --> CP[("Checkpointer<br/>InMemorySaver / SQLite / Postgres")]:::hi
    CP --> G["Graph runs with the<br/>saved messages for user-1"]:::box --> CP
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
from langchain.agents import create_agent
from langgraph.checkpoint.memory import InMemorySaver

agent = create_agent(
    model="openai:gpt-5-mini",          # example; any supported chat model
    tools=[],
    checkpointer=InMemorySaver(),       # short-term memory
)

config = {"configurable": {"thread_id": "user-1"}}
agent.invoke({"messages": [{"role": "user", "content": "My name is Rahul."}]}, config)
reply = agent.invoke({"messages": [{"role": "user", "content": "What is my name?"}]}, config)
print(reply["messages"][-1].content)    # remembers "Rahul" because the thread is the same
```
With `thread_id="user-2"`, the same question gets "I don't know", because that thread has no history.

| Checkpointer | Survives restart? | Use |
|---|---|---|
| `InMemorySaver` | No | Notebooks, demos, tests |
| SQLite saver | Yes (file) | Local apps, prototypes |
| Postgres saver (and other databases) | Yes | Production |

**Example**
A Streamlit travel app creates a new random `thread_id` when the user clicks "New trip", so the old booking conversation does not leak into the new one.

**Where it's used**
Multi-turn agents, human-in-the-loop flows (the paused state is saved and resumed by thread), crash recovery.

**Common mistake**
Treating `thread_id` as a user ID. A thread is **one conversation**. One user can have many threads; long-term facts about the user belong in the store (next section). Older code may use `MemorySaver`; current docs use `InMemorySaver`.

**Interview questions**
1. **Q:** What does a checkpointer do? **A:** Saves the graph state after steps so a thread can continue later.
2. **Q:** What is `thread_id` for? **A:** Selecting which conversation's saved state to load.
3. **Q:** Does `InMemorySaver` survive a restart? **A:** No; use a database-backed checkpointer for that.
4. **Q:** Is thread_id the same as user id? **A:** No; one user can have many threads.
5. **Q:** How does checkpointing help human approval? **A:** The graph pauses, state is saved, and it resumes on the same thread after the human decides.

**In one line**
Checkpointer saves the conversation; thread_id picks which one.

---

## 10. Long-term memory in LangGraph: the store

**What it is**
A **store** is a key-value database for long-term memory, organized by **namespace** (like folders), shared across threads.

**How it works**
```mermaid
flowchart TB
    S[("Store")]:::hi --> N1["('user-1', 'semantic')<br/>preferences"]:::box
    S --> N2["('user-1', 'episodic')<br/>session_001"]:::box
    S --> N3["('agent', 'procedural')<br/>technical_explanation"]:::box
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
```python
from langgraph.store.memory import InMemoryStore

store = InMemoryStore()

# semantic memory: facts about the user
store.put(("user-1", "semantic"), "preferences",
          {"facts": ["Prefers Python examples", "Learning agentic AI"]})

# episodic memory: what happened
store.put(("user-1", "episodic"), "session_001",
          {"event": "Built a RAG prototype", "problem": "Embedding config failed",
           "fix": "Changed the embedding configuration"})

# procedural memory: how the agent should work (shared, not per user)
store.put(("agent", "procedural"), "technical_explanation",
          {"steps": ["Define", "Analogy", "Simple example", "Explain code", "Real use"]})

item = store.get(("user-1", "semantic"), "preferences")
print(item.value)
```
`store.search(namespace, query=..., limit=...)` can find items by meaning when the store is created with an embedding index. In a graph or agent, you pass the store when compiling (`compile(checkpointer=..., store=store)`), and nodes or tools read and write it.

**Example**
On every new thread, a node loads `("user-1", "semantic")` and adds those facts to the system message. After the conversation, another node saves any new confirmed preference.

**Where it's used**
Personalization, user profiles, cross-session task history. `InMemoryStore` is for learning; production uses a database-backed store.

**Common mistake**
Using a namespace without the user id, for example `("semantic",)`. Every user would then share the same memories.

**Interview questions**
1. **Q:** Checkpointer vs store? **A:** Checkpointer saves one thread's state; the store holds long-term memories shared across threads.
2. **Q:** What is a namespace? **A:** A tuple that groups memories, like a folder path, often starting with the user id.
3. **Q:** How do you read a memory? **A:** `store.get(namespace, key)` returns an item whose `.value` is the saved dict.
4. **Q:** Can the store search by meaning? **A:** Yes, if configured with an embedding index; then use `store.search`.
5. **Q:** Why include the user id in the namespace? **A:** To isolate each user's memories.

**In one line**
The store is the agent's filing cabinet, with one drawer per user and memory type.

---

## 11. 🔭 The memory lifecycle: store, retrieve, update, forget

**What it is**
Memory is not "save everything forever". It is a cycle with four actions.

**How it works**
```mermaid
flowchart LR
    S["Store<br/>only useful, confirmed facts"]:::box --> R["Retrieve<br/>only what this step needs"]:::box --> U["Update<br/>when facts change"]:::box --> F["Forget<br/>expire, delete on request"]:::hi --> S
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```
| Question | Good practice |
|---|---|
| What to store? | Stable, useful facts; important events; not every sentence |
| Who decides? | Rules in code, or an LLM step that proposes memories, with checks |
| Conflicts? | Newer confirmed facts replace older ones; keep timestamps |
| Privacy? | Tell users what is remembered; never store secrets; allow deletion |
| Security? | Treat stored memories as untrusted input later: an attacker can try to plant a "memory" (memory poisoning, see [topic 16](../16-ai-security/README.md)) |

**Example**
A user moves from Delhi to Hyderabad. If the agent never updates memory, it keeps suggesting Delhi flights. Updating "home city" with a timestamp fixes it.

**Where it's used**
Any long-term memory system, especially with personal data.

**Common mistake**
No forgetting. Old, wrong or sensitive memories become a liability.

**Interview questions**
1. **Q:** Four steps of the memory lifecycle? **A:** Store, retrieve, update, forget.
2. **Q:** Why not store every message long-term? **A:** Cost, noise, privacy risk and outdated facts.
3. **Q:** How do you handle a changed fact? **A:** Update or replace it, keeping a timestamp.
4. **Q:** What is memory poisoning? **A:** Getting false or malicious information saved into memory so it influences later behavior.
5. **Q:** What privacy controls matter? **A:** Transparency, no secrets in memory, retention limits and user deletion.

**In one line**
Good memory remembers carefully and forgets on purpose.

---

## 12. Old vs new LangChain memory (a common error)

**What it is**
Older tutorials use classes like `ConversationBufferMemory` from `langchain.memory`. In LangChain 1.0 these legacy classes were moved to a separate compatibility package (`langchain-classic`), so this import fails in a fresh install:

```python
from langchain.memory import ConversationBufferMemory   # ModuleNotFoundError in LangChain 1.x
```

**How it works**
| Old pattern | Current pattern |
|---|---|
| `ConversationBufferMemory` attached to a chain | A **checkpointer** + `thread_id` on the agent or graph |
| Window or summary memory classes | Trim or summarize messages in the agent's state (helpers and middleware exist) |
| Custom long-term memory code | A LangGraph **store** with namespaces |

```mermaid
flowchart LR
    O["langchain.memory<br/>(legacy)"]:::box -->|"moved"| C["langchain-classic<br/>(compatibility only)"]:::box
    O -->|"recommended now"| N["checkpointer + store"]:::hi
    classDef box fill:#E3EAF5,stroke:#1E3A8A,color:#0B1F4D
    classDef hi fill:#F5A524,stroke:#0B1F4D,color:#0B1F4D
```

**Example**
A notebook written for an older version fails on the first memory cell. Installing `langchain-classic` can make old code run, but new projects should use the checkpointer and store.

**Where it's used**
Reading older tutorials, upgrading old projects.

**Common mistake**
Downgrading the whole library to make one old tutorial work. Learn the current pattern instead.

**Interview questions**
1. **Q:** Why does `from langchain.memory import ConversationBufferMemory` fail now? **A:** Legacy memory classes moved to `langchain-classic` in LangChain 1.0.
2. **Q:** Current way to add conversation memory? **A:** Pass a checkpointer and use a `thread_id`.
3. **Q:** Current way to add cross-session memory? **A:** Use a store with namespaces.
4. **Q:** Should new projects use `langchain-classic`? **A:** No, it is for backward compatibility.
5. **Q:** What should you do when a tutorial import fails? **A:** Check the library's migration guide for the replacement.

**In one line**
Old memory classes are legacy; checkpointer and store are the current way.

---

## 13. Cheat sheet

| Concept | Remember |
|---|---|
| Stateless model | Every call starts empty; memory is the app's job |
| Context window | Per-call token limit of the model |
| Memory / state / context | Stored for later / happening now / selected slice sent to the model |
| Short-term memory | One thread: messages + task state |
| Long-term memory | Across sessions: facts, events, procedures |
| Growth control | Sliding window · summarize · retrieve · prune tool outputs · compress |
| Memory types | Working (now) · semantic (facts) · episodic (events) · procedural (how-to) |
| Retrieval | Key lookup for profiles; vector search for free text; avoid over-retrieval |
| Memory vs RAG | RAG = documents; memory = user and agent experience |
| LangGraph short-term | `checkpointer=InMemorySaver()` + `{"configurable": {"thread_id": ...}}` |
| LangGraph long-term | `InMemoryStore()` · `put(namespace, key, value)` · `get(...)` · `search(...)` |
| thread_id vs user id | Thread = one conversation; user = many threads |
| Lifecycle | Store · retrieve · update · forget; privacy and memory poisoning |
| Legacy | `langchain.memory` classes moved to `langchain-classic` |

[← Back to Agent Frameworks](README.md) · [← All topics](../README.md)
