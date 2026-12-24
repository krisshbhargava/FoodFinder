# 06 | Build checklist and roadmap

**Current scope:** reliable acquisition. The 23–37 engineering hours below exclude external approvals, access delays and unexpected API changes. Treat the earlier four-weekend sketch as a rough product concept. Use these five sprints for acquisition planning and estimate later phases after the pilot.

| Sprint | Estimate | Deliverable | Exit test |
|---|---:|---|---|
| 1 · Foundation | 4–6 h | Repository, schema, migrations, contracts | Fresh database builds and replay creates no duplicates. |
| 2 · Instagram | 4–8 h | Verified receiver and worker | A real authorized DM creates one durable event, save and job. |
| 3 · Pilot | 3–5 h | 20-case log and coverage report | Identify which evidence types justify extraction work. |
| 4 · Backfill | 4–6 h | Export importer and registry | A second import preserves counts and unresolved saves. |
| 5 · Discovery | 8–12 h | Menu, RSS and email adapters | A newly discovered price changes the correct saved result. |

## Implementation checklist

- [ ] **1** Initialize uv, Compose, Alembic, pytest, Ruff and CI. Add example environment variable names and synthetic fixtures. Test invalid records, rollback and conflicting revisions.
- [ ] **2** Complete both tracks in document 04. Test verification failure, unapproved senders, multiple messages in one callback, duplicate delivery, a worker restart and missing media.
- [ ] **3** Complete every planned row or explain the gap. Record usable branch evidence, missing fields, cost and delivery delay. Choose the next extraction method based on incremental coverage.
- [ ] **4** Dry-run the export, reconcile counts and test one post discovered through two channels. Record permissions and proposed schedules for candidate sources.
- [ ] **5** Activate three diverse sources first. Test page changes, repeated delivery, outages and a revoked source. Expand only when unique discoveries justify the polling cost.

## Later releases

1. **Enrichment.** Label 100 items, extract candidate claims from text, add permitted audio and visual evidence where justified, resolve branches and measure against human labels.
2. **Intelligence.** Model recurring and limited deals, add preference feedback and freshness rules, and enforce budgets and dietary constraints in code.
3. **Search and map.** Validate natural-language queries against saved examples. Add geographic search, evidence cards and proactive digests. Check which results users actually visit.
4. **City discovery.** Add events, schedules, neighborhoods and travel-aware itineraries. Test a second city before expanding coverage broadly.

## Decisions to revisit

- **Media access:** choose text, multimodal or research-assisted processing after the pilot.
- **Operating cost:** earlier monthly planning ranges were $0–10 each for hosting, database and maps, $3–20 for AI, and $0–50+ for optional social data. The combined $3–100+ estimate is unverified. Measure actual usage before choosing paid providers.
- **Privacy:** decide how long to retain evidence, who can send messages and how a deletion removes derived records before expanding beyond personal use.
- **Scaling:** add specialist queues or search infrastructure only after measuring bottlenecks. Keep the first release deployable as one service and worker.
