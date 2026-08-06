# ⚡ Electric Canvas — Multi-Agent Arduino Circuit Design
### Day 4 Hands-on · "AI & Agentic AI for Green Energy" workshop · MIT-WPU · Thursday, 6 Aug 2026

Build a **multi-agent AI system that designs Arduino circuits** — an orchestrator routing to
specialist agents (Component & Power Analyst + Wiring Planner), with Pydantic schema validation
and a LangGraph human-in-the-loop checkpoint. Runs on two backends: the **OpenAI API** and a
model running **locally on your laptop** via Ollama.

> 🔴 **During the session:** live fixes and copy-paste cells are posted in
> **[LIVE_SESSION.md](./LIVE_SESSION.md)** — keep it open in a tab and refresh when announced.

---

## 📥 Get the files

Click the green **`<> Code`** button (top right) → **Download ZIP** → extract it into your
`workshop-day4` folder. **Do not open the notebooks in Colab or in the browser** — they must
run on your machine so the local Ollama backend works.

You need two files from this repo on your laptop:
| File | What it is |
|---|---|
| `00_env_check.ipynb` | Verifies your setup — run it fully BEFORE Thursday |
| `01_electric_canvas.ipynb` | The hands-on notebook we build together in Session XI |

---

## ⏱️ Just joining now, at the start of the session?

No time for the full setup — do this shortcut (~10 min) and you'll run everything on the
OpenAI backend today:

1. Do **Steps 1, 2, 3 and 5** below — **skip Step 4 (Ollama)**, the 2 GB download won't
   finish on campus Wi-Fi.
2. Download the ZIP (above), extract into your `workshop-day4` folder.
3. Activate the venv, run `jupyter notebook`, open `01_electric_canvas.ipynb`.
4. Keep `PROVIDER = "openai"` in Block 0 and follow along — you can pull the local model
   at home tonight and redo the backend switch.

---

## 🛠️ Full setup — complete ALL steps BEFORE Thursday (ideally by Tuesday evening)

Step 4 downloads ~2 GB and **will not be possible on campus Wi-Fi during the workshop**
with 60 students downloading at once. Do it at home/hostel on a good connection.
Total time: **~30 minutes** (plus the model download in the background).

### ✅ Step 1 — Python (5 min)
You need **Python 3.10 or newer**.

```bash
python --version        # Windows
python3 --version       # macOS / Linux
```
If below 3.10 (or not installed), download from https://www.python.org/downloads/
(tick **"Add Python to PATH"** during Windows install).

### ✅ Step 2 — Create the workshop virtual environment (5 min)
We install everything inside a **virtual environment (venv)** — an isolated folder — so this
workshop's libraries can't clash with anything already on your laptop (including installs
from earlier workshop days).

```bash
# Windows (PowerShell)
mkdir workshop-day4
cd workshop-day4
python -m venv .venv

# macOS / Linux
mkdir workshop-day4
cd workshop-day4
python3 -m venv .venv
```

