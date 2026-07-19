# O88-SCOPE-001 — Scope and Boundaries of the Open88 Standard

| | |
|---|---|
| **Document** | O88-SCOPE-001 |
| **Class** | Constitutional |
| **Version** | Draft 0.1 |
| **Status** | **DRAFT — NOT RATIFIED.** Ratification is blocked until: (a) a governance bootstrap (RFC-0002) defines who ratifies; (b) a public comment period of not less than 30 days has elapsed; (c) every provisional clause in this document carries explicit evidence conditions; (d) §3 classifications of licensing and trademark policy have received legal review. |
| **Authority** | Upon ratification, this document is superior to every other Open88 specification. It may be amended only by constitutional RFC (see §10). |
| **Language** | The key words MUST, MUST NOT, SHOULD, SHOULD NOT, and MAY are to be interpreted as described in RFC 2119 and RFC 8174. |

---

## 1. Purpose

### 1.1 The problem

Premium weighted piano actions are mechanical instruments of exceptional quality and multi-decade service life. The electronics attached to them — scanning boards, controllers, firmware, configuration software — have service lives an order of magnitude shorter, and are proprietary, undocumented, and unmaintained after discontinuation. When the electronics die, the instrument dies, though the instrument was never broken.

Open88 exists to sever that coupling. It standardizes the **interfaces** between a piano action, the electronics that observe it, the systems that interpret it, and the applications that configure it — so that each part can be replaced, repaired, or reimplemented independently, by anyone, for as long as the action itself survives.

### 1.2 Why a standard and not a product

A product dies with its vendor. The problem described in §1.1 *is* the death of products. Building a better product would reproduce the disease with newer packaging.

A standard, by contrast, permits redundancy of implementers. If interfaces are public, versioned, testable, and free to implement, then no single vendor's death — including the death of the Open88 project's own reference implementations — strands an instrument. The measure of Open88's success is not any device; it is the number of *independent* implementations that interoperate through its interfaces.

### 1.3 The mission, stated once

> **Extend the useful life of premium piano actions indefinitely, by ensuring that everything attached to them is replaceable through open, stable, testable interfaces.**

Every scope decision in this document derives from that sentence.

### 1.4 Terms

- **Action** — the electromechanical keyboard assembly, including its native sensors. The protected asset.
- **AIM (Action Interface Module)** — the hardware and firmware that observes one action and presents it through the Open88 interfaces. The role previously called "adapter." An action manufactured with native Open88 interfaces embeds the AIM role; the AIM is a role, not necessarily a separate board.
- **Controller** — the system that interprets AIM observations into musical meaning, applies calibration and user preferences, and renders transports.
- **Application** — any software that interacts with an Open88 system through the configuration interface. Applications never see hardware (§5).
- **Module** — an optional performance-control peripheral (levers, wheels, ribbons, surfaces).
- **The waist** — the minimal set of normative interfaces defined in §4.
- **Normative** — required for conformance. **Recommended-Optional** — optional to implement; mandatory in form if implemented. **Informative** — reference material with no binding force. **Out of Scope** — Open88 takes no position and will accept no specification.

---

## 2. Design Philosophy

The following principles are constitutional. A proposal that violates one of them is not merely wrong; it is out of order until the principle itself is amended.

