# Open88 — Founding Architecture Review

| | |
|---|---|
| **Document** | Open88 Founding Architecture Review (FAR-001) |
| **Author** | Chief Systems Architect |
| **Date** | 2026-07-18 |
| **Status** | For discussion. Nothing in this document is frozen. Nothing in the project is frozen. |
| **Scope** | The Open88 charter, vision, and proposed four-layer architecture as presented at Day Zero |

> **Editorial annotation — added 2026-07-19, after this review was written** (repository audit findings A-03/A-04; the original text below is unmodified). This document is advisory. Where it differs from `spec/O88-SCOPE-001.md`, SCOPE-001 governs (its §10.1). Two reading notes:
>
> 1. **Standards naming.** The planned standards named here were renamed in SCOPE-001 §6. Mapping: O88-M1 → O88-MECH · O88-M2 → O88-MECH (apertures) · O88-E1 → O88-LINK · O88-E2 → O88-MODULE · O88-E3 (power) → absorbed into O88-LINK/O88-MODULE (*absorption not yet formally settled — flagged for those RFCs*) · O88-E4 → O88-PEDAL · O88-P1 → O88-AIM · O88-P2 → O88-EVENT · O88-C1 → O88-CONFIG · O88-F1 → O88-UPDATE · O88-T1 → O88-CONFORM · O88-V1 → O88-VERSION · O88-R1 → O88-REG.
> 2. **Terminology.** "Adapter" and "Keybed Protocol" in this document read as **AIM (Action Interface Module)** and **AIM interface** per SCOPE-001 §1.4.

---

## 0. Executive Summary

**The mission is approved. The architecture, as drafted, is not — because it is not yet an architecture.**

What you have written is a *component inventory* wrapped in a *philosophy*. Both are good. The philosophy — "the piano action is the instrument, everything else is modular" — is the correct founding idea, and it is strong enough to carry a twenty-year project. But an architecture is not a list of PCBs and firmware modules. An architecture is a set of **interfaces with invariants**: the contracts between components, the numbers those contracts guarantee (latency, resolution, power, dimensions), and the rules for how those contracts are allowed to change over decades. Almost none of that exists yet. At Day Zero, that is not a failure. It is exactly the thing to fix before the first PCB, the first line of firmware, and the first CAD model — which is why you were right to commission this review now.

The single most important idea in this review is this:

> **Open88 must be an hourglass, and the standard is the narrow waist.**
>
> The internet survived forty years of churn above (applications) and below (physical media) because everything passes through one narrow, stable waist: IP. Open88's waist consists of exactly four contracts:
>
> 1. **The Keybed Protocol** — how any sensing electronics talk to any controller.
> 2. **The Event Model** — what a "key event" *is*: units, resolution, timestamps, budgets.
> 3. **The Configuration & Profile Schema** — how settings are represented, stored, and migrated.
> 4. **The Mechanical Datum & Mounting Standard** — the reference planes and hole patterns that let any action live in any chassis.
>
> Everything above the waist (configurators, chassis products, surface modules, DAW integrations) and everything below it (specific actions, sensor technologies, adapter electronics, MCU silicon) must be free to churn without touching the waist. Anything you standardize that is *not* at the waist is weight you will carry for twenty years. Anything at the waist you *fail* to standardize is a fragmentation vector.

Measured against that principle, roughly a third of your proposed architecture is product design masquerading as standards work (universal chassis, drawer integration, surface modules with 150 mm faders, dual configurators), a third is correctly identified but underspecified (keybed adapters, configuration, firmware update), and the most important layer of all — the event model and its timing budgets — **is missing entirely**.

### Disposition of the proposed architecture

| Proposed component | Verdict | Rationale (short form) |
|---|---|---|
| Universal chassis | **Remove from standard** | Chassis are products. Standardize datums, envelopes, and mounting; let anyone build chassis. This is the actual ATX lesson. |
| Universal mounting rails | **Keep** | This *is* the mechanical standard. |
| Universal drawer integration | **Remove** | Furniture. Not a standards concern. |
| Universal side mounting | **Defer** | Envelope + fastener datum at most. |
| Replaceable keybed adapters | **Keep — promote** | The single most important component. Must be *active* (see §6). |
| Control module mounts | **Modify** | Standardize aperture + fastener pattern only. |
| Universal rear IO mounting | **Modify** | Standardize the aperture (ATX I/O-shield style), not a PCB. |
| Main Controller PCB | **Modify** | Reference design — informative, never normative. The standard is the interfaces it exposes. |
| Keybed Adapter PCB | **Keep** | Per-action; the protocol it speaks is the standard. |
| Control Module PCB | **Modify** | Bus spec is normative; boards are reference designs. |
| Rear IO PCB | **Remove** | Fold into controller or keep vendor-free; standardize the aperture. |
| Pedal PCB | **Remove** | Three jacks and an ADC. Spec the jack behavior; put it on the controller. |
| USB-C | **Keep** | Mandatory, class-compliant. |
| DIN MIDI | **Keep (recommended-optional)** | Costs ~$2; forty-year-old install base; do not make it load-bearing. |
| "Power" (undefined) | **Modify** | Needs an actual power architecture spec: rails, budgets, connectors, ESD floor. |
| Hardware Abstraction Layer | **Keep (internal)** | Engineering practice, not a public standard. |
| **Keybed Drivers (firmware)** | **Remove — collapse** | With a properly designed Keybed Protocol, this entire subsystem disappears from the controller. See §3, §6. |
| Velocity Engine | **Keep — constrain** | Lives in the controller *only*, defined by public test vectors. Never in the adapter. |
| Calibration Engine | **Modify** | Your data-ownership rule is wrong for calibration. See §1, assumption A4. |
| Pedal Engine | **Keep** | With a real pedal input spec behind it. |
| Control Module Layer | **Modify** | Merge with module interface; one abstraction, not two. |
| USB Stack / DIN MIDI stack | **Keep** | Transports are edge renderings of the event model. |
| Configuration Engine | **Modify** | The *protocol and schema* are the standard; the engine is an implementation. |
| Firmware Update System | **Keep — promote** | Bootloader/recovery behavior belongs in the standard. |
| Diagnostics | **Keep — promote** | Strategically undervalued. The "keybed health report" is your killer app for the salvage market. |
| Desktop Configurator | **Modify** | Ship exactly one reference client. The standard is the config protocol. |
| Web Configurator | **Defer** | Community territory once the protocol exists. Browser MIDI/USB APIs are Chromium-weighted today; do not couple the standard to them. |
| Open61 / Open73 / Open76 as siblings | **Remove** | One standard with `key_count` as a descriptor field. Do not fork the spec per key count. Brand later if marketing wants names. |

The remainder of this document follows your sixteen-part structure.

---

## Part 1 — Hidden Assumptions

These are the assumptions embedded in the charter that nobody has said out loud. Some are safe. Several are load-bearing and wrong.

**A1. "A clean boundary exists between the action and the electronics, and it sits at a connector."**
It does not. Premium actions contain electronics *inside the sacred zone*: contact strips, sensor flexes, and small PCBs that are wear items. Rubber-carbon contact strips degrade with use; they are the most common failure mode of the very actions you want to preserve. The honest boundary is not "mechanics vs. electronics" but **"the action and its sensing" vs. "everything downstream of sensing."** Draw the standard's boundary at *sensing output*, and design so that third-party replacement sensing (e.g., optical retrofit strips for actions whose OEM contact strips are unobtainable) can become first-class citizens later. That is not scope creep; in 2040 it will be the mission itself.

