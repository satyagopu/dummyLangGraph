# LangGraph Deep Learning Plan
## From Graph Basics to Production Agents

> **Goal**: Master LangGraph as the orchestration layer for stateful, durable, and human-in-the-loop agent workflows—building on your LangChain foundations.

---

## 📋 Table of Contents

1. [Learning Philosophy](#learning-philosophy)
2. [Prerequisites](#prerequisites)
3. [Project Phases](#project-phases)
4. [Detailed Project Breakdown](#detailed-project-breakdown)
5. [LangGraph vs LangChain](#langgraph-vs-langchain)
6. [Learning Structure](#learning-structure)
7. [Setup Instructions](#setup-instructions)
8. [Progress Tracking](#progress-tracking)

---

## 🎯 Learning Philosophy

- **Build on LangChain**: You already know LCEL, Runnables, agents, and RAG; LangGraph adds **explicit graphs**, **state**, and **control flow**.
- **Graph-first thinking**: Workflows are nodes and edges; state flows through the graph—no “hidden” chains.
- **Stateful & durable**: Persistence, checkpoints, and human-in-the-loop are first-class, not add-ons.
- **Hands-on every phase**: Each phase ends with a runnable graph you can extend.
- **Official sources**: Align with [LangGraph concepts](https://langchain-ai.github.io/langgraph/concepts/) and [how-tos](https://langchain-ai.github.io/langgraph/how-tos/).

---

## 🆕 Why LangGraph After LangChain?

| LangChain | LangGraph |
|-----------|-----------|
| Chains as pipelines (`prompt \| llm \| parser`) | **Graphs**: nodes + edges + conditional routing |
| Implicit state in message history | **Explicit state** (TypedDict / Pydantic) shared by all nodes |
| Linear or fixed parallel flows | **Cycles, branches, loops** (e.g. ReAct “think → act → think”) |
| Session memory via RunnableWithMessageHistory | **Checkpointers**: persistence, resume, time-travel |
| Agents via `create_react_agent` | **Custom agent graphs** + **interrupts** for human-in-the-loop |
| Great for stateless request/response | **Long-running, stateful** multi-step workflows |

---

## ✅ Prerequisites

- ✅ **LangChain learned** (Runnables, LCEL, agents, tools, RAG—from the LangChain Learning Plan)
- ✅ Python (intermediate): TypedDict, Pydantic, async
- ✅ Basic graphs: “nodes and edges” and “state” as shared data
- ✅ API keys and `.env` (OpenAI or Anthropic, etc.)
- ✅ IDE: Cursor (or equivalent)

---

## 📚 Project Phases Overview

| Phase | Focus | Projects | Duration |
|-------|-------|----------|----------|
| **Phase 1** | Graph fundamentals | Projects 1–2 | 2–3 hours |
| **Phase 2** | Conditional flow & cycles | Projects 3–4 | 3–4 hours |
| **Phase 3** | State design & reducers | Projects 5–6 | 2–3 hours |
| **Phase 4** | Persistence & memory | Projects 7–8 | 3–4 hours |
| **Phase 5** | Human-in-the-loop | Projects 9–10 | 2–3 hours |
| **Phase 6** | Advanced & production | Projects 11–12 | 3–4 hours |
| **Total** | **LangGraph deep** | **12 Projects** | **15–21 hours** |

---

## 🎓 Detailed Project Breakdown

### **Phase 1: Graph Fundamentals (Projects 1–2)**  
*Goal: Build your first StateGraph and run it*

---

#### **Project 1: Your first StateGraph**

**Learning Objectives:**
- Understand graph, state, nodes, and edges in LangGraph
- Define a minimal state schema and one or two nodes
- Compile and invoke a graph

**Theory Topics:**
- What is LangGraph? (Low-level orchestration for stateful agents)
- **State**: shared data (e.g. `TypedDict`) that every node reads/writes
- **Nodes**: functions `(state) -> partial state update`
- **Edges**: `add_edge(A, B)` and `set_entry_point(...)`
- **Compile**: `workflow.compile()` → runnable graph

**Hands-on Topics:**
- `StateGraph(MyState)` and a simple `TypedDict` for state
- `add_node(name, fn)` and `add_edge(from, to)`
- `set_entry_point("first_node")`
- `graph.invoke(initial_state)` and `configurable` / `thread_id` (optional)

**What You'll Build:**
- A tiny graph: “start” → “echo” (e.g. append a string to state) → end
- Or: “start” → “llm_node” (call an LLM, put reply in state) → end

**Key Concepts:**
- State is the only way nodes communicate
- Nodes return **updates** (partial state), not full state
- Entry point and edges define the execution path

---

#### **Project 2: Multi-node linear workflow**

**Learning Objectives:**
- Chain several nodes in a line (A → B → C)
- Use an LLM inside a node together with other logic
- Inspect final state and understand execution order

**Theory Topics:**
- Linear workflows as a chain of nodes
- Where to use LangChain inside a node (e.g. `prompt | llm | parser` in one node)
- State as the “carrier” of context between nodes

**Hands-on Topics:**
- Three or four nodes: e.g. `parse_input` → `call_llm` → `format_output` → `done`
- Passing data via state fields (e.g. `messages`, `query`, `answer`)
- `graph.invoke(...)` and reading the last state

**What You'll Build:**
- A small “research assistant” flow: accept a question → call LLM → write answer into state → end

**Key Concepts:**
- One graph can mix LLM calls and pure Python logic in different nodes
- State schema should match what each node reads and writes

---

### **Phase 2: Conditional Flow & Cycles (Projects 3–4)**  
*Goal: Add branches, loops, and tool-calling style flows*

---

#### **Project 3: Conditional edges**

**Learning Objectives:**
- Route to different next nodes based on state
- Use `add_conditional_edges(source, router_fn, path_map)`
- Implement “branch by LLM or tool output”

**Theory Topics:**
- **Conditional edges**: next node depends on state (e.g. “continue” vs “end” vs “retry”)
- Router function: `(state) -> str` or `(state) -> list[str]`
- Mapping router outputs to node names

**Hands-on Topics:**
- `add_conditional_edges("agent", route_fn, {"continue": "tools", "end": END})`
- A simple `route_fn` that inspects `state["messages"]` or `state["next_step"]`
- End node: use `END` from `langgraph.graph`

**What You'll Build:**
- Graph: `agent` → (if “needs_tool”) → `tools` → back to `agent`; else → `END`

**Key Concepts:**
- Conditional edges are the main way to implement agent “decide → act → decide” loops
- Router must return keys that exist in the path map

---

#### **Project 4: ReAct-style agent graph**

**Learning Objectives:**
- Build a minimal “ReAct” loop: think → optionally call tools → think again → … → end
- Use conditional edges to choose “tool_use” vs “finish”
- Integrate LangChain tools and an LLM inside nodes

**Theory Topics:**
- ReAct pattern: reason (LLM) → act (tools) → reason again
- When to loop (tool calls) vs when to go to END (final answer)
- Binding tools to the LLM and parsing `tool_calls` from the response

**Hands-on Topics:**
- Nodes: `agent` (LLM + tools), `tools` (execute tool calls, append results to state)
- Conditional edge from `agent`: if any `tool_calls` → `tools` → back to `agent`; else → `END`
- State schema: e.g. `messages: list[BaseMessage]` and optional `next_step`

**What You'll Build:**
- Custom ReAct graph (even if minimal) so you see how `create_react_agent` is structured under the hood

**Key Concepts:**
- Cycles require a conditional edge that sometimes goes back to an earlier node
- Tools and messages live in state; the graph just routes and executes

---

### **Phase 3: State Design & Reducers (Projects 5–6)**  
*Goal: Design state schemas and multi-channel updates*

---

#### **Project 5: Custom state and reducers**

**Learning Objectives:**
- Define state with several fields (messages, metadata, count, etc.)
- Use **reducers** for fields that “add” (e.g. append to list) instead of replace
- Understand how LangGraph merges node outputs into state

**Theory Topics:**
- State schema: `TypedDict` or Pydantic `BaseModel`
- **Reducers**: e.g. `operator.add` for lists → “append” semantics
- Annotation: `Annotated[list, operator.add]` (or `Reducer`) for reducer-backed channels

**Hands-on Topics:**
- State with `messages: Annotated[list, add_messages]` (or built-in message reducer)
- Additional fields: `total_tool_calls: int`, `current_step: str`
- Nodes that return `{"messages": [new_msg]}` and optionally other fields

**What You'll Build:**
- A small agent or pipeline whose state has both “append-only” messages and “replace” fields

**Key Concepts:**
- Reducers define how concurrent or repeated updates are combined
- Message history in state is usually reducer-based (append)

---

#### **Project 6: Multi-channel state**

**Learning Objectives:**
- Mix “append” channels (messages) and “last-write-wins” channels (flags, counts)
- Use state in routing (e.g. “if count > 3 then end”)
- Keep state schema clear and documented

**Theory Topics:**
- Channel types: reducer vs default (replace)
- Designing for readability and debugging (name fields clearly)

**Hands-on Topics:**
- State: `messages`, `error_count`, `max_retries`, `done`
- Router that uses `state["error_count"]` and `state["done"]`
- One or two nodes that update both messages and numeric/boolean fields

**What You'll Build:**
- Graph that stops after N failures or after a “done” flag, using only state and conditional edges

**Key Concepts:**
- State design drives how easy it is to add nodes and route; keep it minimal but sufficient

---

### **Phase 4: Persistence & Memory (Projects 7–8)**  
*Goal: Durable execution and conversation memory*

---

#### **Project 7: Checkpointing basics**

**Learning Objectives:**
- Use a **checkpointer** so the graph saves state after each step
- Run with `config={"configurable": {"thread_id": "..."}}`
- See that state is restored when you invoke again with the same `thread_id`

**Theory Topics:**
- **Checkpointer**: saves a snapshot of state (and pending work) after each step
- **thread_id**: identifies a conversation or run; same thread_id ⇒ same history
- In-memory vs persistent: `MemorySaver` (RAM) vs `SqliteSaver` (disk)

**Hands-on Topics:**
- `MemorySaver()` and `graph.compile(checkpointer=...)`
- `graph.invoke(init_state, config={"configurable": {"thread_id": "conv-1"}})`
- Second call with same thread_id and new input; observe accumulated state (e.g. messages)

**What You'll Build:**
- Chat-style graph that “remembers” messages within a thread across multiple `invoke` calls

**Key Concepts:**
- Persistence enables resume, human-in-the-loop, and multi-turn conversations without you managing storage yourself

---

#### **Project 8: Persistent checkpointer (SqliteSaver)**

**Learning Objectives:**
- Swap `MemorySaver` for `SqliteSaver` (or equivalent) so state survives process restarts
- Use the same `thread_id` across restarts and see history restored
- Understand where checkpoint files live and how to clear them for testing

**Theory Topics:**
- Why use a DB/file checkpointer: restarts, multi-process, audit
- Thread lifecycle: when to create new thread_id vs reuse
- Checkpoint metadata: step id, parent, etc. (for later “time travel” or debugging)

**Hands-on Topics:**
- `SqliteSaver.from_conn_string(...)` or default path
- Run graph, stop process, start again, invoke with same thread_id
- Optional: list threads or inspect checkpoints (if API allows)

**What You'll Build:**
- Same chat graph as in Project 7, but with SQLite; restart the script and continue the conversation

**Key Concepts:**
- Production graphs that run long or across restarts need a persistent checkpointer

---

### **Phase 5: Human-in-the-Loop (Projects 9–10)**  
*Goal: Pause for human input and resume*

---

#### **Project 9: Interrupts and resume**

**Learning Objectives:**
- Add **interrupts** so the graph pauses before certain nodes and waits for input
- Use `interrupt(value)` in a node (or equivalent API) to break and return control
- Resume by invoking again with the same thread_id and the “human” input in state/config

**Theory Topics:**
- **Interrupt**: graph stops, returns partial state; caller (or user) decides what to do next
- **Resume**: next `invoke` with same thread_id and new input continues from the interrupt point
- Requires a checkpointer (so LangGraph knows where to resume)

**Hands-on Topics:**
- One node that calls `interrupt(...)` or uses the decorator/annotation for “interrupt before”
- Run graph; get back “interrupted” and current state
- Call `invoke` again with `config` and input that “answers” the interrupt (e.g. approval, edited content)

**What You'll Build:**
- Flow that runs until “needs_approval,” interrupts, and resumes after you pass “approved” (or similar)

**Key Concepts:**
- Interrupts + checkpointer = human-in-the-loop without custom queues or workers

---

#### **Project 10: Approval and review workflows**

**Learning Objectives:**
- Model “draft → human review → publish or reject” (or similar) in a graph
- Use interrupts at the “review” step; resume with “approved” / “rejected” and route accordingly
- Optional: validate or normalize human input before merging into state

**Theory Topics:**
- Approval patterns: where to interrupt, what state to show the user, what to accept on resume
- Security: who can resume, and with what payload

**Hands-on Topics:**
- Nodes: `draft` → `review` (interrupt) → conditional edge: `publish` vs `reject` (or back to `draft`)
- Resume input schema: e.g. `{"approved": true/false, "feedback": "..."}`

**What You'll Build:**
- A small “content moderation” or “task approval” graph that always pauses for a human decision

**Key Concepts:**
- Human-in-the-loop is a first-class pattern in LangGraph, not a workaround

---

### **Phase 6: Advanced & Production (Projects 11–12)**  
*Goal: Subgraphs, prebuilts, streaming, and deployment*

---

#### **Project 11: Subgraphs and prebuilt agents**

**Learning Objectives:**
- Compose a **subgraph** as a node (e.g. “research” subgraph that does retrieve → summarize)
- Use **prebuilt** `create_react_agent` (or similar) as a node inside your own graph
- Pass state in/out of the subgraph cleanly

**Theory Topics:**
- **Subgraphs**: a compiled graph used as one node; state mapping in/out
- When to use prebuilt agents vs custom graphs (speed vs control)
- Encapsulation: hide complexity inside a subgraph

**Hands-on Topics:**
- Small StateGraph “research” (or RAG) compiled as `research_graph`
- Main graph: `router` → `research` (subgraph) or `direct_llm` → `END`
- State schema alignment between parent and subgraph (e.g. shared `messages` or a “context” field)

**What You'll Build:**
- Orchestrator graph that decides “use RAG” vs “use direct LLM” and calls a RAG subgraph when needed

**Key Concepts:**
- Subgraphs keep complex workflows understandable and reusable

---

#### **Project 12: Streaming and production patterns**

**Learning Objectives:**
- Stream token/event updates from the graph (`stream()`, `astream()`, or stream modes)
- Run with `stream_mode="values"` / `"updates"` / `"messages"` (or equivalent) and consume in an app
- Optional: deploy as an API (FastAPI/Flask) with streaming responses and `thread_id` in the route

**Theory Topics:**
- **Streaming**: incremental output for UX and for long-running graphs
- **Async**: `ainvoke`, `astream` for non-blocking and concurrency
- Production: env vars, checkpointer choice, observability (LangSmith), rate limits

**Hands-on Topics:**
- `graph.stream(..., stream_mode="values")` and iterate over state snapshots
- Or `stream_mode="updates"` and show only changed fields per step
- Optional: small FastAPI app that keeps `thread_id` in session or query, and streams SSE

**What You'll Build:**
- Same (or previous) agent graph exposed via streaming, and optionally behind a minimal HTTP API

**Key Concepts:**
- LangGraph fits well into production backends: checkpointers, streaming, and observability align with “long-running, stateful” workflows

---

## 📋 LangGraph vs LangChain

| Topic | LangChain | LangGraph |
|-------|-----------|-----------|
| **Unit of composition** | Runnable / LCEL chain | **Graph** (nodes + edges) |
| **State** | Implicit (messages in history) | **Explicit** state schema + reducers |
| **Control flow** | Linear or RunnableBranch | **Edges + conditional_edges** and cycles |
| **Loops** | Not native | **Native** (e.g. agent → tools → agent) |
| **Persistence** | Via third-party or custom | **Checkpointers** (MemorySaver, SqliteSaver, …) |
| **Human-in-the-loop** | Custom | **Interrupts** + resume |
| **Agent building** | `create_react_agent` (black box) | **Custom graphs** or prebuilt as nodes |
| **Long-running** | Request/response | **Durable execution**, resume, time-travel |

---

## 📖 Learning Structure for Each Project

1. **Theory (5–10 min)**  
   - Concepts and where they fit in LangGraph  
   - When to use this pattern  

2. **Setup (2–3 min)**  
   - Env, packages, `thread_id`/checkpointer if needed  

3. **Hands-on (20–30 min)**  
   - Implement the graph and run it  
   - Vary state, edges, or interrupt/resume  

4. **Experiment (10–15 min)**  
   - Change one thing (extra node, new edge, new state field)  
   - Observe behavior  

5. **Review (5 min)**  
   - What you built  
   - How it maps to “graph + state + edges”  

**Rough time per project: 45–60 minutes**

---

## 🛠️ Setup Instructions

### 1. Environment

```bash
python -m venv venv
# Windows:
venv\Scripts\activate
# Mac/Linux:
source venv/bin/activate

pip install langgraph langgraph-core
pip install langchain langchain-openai langchain-anthropic  # or your providers
pip install python-dotenv
```

### 2. `.env`

```env
OPENAI_API_KEY=your_key_here
# or
ANTHROPIC_API_KEY=your_key_here
```

### 3. Project layout (optional)

```
dummyLangGraph/
├── .env
├── LANGGRAPH_LEARNING_PLAN.md   # this file
├── phase1_graph_basics/         # Projects 1–2
├── phase2_conditional_flow/    # Projects 3–4
├── phase3_state_reducers/      # Projects 5–6
├── phase4_persistence/         # Projects 7–8
├── phase5_human_in_loop/       # Projects 9–10
└── phase6_advanced/            # Projects 11–12
```

---

## 📊 Progress Tracking

### **Phase 1: Graph fundamentals**
- [ ] Project 1: Your first StateGraph
- [ ] Project 2: Multi-node linear workflow

### **Phase 2: Conditional flow & cycles**
- [ ] Project 3: Conditional edges
- [ ] Project 4: ReAct-style agent graph

### **Phase 3: State design & reducers**
- [ ] Project 5: Custom state and reducers
- [ ] Project 6: Multi-channel state

### **Phase 4: Persistence & memory**
- [ ] Project 7: Checkpointing basics (MemorySaver)
- [ ] Project 8: Persistent checkpointer (SqliteSaver)

### **Phase 5: Human-in-the-loop**
- [ ] Project 9: Interrupts and resume
- [ ] Project 10: Approval and review workflows

### **Phase 6: Advanced & production**
- [ ] Project 11: Subgraphs and prebuilt agents
- [ ] Project 12: Streaming and production patterns

---

## 🎯 Outcomes

By the end of this plan you will:

- Build **stateful** agent workflows as graphs (state, nodes, edges, conditional edges).
- Use **cycles** for ReAct and tool-calling loops.
- Design **state** with reducers and multiple channels.
- Add **persistence** with checkpointers and **human-in-the-loop** with interrupts.
- Compose **subgraphs** and use **prebuilt** agents where it helps.
- **Stream** and run graphs in production-friendly ways.

---

## 📚 References

- [LangGraph concepts](https://langchain-ai.github.io/langgraph/concepts/)
- [LangGraph how-tos](https://langchain-ai.github.io/langgraph/how-tos/)
- [LangGraph tutorials (get started)](https://langchain-ai.github.io/langgraph/tutorials/get-started/1-build-basic-chatbot/)
- [Reference: graphs, state, checkpointing](https://langchain-ai.github.io/langgraph/reference/graphs/)
- [LangGraph Platform & Studio](https://langchain-ai.github.io/langgraph/concepts/langgraph_platform/) (deployment and UI)

---

*Last updated: January 2025*  
*Assumes LangChain Learning Plan completed; focus on graph, state, persistence, and human-in-the-loop.*