- **P1 — The piano action is the instrument.** Everything in Open88 exists to serve the action. Nothing in Open88 may shorten its life, restrict its use, or subordinate it to any electronic component.
- **P2 — Everything except the action is replaceable.** Any component other than the action — including every reference implementation and every artifact produced by this project — MUST be replaceable by an independent implementation without loss of function.
- **P3 — AIMs observe; controllers interpret.** Musical meaning (velocity, notes, expression) MUST NOT be computed below the waist. AIMs report what happened and when. Interpretation is centralized where it can be improved for every instrument at once.
- **P4 — Applications never see hardware.** Software above the controller interacts only through the configuration and event interfaces. No application may depend on sensor topology, scanning method, or any hardware detail.
- **P5 — The standard defines interfaces; implementations are free within them.** Open88 specifies observable behavior at boundaries, never internal construction.
- **P6 — Reference implementations demonstrate; they never define.** Where a reference implementation and a specification disagree, the specification is correct. Normative behavior is fixed by specification text and test vectors, never by the habits of any codebase.
- **P7 — Products are not standards.** No product — including products built by Open88's maintainers — has any authority over the standard.
- **P8 — The waist stays narrow.** An interface enters the waist only by proving that interoperability between independently developed components is *impossible* without it. Useful is not the bar. Impossible-without is the bar.
- **P9 — Instance data travels with the instance; preference data travels with the user.** Calibration, identity, and history belong to the physical action/AIM and move with it. Preferences, curves, and mappings belong to the user's controller and survive keybed replacement.
- **P10 — Transports are renderings.** MIDI 1.0, MIDI 2.0, USB, DIN, and all future transports are lossy edge renderings of the internal event model. The core MUST remain buildable and testable with no transport present.
- **P11 — Configuration is data.** Configuration MUST be schema-validatable, migratable, and diffable. It MUST NOT be Turing-complete.
- **P12 — No dependency on the living.** A certified Open88 system MUST be fully functional when every external server, service, account, and vendor — including this project — has ceased to exist.
- **P13 — The owner outranks the vendor.** Owners MUST be able to replace the firmware in certified devices. Provenance signing is encouraged; enforcement against the owner is prohibited.
- **P14 — Evidence before freezing.** No interface may be frozen before two independent implementations interoperate through it. No numeric requirement may be frozen before measurement.
- **P15 — Rejections are recorded.** Rejected proposals enter the Graveyard with steelmanned rationale and falsifiable reconsideration conditions. The Graveyard binds future proposals.
- **P16 — Standards evolve slowly; references evolve quickly.** The two cadences MUST never be coupled.
- **P17 — One standard, parameterized.** Variation (key count, sensor class, module population) is expressed through declared parameters and capabilities, never through sibling specifications.

---

## 3. Scope

### 3.1 Classification of items

| Item | Classification | Reason |
|---|---|---|
| Mechanical mounting interface (datums, rail/hole patterns, envelopes, apertures) | **Normative** | Physical interchange of actions and enclosures is impossible without shared reference geometry. Values frozen only after measured survey (P14). |
| AIM interface (link + protocol + descriptor, as a whole) | **Normative** | This is the waist itself (§4). |
| Electrical connector specification (AIM link) | **Normative** | Independent AIMs and controllers cannot mate without it. Pin-level content deferred to O88-LINK; the *category* is constitutionally normative. |
| Action discovery and identification (descriptor) | **Normative** | P9 and plug-interoperability are impossible without self-description. Behavior MUST key on declared capabilities, never on identity (§5.4). |
| Event model | **Normative** | The shared vocabulary of every layer. Waist. |
| Timestamp specification | **Normative** | Part of the event model; interpretation without source timing is fiction. |
| Latency requirements | **Normative category, provisional values** | "Premium" must be measurable or the mark is decorative. Values MUST NOT freeze before rig evidence; each provisional value carries an evidence condition and expiry. |
| Jitter requirements | **Normative category, provisional values** | Same as latency. |
| Configuration schema | **Normative** | User data portability across decades and vendors requires one schema with binding migration rules. |
| Calibration schema (format and ownership rules) | **Normative** | P9 is unenforceable without a defined format and storage locus. Calibration *algorithms* are informative; only format, ownership, and application semantics are normative. |
| Action health metadata (odometer, wear/health fields) | **Recommended-Optional** | High ecosystem value (secondhand trust), but mandating it on all AIMs burdens minimal implementations. If implemented, format MUST conform. |
| Diagnostic protocol | **Split** | The minimal error/fault model inside the AIM protocol is **Normative** (a link that cannot report failure cannot be conformance-tested). Extended self-test and reporting are **Recommended-Optional** with normative format. |
| Firmware update protocol | **Normative properties, Recommended-Optional mechanism** | The properties — owner-updatable, unbrickable, standard transport, no vendor-exclusive tooling — are normative (P13). The concrete mechanism (DFU/UF2-class) is recommended, since mandating one mechanism across all silicon is implementation capture. |
| USB MIDI implementation | **Normative (controllers)** | One universal, driverless transport must exist or "works with everything" is false. USB-MIDI class compliance is the only candidate with that property today. |
| DIN MIDI implementation | **Recommended-Optional** | Forty-year installed base; trivial cost; not load-bearing. If implemented, MUST conform to the O88 rendering. |
| MIDI 2.0 support | **Recommended-Optional** | If implemented, MUST follow the standard rendering of the event model. Expected to migrate toward Normative in a future major revision; the event model MUST NOT depend on that migration. |
| Desktop configurator | **Informative** | An application (P4, P7). One reference client exists to prove the configuration protocol. |
| Web configurator | **Out of Scope** | Ecosystem product territory. The configuration protocol makes it possible; the standard owes it nothing further. Browser API availability is not a dependency Open88 may take (P12-adjacent). |
| Reference controller PCB | **Informative** | P6. Interfaces it exposes are normative; the board is not. |
| Reference AIM PCB(s) | **Informative** | Same. |
| Reference firmware | **Informative** | Behavior pinned by normative test vectors; code has no authority (P6). |
| Composer surface / Production surface | **Out of Scope** | Products. The module interface (below) is the standard's entire obligation to them. |
| Studio drawer | **Out of Scope** | Furniture. |
| Mechanical CAD (reference brackets, survey drawings) | **Informative** | Demonstrations of O88-MECH. Chassis and cosmetic design are Out of Scope. |
| Module interface | **Normative category, content deferred** | Scope is decided now (control-class modules only); the physical/bus selection MUST NOT freeze before comparative prototype evidence (P14). |
| Pedal input specification | **Normative** | Pedals are part of the instrument's expressive core; vendor quirk chaos here is precisely what standards exist to end. |
| Conformance testing | **Normative** | The conformance suite and its test vectors are the operational definition of "Open88." A standard without executable conformance is a press release. |
| Certification requirements | **Normative** | The meaning of the mark. Includes P13 as a certification condition. |
| Repository structure | **Informative** | Project practice. May change without RFC. |
| Governance | **Normative (constitutional)** | Process legitimacy is what makes the standard credible beyond its founders. |
| Licensing policy | **Normative (policy)** | The license matrix is binding project policy; subject to legal review before ratification. |
| Trademark policy | **Normative (policy)** | The only enforcement lever an open standard has. Subject to legal review before ratification. |

