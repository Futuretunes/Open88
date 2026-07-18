# The Open88 Graveyard

Permanent record of ideas intentionally rejected. Entries are **immutable**: amend only by appending, never by editing history. Reopening an entry requires a new RFC that cites the entry and demonstrates its *Reconsider if* conditions are met. The PR/RFC template must ask: *"Does this resurrect a Graveyard entry?"*

Every entry steelmans the proposal. We bury ideas, not the people who had them — most of these were good ideas for a different project.

Template:

```
G-NN  <Idea, stated neutrally>
  Proposed because: <the real, legitimate motivation — steelmanned>
  Rejected because: <the architectural reason, not the political one>
  Would have introduced: <the specific complexity/failure mode>
  Reconsider if: <falsifiable conditions — or "never", justified>
  Record: <links: RFC, ADR, discussion>   Status: REJECTED <date>
```

---

## G-01 — Built-in sound engine

- **Proposed because:** A standalone instrument that makes sound without a computer is obviously attractive; every commercial digital piano has one.
- **Rejected because:** Open88 is a standard for *actions and their control*, not a digital piano brand. A synth engine puts the project in direct competition with its own adopters and moves the normative surface into DSP, sample licensing, and taste — domains that churn on 5-year cycles and can never be conformance-tested as "correct."
- **Would have introduced:** Audio-quality politics, sample IP licensing, a doubling of firmware scope, and a permanent "why does my piano sound worse than X" support burden.
- **Reconsider if:** Never as a normative component. A *product* built on Open88 may add sound; the standard ends at events.
- **Status:** REJECTED 2026-07-18 (Founding Review, FAR-001 Part 12)

## G-02 — Audio interface functionality

- **Proposed because:** "It's already a USB box on a piano; add a DAC/ADC and save the user a device."
- **Rejected because:** Audio I/O is a different engineering discipline (clocking, drivers, latency classes, certification) with zero synergy with the note path. It violates the charter's own exclusion list and widens the waist.
- **Would have introduced:** Driver-quality reputation risk, audio-class USB complexity, and scope the team cannot staff.
- **Reconsider if:** Never in the standard. Module vendors may build audio products above the waist.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-03 — Cloud dependency (accounts, activation, required online services)

- **Proposed because:** Cloud services enable easy onboarding, sharing, and fleet features.
- **Rejected because:** A 2045 instrument must function with zero 2026 servers alive. Every cloud dependency is a countdown timer attached to someone else's budget. This failure mode — orphaned hardware tethered to dead services — is the exact disease Open88 exists to cure.
- **Would have introduced:** Server costs, privacy obligations, account support, and a single point of ecosystem death.
- **Reconsider if:** Never. Optional community *services* may exist, but no certified device or core workflow may require them.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-04 — Passive adapter class (controller scans raw key matrices directly)

- **Proposed because:** Passive adapters are nearly free — a connector and wiring harness, no MCU, no firmware.
- **Rejected because:** A second adapter class forces every controller, forever, to carry worst-case matrix-scanning hardware and per-action scanning knowledge — reintroducing the "keybed drivers" subsystem and fossilizing the keybed interface at the physical layer. The saved cost is under $3 of microcontroller.
- **Would have introduced:** A doubled conformance surface on the most important interface in the system, and a pinout that breaks with every new sensing technology.
- **Reconsider if:** MCU supply chains collapse to the point where a $3 part dominates adapter cost. (Considered implausible through 2045.)
- **Status:** REJECTED 2026-07-18 (FAR-001 §6)

## G-05 — Velocity computation in the adapter

- **Proposed because:** It simplifies the wire protocol ("just send notes") and lets adapter vendors tune "their" feel.
- **Rejected because:** Adapters observe; controllers interpret. Velocity in N adapter firmwares means N divergent feels, N flash targets for every algorithm improvement, and calibration/curve logic split across the waist. The entire value of the standard is that interpretation improves centrally while sensing stays frozen.
- **Would have introduced:** Distributed-firmware update hell, unfixable per-vendor feel divergence, and conformance tests that can no longer define correct behavior.
- **Reconsider if:** Never. This is the project's core invariant: **no velocity below the waist.**
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 16, Decision 2)

## G-06 — Wireless keybed link (Bluetooth/Wi-Fi in the real-time path)

- **Proposed because:** Cable-free rigs are genuinely appealing on stage.
- **Rejected because:** Latency/jitter physics, coexistence in crowded RF, batteries in the sacred zone, per-region radio certification, and radio-stack churn on ~10-year cycles versus a 20-year standard. The keybed link is a 30 cm internal connection; wireless solves a problem the architecture does not have.
- **Would have introduced:** The support burden of pairing/interference forums, and a real-time budget that cannot be guaranteed.
- **Reconsider if:** A wireless PHY demonstrates wired-equivalent determinism (≤0.5 ms added latency, ≤±0.2 ms jitter, 99.999th percentile) with 15-year backward support commitments. Accessory modules above the waist may go wireless anytime — as products.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-07 — General-purpose OS (Linux SBC) required in the note path

- **Proposed because:** The Klipper model is attractive: enormous compute headroom, easy networking, Python-speed iteration.
- **Rejected because:** An instrument must be playable ~2 s after power-on, deterministically, for decades. A required OS imports kernel/driver/distro maintenance, SD-card corruption, and boot-time politics into the core. Klipper's host is tethered to a printer's workflow; a piano's workflow is "switch on, play."
- **Would have introduced:** Boot-time and jitter regressions, an OS security/maintenance treadmill, and a class of failures ("it won't boot") alien to instruments.
- **Reconsider if:** Never for the *required* path. Companion computers above the waist (config, dashboards) are welcome anytime.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-08 — Signed-firmware-only boot (tivoized certified devices)

