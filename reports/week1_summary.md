# Week 1 Baseline Report — Version A (Dense RAG)

- **Target Repo:** `fastapi/full-stack-fastapi-template` (`backend/` only, 41 files)
- **Pinned Commit SHA:** `7578e890e346fad139e34ce8900fd6b72ef7ccb1`
- **Index:** 160 AST/heading chunks, `sentence-transformers/all-MiniLM-L6-v2` (384-d), `FAISS` (`IndexFlatIP`)
- **LLM (inference only, T4 GPU):** `Qwen/Qwen2.5-Coder-1.5B-Instruct`
- **Notebook:** `experiments/week1_baseline_dense_rag.ipynb`

## Retrieval Metrics (`top_k = 8`, 10 draft cases)

| Metric | Value |
| :--- | :--- |
| Avg Precision | `0.722` (72.2%) |
| Avg Recall | `0.602` (60.2%) |
| Avg F1 | `0.625` (62.5%) |
| Retrieval Citation Validity | `1.000` (100% real repo paths) |
| Avg Retrieval Latency | `0.034 s` (34 ms) |
| Sample LLM Latency (C01, T4 GPU) | `18.29 s` |

## Key Observed Failure Modes (Why Weeks 2–3 Matter)

1. **Missed indirect dependencies (`IMPORTS` / `USES` / `Depends`):**
   - `backend/app/api/deps.py` missed in **4 / 10 cases** (`C03`, `C07`, `C09`, `C10`).
   - `backend/app/crud.py` missed in `C07`, `C09`; `backend/app/api/main.py` missed in `C09`; `backend/app/core/config.py` missed in `C08`.
   - `backend/app/alembic/env.py` missed in `C02`, `C04`.
2. **Missed related test files (`TESTED_BY`):**
   - `test_items.py` (`C02`, `C03`, `C06`), `test_login.py` (`C05`, `C07`), `test_user.py` (`C04`, `C07`), `test_private.py` (`C09`).
3. **LLM hallucination & truncation (`1.5B` model):**
   - Retrieval returned `backend/tests/utils/item.py`, but Qwen rewrote it as the **non-existent** path `backend/app/utils/item.py`.
   - Qwen over-classified `delete_item` and `create_random_item` as direct impacts for title search (`C01`).
   - Output cut off at `max_new_tokens=450`.
   - **Action for Week 3:** Enforce programmatic citation verification against real repo files and line ranges.
