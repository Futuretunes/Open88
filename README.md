# Open88

**An open standard for premium weighted piano actions.**

Premium piano actions remain mechanically excellent for decades; the proprietary electronics attached to them do not. Open88 standardizes the interfaces between a piano action, the electronics that observe it, the controllers that interpret it, and the software that configures it — so that every part except the action itself can be repaired, replaced, or reimplemented by anyone, for as long as the action survives.

> The piano action is the instrument. Everything else is modular.
> AIMs observe. Controllers interpret. Applications never see hardware.

Open88 is a **standards project**, not a product. The standard defines interfaces; reference implementations demonstrate them; products are built on top of them — and products are never part of the standard.

## Project Status

⚠️ **Pre-1.0, pre-governance bootstrap.** No standard is ratified. The constitution ([`spec/O88-SCOPE-001.md`](spec/O88-SCOPE-001.md)) exists as **Draft 0.1** and governs provisionally. No hardware, firmware, or protocol specification exists yet — by design: interfaces are being defined before implementations, and nothing freezes without evidence.

See [`PROJECT_STATUS.md`](PROJECT_STATUS.md) for the live dashboard: what is decided, what is provisional, what comes next.

## Reading Order

1. [`PROJECT_STATUS.md`](PROJECT_STATUS.md) — where the project stands
2. [`spec/O88-SCOPE-001.md`](spec/O88-SCOPE-001.md) — the constitution (draft): scope, principles, the hourglass
3. [`ARCHITECTURE_REVIEW.md`](ARCHITECTURE_REVIEW.md) — FAR-001, the founding review (advisory; the "why" behind the constitution)
4. [`GRAVEYARD.md`](GRAVEYARD.md) — permanently rejected ideas, binding on future proposals

## Repository Map

| Path | Contents |
|---|---|
| `spec/` | Normative standards (currently: O88-SCOPE-001 draft) |
| `rfcs/` | RFC record — the only mechanism for normative change |
| `governance/adr/` | Architecture Decision Records — the project's decision history |
| `docs/` | Informative reports (repository audits, etc.) |
| Root | Founding documents, status dashboard, this file |

## Terminology Note

The current term for the hardware/firmware role that observes an action is **AIM (Action Interface Module)**, defined in O88-SCOPE-001 §1.4. Historical documents (FAR-001, Graveyard entries) predate this term and use "adapter" and "keybed protocol"; read those as *AIM* and *AIM interface*. Historical documents are intentionally not rewritten.

## License

**Not yet licensed — see [`LICENSE-PENDING.md`](LICENSE-PENDING.md).** An open licensing matrix is planned (RFC-0010, with legal review) but nothing is granted yet. Until then, all rights reserved by default.

## Contributing

The governance and contribution process is being established (RFC-0002, in review). Until it is adopted, contributions are accepted only by explicit arrangement with the maintainers. The RFC process, comment periods, and DCO-based contribution will be defined by RFC-0002 — watch `PROJECT_STATUS.md`.
