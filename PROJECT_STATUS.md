# Open88 — Project Status

> Read this after [`README.md`](README.md). This dashboard states what has been decided, what is provisional, and what comes next. Update it whenever project state changes; it summarizes authority, it never creates it.

**Updated:** 2026-07-19

## Current Phase

**Phase 0 — Pre-governance bootstrap.** The constitution (O88-SCOPE-001) exists in draft and governs with provisional force under its §10.6 bootstrap clause. The governance bootstrap (RFC-0002) is drafted and awaiting Board review; until adopted, the founding maintainer(s) act as provisional board with every decision recorded as an ADR.

## Repository Authority

Precedence (O88-SCOPE-001 §10.1): **O88-SCOPE-001** (draft, provisional force) → numbered standards (none yet) → accepted RFCs → reference implementations (none yet) → all else. `GRAVEYARD.md` binds proposals via reconsider-if clauses. `ARCHITECTURE_REVIEW.md` (FAR-001) is advisory. ADRs record decisions; they do not create them.

## Standards

| Document | Status |
|---|---|
| `spec/O88-SCOPE-001.md` — Scope and Boundaries (constitutional) | **Draft 0.1 — NOT RATIFIED**; verdict REQUIRES REVISION; operating provisionally |
| Ratified standards | **None** |
| O88-GOV, O88-EVENT, O88-AIM, O88-LINK, O88-CONFIG, O88-PEDAL, O88-MODULE, O88-UPDATE, O88-CONFORM, O88-REG, O88-VERSION, O88-MARK | Planned (SCOPE-001 §6); O88-GOV seed drafted as RFC-0002 |

## RFCs

| RFC | Title | Status |
|---|---|---|
| [RFC-0001](rfcs/RFC-0001.md) | Define the Scope of the Open88 Standard | Closed — Approved with Changes; implemented by SCOPE-001 Draft 0.1 |
| [RFC-0002](rfcs/RFC-0002.md) | Governance Bootstrap (O88-GOV, Phase 0) | **Proposed — awaiting Board review**; confers no authority until accepted |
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
| a | RFC-0002 (O88-GOV bootstrap) must exist | **Drafted (Proposed)** — awaiting Board review, then adoption per its §8.2 checklist |
| b | Public comment period (≥ 45 days, constitutional class per RFC-0002 §6.1) | Not started (clock starts at announcement in the designated venue — venue itself is an RFC-0002 adoption item) |
| c | Provisional-value clauses need evidence conditions + expiry dates | Not started |
| d | Legal review of licensing & trademark classifications (§3.1) | Not started; interim `LICENSE-PENDING.md` notice in place (audit A-01) |

## Next Milestone

**Board review and adoption of RFC-0002**, including its adoption checklist: name the Provisional Board (`governance/BOARD.md`), designate the public comment venue, establish `main` as default branch, record the adopting ADR. This clears blocker (a) and starts the machinery for blockers (b)–(d).

## Immediate Priorities

1. Board review of RFC-0002 (verdict + Graveyard entry if rejected).
2. If accepted: execute the RFC-0002 §8.2 adoption checklist (BOARD.md, venue, `main`, adopting ADR).
3. Start blocker (b): announce SCOPE-001 Draft 0.1 for public comment once the venue exists.
4. Blocker (c) drafting: attach evidence conditions + expiry to every provisional clause in SCOPE-001 (editorial preparation possible now; adoption is constitutional-class).
5. Board confirmation of the "G-17" non-entry disposition (audit A-06).

## Recently Completed (2026-07-19)

Decision history backfilled (ADR-0001…0003, RFC-0001) · `README.md` created (audit A-02) · `LICENSE-PENDING.md` interim notice (A-01) · FAR-001 editorial annotation: standards-name map + terminology (A-03/A-04) · repository audit + structure recommendation (`docs/repository-audit-2026-07-19.md`) · RFC-0002 drafted.

## Key Documents

[`README.md`](README.md) (entry point) · [`spec/O88-SCOPE-001.md`](spec/O88-SCOPE-001.md) (constitution, draft) · [`rfcs/RFC-0002.md`](rfcs/RFC-0002.md) (governance bootstrap, proposed) · [`GRAVEYARD.md`](GRAVEYARD.md) (binding rejections G-01…G-16) · [`ARCHITECTURE_REVIEW.md`](ARCHITECTURE_REVIEW.md) (FAR-001, advisory) · [`governance/adr/`](governance/adr/README.md) (decision records) · [`LICENSE-PENDING.md`](LICENSE-PENDING.md) (license status) · [`docs/repository-audit-2026-07-19.md`](docs/repository-audit-2026-07-19.md) (audit)