**Activate it** (you'll do this in EVERY new terminal you open, including on Thursday):

```bash
# Windows (PowerShell)
.venv\Scripts\Activate.ps1

# Windows (Command Prompt)
.venv\Scripts\activate.bat

# macOS / Linux
source .venv/bin/activate
```
You'll know it worked when your prompt starts with **`(.venv)`**.

> ⚠️ **Windows PowerShell error** `"running scripts is disabled on this system"`?
> Run this once, then activate again:
> ```powershell
> Set-ExecutionPolicy -ExecutionPolicy RemoteSigned -Scope CurrentUser
> ```

### ✅ Step 3 — Install libraries INSIDE the venv (5 min)
With the venv **active** (prompt shows `(.venv)`):

```bash
pip install -U langchain langchain-openai langchain-ollama pydantic notebook
```
The `-U` matters — the notebooks use the current LangChain 1.x API. Because we're inside
the venv, this can't disturb anything else on your machine. `notebook` is included so
Jupyter itself runs from the venv and automatically uses its libraries.

### ✅ Step 4 — Ollama + local model (10 min + background download) ⚠️ MOST IMPORTANT
This lets you run an LLM **entirely on your own laptop** — no internet, no API key.
(Ollama is a standalone app, not a Python package — it installs system-wide, outside the
venv. That's expected.)

1. Download Ollama for your OS: https://ollama.com/download → install → make sure it's running.
2. Open a terminal and pull the model (~2 GB — start it and let it finish):
```bash
ollama pull llama3.2:3b
```
3. Verify it works:
```bash
ollama run llama3.2:3b "Say hello in one line"
```
If you get a reply, you're done. Type `/bye` to exit.

💪 **Have 16 GB+ RAM?** Optionally also pull the stronger model: `ollama pull qwen2.5:7b`

### ✅ Step 5 — Your OpenAI API key (2 min)
You have already been provided an OpenAI API key. Before Thursday:

1. **Locate your key** (it starts with `sk-`) and save it somewhere you can access during
   the session — a note on your laptop, NOT a public place.
2. Optionally set it as an environment variable so notebooks pick it up automatically:
```bash
# Windows (PowerShell)
setx OPENAI_API_KEY "sk-your-key-here"

# macOS / Linux (add to ~/.zshrc or ~/.bashrc)
export OPENAI_API_KEY="sk-your-key-here"
```
If you skip this, the notebook will simply prompt you to paste the key — both work.

> 🔑 Treat the key like a password: don't share it, don't commit it to GitHub, don't post
> it anywhere public. We'll be using the inexpensive `gpt-4o-mini` model, so the session
> costs only a few cents of quota.

**Don't have a key / lost it?** Contact the workshop coordinators BEFORE Thursday.

### ✅ Step 6 — Verification notebook (5 min)
1. Make sure `00_env_check.ipynb` (from this repo's ZIP) is in your `workshop-day4` folder.
2. In a terminal, `cd workshop-day4`, **activate the venv** (Step 2), then:
```bash
jupyter notebook
```
3. Open the notebook and run all cells. You should see ✅ against every item:
   Python version ✅ · **Running inside venv ✅** · Libraries ✅ · Ollama reachable ✅ ·
   Model present ✅ · OpenAI key valid ✅

**Any ❌?** Contact the coordinators with a screenshot of the failing cell — we'll help you
fix it before Thursday.

---

## 🩹 Troubleshooting quick hits

| Problem | Fix |
|---|---|
| `pip` not recognized (Windows) | Reinstall Python with "Add to PATH" ticked, or use `py -m pip install ...` |
| PowerShell won't activate the venv | Run the `Set-ExecutionPolicy` command from Step 2, open a new terminal, retry |
| Env check says "NOT in venv" | You launched Jupyter from a terminal where the venv wasn't active — close Jupyter, activate (`(.venv)` in prompt), run `jupyter notebook` again |
| `ModuleNotFoundError` inside the notebook | Same cause as above — Jupyter must be started from the activated venv |
| `ollama: command not found` | Restart the terminal after installing; on Windows, restart the machine |
| Ollama pull very slow | Normal on slow networks — leave it running; do NOT wait for workshop day |
| OpenAI key gives `AuthenticationError` | Check for missing characters when pasting; keys start with `sk-`. Still failing → contact coordinators |
| Laptop has 8 GB RAM | You're fine — `llama3.2:3b` is chosen exactly for this |
| Laptop has 4 GB RAM / very old | Skip Ollama — you'll use the OpenAI backend and pair up for the local part |
| No laptop | Inform the coordinators in advance — we'll arrange pairing |

---

## ✅ Checklist (bring on Thursday)

- [ ] Laptop + **charger**
- [ ] Steps 1–6 all ✅
- [ ] You remember how to **activate the venv** (`(.venv)` in the prompt) — first thing you'll do
- [ ] OpenAI API key saved and accessible
- [ ] `llama3.2:3b` already pulled (test: `ollama list` shows it)

---

## What you'll build

```
                     ┌──────────────────┐
 "design a circuit  ─►│   ORCHESTRATOR   │──► validated CircuitConfiguration
  that ..."          └───────┬──────────┘        (after YOUR approval)
                    ┌────────┴─────────┐
                    ▼                  ▼
             ┌─────────────┐   ┌────────────────┐
             │ COMPONENT & │   │ WIRING         │
             │ POWER       │   │ PLANNER        │
             │ ANALYST     │   │ (pin rules +   │
             │ (specs +    │   │  resistor      │
             │  power calc)│   │  sizing)       │
             └─────────────┘   └────────────────┘
```

The LLM *reasons and routes* — it never invents engineering numbers. Every number
(current draw, resistor value, pin number) comes from a deterministic tool.

*(No hardware needed — the circuits are designed, not built. But if you have an Arduino
kit, bring it: you can wire up your committed design after the session.)*

Solutions notebook will be pushed to this repo **after the session** — star/bookmark it. ⭐

---

*CCTech · simulationHub · Questions? Reach the workshop coordinators.*
