# 🔴 LIVE SESSION BOARD — Day 4 Hands-on
### Refresh this page when announced. Newest fixes are posted at the TOP of the Fixes section.

**Status: 🟢 No fixes needed yet — follow the notebook.**

*(Last updated: — )*

---

## 🔧 Fixes

*Nothing here yet. When a fix is announced, it appears below as a complete replacement cell —
copy the whole block (hover over it → copy button in the top-right corner), then in Jupyter
select ALL text in the target cell, paste, and re-run the cell.*

<!-- INSTRUCTOR TEMPLATE — copy, fill, paste above this line, update Status + timestamp:

### ⚠️ FIX N · Block X — replace the ENTIRE <description> cell with this
Posted HH:MM — <one line: what was wrong>

```python
<full replacement cell>
```
-->

---

## 📌 Canonical copies of key cells

These are **identical to the notebook** — not fixes. Use them if your cell got mangled by a
bad paste or you fell behind. Copy the whole block, replace your whole cell.

### Block 0 · Setup & backend switch

```python
import os, getpass

if not os.environ.get("OPENAI_API_KEY"):
    os.environ["OPENAI_API_KEY"] = getpass.getpass("OpenAI API key (sk-...): ")

PROVIDER = "openai"          # ← flip to "ollama" any time to go fully local

def get_llm():
    """Return a chat model for the selected backend."""
    if PROVIDER == "openai":
        from langchain_openai import ChatOpenAI
        return ChatOpenAI(model="gpt-4o-mini", temperature=0)
    elif PROVIDER == "ollama":
        from langchain_ollama import ChatOllama
        return ChatOllama(model="llama3.2:3b", temperature=0)
    raise ValueError(f"Unknown provider: {PROVIDER}")

llm = get_llm()
print(llm.invoke("Reply with exactly: READY").content)
```

### Block 2 · The structurer (note `method="function_calling"`)

```python
# method="function_calling" because our schema has an open-ended dict
# (pin_assignments: dict[str, str]) — OpenAI's default "strict" structured-output
# mode requires every JSON key to be declared in advance, so open dicts trigger a
# warning and a fallback. Function calling handles them cleanly on both backends.
structurer = get_llm().with_structured_output(CircuitConfiguration,
                                              method="function_calling")

rec = structurer.invoke(
    "Convert this design into the schema: "
    "Arduino Uno circuit with a DHT22 on pin D2 and a red LED on pin D4 "
    "(with a 150 ohm resistor). Total draw is 22.5 mA — well within USB budget. "
    "It's a simple temperature indicator."
)
print(type(rec).__name__, "→", rec.model_dump())
```

### Block 5 · `structure_with_retry` (validation self-repair)

```python
from pydantic import ValidationError

SCHEMA_HINT = ("Convert this circuit design into the CircuitConfiguration schema. "
               "IMPORTANT: pin_assignments values must be STRINGS — if a component uses "
               "multiple pins, join them with '+', e.g. 'A4(SDA)+A5(SCL)' or 'D4+D7'. "
               "Use lowercase component ids (e.g. lcd_i2c, dht22) as the dict keys.\n\n")

def structure_with_retry(raw: str, max_attempts: int = 2):
    """Validate the design into the schema; on failure, send the validation error
    back to the model so it can repair its own output (a core production pattern)."""
    prompt = SCHEMA_HINT + raw
    for attempt in range(1, max_attempts + 1):
        try:
            return structurer.invoke(prompt)
        except ValidationError as e:
            print(f"⚠️  Validation failed (attempt {attempt}/{max_attempts}) — "
                  "feeding the error back to the model for self-repair...")
            prompt = (SCHEMA_HINT + raw +
                      f"\n\nYour previous answer FAILED validation with this error — fix it:\n{e}")
    raise RuntimeError("Model could not produce a valid CircuitConfiguration — escalate to a human.")
```

### Block 5 · The HITL graph (TODO 5.1 is YOURS to solve — the `...` stays until you do)

```python
from typing import TypedDict
from langgraph.graph import StateGraph, START, END
from langgraph.types import interrupt, Command
from langgraph.checkpoint.memory import InMemorySaver

class DesignState(TypedDict):
    request: str        # what the user asked for
    feedback: str       # reviewer feedback (empty until a rejection)
    config: dict        # the validated CircuitConfiguration
    approved: bool

def design_node(state: DesignState):
    """Run the orchestrator (Block 4) and validate its output (Block 2)."""
    prompt = state["request"] if not state.get("feedback") else (
        f"{state['request']}\n\nA human reviewer REJECTED the previous proposal "
        f"with this feedback — address it: {state['feedback']}")
    raw = run(orchestrator, prompt, show_trace=False)
    rec = structure_with_retry(raw)
    return {"config": rec.model_dump()}

def human_review_node(state: DesignState):
    """Pause the ENTIRE graph and wait for a human decision."""
    decision = interrupt({                      # ← the graph stops here
        "proposed_circuit": state["config"],
        "question": "Approve? Reply 'y', or describe what to change.",
    })
    if str(decision).strip().lower() == "y":
        return {"approved": True}
    return {"approved": False, "feedback": str(decision)}

def route_after_review(state: DesignState):
    """🔧 TODO: return END if the design was approved, otherwise "design"."""
    ...

builder = StateGraph(DesignState)
builder.add_node("design", design_node)
builder.add_node("human_review", human_review_node)
builder.add_edge(START, "design")
builder.add_edge("design", "human_review")
builder.add_conditional_edges("human_review", route_after_review, {END: END, "design": "design"})

hitl_app = builder.compile(checkpointer=InMemorySaver())   # checkpointer = where paused state lives
print(hitl_app.get_graph().draw_mermaid())                 # paste at mermaid.live to see your graph
```

### Block 5 · Kickoff + resume cells

```python
def show(result):
    """Print either the pending proposal (graph paused) or the committed design (done)."""
    if "__interrupt__" in result:
        payload = result["__interrupt__"][0].value
        print("=" * 60)
        print("⏸️  GRAPH PAUSED — awaiting your review")
        print("=" * 60)
        for k, v in payload["proposed_circuit"].items():
            print(f"  {k:>17}: {v}")
        print("\n" + payload["question"], "→ set DECISION in the next cell and run it.")
    else:
        print("✅ COMMITTED — ready to build on a breadboard:")
        for k, v in result["config"].items():
            print(f"  {k:>17}: {v}")

thread = {"configurable": {"thread_id": "circuit-1"}}   # new id = new design session

result = hitl_app.invoke(
    {"request": "Design an Arduino Uno circuit that reads temperature and humidity, "
                "switches a fan through a relay when it gets hot, and has a red status LED.",
     "feedback": "", "config": {}, "approved": False},
    thread)
show(result)
```

```python
# ↓ Run this cell as many times as needed: "y" to approve, or type feedback to revise.
DECISION = "y"        # e.g. "add an LCD display so I can read the temperature without a computer"

result = hitl_app.invoke(Command(resume=DECISION), thread)
show(result)
```

---

*Setup instructions and notebook downloads: back to the **[README](./README.md)**.*
