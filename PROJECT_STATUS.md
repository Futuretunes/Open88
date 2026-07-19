# Open88 — Project Status

> Read this after `README.md` *(README does not exist yet — audit finding A-02)*. This dashboard states what has been decided, what is provisional, and what comes next. Update it whenever project state changes; it summarizes authority, it never creates it.

**Updated:** 2026-07-19

## Current Phase

**Phase 0 — Pre-governance bootstrap.** The constitution (O88-SCOPE-001) exists in draft and governs with provisional force under its §10.6 bootstrap clause. No governance body exists yet; the founding maintainer(s) act as provisional board, with every decision recorded as an ADR and subject to reaffirmation under ratified governance.

## Repository Authority

Precedence (O88-SCOPE-001 §10.1): **O88-SCOPE-001** (draft, provisional force) → numbered standards (none yet) → accepted RFCs → reference implementations (none yet) → all else. `GRAVEYARD.md` binds proposals via reconsider-if clauses. `ARCHITECTURE_REVIEW.md` (FAR-001) is advisory. ADRs record decisions; they do not create them.

## Standards

| Document | Status |
|---|---|
| `spec/O88-SCOPE-001.md` — Scope and Boundaries (constitutional) | **Draft 0.1 — NOT RATIFIED**; verdict REQUIRES REVISION; operating provisionally |
| Ratified standards | **None** |
| O88-GOV, O88-EVENT, O88-AIM, O88-LINK, O88-CONFIG, O88-PEDAL, O88-MODULE, O88-UPDATE, O88-CONFORM, O88-REG, O88-VERSION, O88-MARK | Planned (SCOPE-001 §6); not drafted |

## RFCs

| RFC | Title | Status |
|---|---|---|
| [RFC-0001](rfcs/RFC-0001.md) | Define the Scope of the Open88 Standard | Closed — Approved with Changes; implemented by SCOPE-001 Draft 0.1 |
| RFC-0002 | O88-GOV bootstrap | **Next to be drafted** (roadmap rank 1; not started — deliberately excluded from the 2026-07-19 housekeeping session) |
| RFC-0003…0013 | Per roadmap, SCOPE-001 §11 | Planned |

## Completed Reviews

| Review | Outcome | Record |
|---|---|---|
| Founding Architecture Review (FAR-001) | Mission approved; architecture not approved for freezing; ten ranked decisions; six-month plan | `ARCHITECTURE_REVIEW.md`; ADR-0001 |
| RFC-0001 Board review | APPROVED WITH CHANGES (3 required changes, all addressed) | `rfcs/RFC-0001.md` §2; ADR-0002 |
| O88-SCOPE-001 self-review | REQUIRES REVISION — content affirmed; 4 process blockers; weaknesses W1–W8 | SCOPE-001 status block; ADR-0003 |

## Current Blockers (SCOPE-001 ratification checklist)

| # | Blocker | State |
|---|---|---|
| a | RFC-0002 (O88-GOV bootstrap) must exist | Not started |
| b | Public comment period ≥ 30 days | Not started (clock starts at public draft announcement) |
| c | Provisional-value clauses need evidence conditions + expiry dates | Not started |
| d | Legal review of licensing & trademark classifications (§3.1) | Not started |

## Next Milestone

**RFC-0002 — O88-GOV bootstrap**: minimal viable governance (who decides, how RFCs are processed, how ratification works), clearing blocker (a) and enabling formal ratification of SCOPE-001 thereafter.

## Immediate Priorities

1. Draft RFC-0002 (next working session).
2. Resolve audit findings A-01 (no license — legal exposure) and A-02 (no README) — see `docs/repository-audit-2026-07-19.md`.
3. Begin blocker (b): publish SCOPE-001 Draft 0.1 for comment once a public venue exists.
4. Confirm the "G-17" disposition and the FAR-001↔SCOPE-001 standards-name mapping note (audit findings A-06, A-03).

## Key Documents

`spec/O88-SCOPE-001.md` (constitution, draft) · `GRAVEYARD.md` (binding rejections G-01…G-16) · `ARCHITECTURE_REVIEW.md` (FAR-001, advisory) · `governance/adr/` (decision records) · `rfcs/` (RFC record) · `docs/repository-audit-2026-07-19.md` (audit + structure recommendation)
