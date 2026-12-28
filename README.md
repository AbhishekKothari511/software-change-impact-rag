# Software Change Impact Analysis (RAG → Graph-Enhanced RAG)

A tool that reads a Python codebase and answers a natural-language change request (e.g., *"Allow users to archive items, hide them from the list, and restore them later"*).  
It returns **ranked affected files**, **direct vs. indirect impacts**, **exact file & line citations**, and **dependency paths** — comparing basic RAG against graph-enhanced RAG.

---

## How It Works (Big Picture)

```mermaid
flowchart LR
    A["Change Request\n(plain English)"] --> B["Search Code Cards\n(Meaning + Keywords)"]
    B --> C["Walk Dependency Map\n(IMPORTS / CALLS / USES / TESTED_BY)"]
    C --> D["Grab Real Code\n(Files + Line Numbers)"]
    D --> E["AI Writes Report\n(Ranked + Cited + Exportable)"]
```

---

## 4-Week Roadmap

```mermaid
flowchart LR
    W1["Week 1\nBasic RAG\n(Version A)"] --> W2["Week 2\nHybrid Search +\nCode Graph (Version B)"]
    W2 --> W3["Week 3\nGraph Walking +\nFastAPI (Versions C & D)"]
    W3 --> W4["Week 4\nFair Benchmark +\nUI & Deploy"]
```

---

## Week-by-Week Plan

### Week 1 — Basic Detective (`Version A: Dense RAG`)
- **What we do:** Set up this repo, clone the FastAPI template backend (pinned to 1 commit), and create 10 labeled change requests (kept hidden from the index). Split code into neat cards using `ast`, embed them, retrieve top-K chunks, and generate cited answers with an LLM.
- **Outcome:** A working baseline script/notebook that cites real files & line numbers, plus saved first metrics (Precision, Recall, F1, latency) and notes on what it missed.
- **Tools & Requirements:**
  - Accounts: GitHub, Google Colab (T4 GPU for LLM)
  - Python packages: `sentence-transformers` (`all-MiniLM-L6-v2`), `numpy`, `faiss-cpu`, `transformers`, `accelerate`, `torch`
  - Built-in: Python `ast`, `json`
  - LLM: `Qwen2.5-Coder-1.5B-Instruct` or `7B-Instruct` (free on Colab)

### Week 2 — Exact Words & Yarn Map (`Version B: Hybrid RAG` + Graph)
- **What we do:** Add keyword search (`BM25`) + ranking merge (`RRF`) on top of vector search and compare against Week 1. Then build a directed dependency graph (`NetworkX`) connecting modules, functions, routes, models, and tests with `IMPORTS`, `CALLS`, `USES`, and `TESTED_BY` edges.
- **Outcome:** Saved benchmark for Version B, plus a validated dependency graph with real source lines on every edge (marking uncertain calls clearly instead of guessing).
- **Tools & Requirements:**
  - Python packages: `rank-bm25`, `networkx`, `matplotlib` (optional: cross-encoder reranker)
  - Built-in: `ast.parse`, `ast.NodeVisitor`

### Week 3 — Follow the Yarn & API (`Versions C & D: Graph-Enhanced RAG`)
- **What we do:** Start from hybrid-search seed nodes and walk 2–3 hops (avoiding cycles; checking reverse edges too). Compare plain `BFS` (Version C), weighted propagation `P(v) = P(u) × w(u,v) × λ` (Version D), and `PageRank`. Plug ranked nodes into the LLM (graph ranks, LLM only explains) and expose a `FastAPI` endpoint that verifies citations exist.
- **Outcome:** Working Versions C & D with saved evidence paths, plus a structured `FastAPI` backend returning verified citations.
- **Tools & Requirements:**
  - Python packages: `fastapi`, `uvicorn`, `pydantic`, `pytest`
  - Testing: `curl` or Postman

### Week 4 — Fair Race, App & Deploy
- **What we do:** Lock a held-out test set (never tune on it; grow toward 30–50 cases if feasible using pre-change PR commits). Run a fair race across A, B, C, and D with identical commit, model, and `K`. Build a simple `Streamlit` UI with report export, add basic guardrails (health check, logging, timeouts, limits, `.env`), deploy, and write the final report.
- **Outcome:** Live demo link, reproducible comparison table (Precision, Recall, F1, Recall@K, citation accuracy, median/P95 latency, token cost), documented failures, and an honest conclusion.
- **Tools & Requirements:**
  - Python packages: `streamlit`
  - Packaging & Hosting: `Docker` + cloud demo host

---

## The 4-Way Fair Comparison

```mermaid
flowchart LR
    T["Locked Test Set\n(Same commit, LLM & K)"] --> A["A. Dense RAG\n(Baseline)"]
    T --> B["B. Hybrid RAG\n(Dense + BM25 + RRF)"]
    T --> C["C. Graph + BFS\n(Hop expansion)"]
    T --> D["D. Graph + Weighted\n(Scored + PageRank check)"]
    A --> R["Compare\nPrecision / Recall / F1\nCitations / Latency / Cost"]
    B --> R
    C --> R
    D --> R
```

---

## Quick Start

### 1. Clone the Target Repository (separate from this repo)
```bash
git clone https://github.com/fastapi/full-stack-fastapi-template.git
cd full-stack-fastapi-template
git rev-parse HEAD   # copy this commit SHA into datasets/manifest.json
```

### 2. Install Week 1 Packages (Google Colab or local venv)
```bash
pip install -r requirements.txt
```

### 3. (Optional) Run the FastAPI Template Locally
Only needed later if you want to export `/openapi.json` or test the target app live. Indexing works without running it.

---

## Folder Structure

```text
software-change-impact-rag/
├── README.md
├── src/
│   ├── ingest/       # file reading + AST chunking
│   ├── rag/          # embeddings, BM25, RRF, LLM report
│   ├── graph/        # NetworkX dependency builder + propagation
│   └── api/          # FastAPI endpoints + citation verifier
├── datasets/         # cases.jsonl (answer key) + manifest.json
├── experiments/      # benchmark scripts (A vs B vs C vs D)
├── tests/            # pytest checks
├── reports/          # saved metrics + final write-up
├── requirements.txt
├── .env.example
└── .gitignore
```

---

## Golden Rules
1. **No test leakage:** Never index `datasets/cases.jsonl`.
2. **Pin one commit:** Record the exact FastAPI template commit SHA in `datasets/manifest.json`.
3. **Baseline first:** Finish and measure Week 1 before adding graph code or UI.
4. **Graph ranks, LLM explains:** Never let the LLM invent edges, scores, or line numbers.
5. **Honest metrics:** Report errors and cases where adding the graph made results worse.

---

## Dataset Attribution
Reference codebase: [fastapi/full-stack-fastapi-template](https://github.com/fastapi/full-stack-fastapi-template) (MIT License — backend only, pinned to the commit SHA in `datasets/manifest.json`).
