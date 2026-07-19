# Open88 Repository Audit — 2026-07-19

| | |
|---|---|
| **Type** | Point-in-time editorial audit (informative) |
| **Auditor** | Senior systems engineer / technical editor, working session of 2026-07-19 |
| **Baseline** | Branch `claude/open88-architecture-review-9a1v7p`, commits `814c065` and `dcf7715`, plus the housekeeping additions of this session (ADRs, RFC-0001 backfill, PROJECT_STATUS) |
| **Authority** | None. This report identifies and prioritizes; it decides nothing. Architectural items are referred to the Board/RFC process. Editorial items await maintainer approval. |

## Purpose

Report inconsistencies, gaps, and structural questions so the repository can serve as the project's canonical memory before RFC-0002 is drafted. Per the session constraints: findings are reported, not fixed; architectural conflicts are never resolved editorially.

## Scope and Method

All tracked files as of the baseline were reviewed against: the project bootstrap charter, O88-SCOPE-001 Draft 0.1, FAR-001, GRAVEYARD.md, and session-recorded decisions (ADR-0001…0003). Checked for: missing documents, dangling references, terminology inconsistencies, structural inconsistencies, references to non-existent files, duplicated concepts.

## Findings

Classification: **[A]** architectural (Board/RFC required) · **[E]** editorial (maintainer approval sufficient) · **[D]** deferred by design (blocked on planned work). Priority: P1 (urgent) → P4 (defer).