### 3.2 Scope change control

Any RFC that adds, removes, or reclassifies an item in §3.1 is a **constitutional amendment** and follows the elevated process in §10. Classifications do not drift; they are moved deliberately or not at all.

---

## 4. The Open88 Hourglass

```
        many products, applications, transports, surfaces        (free to churn)
   ══════════════════════════ THE WAIST ══════════════════════════
   W1  AIM Interface        — link, protocol, descriptor, time sync
   W2  Event Model          — typed, timestamped, high-resolution events
   W3  Configuration        — protocol, schema, profiles, migration rules
   W4  Mechanical Interface — datums, mounting, envelopes, apertures
   ══════════════════════════════════════════════════════════════════
        many actions, sensor technologies, AIM implementations    (free to churn)
```

**Below the waist:** every piano action ever made or yet to be made; every sensing technology (discrete contacts, optical, Hall, future); every AIM implementation, including future factory-native ones and future retrofit sensing.

**Inside the waist:** the four contracts W1–W4, their conformance definitions, and nothing else.

**Above the waist:** controllers' interpretation engines, all transports, all applications, all modules and surfaces, all products.

**Why the waist must remain narrow:** every contract in the waist is a promise made to strangers for decades. Each addition multiplies the conformance surface, constrains every present and future implementer, and can never be cleanly withdrawn (a removed promise strands hardware). The waist is therefore governed by the **waist test** (P8): an interface is admitted only on proof that independently developed components *cannot interoperate without it*. Everything that merely helps lives above or below, where it can be replaced.

---

## 5. Architectural Layers

| Layer | Name | Responsibility |
|---|---|---|
| M | Mechanical | Physical interchange: datums, mounting, envelopes, apertures. |
| S0 | Sensing (Action + AIM) | Observe the action; timestamp at source; stream raw sensor events; hold instance data (identity, calibration, history); declare capabilities. |
| S1 | Link | Carry S0 events, descriptor exchange, time synchronization, and the fault model between AIM and controller. |
| S2 | Interpretation (Controller) | Convert observations to musical meaning: velocity, calibration application, mapping, pedal semantics, profiles, diagnostics assembly. |
| S3 | Rendering | Translate musical events to/from transports (USB-MIDI, DIN, MIDI 2.0, future); expose the configuration protocol endpoint. |
| S4 | Application | Configure, monitor, and manage via the configuration protocol exclusively. |

