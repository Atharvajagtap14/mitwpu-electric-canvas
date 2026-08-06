# 🔴 LIVE SESSION BOARD — Day 4 Hands-on · Electric Canvas
### Refresh this page when the instructor announces an update. Newest posts appear at the TOP.

**Status: 🟢 Nothing posted yet — follow the notebook.**

*(Last updated: — )*

---

## How to use a posted cell

1. Hover over the code block → click the **copy button** (top-right corner; on mobile it's always visible).
2. In Jupyter, click into the target cell → **select ALL** (`Ctrl+A` / `Cmd+A`) → paste.
3. Re-run the cell (`Shift+Enter`).

Always replace the **whole cell** — never patch individual lines.

---

## 📋 Posts

# Block 0 · Setup & backend switch

## Backend switch (get_llm)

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

---

*Setup instructions and notebook downloads: back to the **[README](./README.md)**.*