| ID | Pri | Class | Finding |
|---|---|---|---|
| A-01 | **P1** | E→A | **No license of any kind exists.** The repository is effectively all-rights-reserved by default, contradicting the project's open charter and exposing early adopters/contributors to uncertainty. FAR-001 Part 10 proposes a full matrix; SCOPE-001 §3.1 classifies licensing policy as normative pending legal review (blocker d); RFC-0010 is the planned instrument. An **interim** license decision (or at minimum an explicit `LICENSE-PENDING` notice stating intent and the RFC-0010 path) is needed now; the final matrix remains RFC-0010's job. Interim choice is a maintainer decision with Board awareness. |
| A-02 | **P1** | E | **`README.md` does not exist**, yet the bootstrap charter and `PROJECT_STATUS.md` both presume it as the entry document. A minimal README (what Open88 is, status warning, pointer to PROJECT_STATUS and SCOPE-001) suffices. Not created in this session because it was not among the commissioned deliverables. |
| A-03 | P2 | E | **Standards-naming divergence between FAR-001 and SCOPE-001.** FAR-001 plans "O88-M1, O88-E1, O88-P1, O88-C1, O88-T1, O88-V1…"; SCOPE-001 §6 plans "O88-MECH, O88-LINK, O88-AIM, O88-EVENT, O88-CONFIG, O88-CONFORM, O88-VERSION…". SCOPE-001 governs (precedence §10.1), but no document states the mapping, and a future reader of FAR-001 will search for standards that will never exist under those names. **Proposed minimum edit:** a short "historical naming" note appended to FAR-001's header block (marked as an editorial annotation, not a rewrite), plus the mapping table kept in this audit: M1→MECH, E1→LINK, P1→AIM, P2→EVENT, E2→MODULE, E3→(power: absorbed into LINK/MODULE, unresolved), E4→PEDAL, C1→CONFIG, F1→UPDATE, T1→CONFORM, V1→VERSION, R1→REG. The E3 (power) absorption is **not settled anywhere** — flagged as a gap for the O88-LINK/O88-MODULE RFCs. |
| A-04 | P2 | E/A | **Terminology: "adapter" vs. "AIM"; "keybed" undefined.** SCOPE-001 §1.4 adopts AIM (self-review W1: adoption pending ratification confirmation). FAR-001, GRAVEYARD.md (e.g., G-04, G-05), and the bootstrap charter use "adapter". FAR-001 also uses "keybed" pervasively (e.g., "Keybed Protocol" = SCOPE-001's W1 "AIM interface") without formal definition anywhere. **Proposed minimum edit:** one terminology note in README (once it exists) or in FAR-001's header: historical documents retain original wording; "adapter" and "keybed protocol" read as AIM and AIM interface; new documents MUST use SCOPE-001 §1.4 terms. Renaming inside GRAVEYARD entries is prohibited by the Graveyard's own immutability rule — do not edit them. Final term confirmation belongs to SCOPE ratification (W1), which is architectural. |
| A-05 | P3 | E | **No document-ID↔filename convention.** `spec/O88-SCOPE-001.md` matches its ID; FAR-001 lives at `ARCHITECTURE_REVIEW.md`; ADRs use `ADR-NNNN-slug.md`; RFC-0001 uses `RFC-0001.md`. Tolerable now; will not scale. Proposed: adopt "ID-first filenames" as a documented convention for future files; do **not** rename existing committed files (stability > cleanliness; FAR-001's path is already cited in ADRs and commits). |
| A-06 | P3 | A | **"G-17" disposition unconfirmed.** The RFC-0001 review raised a note styled G-17; it was not entered into GRAVEYARD.md on the reasoning that it recorded an assumption, not a rejected proposal (see ADR-0002, RFC-0001 §2). That reasoning is sound but is currently an editor's/Board-session judgment; it deserves one line of explicit Board confirmation (can ride along with any future Board session — no dedicated process needed). |
| A-07 | P3 | E | **Three repository layouts in circulation:** FAR-001 Part 8 (multi-repo organization: `spec/`, `conformance/`, `firmware/`…), the bootstrap charter (single repo: `charter/`, `governance/`, `standards/`, `rfcs/`, `reference/`…), and the actual tree. SCOPE-001 §3.1 classifies repository structure as informative (changeable without RFC). Resolved by the recommendation in §Structure below; committing this session's additions constitutes adoption of that recommendation, recorded here. |
| A-08 | P3 | D | **No default-branch/merge discipline.** All history lives on one working branch; no `main` exists; merge and review process is undefined. Correctly blocked on RFC-0002 (governance). Record only. |
| A-09 | P3 | D | **No `CONTRIBUTING.md` / DCO mechanism**, though FAR-001 Part 9 and SCOPE-001's governance direction presuppose DCO-based contribution. Premature before RFC-0002 defines the process; record only, revisit immediately after RFC-0002. |
| A-10 | P4 | D | **Single-repo reality vs. FAR-001's multi-repo plan.** FAR-001 Part 8 assumed an organization of repositories; the project is one repository. No action now; becomes real when the first reference implementation or conformance artifact arrives. The eventual split decision should be recorded (ADR) when taken. |
| A-11 | P4 | D | **Provisional-board membership undefined.** SCOPE-001 §10.6 and the ADRs attribute decisions to "founding maintainer(s)" without naming them. Acceptable during bootstrap; RFC-0002 must make decision authority explicit. |
| A-12 | P4 | E | **Minor citation-style drift:** "Part N" vs "§N" for FAR-001 references (e.g., GRAVEYARD G-04 cites "FAR-001 §6" where sibling entries cite "Part 12"). Cosmetic; fix opportunistically only if the files are edited for other reasons — GRAVEYARD immutability applies to entry *content*, and citation-style normalization there is not worth testing that rule. |

**Duplicated concepts (reviewed, no action needed):** the Graveyard template appears in FAR-001 Part 15 and in GRAVEYARD.md's preamble (GRAVEYARD.md is operative; FAR-001 is the design rationale); versioning philosophy appears in FAR-001 Part 9 and SCOPE-001 §9 (SCOPE governs); constitutional principles appear in FAR-001 and SCOPE-001 §2 (SCOPE governs). These are acceptable advisory/normative pairs under the §10.1 precedence chain, not conflicts.

**Dangling references (verified):** all planned-but-absent artifacts referenced from SCOPE-001 (§6 standards, §11 RFCs) are explicitly labeled as planned — acceptable. RFC-0001's previously dangling existence is resolved by the backfill. No references to files claimed to exist but absent were found, with the deliberate exception of `README.md` (A-02), which PROJECT_STATUS flags inline.

## Prioritized Remediation List

1. **A-01** — interim license decision or LICENSE-PENDING notice *(maintainer, this week; final via RFC-0010)*
2. **A-02** — minimal README.md *(maintainer approval; trivial to draft on request)*
3. **A-03** — FAR-001 historical-naming annotation + this audit's mapping table as the reference *(editorial, one small PR)*
4. **A-04** — terminology note (adapter/keybed → AIM) in README or FAR-001 header *(editorial; term confirmation itself stays with SCOPE ratification)*
5. **A-05** — document ID↔filename convention, forward-looking only *(editorial)*
6. **A-06** — one-line Board confirmation of the G-17 non-entry *(next Board session)*
7. **A-08, A-09, A-11** — fold into RFC-0002's mandate *(no separate action)*
8. **A-10, A-12** — defer; act only when triggered.

## Repository Structure Recommendation

**Recommendation: keep the current structure; no file moves.** The compelling-reason bar for moving any existing committed file is not met, and paths are already cited in ADRs, commit messages, and cross-references.

Adopted layout (this session's additions included), with the mapping to the bootstrap charter's aspirational layout recorded:

```
/                       PROJECT_STATUS.md, ARCHITECTURE_REVIEW.md (FAR-001),
                        GRAVEYARD.md            [root: entry + founding records]
/spec/                  normative standards      [≙ bootstrap "standards/"]
/rfcs/                  RFC record               [= bootstrap "rfcs/"]
/governance/adr/        decision records         [⊂ bootstrap "governance/"]
/docs/                  informative reports      [= bootstrap "docs/"]
```

Notes:

1. **`spec/` is retained as the standards home** rather than renamed to `standards/`. The bootstrap layout is explicitly aspirational ("should eventually resemble"), SCOPE-001 classifies structure as informative, and stability is preferred over cosmetic alignment. This mapping line is the record of that choice.
2. **Directories are created only when content exists for them.** `charter/`, `reference/`, `conformance/`, `tools/`, `diagrams/` from the bootstrap layout are *not* created now — each will be created by the work that first populates it (e.g., `conformance/` by the RFC-0008 skeleton). This follows the bootstrap's own rule against purposeless directories.
3. **GRAVEYARD.md and ARCHITECTURE_REVIEW.md stay at root.** They are founding documents with maximum visibility value, their paths are extensively cross-referenced, and the Graveyard's prominence is itself a design feature (P15). If a future reorganization RFC moves them, redirects/stubs MUST be left; until then, do not move.
4. **PROJECT_STATUS.md at root** is required by its function (first-read after README).

## Revision History

| Date | Change |
|---|---|
| 2026-07-19 | Initial audit: findings A-01…A-12, remediation list, structure recommendation. |
| 2026-07-19 | Remediation applied (same day, follow-up session): A-01 — `LICENSE-PENDING.md` interim notice (final licensing remains RFC-0010); A-02 — `README.md` created; A-03/A-04 — editorial annotation added to FAR-001 header (naming map + terminology), terminology note in README. RFC-0002 drafted (Proposed), carrying the A-08/A-09/A-11 items as in-scope. Findings text above left unmodified as the point-in-time record. |