### 5.1 Information permitted to cross boundaries

- **M ↔ all:** geometry only.
- **S0 → S1 → S2:** raw timestamped sensor events, capability declarations, instance data, fault reports.
- **S2 → S3:** musical events and device state; **S3 → S2:** configuration operations and transport-agnostic input.
- **S3 ↔ S4:** configuration protocol messages and rendered musical data only.

### 5.2 Information that MUST NOT cross boundaries

1. **Musical interpretation MUST NOT occur below the waist.** No velocity, no notes, no expression semantics in S0/S1. (P3)
2. **Hardware topology MUST NOT be visible above S2.** Applications and transports see capabilities, events, and configuration — never matrices, sensors, pins, or scanning methods. (P4)
3. **Preference data MUST NOT be stored below S2; instance data MUST NOT be stored above S1.** (P9)
4. **Behavior MUST NOT branch on identity.** Every layer above S0 keys behavior on *declared capabilities*, never on vendor or model identifiers. Identity exists for humans, registries, and records — not for `if (model == X)`. A conformance suite SHOULD detect and fail identity-conditional behavior.

Rules 1–4 are constitutional invariants of equal rank with §2.

---

## 6. Normative Standards (planned)

Responsibilities only; none of these documents exists yet, and none may freeze except per P14.

| Standard | Responsibility |
|---|---|
| **O88-GOV** | Governance: decision authority, RFC lifecycle, ratification, amendment, Graveyard maintenance, registry authority, foundation path. |
| **O88-SCOPE** | This document. |
| **O88-EVENT** | The event model: event types, semantics per sensor class, timestamp units and discipline, extension and reserved ranges. |
| **O88-AIM** | The AIM protocol: framing, descriptor content, capability declaration, instance-data storage semantics, time synchronization, minimal fault model. |
| **O88-LINK** | The AIM electrical link: connector family, pinout with reserved positions, power delivery and limits, signaling, ESD/EMI floor. |
| **O88-CONFIG** | Configuration protocol, schema, profile format, calibration format and ownership semantics, migration obligations. |
| **O88-PEDAL** | Pedal input electrical behavior, polarity handling, continuous (half-damper) semantics, calibration semantics. |
| **O88-MODULE** | Module interface: scope, latency classes, discovery, power declaration. Physical selection deferred pending evidence. |
| **O88-UPDATE** | Firmware update and recovery properties: owner access, unbrickability, standard transports, provenance signing. |
| **O88-CONFORM** | Conformance suite governance, canonical test vectors, measurement methodologies, performance floors (values evidence-gated), certification tiers. |
| **O88-REG** | Identifier registry: vendor, action model, module identifiers; allocation and reclamation process. |
| **O88-VERSION** | Versioning and compatibility policy binding all of the above (§9 is its constitutional seed). |
| **O88-MARK** | Trademark and certification policy. |

## 7. Reference Implementations (informative by definition)

The project intends to maintain, as demonstrations only: a reference controller firmware and portable core library; a reference AIM firmware (protocol executor); reference controller and AIM boards; a capture corpus and replay/simulation tooling; a command-line reference configurator; reference brackets and survey drawings; developer tooling.

**Why these are intentionally not part of the standard:** P2 requires that every one of them be replaceable; P6 denies them authority; P16 requires them to iterate at implementation speed. A reference implementation holds no privileged status in conformance: **it passes the suite; it does not define the suite.** The single exception of authority is the canonical test-vector set, which belongs to O88-CONFORM (normative) — vectors are specification, even though the tools that execute them are implementations.

## 8. Explicitly Out of Scope

Open88 will accept no specification for the following. Established Graveyard entries are cited; they bind per P15.

