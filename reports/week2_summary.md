# Week 2 Report — Hybrid Search (Version B) & Dependency Graph

- **Pinned Commit SHA:** `7578e890e346fad139e34ce8900fd6b72ef7ccb1`
- **Notebook:** `experiments/week2_hybrid_and_graph.ipynb`
- **Graph Visualization:** `reports/week2_dependency_graph.png`

## 1. Hybrid Retrieval Benchmark (`top_k = 8`, `rrf_k = 60`, `pool_k = 30`)

| Method | Avg Precision | Avg Recall | Avg F1 | Citation Validity | Avg Latency |
| :--- | :---: | :---: | :---: | :---: | :---: |
| `A_dense_rag` | **0.722** | **0.602** | **0.625** | 1.000 | 0.0914 s* |
| `bm25_only` | 0.468 | 0.420 | 0.433 | 1.000 | **0.0031 s** |
| `B_hybrid_rrf` | 0.688 | 0.581 | 0.615 | 1.000 | 0.0403 s |

*\*First query in session included cold-start overhead (Week 1 steady-state was `0.034 s`).*

### Honest Observation: Hybrid RRF Did NOT Beat Dense on Average (`0.615` vs `0.625`)
- **Where Hybrid helped:** `C02` (**+0.223**), `C09` (**+0.150**), `C06` (**+0.071**) — exact keyword matches pulled in `test_items.py` and route handlers.
- **Where Hybrid hurt:** `C03` (**-0.200**), `C05` (**-0.166**), `C01` (**-0.139**) — BM25 flooded the top-8 pool with multiple test functions containing repeated words like `item`/`items`, crowding out `models.py` and `deps.py`.
- **Key takeaway:** Unweighted keyword fusion on **function-level chunks** over-represents files with many similarly named functions. **File-level deduplication/diversity** or **dependency graph expansion (Week 3)** is needed to recover indirect modules like `deps.py`, `crud.py`, and `config.py`.

## 2. Directed Dependency Graph (`ast` → `NetworkX`)

| Stat | Value |
| :--- | :---: |
| Nodes (`.py` files) | **40** |
| Directed Edges | **101** |
| `IMPORTS` edges | 75 |
| `CALLS` edges | 36 |
| `TESTED_BY` edges | 25 |
| `USES` edges | 19 |
| Uncertain edges (flagged, not guessed) | **1** |

### Verified Key Edges (Direct Evidence for Week 3 Propagation)
- `items.py` → `deps.py` (L7, 15, 49) & `models.py` (L8, 13, 22)
- `users.py` → `deps.py`, `config.py`, `security.py`, `crud.py`, `models.py`, `utils.py`
- `login.py` → `deps.py`, `config.py`, `security.py`, `crud.py`, `models.py`, `utils.py`
- `private.py` → `deps.py`, `security.py`, `models.py`

### Important Limitation Caught for Week 3
- **HTTP-tested routes lack direct import edges:** `backend/tests/api/routes/test_items.py` calls `/api/v1/items/` over FastAPI's `TestClient` instead of importing `app.api.routes.items`, so AST import parsing alone didn't add `items.py --TESTED_BY--> test_items.py`.
- **Week 3 fix:** Add route-prefix/convention-based `TESTED_BY` linking (clearly marked separate from AST import edges) alongside `BFS`, `PageRank`, and weighted propagation.