- **Proposed because:** Supply-chain integrity and anti-tamper arguments are real and made in good faith.
- **Rejected because:** User sovereignty over hardware is the mission. A bootloader that refuses the owner's firmware recreates, in open clothing, the exact obsolescence trap Open88 exists to escape. Release signing for *provenance* — yes, always. Boot *enforcement against the owner* — never certifiable, and GPLv3 firmware makes it legally incoherent anyway.
- **Would have introduced:** Vendor lock-in with our logo on it.
- **Reconsider if:** Never for certified devices. Vendors may offer secure boot **only if** user-disableable with physical access.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-09 — App store / module marketplace infrastructure

- **Proposed because:** Discoverability helps small module makers; curation helps users.
- **Rejected because:** Distribution platforms are governance sinkholes — curation disputes, payments, tax, liability — unrelated to interoperability. The registry (IDs) plus an informative hardware directory covers discoverability without the project becoming a storefront.
- **Would have introduced:** A permanent non-engineering workload and a gatekeeping role that corrodes neutrality.
- **Reconsider if:** Never as infrastructure the project operates. Community-run directories are fine.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-10 — Turing-complete configuration (scripting in config)

- **Proposed because:** Power users legitimately want conditional mappings and clever behaviors; a script field is the fastest way to say yes.
- **Rejected because:** Configuration must be **data**: validatable against a schema, migratable across 15 years of versions, and diffable. Scripts are unfalsifiable state — no migration tool can reason about them, no conformance test can bound them, and they become load-bearing instantly (see: every Klipper macro forum thread).
- **Would have introduced:** Un-migratable user state and a de-facto language standard nobody designed.
- **Reconsider if:** Never inside the config schema. Declarative, schema-versioned constructs (e.g., mapping tables, curve definitions) may grow richer via RFC.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-11 — Cloud profile sync as a core feature

- **Proposed because:** Profiles following the user across instruments is a lovely experience.
- **Rejected because:** Profiles are files in a documented, device-independent format (O88-C1). Files are already syncable by every mechanism users own. Core sync would drag in accounts and servers (see G-03) to re-solve a solved problem.
- **Would have introduced:** G-03's entire failure surface, for convenience the file format already provides.
- **Reconsider if:** Never as core. Third-party sync tools above the waist are welcome.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-12 — Feature-gated firmware in certified devices (paid unlocks)

- **Proposed because:** Vendors want price tiers from one SKU; it is rational product strategy.
- **Rejected because:** Certified devices selling back capabilities their hardware already has violates the repairability ethos and poisons the used market this project serves (what does a second owner "own"?). Vendors may tier *hardware*; the mark may not bless software locks on it.
- **Would have introduced:** A used market of mystery-capability devices and a certification mark that means "maybe."
- **Reconsider if:** Never for the certified tier.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-13 — Machine-learned models as normative behavior

- **Proposed because:** ML calibration/velocity estimation may genuinely outperform closed-form methods.
- **Rejected because:** Normative behavior must be deterministic and conformance-testable from the spec text and vectors alone. A weights blob is neither reviewable nor reimplementable from the standard. Offline *tools* using ML to fit parameters (whose outputs are ordinary schema data) are unaffected.
- **Would have introduced:** Unreproducible "correctness," opaque regressions, and conformance by vibes.
- **Reconsider if:** A future spec process can express such models as reviewable, exactly-reproducible artifacts with bounded behavior — revisit via RFC then.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 12)

## G-14 — Per-key-count sibling standards (Open61 / Open73 / Open76 as separate specs)

- **Proposed because:** The ecosystem vision named them, and per-size branding feels like market coverage.
- **Rejected because:** Key count is one field in the keybed descriptor. Sibling specs would fork conformance, documentation, and community per size — fragmentation with a friendly face. One standard; many key counts; marketing names can exist without spec forks.
- **Would have introduced:** N× spec maintenance and drift between siblings.
- **Reconsider if:** Never as separate *standards*. Product/brand names per size are marketing's business.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 1, A11)

## G-15 — MIDI 1.0 as the internal event model

- **Proposed because:** MIDI 1.0 is universal, simple, and every tool understands it; "just be MIDI inside."
- **Rejected because:** A 7-bit internal model amputates high-resolution sensing at birth and makes MIDI 2.0 a rewrite instead of a rendering. Internally: µs-timestamped, ≥16-bit, sensor-semantic events; MIDI 1.0 is a lossy *edge rendering* — as is MIDI 2.0, as will be whatever exists in 2045.
- **Would have introduced:** A resolution ceiling fossilized into every engine and stored artifact.
- **Reconsider if:** Never. Transports render; the model outlives them.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 5)

## G-16 — Universal chassis as a normative standard

- **Proposed because:** "One chassis, any action" is the seductive literal reading of the ATX analogy.
- **Rejected because:** Actions differ too much in depth, height, mass, and geometry; a chassis fitting all fits none well. The actual ATX lesson is that the *interfaces* (datums, hole patterns, apertures, envelopes) are the standard and enclosures are a competitive product ecosystem. O88-M1/M2 standardize the interfaces; chassis builders do the rest.
- **Would have introduced:** Years of mechanical committee work producing a compromise nobody ships, blocking the specs everybody needs.
- **Reconsider if:** Never as "the" chassis. Informative reference chassis designs are welcome in `cad/`.
- **Status:** REJECTED 2026-07-18 (FAR-001 Part 3)