| Item | Why | Record |
|---|---|---|
| Sound generation | Competes with adopters; taste and DSP churn; waist ends at events. | G-01 |
| Audio interfaces | Foreign discipline; zero waist synergy. | G-02 |
| Cloud dependencies, accounts, telemetry | Violates P12. | G-03 |
| Passive (unintelligent) AIM class | Would force worst-case scanning into every controller forever. | G-04 |
| Interpretation below the waist | Violates P3; core invariant. | G-05 |
| Wireless in the real-time path | Physics, batteries, radio churn vs. 20-year determinism. | G-06 |
| General-purpose OS required in the note path | Boot, determinism, maintenance treadmill. | G-07 |
| Owner-locked boot | Violates P13. | G-08 |
| Marketplace/app-store infrastructure | Governance sinkhole unrelated to interoperability. | G-09 |
| Turing-complete configuration | Violates P11. | G-10 |
| Cloud profile sync | Profiles are files; G-03 applies. | G-11 |
| Feature-gated certified firmware | Poisons the secondhand market the mission serves. | G-12 |
| Machine-learned normative behavior | Not reviewable or reproducible from spec text. | G-13 |
| Per-key-count sibling standards | Violates P17. | G-14 |
| MIDI-shaped internal event model | Transports are renderings (P10). | G-15 |
| Universal chassis as standard | Interfaces are the standard; enclosures are products. | G-16 |
| MCU/silicon requirements, PCB layouts, UI design, DAW-specific behavior, vendor-exclusive parts | Implementation capture; P5, vendor neutrality. | — |

## 9. Versioning Philosophy

1. **Per-document versions.** Every standard versions independently (semantic versioning). **Platform Levels** — small integers, changed rarely — name coherent, certified-together sets of document versions. Marketing names never appear in conformance.
2. **Compatibility is negotiated, never sniffed.** Implementations declare capabilities; peers adapt to declarations. Version numbers identify documents, not behaviors.
3. **Unknown data MUST be ignorable, never fatal.** Every wire format, schema, and descriptor MUST define skip rules for unrecognized fields and types. This single rule is what makes minor versions possible.
4. **Minor versions are strictly additive.** An older conforming peer MUST continue to function, ignoring additions.
5. **Major versions may break — expensively.** A breaking revision MUST ship with a migration path in the same release, and the prior major remains supported for not less than 24 months.
6. **Deprecation is announced, scheduled, and survivable.** Nothing is removed while certified field hardware depends on it without a shipped migration.
7. **Extensions are legal without permission.** Reserved vendor namespaces exist in every extensible surface. An extension may be promoted to the standard by RFC after two independent implementations. Use of ranges reserved for the standard fails conformance.
8. **Experiments expire.** Experimental specifications are non-normative, clearly marked, and carry mandatory sunset dates. An experiment that never ends is a standard nobody reviewed.
9. **Conformance is versioned with the specifications.** Devices certify against a Level; suites pin document versions; certification records state both.

## 10. Governance Relationship

1. **Precedence:** O88-SCOPE-001 > numbered standards > accepted RFCs (which amend standards) > reference implementations > all other artifacts. Specification text and canonical vectors prevail over any implementation's behavior.
2. **RFCs** are the sole mechanism for normative change. Every RFC MUST declare which §3.1 classifications it touches; touching one invokes the constitutional amendment process (elevated review, longer comment period, higher approval bar — defined in O88-GOV).
3. **Reference implementations** carry no authority and may not be cited as justification for normative change without accompanying evidence (P14).
4. **The Graveyard** binds: proposals resurrecting an entry MUST cite it and satisfy its reconsideration conditions.
5. **Architecture reviews** advise; RFCs decide; ratification per O88-GOV.
6. **Bootstrap clause:** until O88-GOV is ratified, the founding maintainers act as a provisional board whose every decision is recorded as a public ADR and is subject to reaffirmation under the ratified governance. This document itself MUST be re-ratified under O88-GOV once that document exists.

## 11. Future RFC Roadmap (ranked)

