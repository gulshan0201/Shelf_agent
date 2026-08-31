# AgentShelf — Phase 1 MVP

A machine-readable, semantically-searchable storefront that lets an **AI buyer** discover,
understand, and purchase from a merchant end-to-end — with every money action **bounded,
gated, explainable, and auditable**, plus **graceful failure** handling.

Built for the *AI Growth & Agentic Commerce* brief (Razorpay test-mode).

## What runs today (Phase 1)

The full offline pipeline + online serving loop, tested end-to-end:

```
generate → ingest → normalize → dedup → confidence gate → embed + index → store
                                                                  │
                      FastAPI:  /feed   /search   /checkout   /audit
                                          │
                       governance (bounds + gates) → payment → receipt → audit ledger
                                          │
                                graceful-failure handler
```

## Quickstart

```bash
python3 -m venv .venv && source .venv/bin/activate
pip install -r requirements.txt

# 1) Run the full end-to-end demo + retrieval evaluation
PYTHONPATH=src python3 demo.py

# 2) Or run the API and call it as an AI buyer would
PYTHONPATH=src uvicorn agentshelf.api:app --reload
#   GET  /feed?limit=20
#   POST /search    {"query": "waterproof trail shoes under 3000 in stock", "top_k": 5}
#   POST /checkout  {"buyer_id":"agent_x","items":[{"product_id":"p_0001","quantity":1}]}
#   GET  /audit
```

## Sandbox defaults vs production

The project runs anywhere out of the box using offline-safe fallbacks. Two swaps take it to production:

| Concern | Sandbox default (works offline) | Production swap |
|---|---|---|
| Embeddings | `TfidfEmbedder` (no download) | `embedder_backend="st"` → `sentence-transformers` (bge-small/MiniLM) |
| Payments | `MockPaymentClient` (simulated, deterministic declines) | `payment_mode="razorpay"` + `RAZORPAY_KEY_ID` / `RAZORPAY_KEY_SECRET` env vars |

Both are single-argument changes to `AgentShelfService(...)` — see `src/agentshelf/service.py`.

## How it maps to the judges' bar

- **Explainable** — every `/search` result carries a `match_reason`; every checkout returns a structured decision + `trace_id`.
- **Bounded** — `governance.yaml`: max order value, max qty, price/stock freshness, min product confidence.
- **Gated** — auto-approve under a threshold; require a `confirm_token` above it; refuse outside policy.
- **Audit trail** — append-only `audit_log` records every search, policy decision, payment, and failure.
- **Graceful failure** — transient declines recover on a bounded retry; terminal declines return a clean `failed` result with no partial state; out-of-stock refuses with suggested alternatives.

## Layout

```
governance.yaml            # single source of truth for money-action policy
demo.py                    # end-to-end demo + retrieval eval (P@k / R@k / MRR)
src/agentshelf/
  schema.py                # RawListing (messy) + Product (canonical) pydantic models
  generate_catalog.py      # Stage 0 — synthetic messy catalog
  normalize.py             # Stages 1-2 — ingest + attribute extraction (per-field confidence)
  dedup.py                 # Stage 3 — entity resolution / dedup
  confidence.py            # Stage 4 — confidence gate (publish vs flag)
  embed.py                 # Stage 5 — embedder (tfidf offline / sentence-transformers prod)
  index.py                 # vector index (FAISS + numpy fallback)
  store.py                 # SQLite: products + append-only audit ledger
  pipeline.py              # runs Stages 0-5
  retrieval.py             # query understanding + hybrid ranking + explanations
  governance.py            # policy engine + checkout orchestration + graceful failure
  payments.py              # Razorpay test-mode client + deterministic mock
  audit.py                 # ledger helper
  service.py               # assembles the runtime
  api.py                   # FastAPI serving layer
```

## Known Phase-1 simplifications (Phase 2/3 targets)

- Dedup threshold is tuned for the synthetic generator; real catalogs need a learned matcher + a labeled dedup eval.
- TF-IDF is the offline embedder; switch to `sentence-transformers` for real semantic quality (the eval harness will reflect the jump).
- LLM-based attribute extraction slot exists but is off by default; wire it in for the hard category/brand inference.
- MCP tool wrapper + ACP/AP2-shaped product objects are Phase 3.
