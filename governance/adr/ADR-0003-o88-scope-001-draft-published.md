# ADR-0003 — Publication of O88-SCOPE-001 Draft 0.1

| | |
|---|---|
| **Status** | Accepted (backfilled) |
| **Date** | 2026-07-19 |
| **Deciders** | Open88 founding maintainer(s), acting with the chartered Architecture Review Board function; pre-governance |
| **Provenance** | Backfilled 2026-07-19 from working-session records. The draft, its self-review, and its verdict were produced in-session; no formal vote occurred. |

## Context

Per ADR-0002, the Board was commissioned to produce O88-SCOPE-001 as the first constitutional document of the standard, with a mandated twelve-section structure, a pre-drafting disclosure of unknowns and assumptions, a formal self-review, and a binary verdict: READY FOR RATIFICATION or REQUIRES REVISION.

## Decision

1. **O88-SCOPE-001 Draft 0.1** was authored and committed at `spec/O88-SCOPE-001.md` (commit `dcf7715`, 2026-07-19), containing: purpose and terminology (including formal adoption of **AIM — Action Interface Module** for the role previously called "adapter"); constitutional principles P1–P17; four-tier scope classification of all thirty-one candidate items with a scope-change-control clause; the hourglass waist W1–W4 and the waist test; layers M/S0–S4 with four boundary-crossing invariants; thirteen planned normative standards; the reference-implementation doctrine; the out-of-scope register bound to Graveyard entries; nine versioning principles; governance precedence with a bootstrap clause (§10.6); a ranked RFC roadmap (RFC-0002…RFC-0013); and fourteen open questions.
2. The Board's self-review rendered: **REQUIRES REVISION** — content affirmed, ratification blocked on process. Four blockers, recorded in the document's status block:
   - (a) RFC-0002 (O88-GOV bootstrap) must exist so that a body capable of ratifying exists;
   - (b) a public comment period of ≥30 days must elapse;
   - (c) every provisional-value clause must gain written evidence conditions and expiry dates;
   - (d) §3 licensing and trademark classifications require legal review.
3. The document was published as **DRAFT — NOT RATIFIED**, operating with provisional force under its own §10.6 bootstrap clause.
4. The self-review recorded eight weaknesses, preserved here because they otherwise exist only in session history:
   - **W1** — "AIM" terminology adopted without an RFC; ratification must confirm or replace it.
   - **W2** — the "normative category, provisional values" pattern is abusable until each provisional clause carries evidence conditions and expiry (blocker c).
   - **W3** — the ratification paradox; patched by the §10.6 bootstrap clause, resolved only by RFC-0002 (blocker a).
   - **W4** — single-author draft with zero external exposure; conflicts with the spirit of its own comment-period rule (blocker b).
   - **W5** — legal classifications made without counsel (blocker d).
   - **W6** — the layer model silently assumes a single controller; multi-AIM systems are Open Question 8.
   - **W7** — the constitutional amendment bar is asserted but uncalibrated; to be set in O88-GOV.
   - **W8** — Open Question 1 (one protocol across all sensor classes) is load-bearing for the waist's unity; failure would require amending §4.

## Consequences

- The project's constitution exists in draft and governs provisionally; every provisional decision is subject to reaffirmation after ratification.
- RFC-0002 (O88-GOV bootstrap) is the designated next normative artifact (roadmap rank 1; also blocker a).
- Any change to §3.1 classifications is a constitutional amendment under §3.2/§10.2.
- The four blockers define the ratification checklist tracked in `PROJECT_STATUS.md`.

## Related Documents

- `spec/O88-SCOPE-001.md` (Draft 0.1)
- `rfcs/RFC-0001.md` §3 (mapping of required changes into the draft)
- ADR-0002; commit `dcf7715`
- `PROJECT_STATUS.md` (blocker tracking)