1. **RFC-0002 — O88-GOV bootstrap.** Nothing else can be *ratified* until someone can ratify. Minimal viable governance first.
2. **RFC-0003 — O88-EVENT draft.** The most load-bearing technical contract; every other spec consumes its vocabulary.
3. **RFC-0004 — O88-AIM protocol and descriptor draft.** The waist's largest contract; co-evolves with RFC-0003.
4. **RFC-0005 — Capture format and evidence program.** Defines the recording format, corpus, and rigs that gate every freeze (P14). Evidence infrastructure precedes the things it must judge.
5. **RFC-0006 — O88-CONFIG schema and migration discipline.** Must exist before any implementation stores anything, or migration debt begins at day one.
6. **RFC-0007 — O88-LINK electrical.** After bench evidence from RFC-0005's program begins to arrive.
7. **RFC-0008 — O88-CONFORM skeleton.** Suite structure, vector governance, and measurement methodology — before performance values exist to argue about.
8. **RFC-0009 — O88-MECH survey program.** The measurement campaign across candidate actions that must precede all dimensions.
9. **RFC-0010 — Licensing, trademark, IPR ratification.** With counsel; before any public v1.0 attention.
10. **RFC-0011 — O88-REG bootstrap.** Cheap, and collision damage is permanent once third parties allocate informally.
11. **RFC-0012 — Module interface decision.** After comparative prototype evidence; deciding earlier would violate P14.
12. **RFC-0013 — O88-UPDATE properties.** Needed before the first certified device, not before the first prototype.

## 12. Open Questions

Identified, deliberately unanswered; each is future-RFC material.

1. Can a single AIM protocol span discrete-contact and continuous-position sensing without bifurcating into modes? (Gates the waist's unity; prototype evidence required.)
2. Where do release-velocity and repetition semantics live — event model or interpretation layer?
3. What clock-synchronization method is required, and what error bound is achievable over the candidate links?
4. Module physical interface: existing bus (USB-class) or dedicated link? What evidence decides?
5. Do AIM instance-data writes (calibration, odometer) require integrity protection, and how — without violating P13?
6. Are performance floors uniform, or classed (e.g., stage vs. archival) per Level?
7. How are multi-pin proprietary pedal units handled — AIM-like modules, or controller-side inputs only?
8. Multi-AIM systems (dual-manual, pedalboard instruments): in scope for v1, or a declared future extension?
9. Key-count parameter bounds and note-mapping rules for non-88 actions (P17 mechanics).
10. Profile portability semantics across controllers with differing capabilities: what degrades, and how is degradation declared?
11. What is the *minimal* normative fault model in O88-AIM — the smallest set of failures every implementation must report?
12. Is one mechanical rail pattern achievable across surveyed actions, or does O88-MECH standardize datums plus per-family brackets only?
13. When and under what criteria does trademark and specification custody transfer to a neutral foundation?
14. What are the certification obligations of firmware *forks* — does the mark attach to hardware, firmware, or attested combinations?

---

## Annex A — Pre-Drafting Disclosure (as required by the commissioning proposal)

**Unknown at time of drafting:** no dimensional survey of candidate actions exists; no timing, power, or link measurements exist; no second implementer exists; no legal review of licensing/trademark classifications has occurred; no governance body exists to ratify.

**Assumptions made, classified:**

| # | Assumption | Class | Handling |
|---|---|---|---|
| D1 | The hourglass with four waist contracts is the correct decomposition | Architectural (a choice, not a fact) | Constitutional; revisable only by amendment |
| D2 | Observe/interpret split; instance/preference data split; transports-as-renderings; config-as-data | Architectural | Constitutional (P3, P9, P10, P11) |
| D3 | One AIM protocol can span all sensor classes | Empirical | MUST be prototype-validated (Open Question 1) before O88-AIM freezes |
| D4 | Active-AIM economics remain trivial (MCU cost ≪ system cost) | Empirical, currently overwhelming | Recorded; G-04 reconsideration clause covers collapse |
| D5 | Specific latency/jitter/power/dimension values | Empirical | MUST NOT become normative until measured (§3.1 provisional-value clauses) |
| D6 | USB-MIDI class remains the universal driverless transport | Empirical, slow-moving | Normative today; P10 contains the blast radius of its eventual death |
| D7 | A measurement/evidence program (captures, rigs, survey) will exist | Programmatic | RFC-0005/0009 are its commissioning instruments |

**Never normative until validated:** all numeric performance values; connector and pinout selections; module bus selection; all mechanical dimensions; clock-sync error bounds.

---

*End of O88-SCOPE-001 Draft 0.1.*
