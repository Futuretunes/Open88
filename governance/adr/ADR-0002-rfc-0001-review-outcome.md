# ADR-0002 — RFC-0001 Review Outcome

| | |
|---|---|
| **Status** | Accepted (backfilled) |
| **Date** | 2026-07-19 |
| **Deciders** | Open88 founding maintainer(s), acting with the chartered Architecture Review Board function; pre-governance |
| **Provenance** | Backfilled 2026-07-19 from working-session records. The review was rendered in-session; no formal vote occurred. RFC-0001 itself was submitted in-session and is recorded retroactively at `rfcs/RFC-0001.md` (see ADR notes below). |

## Context

Following acceptance of FAR-001 (ADR-0001), the founders chartered an **Architecture Review Board** function with authority to protect the architecture, reject weakening proposals, and record rejections in the Graveyard. In the course of chartering and the RFC-0001 review, the Board adopted three standing operating terms, applied to all subsequent reviews:

1. **Three-tier normativity** — material is classified normative / recommended-optional / informative (later extended to a fourth explicit class, out-of-scope, in O88-SCOPE-001 §1.4).
2. **The evidence rule** — no interface freezes without two independent interoperating implementations; no numeric requirement freezes without measurement.
3. **The waist test applied first** — every proposal is first placed relative to the hourglass waist before detailed review.

RFC-0001 ("Define the Scope of the Open88 Standard") was then submitted, proposing that before any specification is written, the project define what Open88 must standardize, must never standardize, what belongs in reference implementations, what belongs in separate projects, and what constitutes the narrow waist — evaluating thirty-one named items and requesting six concluding outputs.

## Decision

The Board rendered: **APPROVED WITH CHANGES.**

Approved: the scope-setting exercise as essential and correctly sequenced before all technical specification, with its output to be treated as normative *governance* (a charter all future standards inherit), not as technical specification.

Required changes:

1. Replace the binary normative/informative distinction with the three-tier categorization.
2. Add a section identifying which scope decisions are contingent on prototype evidence versus purely architectural choice ("binding technical constraints").
3. Explicitly classify the descriptor (action discovery/identification) and versioning as normative scope items.

The Board further commissioned the production of the concluding outputs as a formal scope document, designated **O88-SCOPE-001**.

A review-session note styled "G-17" (regarding the non-binary nature of normativity) was **not** entered into `GRAVEYARD.md`: it recorded an assumption, not a rejected proposal, and therefore falls outside the Graveyard's charter. Its substance was instead constitutionalized in O88-SCOPE-001 §1.4. Final confirmation of this disposition is held as an open item in the repository audit of 2026-07-19.

## Consequences

- O88-SCOPE-001 was commissioned and drafted (ADR-0003). All three required changes were addressed there; the mapping is recorded in `rfcs/RFC-0001.md` §3.
- Open88 RFC numbering begins at RFC-0001. Because the proposal predated the existence of an `rfcs/` directory, it is backfilled at `rfcs/RFC-0001.md` with an explicit provenance notice.
- The Board's three operating terms became project doctrine and were subsequently constitutionalized (O88-SCOPE-001 §1.4, P8, P14).

## Related Documents

- `rfcs/RFC-0001.md` (backfilled record: original proposal, review outcome, resulting actions)
- `spec/O88-SCOPE-001.md` (the commissioned result; see ADR-0003)
- `GRAVEYARD.md` (unchanged by this decision; "G-17" intentionally not entered)
- ADR-0001
