# AI-Native Contract Manufacturing

**A reference architecture for running a precision contract manufacturer as an AI-native operation.**

The digital thread — the unbroken chain of structured data that follows a part from design to delivery — has been defined for the primes at the top of the supply chain. It goes dark exactly where parts are actually made: at the contract manufacturer. Every job shop reinvents the model privately, and information leaks at every handoff between machining, outside processing, inspection, and certification.

This repository is a published, vendor-neutral map of how to close that gap: a canonical data spine, deterministic software, bounded AI agents, and accountable humans — built so the **audit trail is the system**, not a report you generate from it. It is the architecture for a shop that treats reindustrializing demand and consolidating compliance (CMMC, AS9100, ITAR) as opportunities rather than taxes.

## Read this

→ **[REFERENCE-ARCHITECTURE.md](REFERENCE-ARCHITECTURE.md)** — the full document.

→ **[npi-operating-system.md](npi-operating-system.md)** — companion document: the NPI operating system. Makes §5/§7/§11 concrete for new-product introduction — the manufacturing graph (assertion provenance and `extracted | computed | proposed | approved` status), the classification-partitioned data planes, a controlled-plane stack on AWS GovCloud designed against NIST SP 800-171 (CMMC L2) controls, a cited survey of what state-of-the-art print/model extraction actually achieves, and the proposal that is new here: dual deterministic-first lanes (software extraction from PDF and B-rep) reconciled by iterative, narrow-contract LLM passes under assertion-status governance.

It is one long-form narrative with diagrams, written for people who build manufacturing software. The shape, in brief:

| § | Section | The idea |
|---|---|---|
| 2 | The thesis | Intelligence is becoming an abundant, metered utility; the job is to make the firm *legible* to it. Accountability stays human; the moat is the owned substrate, not the rented intelligence — **data is the product, too**. |
| 3 | The four-layer model | **Data / Software / AI / Humans** — and the key move: these are *kinds of activity (faces)*, not *kinds of service*. |
| 4 | The Data layer | Event-sourced, append-only, chain-hashed canonical spine. Every mutation is an event; the work is a state transition on a business object. |
| 5 | The ontology | The contract-manufacturer data model that fills the dark stretch of the thread — plus the **provenance & verification substrate** (every AI fact is an *assertion*, not a fact). |
| 6 | The Software layer | Deterministic systems, and the **maturity ladder**: proven AI behavior graduates into testable code. AI is the R&D function that discovers which software to write. |
| 7 | The AI layer | Agents as **first-class, scoped, audited principals** — invoked with bounded work items, confidence-gated, shadow-tested, with provenance discipline. |
| 8 | The Human layer | Accountability is structural, not capability-based. The lead runs a mixed crew; the **accountability seam is permanent** while the verification burden narrows. |
| 9 | The department vertical | The unit of delivery — a full-stack slice per department, SOP-driven, human-reviewed. How a department gets brought online. |
| 10 | Operating discipline | **Crew Resource Management** for mixed human+agent crews — the failure-mode table and verifiable success criteria. |
| 11 | Compliance as architecture | CMMC/CUI/ITAR as a *byproduct* of building correctly: the audit chain is the evidence; CUI-native, not CUI-gated; lease-based file control. |
| 12 | Substrate & portability | Domain code never touches infrastructure directly — the testability, portability, and **accreditation-portability** guarantee. |
| 13 | Reference implementation | What this is generalized from (Final Frontier Manufacturing), with the real pieces named. |
| 14 | Operating principles | The one-page list of invariants. |
| 15 | What this is not, & open questions | Honest unsettled questions, for argument. |

## Status

v1.0 — public reference, generalized from a production implementation. This is a living document; the argument matters more than the prose. If your experience contradicts a claim here, that contradiction is the most valuable thing you can send back.

## License

[Apache 2.0](LICENSE). Take it, fork it, argue with it.