**A2. "Key scanning is generic enough to centralize in the controller."**
False, and this assumption silently dictates your worst architectural outcome. Actions differ in sensor count (2-contact, 3-contact), topology (matrix dimensions, diode orientation), electrical class (resistive contacts vs. optical vs. Hall, digital vs. analog), and timing requirements. If the controller scans raw matrices, the "universal" keybed connector must carry the worst case of every present and future action — pin counts, analog integrity, cable parasitics — and every new sensing technology breaks the pinout. The interface fossilizes at the physical layer, which is the layer least able to absorb change. §6 resolves this: adapters are active; the interface is a protocol, not a wiring harness.

**A3. "The keybed supplies mechanics; the controller owns *all* intelligence."**
Mostly right, and the instinct behind it (don't let smarts fragment into peripherals) is exactly correct. But taken literally it forbids the adapter from doing the one thing it must do: scan and timestamp at the source. The correct rule is sharper: **adapters may *observe and report*; only the controller may *interpret*.** Raw timestamped sensor transitions cross the wire. Velocity, calibration application, curves, and mapping never happen below the waist. Write that sentence into the constitution.

**A4. "Configuration belongs to the controller, never the keybed — replacing a keybed preserves every user preference."**
This conflates two different kinds of data and gets one of them wrong.
- *Preferences* (velocity curves, mappings, MIDI settings, profiles) describe the **user**. They belong to the controller. Your rule is right.
- *Calibration* (per-key sensor offsets, thresholds, compensation for wear and manufacturing tolerance) describes a **physical keybed instance**. If you replace the keybed, last year's per-key calibration is not merely useless — it is actively wrong. And if you move a keybed to a new controller, its calibration should travel with it.

Therefore: calibration and identity are stored **with the keybed** (in the adapter's non-volatile memory), preferences with the controller. A used Open88 keybed then arrives carrying its own identity, calibration history, and odometer — which transforms the salvage market. This is the review's most consequential correction of an explicit charter statement.

**A5. "Velocity is a uniform computation."**
Velocity from a 2-contact action, a 3-contact action, and a continuous-position sensor are different problems with different failure modes (repetition handling, bounce, release velocity). The event model must carry *sensor semantics* (which transition, which sensor class, when — in microseconds), not pre-chewed "velocity," so the controller-side engine can evolve per sensor class without wire-format changes.

**A6. "Premium actions will remain available."**
Roland, Kawai, and Yamaha actions are effectively **salvage-only** — harvested from donor instruments. Only Fatar sells premium actions new to the public (via distributors such as Doepfer). This asymmetry dictates your bootstrap strategy: the reference platform must target a *purchasable* action first (so contributors can actually build one) and a salvage action second (to prove the abstraction). It also means legal hygiene matters: pinouts documented by clean observation, no scanned service manuals, no dumped proprietary firmware, nominative-use-only of manufacturer trademarks.

**A7. "Performance is implied by the word 'premium.'"**
Nowhere does the charter state a number. Without normative latency, jitter, and velocity-fidelity requirements, "Open88-compatible" junk will erode the brand faster than any competitor could. A standard for premium actions without measurable performance floors is a logo, not a standard.

**A8. "USB-C and DIN MIDI are sufficient transports for decades."**
Probably true (DIN has survived forty years; USB thirty), but the safe version of this bet is architectural: transports are **lossy edge renderings** of an internal event model that is richer than any of them. Then MIDI 2.0/UMP, or whatever exists in 2040, is a rendering module — not a rewrite.

**A9. "We need both a desktop and a web configurator."**
Hidden assumption: that the configurator is the product surface. It isn't — the **configuration protocol and schema** are. Ship one reference client; let the ecosystem build ten more. (Reality check: browser hardware APIs — WebMIDI/WebUSB — are Chromium-weighted and politically unstable; a standard must not depend on them.)

**A10. "Modules need a new bus."**
Maybe. USB already exists, is self-describing, hot-pluggable, and will outlive us all. Inventing a proprietary module bus is exactly the kind of elegant-looking decision that dies in year three. The burden of proof is on the new bus. (§6 and Part 16 give the decision rule: real-time path gets a dedicated link; convenience path rides USB unless prototyping proves otherwise.)

**A11. "The ecosystem = Open61/73/76/88 as sibling standards."**
That is fragmentation with a friendly face. Key count is a **field in the keybed descriptor**, not a spec fork. One standard; many key counts; brand names are marketing's problem, later.

**A12. "One firmware, one MCU."**
Unstated but implied. Silicon dies (ask anyone who lived through the STM32 shortage). The standard must never name an MCU; the reference implementation must run on **two architectures from day one** to keep the HAL honest.

**A13. "The community will come."**
Communities come where they can participate cheaply. Every canonical artifact must be editable with free tools (KiCad for electronics, parametric open formats + STEP for CAD), and — critically — contributors must be able to develop *without owning a keybed*, via recorded capture corpora and simulators (Part 11).

**A14. "The controller is one physical box."**
Keep the *logical* role of "controller" distinct from any physical board from the start; it costs nothing now and preserves options (split controllers, integrated controller-in-chassis products) later.

---

## Part 2 — Architectural Risks

Ranked by expected damage over fifteen years.

**R1. Interface underspecification (the meta-risk).**
A component list with undefined contracts invites every implementer to invent the missing pieces differently. The first two independent implementations will define your de-facto standard by accident. *Mitigation:* freeze nothing until specified; specify nothing until two implementations have proven it (Part 9's two-implementation rule).

**R2. Distributed-firmware hell.**
Active adapters mean firmware in every keybed. If adapter firmware is clever, every protocol improvement requires flashing N adapter types in the field — the ecosystem ossifies. *Mitigation:* the Klipper pattern. Adapter firmware is a **dumb, feature-frozen protocol executor**: scan, timestamp, stream, store calibration, nothing else. All cleverness lives in the controller, which is one flash target. Klipper's MCU firmware barely changes year to year *by design*; steal that.

**R3. Configuration schema drift.**
Fifteen years of settings, migrated across firmware versions, controllers, and forks. Unversioned config is how projects strand their users. *Mitigation:* versioned schema from v0; migrations are mandatory deliverables of any schema change; CI replays a golden corpus of historical configs through every migration path forever.

**R4. Fragmentation by "compatible" junk.**
The QMK/Arduino lesson: the word "compatible" will be applied to anything. *Mitigation:* conformance test suite + certification tiers + a **registered trademark** enforced only on the mark, never on the tech. Trademark is the sole enforcement lever an open standard has. File it before v1.0 publicity, not after.

**R5. Governance bus-factor.**
Founder-owned standards die with founder attention (or credibility). *Mitigation:* staged governance (Part 9): BDFL with public ADRs → technical steering committee → foundation custody of trademark and IP. Start the paper trail on day one.

**R6. Legal exposure.**
Reverse-engineered pinouts (fine, if clean), manufacturer trademarks (nominative use only), patents on sensing methods (real risk for optical/Hall). *Mitigation:* written contribution rules (clean-observation only), an IPR policy requiring royalty-free licensing of contributions to the spec, Apache-2.0's patent grant on SDKs, defensive publication of novel techniques, and eventual membership in a defensive patent pool.

**R7. Supply-chain mortality.**
Donor actions dry up; MCUs EOL; connectors vanish. *Mitigation:* two-architecture rule (A12); connector selection criteria that require multi-source availability and 15-year procurement outlook; the sensing-retrofit path (A1) as the long-term answer to donor scarcity.

**R8. Performance erosion through layering.**
Every abstraction you add taxes a budget measured in microseconds. *Mitigation:* normative end-to-end latency/jitter budgets, allocated per interface (Appendix A), enforced by hardware-in-the-loop regression rigs, forever.

**R9. Scope creep into a product company.**
The charter already contains it: 150 mm orchestral faders, OLED labels, transport modules, composer surfaces. That is a MIDI-controller product line smuggled into a standards project. It will consume your best contributors on work that does not defend the waist. *Mitigation:* the Graveyard (Part 15), a charter boundary (Part 12), and the six-month "do not build" list (Part 16).

**R10. Premature freezing under launch pressure.**
The v1 rush is where twenty-year mistakes are made. *Mitigation:* the standing rule — **no interface may be frozen until two independent implementations interoperate through it** (IETF's "rough consensus and running code," made binding).

**R11. Web-platform churn.**
WebMIDI/WebUSB availability is a browser-politics question you do not control. *Mitigation:* protocol-first configurators (A9); web client is one replaceable skin among several.

**R12. Reliability reputation.**
Pianos tour. Winter static, hostile stage power, ESD through a pedal jack. One viral "it crashed on stage" thread costs more than a year of features. *Mitigation:* electrical standard includes an ESD/EMI floor (target IEC 61000-4-2 level 4 contact on all external ports, automatic recovery without reboot) and conformance includes abuse testing.

---

## Part 3 — Unnecessary Complexity

Things currently in the charter that should be deleted or demoted, with reasons.

1. **The universal chassis.** Actions vary wildly in depth, height, mass, and mounting geometry. A chassis that fits everything fits nothing well, and you will burn years on it. ATX did not standardize the case; it standardized the *interfaces between* board, case, and PSU — hole patterns, apertures, envelopes. Do the same: datums, mounting rail pattern, per-action bracket adapters, maximum envelopes. Chassis become an ecosystem of products (flight-case builds, furniture builds, minimal skeletons) — which is more life, not less, for the project.

2. **Drawer integration and side-mounting standards.** Furniture. At most, reserve envelope allowances. Delete from the standard.

3. **Rear IO PCB and Pedal PCB as standardized boards.** A rear panel is an aperture; pedals are three TRS jacks and ADC channels. Standardize the aperture drawing and the jack electrical/behavioral spec. Boards are implementation.

4. **The "Keybed Drivers" firmware subsystem.** This is the big one. With an active-adapter protocol (§6), *the controller needs no per-keybed driver at all* — it speaks one protocol to every keybed ever made, and reads a descriptor for parameters. An entire subsystem in your firmware diagram evaporates. When a genuinely weird action needs custom handling, that weirdness is contained inside its adapter's firmware, invisible to the ecosystem. Deleting this layer is worth more than any feature you could add.

5. **Two configurators as core deliverables.** One reference client. The protocol is the product (A9).

6. **Surface modules in the core standard.** Park them. The standard's obligation is to make them *possible* (module interface + mounting apertures), not to design them.

7. **Sibling standards per key count.** `key_count` is a descriptor field (A11).

8. **"Control Module Layer" and "Module Interface" as separate concepts.** One module abstraction. A pitch/mod lever and a transport bar differ in latency class, not in kind; the interface should express latency class, not duplicate itself.

A note on what is *not* over-engineered: DIN MIDI. It costs two dollars and an opto-isolator, and it is the only transport here with a proven forty-year lifespan. Keep it as recommended-optional; never make it load-bearing.

---

## Part 4 — Missing Abstraction Layers

What the four-layer diagram omits — and most of what it omits is the actual standard.

1. **The Event Model.** The most important abstraction in the entire project, and it is absent. What is a key event? Answer required: typed, timestamped (microsecond units), high-resolution (≥16-bit values, MIDI 2.0-aligned), carrying raw sensor semantics below the waist and musical semantics above it, with reserved ranges for vendor extensions and future event types (continuous position, release velocity, aftertouch). Every engine, transport, and tool hangs off this definition. It must be the first thing specified and the last thing ever broken.

2. **The Keybed Protocol.** Implied by "keybed drivers," never named. The wire contract between adapter and controller: framing, transitions-with-timestamps, descriptor exchange, calibration storage access, error handling, versioned capability negotiation. This *is* interface #1 of the waist.

3. **The Keybed Descriptor (identity & self-description).** The EDID/USB-descriptor/Raspberry-Pi-HAT-EEPROM pattern: every adapter carries vendor ID, model ID, serial, key count, sensor class, capability bits, link parameters, calibration blob, and an odometer (per-key actuation counters — priceless for the used market). Plug-and-play is impossible without it; nobody has specified it.

4. **Time.** Adapter and controller have different clocks. Velocity accuracy of ~1% at fast strikes needs timestamp fidelity in the tens of microseconds. You need a clock-sync discipline at the protocol level (RTT-based sync, Klipper-style — a solved problem, but only if you admit it exists).

5. **Normative budgets.** Latency, jitter, scan rate, power. A multi-vendor system composes predictably only if each interface carries its allocated budget (Appendix A). "Premium" must be a number.

6. **Persistence & migration.** Not "Configuration Engine" (an implementation) but the schema, its versioning rules, and the migration obligation (R3).

7. **The Configuration Protocol.** The missing layer between engines and configurators: a documented request/response protocol (CBOR over a vendor USB interface; optionally tunneled over MIDI SysEx) that any client — desktop, web, CLI, DAW plugin — can speak. This is what makes "no mandatory drivers" and "no closed software" real.

8. **Power architecture.** "Power" is one word in the charter. Needed: rail definitions, per-port budgets, connector families, inrush rules, ESD floor, and the promise that a base system runs from USB-C alone.

9. **Diagnostics & health model.** A standard self-test and health-report format (per-key timing histograms, dead-sensor detection, odometer). Strategically, this is your salvage-market killer app: plug in a flea-market keybed, get a health certificate.

10. **The process layers.** ADRs, an RFC process, a conformance suite, an ID registry (vendor/model/module IDs, PCI-SIG style, allocated by pull request). Standards are 50% process; none of it is in the charter.

---

## Part 5 — Future Compatibility Risks

1. **MIDI 1.0 shaping the internal model.** If your event model is 7-bit because MIDI 1.0 is, high-resolution sensing is amputated at birth and MIDI 2.0 becomes a rewrite. Internal model ≥ MIDI 2.0 resolution; transports are lossy renderings (A8).

2. **Continuous-position sensing.** Optical/Hall sensing (already present in high-end actions) turns a key from a switch into a stream. If the Keybed Protocol cannot carry sampled position streams (~88 keys × 1 kHz × 16 bit ≈ 1.4 Mbit/s), it dies young. Spec the link PHY with an order-of-magnitude headroom over v1 needs (≥10 Mbit/s capable family, even if v1 runs at 2).

3. **Connector EOL.** Choose connector *families* with multi-decade, multi-source records (Molex Micro-Fit-class, JST-class, IDC); reserve pins in every pinout (the pins you reserve today are the compatibility you have in 2035); never allow the keybed connector and module connector to be mate-compatible.

4. **MCU EOL.** Never in the spec; two reference architectures always (A12).

5. **Schema stranding.** Covered (R3) — but note the subtle version: *implicit units*. A field named `delay` will be read as ms by one vendor and µs by another. Units live in field names and in the schema, from v0.

6. **Web APIs.** Do not couple the standard to WebMIDI/WebUSB availability (R11).

7. **The USB question in 2040.** USB-C will fade eventually. Because transports are edge renderings, the answer is a new rendering module, not a new architecture. Verify this property by construction: the core must build and pass conformance with *no USB stack present*.

8. **Salvage supply exhaustion.** The long game is A1's retrofit-sensing path: when OEM contact strips are unobtainable, Open88-certified replacement sensing keeps the actions alive. Design the protocol so a retrofit sensor strip is just another adapter. This is the difference between "we extended the life of old electronics" and "we made the actions immortal."

9. **Your own success.** If a manufacturer someday ships an action with a native Open88 link (no adapter), the standard becomes the primary interface, not the retrofit. Nothing in the protocol should assume an adapter exists — "adapter" is a role, not a required box.

---

## Part 6 — A Cleaner Layered Architecture

```
            ┌─────────────────────────────────────────────────────┐
  S4  APPS  │  Configurators (any), DAWs, dashboards, scripts     │   products
            └───────────────▲─────────────────────────────────────┘
                            │  Configuration Protocol (CBOR)  ← STANDARD (waist #3)
            ┌───────────────┴─────────────────────────────────────┐
  S3  EDGE  │  Transport renderings: USB-MIDI 1.0, MIDI 2.0/UMP,  │   thin, replaceable
            │  DIN MIDI, future transports                        │   (mappings are standard)
            └───────────────▲─────────────────────────────────────┘
            ┌───────────────┴─────────────────────────────────────┐
  S2  CORE  │  Controller engines: velocity, calibration apply,   │   reference impl;
            │  pedal, mapping, profiles, diagnostics, update      │   behavior fixed by
            │  (portable library + thin HAL, no HW deps in core)  │   public test vectors
            └───────────────▲─────────────────────────────────────┘
                            │  EVENT MODEL: typed, µs-timestamped,
                            │  ≥16-bit, versioned            ← STANDARD (waist #2)
            ┌───────────────┴─────────────────────────────────────┐
  S1  LINK  │  Keybed Protocol + Descriptor + clock sync          │ ← STANDARD (waist #1)
            │  (also: pedal input spec, module interface)         │
            └───────────────▲─────────────────────────────────────┘
            ┌───────────────┴─────────────────────────────────────┐
  S0  SENSE │  Adapters: scan, timestamp, stream raw transitions; │   dumb executors;
            │  store identity + calibration + odometer            │   impl free, protocol
            │  (2-contact / 3-contact / continuous / future)      │   conformance required
            └───────────────▲─────────────────────────────────────┘
            ┌───────────────┴─────────────────────────────────────┐
  M  MECH   │  Datums, mounting rails, brackets, envelopes,       │ ← STANDARD (waist #4)
            │  apertures                                          │
            └─────────────────────────────────────────────────────┘
```

**Rules that make this architecture, not a diagram:**

1. **Standards live at layer boundaries; implementations within layers are free.** The four waist contracts (S1 protocol, S1/S2 event model, S3/S4 config protocol+schema, M datums) are normative. Reference PCBs, engines, and apps are informative.
2. **Adapters observe; controllers interpret** (A3). No velocity computation below the waist, ever. Adapter firmware is a feature-frozen executor (R2).
3. **Exactly one adapter class: active.** No passive/matrix pass-through class. A second class would force every controller to carry matrix-scanning hardware forever, doubling the surface of the most important interface to save three dollars of microcontroller. Rejected (see Graveyard G-04).
4. **Two-tier connectivity.** The real-time path (keybed, pedals) uses dedicated, dumb, deterministic links. The convenience path (control modules, surfaces) uses the module interface — with USB as the default candidate unless M5 prototyping proves a dedicated bus earns its keep (Part 16, decision D5).
5. **The core builds with no transport present.** Enforced in CI, forever (Part 5, item 7).
6. **Calibration travels with the keybed; preferences with the controller** (A4).
7. **Everything self-describes.** Keybeds, modules, and controllers expose descriptors with capability bits; clients negotiate capabilities, never sniff versions.

Provisional physical-layer direction for the S0↔S1 link (to be validated in months 2–5, not frozen today): full-duplex differential serial (RS-422-class transceivers, $1, forty years of multi-source supply), 8-position latching polarized connector — 5 V, 5 V, GND, GND, TX±, RX± — with **two positions reserved**, base rate 2 Mbit/s, family headroom ≥10 Mbit/s (Part 5, item 2). Timestamps in microseconds at the adapter; RTT clock sync at the protocol layer.

---

## Part 7 — What Should Become Official Open88 Standards

Each candidate, with the belongs/does-not-belong reasoning the charter asked for. Naming convention: numbered standards documents, each with a conformance checklist and machine-readable artifacts (pinout tables, schemas, test vectors) as canonical.

| ID | Standard | Belongs? | Why |
|---|---|---|---|
| O88-M1 | Mechanical Datum & Mounting | **Yes** | Interop requires shared reference planes (key-front datum, keytop-height datum, mounting plane), a rail/hole pattern, per-action bracket definitions, and maximum envelopes. Without it, "any action in any chassis" is a slogan. Numbers must be *derived from a measurement survey of ≥4 real actions* before freezing — do not invent dimensions at a desk. |
| O88-M2 | Apertures (rear IO, module bays) | **Yes** | The ATX I/O-shield lesson: standardize the hole, not the board behind it. |
| O88-E1 | Keybed Electrical Link | **Yes** | Connector family, pinout (with reserved pins), power (5 V, ≤500 mA/adapter), signaling levels, ESD/EMI floor. |
| O88-P1 | Keybed Protocol & Descriptor | **Yes — the crown jewel** | The waist. Framing, raw transition events with µs timestamps, clock sync, descriptor (identity, sensor class, key count, capabilities, calibration, odometer), error model, versioned capability negotiation. |
| O88-P2 | Event Model | **Yes** | The shared vocabulary of every layer (Part 4, item 1). Versioned; reserved ranges; extension rules. |
| O88-E2 | Module Interface | **Yes, scoped** | One spec for control modules (latency-classed). Surfaces use the same interface later. Physical decision (USB vs. dedicated) deferred to prototyping; *scope* decided now. |
| O88-E3 | Power Architecture | **Yes** | Rails, budgets, base-system-on-USB-C guarantee, declared module budgets, ESD floor. |
| O88-E4 | Pedal Input | **Yes** | TRS jack behavior, ADC ranges, polarity autodetect, half-damper calibration semantics. Small, unglamorous, and the source of endless vendor quirks — exactly what standards are for. |
| O88-C1 | Configuration Protocol & Schema | **Yes** | CBOR request/response over USB vendor interface (+ SysEx tunnel, optional); CDDL-defined schema; units in field names; migration obligation. The profile format is part of this: a device-independent, documented file format so profiles outlive any controller. |
| O88-F1 | Firmware Update & Recovery | **Yes** | Unbrickable-bootloader requirement (ROM DFU or fallback partition), update over standard transport (DFU/UF2-class), release-signing for *provenance*, and — as a certification requirement — user-replaceable firmware. No tivoization wearing the mark. |
| O88-T1 | Conformance & Certification | **Yes** | Test vectors, capture-replay conformance, performance floors (Appendix A), certification tiers, trademark linkage. A standard without a conformance suite is a press release. |
| O88-V1 | Versioning & Compatibility Policy | **Yes** | Per-document semver; platform "Levels" (integer, rare) naming coherent sets; deprecation windows; capability negotiation rules. |
| O88-R1 | ID Registry | **Yes** | Vendor/model/module IDs. Allocation by pull request, no fee, use-it-or-lose-it. Boring, essential. |
| — | Firmware internal APIs (HAL, engine interfaces) | **No** | Internal engineering surface. Standardizing it freezes implementation detail and strangles refactoring. The *behavior* of engines is fixed by O88-T1 test vectors instead — conformance by observable output, not by code shape. |
| — | "Driver API" | **No — dissolved** | With O88-P1, per-keybed drivers cease to exist (Part 3, item 4). The protocol is the driver API. |
| — | Controller/adapter PCB designs, chassis designs, configurator apps, velocity curve *contents* | **No** | Reference implementations and content, not standards. (The curve *format* is in O88-C1; the curves themselves are data.) |
| — | MCU choice, RTOS choice, PCB layout rules | **No** | Implementation freedom; the two-architecture rule protects portability without standardizing silicon. |

---

## Part 8 — Repository Structure

One GitHub organization; **separate repos along release-cadence and authority lines**, because a spec must not be entangled with any implementation's release schedule, and a conformance suite must not live inside the thing it judges.

```
open88/
├── spec/                 # THE authority. Normative documents only.
│   ├── o88-m1-mechanical/     (drawings as parametric source + STEP + PDF)
│   ├── o88-p1-keybed-protocol/ (prose + machine-readable: CDDL, event tables,
│   ├── o88-p2-event-model/      pinout CSVs — canonical, code-gen source)
│   ├── o88-c1-configuration/
│   ├── ...
│   ├── rfcs/                  (RFC process lives here)
│   ├── adr/                   (architecture decision records)
│   └── graveyard/             (Part 15 — rejected decisions, immutable)
├── registry/             # ID allocations. PR-based. Machine-readable.
├── conformance/          # Test vectors, capture corpus (.o88cap), simulator
│                         # (o88sim), protocol exercisers. Pinned to spec
│                         # versions. Deliberately independent of firmware/.
├── firmware/             # Controller firmware: libopen88 core (no HW deps,
│                         # builds native for CI), thin HALs (≥2 MCU archs),
│                         # adapter executor firmware (small, frozen-ish).
├── hardware/             # Reference electronics. KiCad only. ERC/DRC + CI
│                         # fabrication outputs. Informative, never normative.
├── cad/                  # Reference mechanical: brackets, survey drawings.
│                         # Parametric open sources + STEP exports mandatory.
├── sdk/                  # Protocol libraries (C, Python, TypeScript),
│                         # code-generated from spec/ machine-readable files.
├── configurator/         # ONE reference client (protocol-first; CLI first).
├── docs/                 # Website, guides, tutorials. Informative. Normative
│                         # text lives in spec/ ONLY — one source of truth.
└── infra/                # CI definitions, HIL-rig tooling, dev containers.
```

**Why this shape:**

- **`spec/` standalone:** authority and cadence. Spec releases are rare and ceremonial; firmware releases are frequent. Entangling them lets implementation pressure mutate the standard silently. Machine-readable artifacts in `spec/` are the single source of truth from which `sdk/` code-gens — eliminating the classic drift between document and implementation.
- **`conformance/` standalone:** a test suite living inside the reference implementation tests the implementation against itself. Independence is what makes certification mean something. It pins spec versions explicitly.
- **`firmware/` monorepo-of-firmware:** QMK proves a firmware monorepo scales socially; controller + adapters + HALs share CI and release trains. The `libopen88` core building natively (host machine) is what makes CI fast and contributor-cheap (A13).
- **`hardware/` and `cad/` separate from firmware:** different tools, contributors, review skills, and CI (ERC/DRC vs. compilers). KiCad-only canonical (free tooling = participation).
- **`registry/` separate:** allocation authority with its own lightweight process; PR history *is* the allocation log.
- **CI everywhere, from week one:** spec (schema/link/IDL lint, test-vector consistency), firmware (two-arch build matrix + native-core tests + simulator conformance), hardware (ERC/DRC + fabrication artifact generation), conformance (self-checks + corpus integrity). Hardware-in-the-loop rigs join as self-hosted runners (Part 11).

---

## Part 9 — Governance Model

**Phases (pre-announced, so the transfer of power is a promise, not a crisis):**

- **Phase 0 — now:** Founders as maintainers (BDFL-style), but every architectural decision recorded as a public ADR from day one. Legitimacy later depends on the paper trail starting now.
- **Phase 1 — first third-party adapter merged:** Technical Steering Committee (3–5 people, at most one per employer), RFC process becomes mandatory for all normative changes.
- **Phase 2 — second manufacturer ships certified hardware:** move trademark + spec copyright custody into a neutral foundation (Linux Foundation / SFC-style umbrella). Announce this intention in year one; execute by year four even if it feels early. Standards bodies fail when one company owning the mark starts feeling unfair — pre-commit before there is anything to fight over.

**How standards evolve — the RFC lifecycle:**
Draft → Public discussion (≥30 days) → Final Comment Period (10 days, Rust-style) → Accepted / **Rejected-to-Graveyard**. Normative changes only by RFC. Editorial fixes by PR.

**The two-implementation rule:** no interface freezes at 1.0 until **two independent implementations** interoperate through it under the conformance suite. This is the single best anti-regret mechanism known to standards work.

**Breaking changes:** major-version bump; the previous major remains supported for **≥24 months**; a migration tool ships *in the same release* as the break — "no spec bump without a shipped migration path" is a hard rule, not an aspiration. Capability negotiation (descriptor feature bits), never version sniffing, so mixed-version systems degrade gracefully instead of failing.

**Extensions:** reserved vendor namespaces in the event model, descriptor, and config schema (`x-vendor-*` fields; reserved ID ranges). Extensions are legal without permission — that is the pressure-relief valve that prevents forking. An extension may be promoted to standard via RFC once two implementations exist. Undocumented use of *reserved-for-standard* ranges fails conformance.

**Fragmentation prevention — the honest answer:** you cannot forbid forks of open artifacts, and should not try. You prevent *harmful* fragmentation with (1) the conformance suite as the definition of "Open88," (2) the trademark as the only thing forks cannot take, (3) the extension valve above so vendors rarely *need* to fork, and (4) cheap certification — free or at-cost, results public. The moment certification becomes a revenue gate, vendors route around it and the mark dies.

**Contributor IP:** DCO (Developer Certificate of Origin, Linux-style), **no CLA**. A CLA enables future relicensing — which is precisely the betrayal vector contributors fear; its absence is a structural trust guarantee. Spec contributions additionally carry a royalty-free patent commitment (W3C-style IPR policy).

---

## Part 10 — Licensing

Different artifact classes, different jobs, different licenses. The unifying logic: **copyleft where cohesion of the commons matters; permissive where third-party (including proprietary) adoption of the *interfaces* matters; trademark — not copyright — as the compatibility enforcement tool.**

| Artifact | License | Why |
|---|---|---|
| **Firmware** (controller + adapter) | **GPLv3** | The QMK/Klipper/Marlin precedent: strong copyleft is *why* those ecosystems cohered instead of splintering into proprietary forks — and commercial vendors demonstrably ship GPL firmware anyway (Keychron/QMK, Creality/Klipper). GPLv3's anti-tivoization matches O88-F1's user-replaceable-firmware requirement: the legal layer and the certification layer say the same thing. |
| **SDK / protocol libraries** | **Apache-2.0** | The protocol must be implementable by *everyone*, including closed DAWs, plugins, and commercial controllers — otherwise the standard loses its network effects. Apache's explicit patent grant also quietly de-fangs contributor patent games (R6). GPL here would be self-sabotage. |
| **Reference hardware designs** (schematics, PCBs) | **CERN-OHL-S v2** | Strong reciprocal: derive from our reference controller, share back. Crucially paired with the next row — |
| **Interface definitions** (pinouts, mechanical interface drawings, connector specs) | **CERN-OHL-P v2** (permissive) | The split that makes commercial adoption possible: anyone may build a fully proprietary Open88-*compatible* product from scratch using the published interfaces, no strings; only *derivatives of our reference designs* owe reciprocity. Interfaces free, implementations reciprocal. This distinction is the difference between a standard and a club. |
| **CAD** (reference mechanical) | **CERN-OHL-S v2** sources; interface/datum drawings **CERN-OHL-P** | Same logic as hardware. |
| **Documentation & spec texts** | **CC-BY-SA 4.0** | Share-alike keeps improved documentation in the commons; forks are legal (openness) but cannot carry the trademark (compatibility control lives in the mark, not in copyright — do not use ND clauses, which would make the spec un-forkable and therefore not credibly open). |
| **Desktop configurator** | **GPLv3** | End-user application; ecosystem cohesion; no reason to permit proprietary capture of the reference client. |
| **Web configurator** (if/when hosted) | **AGPLv3** | Closes the SaaS loophole: anyone hosting a modified configurator service must publish their modifications. The only artifact where network use is the primary distribution mode. |
| **Conformance suite & test vectors** | **Apache-2.0** | Maximum reach: every vendor, including proprietary ones, must be able to run and embed it without legal review friction. Adoption of the *tests* is adoption of the *standard*. |
| **Trademark ("Open88", logo, "Open88 Certified")** | **Separate trademark policy** (not a copyright license) | The enforcement lever (R4). Certification grants the mark; the mark requires conformance + user-replaceable firmware + published interface compliance. Register early; assign to the foundation in Phase 2. |

---

## Part 11 — Testing Strategy

The theme: **conformance by observable behavior, defined by shared artifacts (captures and vectors), executable without owning hardware.**

**1. The capture corpus — the foundation.**
Define `.o88cap`: a versioned recording format for raw sensor transition streams captured (logic analyzer or adapter debug mode) from real actions, annotated with action model, key, and strike metadata. Build the corpus from day one (it is Month-1 work, before any firmware). The corpus is simultaneously: regression input, conformance input, the way a contributor in another country develops against a keybed they don't own (A13), and the ground truth that outlives every implementation.

**2. Simulation (CI tier, no hardware).**
`o88sim` replays captures as a virtual adapter speaking O88-P1. The `libopen88` core builds natively and runs against it. CI validates: protocol conformance, velocity-engine outputs against golden vectors (known capture → expected velocity stream, tolerance-banded), config schema migrations against the golden config corpus (every historical version, forever), and two-architecture firmware builds.

**3. Hardware-in-the-loop (self-hosted runners).**
- **Protocol exercisers:** cheap boards replaying captures *electrically* into real controller hardware; validate timing, sync, error recovery.
- **Actuation rigs:** a calibrated mechanical striker (falling-mass jig at first — dumb and repeatable; voice-coil later) on a reference action. Measures end-to-end: strike energy → MIDI output distribution. Regression bounds on velocity repeatability, latency, jitter (Appendix A). This is how you make "premium feel" a number instead of a vibe.

**4. Validating new keybeds (adapter bring-up path).**
(1) Submit descriptor + registry IDs; (2) capture corpus contribution for the action; (3) adapter passes protocol conformance against the exerciser suite; (4) timing validation (scan rate, timestamp fidelity vs. reference logic-analyzer truth); (5) power draw within E1 budget; (6) mechanical checklist: measured datums vs. O88-M1 declaration. Result artifacts are published — certification is reproducible, not anointed.

**5. Validating new modules.** Descriptor + registry ID; interface conformance; declared power budget verified; latency class verified.

**6. Mechanical compatibility.** Per-action bracket definitions carry measured datum reports; a physical go/no-go gauge design is published for chassis builders (cheap, printable, decisive).

**7. Electrical compatibility.** Conformance includes abuse: ESD per floor spec, hot-plug of modules, miswired pedal polarity, undervoltage brownout — device must recover without user intervention. Pianos live on stages; test like it.

**8. Regression & releases.** Golden vectors are versioned with the spec; any behavioral change requires a vector change reviewed as part of the RFC — behavior changes become *visible in diffs*. LTS firmware branches map to certified platform Levels.

**9. Certification tiers (O88-T1):**
- **Self-certified "Open88 Compatible":** run the public suite, publish the results artifact. Free, automated, honest.
- **"Open88 Certified" (trademark license):** community lab (maintainer-run rig farm) reproduces results; requires user-replaceable firmware and published interface compliance. Free or at-cost (Part 9).
- **Reference designs:** continuously certified by definition; they are the lab's own fixtures.
- Annual **plugfest** once ≥3 vendors exist — the cheapest interoperability instrument ever invented (USB-IF proved it).

---

## Part 12 — What Should NEVER Become Part of Open88

The permanent no-list. Each entry gets a Graveyard record with full rationale; summary here.

1. **Sound generation.** A synth engine makes Open88 a digital piano brand competing with its own adopters, drags in audio licensing and taste, and dies with DSP fashion. The waist ends at events. (G-01)
2. **Audio interfaces.** Different engineering discipline, different certification world, zero synergy with the mission. (G-02)
3. **Cloud dependency of any kind** — accounts, activation, telemetry, cloud profile sync. A 2045 instrument must work with zero servers alive. Profiles are files; users may sync files however they like. (G-03, G-11)
4. **Signed-firmware-only boot / any tivoization.** The mission is user sovereignty over hardware; a locked bootloader is the exact failure mode Open88 exists to escape. Release *signing for provenance*: yes. Boot *enforcement against the owner*: never certifiable. (G-08)
5. **Wireless in the real-time path.** Latency/jitter physics, batteries, radio certification, and 15-year protocol churn (how are your 2010 Bluetooth devices doing?). A wireless *accessory module* is someone's product; the keybed link is wired, forever. (G-06)
6. **A required general-purpose OS in the note path.** Boot-to-playable must be near-instant and deterministic; a Linux host in the core path imports an entire OS's maintenance burden into an instrument. MCU-class core, mandatory. Companion computers may do config — above the waist. (G-07)
7. **Turing-complete configuration.** Config is **data**, validatable and migratable. A scripting language in config is unfalsifiable state that no migration tool can ever reason about. Klipper macros are the cautionary tale. (G-10)
8. **DAW-specific behavior in the standard.** Mackie/HUI-style integrations are module-firmware products above the waist; the standard stays DAW-agnostic or it starts aging at DAW speed. (Charter already says this — it goes in the Graveyard so it *stays* said.)
9. **Feature-gated certified firmware.** Paid unlocks of capabilities present in hardware violate the repairability ethos and poison the used market the project serves. Not certifiable. (G-12)
10. **An app store / marketplace infrastructure.** Distribution platforms are governance sinkholes (curation, payments, liability) unrelated to the mission. Modules are hardware+firmware; people sell them wherever they like. (G-09)
11. **Nondeterministic ("AI") behavior as normative.** Curve *fitting* as an offline tool is math and fine; a normative behavior that cannot be conformance-tested deterministically cannot be in a standard. (G-13)
12. **Vendor-exclusive required components.** No standard shall require a part with a single source and no published second source path — this includes "our own" controller. The standard must survive every vendor, including us.

---

## Part 13 — Five-Year Retrospective (written from 2031)

*Style note: this is the honest retrospective I would expect to write if you execute the recommendations above imperfectly, which you will.*

Five years in: ~40 certified adapter designs covering 23 action models, four commercial controllers (two from companies we'd never heard of, which is the point), one manufacturer shipping an action with a **native Open88 link** — no adapter, straight from the factory. That last one was the day it stopped being a retrofit project.

**What became mistakes:**

- **We stood up certification a year too late.** In year one, a vendor shipped "Open88-compatible" hardware with a velocity feel we'd be embarrassed by. Reviews blamed *us*. The conformance suite existed; the trademark program didn't. We spent a year rebuilding brand trust that two weeks of trademark paperwork would have protected. *Lesson: the mark before the marketing.*
- **Config schema v1 had a field named `delay`.** One vendor read milliseconds, one read microseconds. The migration was easy; the forum archaeology was not. Units went into field names in v2, as the founding review told us to do on day zero, and we were sheepish about it.
- **We under-resourced the mechanical survey.** Chassis builders begged for tolerance data through year two while we polished firmware. Mechanical standards are slower and less fun than protocols, and they attract different contributors we didn't court early enough.
- **We kept the SysEx config tunnel "for DIN-only workflows."** Nobody had DIN-only workflows. It complicated three client implementations before we deprecated it. Speculative fallback paths are debt with a bow on them.
- **One reserved pin was not enough.** Continuous-position sensing arrived faster than expected (an optical retrofit strip, of all things — from a university lab). The differential pair had bandwidth headroom, so the protocol absorbed it — but connector pin budget got tight, and the adapter respin was avoidable. The review said reserve two; we reserved one; reserve *more than feels reasonable*.

**Which abstractions leaked:**

- **Pedals.** "Three TRS jacks" concealed a swamp of vendor polarity, taper, and half-damper quirks. The pedal autodetect table is now our wiki's hall of shame, and E4 rev 2 is the spec we should have written first, not fourth.
- **The descriptor grew warts.** Per-keybed special cases crept into the *configurator* as `if (model == ...)` — exactly the fragmentation the descriptor exists to prevent. Descriptor v2 moved those capabilities into declared fields; the audit that found 14 special cases is now a standing CI check that fails on model-conditional code.

**What aged poorly:** the assumption that contributors' scarcest resource was documentation. It was **hardware access**. The fix wasn't docs — it was the loaner program: instrumented actions shipping between contributors in flight cases, and the capture corpus for everyone else. Logistics turned out to be infrastructure.

**Where debt pooled:** the "temporary" Python conformance scripts are load-bearing (they always are); the actuation rig's calibration procedure lives in one maintainer's head — bus-factor one on the thing that defines "premium."

**What proved brilliant:**

- **Dumb adapters.** Adapter executor firmware v1.0.x is *still shipping essentially unchanged*. Every improvement in five years — better repetition handling, release velocity, the continuous-sensor engine — was a controller-side update. One flash target. The Klipper pattern paid for this entire project.
- **Calibration living with the keybed.** Used keybeds arrive with identity, calibration, and an odometer. The "health certificate" flow — plug in a flea-market find, get a per-key report — is the single most-cited reason people join. We accidentally built the trust layer for a secondhand market.
- **The capture corpus.** It outlived one full velocity-engine rewrite and is the first thing every new contributor touches. Test vectors turned "feel" arguments into diffs.
- **The two-implementation rule.** It delayed v1.0 by four months and prevented — we later counted — at least three interface mistakes that would have been permanent.

**What surprised us:** DIN MIDI ports are used by almost nobody and demanded loudly by everybody (keep shipping them; $2 well spent). The diagnostics engine, an afterthought in the founding charter, became the killer app. And the community's center of gravity was Fatar builds for two full years — purchasable hardware beats aspirational hardware every time — before salvage builds took over.

---

## Part 14 — Fifteen-Year Vision (2045)

**What made it work, looking back from 2045:**

- **The waist held.** USB-C is finally fading; the core never knew USB existed, so nobody cried. MIDI 2.0 took until the early 2030s to matter — and slotted in as the rendering layer it was always designed to be. Two full firmware rewrites happened; the capture corpus, event model, and test vectors passed through both untouched. The narrow waist is why a 2026 adapter still works, unmodified, on a 2045 controller.
- **The retrofit-sensing path became the mission.** The donor supply of 2020s actions thinned by the late 2030s — but by then certified replacement sensor strips existed, and "Open88" quietly changed meaning: from *rescuing actions from dead electronics* to *keeping actions alive indefinitely*. The decision that enabled it was made in 2026, in one sentence: draw the boundary at sensing output, and let a retrofit strip be just another adapter.
- **Actions now ship Open88-native.** Three manufacturers build the link in at the factory. The standard stopped being aftermarket and became the interface. That is the win condition, and it was won by the permissive interface licensing (CERN-OHL-P on interfaces) that let commercial vendors adopt without lawyers in the room.

**What nearly killed it:**

- **The year-6 governance wobble.** The founder stepped back mid-transition to the foundation; for nine months, nobody could sign a trademark license. The project survived on pre-written policy and the ADR trail. *Advice: execute the foundation transfer earlier than feels necessary. Paper beats presence.*
- **The patent assertion (year 8)** against optical sensing methods. Survived by: defensive publications filed since year one, Apache-2.0 patent grants across the SDK, the foundation's pool membership — and prior art from, of all places, the public capture-rig documentation. *Advice: publish everything, dated, always.*
- **A well-funded "open-ish" competitor (year 9)** with a slicker configurator and a locked bootloader. It looked existential for two years; then their company pivoted, their cloud died, and every one of their users needed exactly what Open88 was built to provide. We were kind about it. Membership doubled.

**Foundational in hindsight:** the event model's resolution headroom; the descriptor; the graveyard (which by 2045 has prevented the synth-engine debate approximately eleven times); DCO-no-CLA (three attempted acquisitions of "the project" failed on the simple fact that nobody owned relicensing rights); boring connectors.

**Advice sent back to 2026:** Freeze less. Measure more. Reserve more pins. Fund the test rig before the logo. Write the units into the field names. Ship the loaner program in year one, not year three. And keep the waist narrow — every time you are tempted to widen it, someone in 2045 pays.

---

## Part 15 — The Open88 Graveyard

**Design.** A permanent, version-controlled record of intentionally rejected ideas, instantiated at `GRAVEYARD.md` in the spec repository (seeded today — see the file accompanying this review) and growing via the RFC process: every *Rejected* RFC produces a Graveyard entry as a mandatory closing artifact.

**Entry template (normative):**

```
G-NN  <Idea, stated neutrally>
  Proposed because: <the real, legitimate motivation — steelmanned>
  Rejected because: <the architectural reason, not the political one>
  Would have introduced: <the specific complexity/failure mode>
  Reconsider if: <falsifiable conditions — or "never", justified>
  Record: <links: RFC, ADR, discussion>   Status: REJECTED <date>
```

**Maintenance rules:**

1. Entries are **immutable** — amended only by appending, never by editing history. A graveyard you can quietly rewrite is a graveyard that will be quietly rewritten.
2. Reopening requires a **new RFC that must cite the entry and demonstrate its "reconsider if" conditions are met**. This converts "let's discuss it again" (unbounded) into "here is new evidence" (bounded).
3. The PR/RFC template asks: *"Does this resurrect a Graveyard entry?"* — making the check structural, not heroic.
4. Each entry steelmans the proposal. A graveyard of strawmen persuades no one and will be relitigated forever.
5. Reviewed annually — not to reverse entries, but to check the "reconsider if" clauses against reality.

**Why preserving rejections matters:** (1) *Maintainer time is the scarcest resource in open source* — the same debate, rerun annually by newcomers acting in good faith, is how maintainers burn out; the graveyard converts each rerun into a link. (2) *Rejections encode invariants* — often more precisely than the accepted designs do; "no velocity below the waist" is legible mostly through what it forbids. (3) *It is the fastest onboarding document you will ever have* — reading what a project refused, and why, teaches its values faster than any manifesto. (4) *It keeps rejections honest* — writing "reconsider if" forces the rejectors to state conditions under which they would be wrong, which is the difference between engineering judgment and dogma.

Seed entries (full text in `GRAVEYARD.md`): built-in sound engine; audio interface; cloud/account dependencies; the passive adapter class; velocity computation in adapters; wireless keybed link; Linux-in-the-note-path; tivoized boot; app-store infrastructure; Turing-complete configuration; cloud profile sync; feature-gated firmware; normative ML behavior; per-key-count spec forks (Open61/73/76); MIDI-1.0-shaped internal event model; universal chassis as a standard.

---

## Part 16 — Final Verdict

**Verdict: the mission and philosophy are approved. The current architecture is NOT approved for freezing** — not because it is wrong, but because it is not yet the kind of thing that *can* be frozen: it is a component list whose interfaces, budgets, and lifecycle rules — the actual standard — are undefined. Nothing here is fatal, and Day Zero is precisely when this costs nothing to fix. That is the best position a standards project can be in.

### The ten decisions that MUST be resolved before a single PCB, line of firmware, or CAD model

Ranked. Each earlier decision constrains all later ones.

1. **Adopt the hourglass; name the waist.** Ratify that Open88's normative surface is exactly four contracts — Keybed Protocol, Event Model, Configuration Schema, Mechanical Datums — and that everything else is reference material. Every subsequent decision inherits from this one; skip it and the next nine have no frame.
2. **Fix the keybed boundary: active adapters only; adapters observe, controllers interpret.** One adapter class; raw timestamped transitions on the wire; **no velocity below the waist, ever**; adapter firmware as feature-frozen executor. This kills the "keybed drivers" subsystem, the distributed-update trap, and the fossilized-pinout trap in one decision. It is the project's single most consequential technical choice.
3. **Define the event model and time base with numbers.** Microsecond timestamps, ≥16-bit values, sensor-semantic events below the waist / musical events above, clock-sync method, and the normative latency/jitter/bandwidth budgets (Appendix A) that make "premium" measurable and multi-vendor systems composable.
4. **Fix data ownership: calibration and identity live with the keybed; preferences with the controller.** Requires the descriptor + adapter NVM + odometer. This corrects the charter's own rule (A4) and unlocks the salvage-market trust story.
5. **Scope the module strategy.** Now: control modules in-scope via one latency-classed interface; surface modules out of core. Defer only the *physical bus* choice (USB vs. dedicated) to month-5 prototype evidence — deferring the scope decision, by contrast, invites a product line to grow inside the standard.
6. **Scope the mechanical standard: datums + mounting + envelopes + apertures; chassis are products.** Commission the ≥4-action measurement survey *now*; freeze numbers only from measured data.
7. **Define the power architecture.** Rails (5 V base; auxiliary rail decision), per-port budgets, base-system-on-USB-C guarantee, ESD/EMI floor. Every PCB drawn before this exists will be redrawn.
8. **Ratify versioning, conformance, and certification — including the trademark.** Per-doc semver, platform Levels, the two-implementation freeze rule, self-cert vs. certified tiers, and trademark filing *before* v1.0 publicity.
9. **Ratify governance and IP.** DCO (no CLA), the license matrix (Part 10), the IPR/patent policy, RFC + ADR + Graveyard processes, ID registry, and the pre-announced foundation path.
10. **Fix the reference-platform policy.** Two MCU architectures from day one; KiCad/open-parametric-CAD as canonical formats; bootstrap on one *purchasable* action (Fatar-class) plus one salvage action of a different sensor class — two actions, or the abstraction is fiction.

### The first six months

**Guiding rule: interfaces before implementations; captures before code; two of everything before freezing anything.**

| Month | Milestone |
|---|---|
| **M1** | **Process online.** Repos, ADR/RFC/Graveyard templates seeded, DCO, licenses, registry skeleton, CI skeletons. Decisions 1–10 ratified as ADR-001…010. Acquire both target actions; begin the mechanical survey. Define `.o88cap`; build the logic-analyzer capture harness. |
| **M2** | **First capture corpus published** from real action #1 — before any protocol code exists, the ground truth exists. Keybed Protocol + Event Model v0 drafts. `o88sim` replays captures; conformance skeleton runs in CI. |
| **M3** | **First note.** Dev-board adapter (no custom PCB) streams action #1 live over draft protocol; dev-board controller renders USB-MIDI. End-to-end latency measured against Appendix A targets, published. |
| **M4** | **Velocity + config online.** Velocity engine v0 validated against corpus golden vectors; falling-mass jig gives repeatability numbers; per-key calibration v0 stored in adapter NVM; config protocol/schema v0 with CLI client — **including one executed schema migration (v0→v0.1) in CI**, so migration discipline exists before there is anything to migrate. |
| **M5** | **Second action integrated** (different sensor class). The protocol will bend — *this is the designed breakage window*; revise P1/P2 from friction evidence. Module-bus prototype data gathered (USB vs. dedicated) → decision D5 closed. Adapter PCB rev A — **the only custom PCB in the entire six months.** |
| **M6** | **"Two actions, one firmware" demo:** both actions, unmodified controller firmware, per-key calibrated, class-compliant USB-MIDI. Publish spec set v0.3 for public comment + conformance suite v0 + governance docs. Go/no-go review for the v1.0 track. |

**Deliberately NOT built in the first six months** — each a recorded decision, not an accident:
custom controller PCB (dev boards are enough, and cheaper to be wrong on); any chassis or cosmetic CAD (survey drawings only); any GUI configurator (CLI proves the protocol; GUIs prove nothing); control or surface module hardware (the *interface* gets decided, not products); DIN MIDI (trivial, add in month 7+); web anything; firmware-update system beyond dev-flashing (bootloader *spec* drafted only); Open61/73/76 anything; logos and launch marketing (until the trademark is filed and M6 passes).

Six months from now you should possess: a corpus, a protocol proven across two dissimilar actions, budgets with measured evidence, a migration that already ran, a conformance suite that already failed somebody honestly, and a paper trail. That — not a PCB — is what the de-facto standard of 2045 looks like at month six.

---

## Appendix A — Provisional Normative Budgets (v0 targets, to be validated M2–M5, frozen only with measured evidence)

| Quantity | Target | Notes |
|---|---|---|
| Adapter full-scan period | ≤ 250 µs | 4 kHz sweep; bounds velocity quantization at fast strikes |
| Timestamp resolution | 1 µs units | Clock-sync error budget ≤ ±50 µs |
| Contact→adapter event | ≤ 0.5 ms | Includes debounce policy (specified, not vendor-secret) |
| Keybed link transit | ≤ 0.2 ms | At 2 Mbit/s base rate |
| Controller processing | ≤ 0.5 ms | Velocity + calibration + mapping |
| Event→USB packet | ≤ 1.0 ms | Full-speed USB framing dominated |
| **End-to-end (contact→host)** | **≤ 2.5 ms typical / 5 ms max; jitter ≤ ±0.5 ms** | The number "premium" means |
| Velocity repeatability | ±2 units (7-bit scale) at fixed strike energy | Measured on actuation rig, statistical bound |
| Link PHY headroom | family ≥ 10 Mbit/s | Continuous-position sensing: 88 × 1 kHz × 16 bit ≈ 1.4 Mbit/s payload |
| Adapter power | ≤ 150 mA typ / 500 mA max @ 5 V | Optical arrays are the sizing case |
| Base system power | ≤ 1 A @ 5 V | Playable from any USB-C port, no PSU |
| Boot-to-playable | ≤ 2 s | Precludes general-purpose OS in note path (G-07) |
| ESD floor | IEC 61000-4-2 level 4 contact, external ports | Recover without reboot |

*These numbers are engineering positions, not spec text. They exist so that month-2 measurements have something to argue with. Freezing any of them before M5 evidence would violate this review's own rules.*

---

*End of review. Nothing above is frozen — including this document. File the disagreements as RFCs; that is what the process is for.*
