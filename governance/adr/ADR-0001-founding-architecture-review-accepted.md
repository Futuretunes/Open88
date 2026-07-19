# ADR-0001 — Founding Architecture Review Accepted

| | |
|---|---|
| **Status** | Accepted (backfilled) |
| **Date** | 2026-07-18 |
| **Deciders** | Open88 founding maintainer(s), pre-governance |
| **Provenance** | Backfilled 2026-07-19 from working-session records. No formal vote occurred; the project had no governance process at the time. Acceptance is evidenced by the founders' subsequent adoption of the review's doctrine (see Consequences). |

## Context

At project inception (Day Zero: empty repository, no designs, no code), the founders commissioned a formal founding architecture review with a sixteen-part charter covering hidden assumptions, risks, complexity, missing abstractions, layered architecture, standards scoping, repository structure, governance, licensing, testing, permanent exclusions, retrospective/vision exercises, and a final verdict with a six-month plan. The commissioning charter granted the reviewer authority to challenge every assumption and directed optimization for the year 2045 rather than for version 1.

## Decision

1. The founding review was delivered as `ARCHITECTURE_REVIEW.md` (document identifier **FAR-001**) and committed together with `GRAVEYARD.md` seeded with entries G-01 through G-16 (commit `814c065`, 2026-07-18).
2. The founders accepted FAR-001 as **authoritative advisory input** — not as a ratified standard. Its core doctrine was subsequently incorporated verbatim into the project's working charters: the hourglass architecture with a narrow normative waist; "adapters observe; controllers interpret"; the evidence rule (no freeze without two implementations and measurement); the waist test ("useful is not the bar; impossible without is the bar"); and the Graveyard as a permanent record of rejected proposals.
3. FAR-001's verdict was recorded as: mission approved; the architecture as then drafted **not approved for freezing**; ten ranked pre-implementation decisions; a six-month plan.

## Consequences

- FAR-001 vocabulary and doctrine became the basis of the Architecture Review Board charter and of O88-SCOPE-001 (see ADR-0002, ADR-0003).
- `GRAVEYARD.md` became an active project instrument. Its entries bind future proposals via reconsider-if clauses (later constitutionalized as principle P15 in O88-SCOPE-001).
- FAR-001 itself remains advisory. Where FAR-001 and O88-SCOPE-001 disagree (e.g., planned standards naming: FAR-001 "O88-P1/O88-E1..." vs. SCOPE-001 "O88-AIM/O88-LINK..."), SCOPE-001 governs per its §10.1 precedence; the divergence is recorded in the repository audit of 2026-07-19.
- FAR-001's Part 8 repository layout and Part 10 licensing matrix are recommendations awaiting their own decisions (structure: audit of 2026-07-19; licensing: planned RFC-0010).

## Related Documents

- `ARCHITECTURE_REVIEW.md` (FAR-001)
- `GRAVEYARD.md` (G-01…G-16)
- `spec/O88-SCOPE-001.md` (constitutionalizes FAR-001 doctrine; see ADR-0003)
- Commit `814c065`
