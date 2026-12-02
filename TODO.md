# TODO — rhizomatic (committed resume pointer)

**Last session:** 2026-12-02 — migration-confirmation only (no SDLC phase advanced).
**Resume protocol:** `session_start` → read `self:session-close` → this file.

## Status
- ✅ **Migration into /projects VERIFIED COMPLETE (2026-12-02):** read/write/delete OK; `git fsck` clean; full 4-commit history + all uncommitted work intact. Nothing lost.
- ⏸ **Phase machine NOT started** — next = Phase 0 *Planning & DDD* (1 of 21).

## Next actions (operator's call)
1. `phase_advance` into **Phase 0 — Planning & DDD**. Deliverables: `design/kano.md`, `task-flow.md`, `user-flow.md`, `event-storm.md`, `bounded-contexts.md`, `glossary.md` + offline contract / caching strategy / push use cases + `docs/product-development/product-story.md`.
2. **OR** address the open defect below.

## Open defects
- `dfx-rhizomatic-vector-dead` (low, mode-b) — `SearchClient.vectorSearch` (kNN) has zero callers and the `dense_vector(384)` mapping is never populated; live retrieval is three keyword-only ES queries merged on raw `_score`. Presented as hybrid search, it is keyword-only. See `design/defect-remediation/portfolio-defects.md`.
