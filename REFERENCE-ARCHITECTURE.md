# AI-Native Manufacturing — A Reference Architecture for the Contract Manufacturer

**A reference architecture for running a precision contract manufacturer as an AI-native operation: a canonical data spine, deterministic software, bounded AI agents, and accountable humans — built so the audit trail is the system, not a report you generate from it.**

**Status:** v1.0 — public reference. Generalized from a production implementation (see [§13, Reference Implementation](#13-reference-implementation)).
**Audience:** People who build manufacturing software — ERP/MES/QMS authors, platform engineers, and the technical leadership of shops that intend to run AI on regulated work.
**License:** Apache 2.0. Take it, fork it, argue with it.

---

## Table of contents

1. [Why this document exists](#1-why-this-document-exists)
2. [The thesis](#2-the-thesis)
3. [The four-layer model](#3-the-four-layer-model)
4. [The Data layer — the canonical spine](#4-the-data-layer--the-canonical-spine)
5. [The ontology — domain made canonical](#5-the-ontology--domain-made-canonical)
6. [The Software layer — deterministic systems and the maturity ladder](#6-the-software-layer--deterministic-systems-and-the-maturity-ladder)
7. [The AI layer — agents as first-class principals](#7-the-ai-layer--agents-as-first-class-principals)
8. [The Human layer — leading a mixed crew](#8-the-human-layer--leading-a-mixed-crew)
9. [The department vertical — the unit of delivery](#9-the-department-vertical--the-unit-of-delivery)
10. [Operating discipline — Crew Resource Management for mixed crews](#10-operating-discipline--crew-resource-management-for-mixed-crews)
11. [Compliance as architecture — CMMC, CUI, ITAR](#11-compliance-as-architecture--cmmc-cui-itar)
12. [Substrate and portability](#12-substrate-and-portability)
13. [Reference implementation](#13-reference-implementation)
14. [Operating principles](#14-operating-principles)
15. [What this is not, and open questions](#15-what-this-is-not-and-open-questions)

---

## 1. Why this document exists

Modern aerospace runs on a *digital thread* — an unbroken chain of structured data that follows a part from design to delivery, so nothing is lost and everything is traceable. The major standards bodies have defined that thread for the prime contractors at the top of the supply chain: STEP for geometry, QIF for inspection, MTConnect for machine telemetry, X12 for commerce.

**The thread goes dark exactly where parts are actually made.** At the contract manufacturer — the job shop that takes a drawing and produces certified hardware — no one published the underlying model. Every shop reinvents it privately, in a tangle of ERP fields, spreadsheets, tribal knowledge, and email. Information leaks at every handoff between machining, outside processing, inspection, and certification.

Two forces now make this gap the most interesting place in manufacturing software to be standing:

- **Demand is reindustrializing.** Defense and space are pulling precision-manufacturing demand up faster than the supply base can grow. The shops that take that work have to scale throughput without scaling headcount in lockstep.
- **Compliance is consolidating.** CMMC, AS9100, ITAR, and Nadcap are raising the floor. Small shops that can't carry the compliance overhead exit; the ones that remain need that overhead to cost *near zero at the margin*, which only happens if compliance is a property of the system rather than a department.

This document is the architecture for a shop that treats both forces as opportunities rather than taxes. It is deliberately **abstracted from a working implementation** so it can be argued with on its merits, adopted in pieces, and improved by people who don't work where it was born. It is opinionated about *shape* and quiet about *vendors* — the substrate section ([§12](#12-substrate-and-portability)) explains why the architecture survives swapping nearly every box in the diagram.

If you build manufacturing software, the claim to evaluate is this: **the contract manufacturer that runs on the cleanest digital substrate wins the AI-native era, and the substrate is buildable today by a small team.**

---

## 2. The thesis

For a century the binding input to a machine shop was a person who knew something — how to program the part, plan the process, run the machine, read the print, judge the inspection. Cognition was scarce, slow to train, and expensive, so a shop scaled the only way it could: hire more people who know things, and carry the overhead that grows alongside them.

That input has stopped being scarce. **Intelligence is becoming an abundant, metered utility** — wired into the firm like power, and climbing in capability with no ceiling in view. This is not a better tool bolted onto the old shop. It is electricity arriving at a factory built around a central steam shaft: the gain never came from swapping the engine for a motor — it came from re-laying the entire plant around distributed power. The shops that only changed the prime mover saw little; the ones that re-architected around the new input ran away from the field.

So the job is not "adopt AI." **The job is to restructure the firm and its operations to be legible to digital intelligence** — to take the physical, tacit, paper-and-tribal-knowledge reality of a machine shop and render it into something an intelligence can read, reason over, and act on. That is the whole game, and it is what this document is about. It has a definite shape:

- **A translation layer from physical to digital** — an ontology that turns parts, processes, materials, and judgments into canonical objects an agent can manipulate without guessing what anything means ([§5](#5-the-ontology--domain-made-canonical)).
- **Scaffolding that makes the digital trustworthy** — immutability and a chained, append-only ledger, so the record can be reasoned *from*; plus software-defined primitives and paths, so work moves the same way every time ([§4](#4-the-data-layer--the-canonical-spine), [§6](#6-the-software-layer--deterministic-systems-and-the-maturity-ladder)).

Build that, and the binding constraint stops being permanent. Every loop in the shop — first the cognitive ones (programming, planning, quoting, inspection reasoning), then the physical ones (the machines, the handling, the metal) — gets handed to intelligence as fast as it can be made legible and proven safe. There is no resting place where "this part is forever human." The constraint at any moment is simply *what you haven't made legible yet* — which is why you don't have to bet on how fast the frontier moves: **the shop that makes itself legible to digital intelligence wins at every timeline, and wins most under the fast one.**

Two things hold while everything else crumbles, and they are the source of the durable advantage.

1. **Accountability stays human.** When a machine becomes demonstrably safer than a person — autopilot, not the pilot — you are *obligated* to use it; the human still owns the outcome, signs the contract, and answers to the regulator and the court. That is a property of law and responsibility, not of capability, so it is the last construct standing as intelligence dissolves the rest. The human's job stops being to *do the work* and becomes to *manage the outcomes* — and to build the next loop once the current one runs itself.
2. **The moat is the substrate, not the intelligence.** A utility is something anyone can buy; if a competitor rents the same models, the edge cannot be the models. It is the same answer as the electrical era — the advantage was never the power, it was the proprietary layout and process wired into it. Commodity intelligence applied to *your* canonical record — your routings, your rubrics, your history of what went wrong and why — is the thing a competitor cannot copy by signing the same model contract. **The intelligence is rented; the substrate is owned.**

The shorthand: **data is the product, too.** The parts are what the customer pays for; the structured record of how those parts came to be is what turns commodity intelligence into *your* advantage — and makes the *next* thousand parts cheaper, faster, and more certain to be right.

Everything below is the *how*. The four-layer model is the organizing idea; the rest is what each layer has to be true to make the thesis hold.

---

## 3. The four-layer model

The platform is built on four layers. State them in the plainest possible language first, because the plain version is the one a shop owner and a staff engineer can both hold in their heads:

![The four-layer model: Data, Software, AI, Humans](diagrams/01-four-layer-model.svg)

- **Data** is the memory of the company — the canonical record of what happened, what exists, and what changed.
- **Software** is the machinery that moves work the same way every time — rules, routing, checklists, APIs, state machines.
- **AI** is the reasoning layer for fuzzy tasks — reading a messy PDF, comparing a PO to a quote, drafting an acknowledgment, classifying an inbound message, proposing a machining sequence from a model — and the list grows as more of the shop is made legible to it.
- **Humans** remain the accountable owners — judgment, escalation, customer trust, and the meta-cognition that keeps the whole stack honest.

### Layers are *kinds of activity*, not *kinds of service*

This is the single most important and most counter-intuitive claim in the model, so it gets stated before anything else: **do not label each service "a System" or "an Agent."** Every service in the platform has up to four *faces*.

Take an email-intake service as the worked example:

| Face | What it does | In an email-intake service |
|---|---|---|
| **Data** | Owns canonical state | object storage for raw messages + content-addressed attachments; a ledger of envelopes and classifications |
| **Software** | Deterministic actions on that state | the webhook handler, content addressing, queue routing, filter rules |
| **AI** | Renders judgment under instruction | the classifier (which department? how confident?) |
| **Human** | Surfaces oversight and direction | the triage console; the exception queue |

The discipline lives at the *function* level, not the service level. A given function is exactly one of these things at a time, and each face is **governed differently**:

- **Data faces** get integrity invariants — append-only history, content hashing, idempotency.
- **Software faces** get type-checked tests, deterministic guarantees, conformance vectors.
- **AI faces** get evaluation sets, shadow mode, confidence gating, per-agent audit.
- **Human faces** get UX review, accessibility, mode clarity, calibration rituals.

The mailroom analogy makes it concrete: a mailroom has bins (Data), sorting procedures (Software), clerks who exercise judgment about ambiguous mail (AI), and a supervisor who handles the tricky calls (Human). Same room, same building, four kinds of activity, each governed by a different standard. A team that ships "the orders microservice" and reasons about it as one thing will mis-govern it. A team that can point at any function and name its face will get the integrity guarantees, the eval coverage, and the human oversight each one actually needs.

The rest of this document walks the four layers in turn, then shows how a **department vertical** ([§9](#9-the-department-vertical--the-unit-of-delivery)) assembles all four into the unit you actually build and ship.

---

## 4. The Data layer — the canonical spine

If the four-layer model is the thesis, the Data layer is the load-bearing wall. Nothing above it can grip if the substrate is mushy. Most manufacturing software fails here invisibly: it stores *current state* well and *history* badly, so the moment you need to answer "what did we know, when did we know it, and who decided" — which is every regulated workflow and every AI-trust question — you're reconstructing the past from logs that were never designed to be authoritative.

The Data layer inverts that. It is an **event-sourced, append-only, cryptographically chained ledger of canonical business objects**, and it commits to a small set of invariants that everything else depends on.

### Every mutation is an event

There is no direct `UPDATE` on an entity's history. All writes route through a single commit path:

```
commit(event, principal, correlation_id) -> recorded_event
```

The current state of any object is a *projection* over its event history, not a row you overwrite. This is what makes "the audit history" not a feature you add but a property you can't avoid — the history *is* the data, and current state is the derived view.

![The Data layer write path and read projections](diagrams/02-data-write-path.svg)

### The invariants

These are normative. An implementation that violates one is either revising the spec on purpose or has a bug:

1. **Every mutation is an event.** No direct writes to history tables; everything goes through `commit()`. Projection modules export *read* functions only — the module boundary enforces it, and a CI check fails the build on violation.
2. **The chain hash is normative.** Each event carries a hash over its canonical-JSON serialization plus the prior event's hash. The chain is replay-verifiable: you can walk it from genesis and prove no event was altered or dropped. Conformance vectors pin the canonical-JSON and hashing rules so independent implementations agree byte-for-byte.
3. **Idempotency is not optional.** Every mutation carries a `correlation_id`. A unique index rejects duplicates; a retry returns the *original* event's result. This is what makes agents and queues safe — at-least-once delivery meets exactly-once effect.
4. **Default-deny authorization, checked in the domain.** Every call resolves a principal and checks an active policy *in the domain layer*, not at the edge. Every access decision writes an `access_granted` or `access_denied` event — so "who could see what, when" is itself part of the chain.
5. **No record duplication.** If a piece of data has a canonical home, every other system references it by ID rather than copying. Parts live in one place; email envelopes in another; quality records in a third. Cross-system reads are by reference. This keeps the "who owns the truth" question answerable with a one-line table ([§14](#14-operating-principles)).

### The business-object spine

The unit of work in this architecture is **a state transition on a canonical business object** — never a free-floating "task" in a side system. The objects the platform already models *are* the work spine:

![The business-object spine](diagrams/03-business-object-spine.svg)

This matters for three reasons:

- **The record people care about is the same record the software works on.** No translation layer between "the business" and "the system."
- **Audit history attaches to the real object,** not to a ticket that references it.
- **Handoffs happen through shared business reality,** not side notes. Engineering, quality, and purchasing coordinate by reading and transitioning the same objects.

A consequence worth making explicit: **the work taxonomy is implicit in the state machines you already model.** The "type" of a piece of work is the tuple `(object_type, current_state, triggering_event)` — e.g. `(customer_purchase_order, received, email_arrived)` is "process an inbound PO." There is no separate work-task registry to maintain, and no central task store. The audit thread stitches across systems by the canonical IDs that already exist (the message ID for pre-object work; the entity IDs once work has materialized; the correlation ID in the event log). This is also the answer to "how do we get cross-system traceability for CMMC" — it falls out of the spine rather than requiring a bolt-on aggregator ([§11](#11-compliance-as-architecture--cmmc-cui-itar)).

---

## 5. The ontology — domain made canonical

The Data layer is the *machinery* of canonical truth. The **ontology** is the *vocabulary* — the precise, software-agnostic map of everything the Print-to-Part path touches. It is the **translation layer from physical to digital**: the thing that turns the parts, processes, materials, and judgments of a machine shop into canonical objects an intelligence can read and reason over without guessing what anything means. It is what fills the dark stretch of the digital thread.

A useful way to see where it sits is a four-layer stack of its own, from open standards up to the screens an operator touches:

| Layer | What it is | Status in this architecture |
|---|---|---|
| **1 — Standards** | Existing open standards: STEP/AP242 (geometry), QIF (inspection), MTConnect (machine telemetry), X12 (commerce) | Adopted as-is, referenced not re-authored |
| **2 — Manufacturer data model** | The entities that fill the gap the standards leave — the contract-manufacturer layer | **The ontology's canon** |
| **3 — Data layer** | A real system that stores it | [§4](#4-the-data-layer--the-canonical-spine), generated from the ontology |
| **4 — Interface layer** | How people and AI interact with it | The department verticals, [§9](#9-the-department-vertical--the-unit-of-delivery) |

The model spans the operational domains a real shop runs — materials and certs, quality and inspection, supply chain and outside processing, tooling, change management, packaging, and the design-ingestion front of the thread (CAD model → derived views → manufacturing features). It is judged not by entity count but by **composition**: success means any real complex aerospace part — machined, finished, assembled, inspected under AS9102, shipped with a full cert package — can be described by walking its decomposition tree against the spec without hitting a gap.

The ontology is **upstream of code**. Entity types and validation schemas are *generated* from it; you don't hand-edit the generated types. This keeps the data spine and the published model from drifting, and it means the ontology can be a public artifact while the implementation stays private — the contract between them is the schema.

### The provenance and verification substrate

This is the part that earns its place in an AI-native architecture, and the part most data models omit.

**Every fact the system asserts is an *assertion*, not a fact.** Each one carries:

- **how** it was established — measured, computed from the model, AI-inferred, or human-authored,
- **how confident** the asserting agent is,
- **what it was based on** — the drawing, the model, the cert, the prior measurement,
- **whether a human has verified it** — and who signed.

![Assertion to verified fact](diagrams/04-assertion-verification.svg)

A measured dimension and an AI-guessed thread callout **do not look the same in the record.** An unverified AI reading is a *candidate*, not a fact. The act of verification — a person confirming or correcting — is itself a permanent, signed event in the chain.

This substrate is what makes it *safe* to put AI on regulated work. It is not a compliance afterthought; it is the structural seam where human accountability attaches to machine output ([§8](#8-the-human-layer--leading-a-mixed-crew)). Without it, "AI helped make this part" is a liability with no audit trail. With it, "AI proposed, a named human verified, here is the signed record" is exactly the evidence AS9100 and CMMC want anyway.

---

## 6. The Software layer — deterministic systems and the maturity ladder

The Software layer is where domain expertise becomes **deterministic, repeatable, testable action**. These are the services that encode "this is how we do it, every time": the webhook handlers, the routing rules, the state validators, the readiness engines, the cost calculators with their fixed formulas.

Software faces get the treatment determinism allows: type-checked tests, conformance vectors, hard guarantees. When a function is a Software face, "did it work" has a yes/no answer you can put in CI.

### The maturity ladder — AI face graduates to Software face

The most important dynamic in the platform is the **graduation of proven AI behavior into deterministic systems.** This is the mechanism by which a shop accumulates process knowledge as a compounding asset rather than a stack of prompts — the owned substrate a competitor cannot copy by renting the same models.

![The maturity ladder: AI face graduates to Software face](diagrams/05-maturity-ladder.svg)

A function lives on the **AI face** when the mapping from input to output requires open-ended judgment, the input space is too varied to enumerate, and acceptable answers vary with context.

A function **moves to the Software face** when, over months of shadow + supervised + live operation: the eval set has stabilized, confidence is consistently high on a *definable subset* of inputs, the decision rules can be written in code, and the remaining edge cases are manageable as exceptions.

Concretely: an inbound-email classifier starts entirely on the AI face. Over time, very-confident patterns — a PO acknowledgment from a known vendor carrying your PO number in the body — crystallize into deterministic filter rules. The AI face *shrinks* toward the cases that genuinely need judgment. Every agent is a candidate factory for new deterministic systems.

This is the ladder that turns tacit expertise into a durable moat. It runs the opposite direction from the usual "AI eats software" narrative: here, **AI is the R&D function that discovers which software to write**, and software is where proven knowledge goes to become cheap, fast, and certain.

### The Knowledge layer

Both Software and AI need a continuous supply of domain knowledge: SOPs, workflow definitions, decision rubrics, escalation policies, eval criteria. Much of this scaffolding already exists in an AS9100 shop — document control, work instructions, control plans, FAI protocols, NCR procedures — and in the QMS and operations manuals. The **Knowledge layer** is the rest: the decision rubrics, escalation policies, customer-specific norms, and the tacit "how this department actually does the work" that has no formal home yet.

Same artifact, three audiences:

- **Humans** read it as living SOPs, training material, and decision support.
- **AI** consumes it as prompt context, decision rubrics, and eval rubrics.
- **Software** validates against it — a workflow definition can become a state machine in code.

Authored once, rendered many ways. Two design consequences follow from one hard truth — **authoring is the binding constraint, not consumption:**

- **Human-readable first.** Markdown beats YAML beats schema. If a department lead won't write it, it doesn't exist. Tooling adapts authored prose into machine-consumable forms *after* the fact; you do not burden the author with structure.
- **AI-assisted authoring is the norm.** Leads draft with AI help — pulling tacit knowledge into structured prose, surfacing edge cases and inconsistencies. The loop is human-driven, AI-supported.

And one anti-pattern to name out loud: **do not design the Knowledge layer top-down.** Each department's software+AI hybrid will produce its own knowledge artifacts as it develops. Expect a proliferation of shapes; harvest the norm from many parallel attempts. Premature standardization is the failure mode.

---

## 7. The AI layer — agents as first-class principals

The AI layer does the transactional heavy lifting under instruction. The architectural commitments here are what separate "we put a chatbot on our ERP" from "we run regulated work through AI and can prove it."

### Agents are invoked, not auto-ranging

At this stage of model capability, agents are **invoked with a discrete work item** — not autonomous workers that range over a stream and decide what to do. The orchestration layer (queues, schedulers, handlers) decides *which* agent runs *when* on *what input*; the agent handles one bounded thing and exits.

This is a deliberate constraint, and it buys a lot: it **bounds blast radius**, it makes the audit chain trivial (one invocation = one work item = one decision), and it matches where the models actually excel today — deeply task-focused, not strategic-roaming. The constraint can relax as capability and trust grow; for now it is a design constant.

### Agents are first-class principals

This is policy with teeth:

- **Each agent is a principal** in the data layer and anywhere it writes — identified, attributed in the audit chain, scoped by policy. No shared service keys in steady state.
- **Least privilege by default.** Each agent's policy enumerates exactly the entity types and actions it needs. New agents start narrow; scope widens by request, with audit.
- **Time-bounded credentials, automated rotation.** Long-lived static keys are an anti-pattern.
- **Per-agent eval and audit identity.** When an agent writes `SO-1234`, the chain records *which* agent — which version, which model, with which prompt — wrote it.

### Provenance discipline

Every invocation carries a work item with explicit provenance, and an agent that cannot articulate its provenance is not shippable. This is the AI-side equivalent of the chain-hash invariant:

![Agent invocation with explicit provenance](diagrams/06-agent-provenance.svg)

Each agent owns its own invocation log, keyed by the canonical business-object ID it's acting on. The schema can be per-agent (consistent with human-readable-first — let agents iterate on their working ledgers, harvest patterns later), but the discipline is universal: record what the system handed the agent, what it additionally fetched and why, what it decided with confidence and version stamps, and the terminal state of the invocation.

### Confidence-gated automation, shadow before live

Two non-negotiable operating rules govern every AI face:

- **Confidence-gated automation.** Every probabilistic decision carries a calibrated confidence. High-confidence + verified context auto-acts; medium goes to human review; low / novel / conflicting escalates. **Recall over precision — a silent miss is worse than a loud mistake.**
- **Shadow mode before live action.** Every new agent, and every new *intent* within an agent, runs classify-only for a meaningful window. Human reclassifications during shadow become eval feedstock. The shadow flag flips off only when the eval pass rate clears a per-intent threshold. Skipping shadow is flying blind.

### Meta-agents — agents that operate on the agent fleet

A class of agents exists to govern the fleet itself. They have broader scope by definition, and therefore tighter evals, shorter credential lifetimes, and explicit human approval for their own scope expansions. The shape is worth reserving early so fleet-management doesn't accidentally get baked into a departmental agent's surface:

| Meta-agent | Role |
|---|---|
| **IT** | Manages principals, policies, secrets. Grants temporary scope expansion on request; logs every grant. |
| **Eval** | Runs eval sets against agents on a schedule. Flips shadow flags. Raises alarms on regression or eval drift. |
| **Audit** | Walks the distributed audit chain. Verifies traceability end-to-end. Detects dropped breadcrumbs across system boundaries. |
| **Dispatch** | Routes work across agent instances. Handles backpressure. |
| **On-call** | Pages humans when escalation triggers fire; routes by department + severity + business hours. |

---

## 8. The Human layer — leading a mixed crew

The hardest idea to get right — and the one most likely to be heard cynically — is what happens to people. The honest version is not "AI replaces the department." It is also not "nothing changes." It is that the human role gets **structurally redefined**, and the new role is more durable than the old one as model capability climbs.

### Accountability is structural, not capability-based

The human's defensibility does not rest on being smarter than the model. It rests on things that don't transfer to an agent no matter how capable it gets:

- **Accountability is structural.** A human signs the contract. An agent cannot be sued, fined, or fired in any meaningful sense. Legal and commercial weight rests on a person.
- **Direction-setting requires values.** What should we want? How do we trade margin against a customer relationship against an employee's growth? Models don't bring that; humans do.
- **Customer relationships are personal.** A prime's program manager wants to look a human in the eye on the hard call. B2B aerospace contracts are forged in trust networks that don't transfer to agents.
- **Meta-cognition over the crew.** Is this whole system working? What's drifting? What needs to change? This is the one job that *scales* as the agent fleet scales.

### The department lead leads a mixed crew

![The department lead leads a mixed crew](diagrams/07-department-lead-crew.svg)

The role description, in one sentence: **the department lead leads a mixed crew of agents and humans, evolves the knowledge artifacts that govern both, owns the customer relationships, and signs the contracts.**

The "humans become leaders" claim is hollow unless the lead's *daily work* is evolving the knowledge artifacts that drive their agents and onboard their people. That is the new job. A lead doesn't process inbound orders; the lead evolves the order-intake SOP, reviews exceptions for what should change in it, and runs the eval set when they revise it.

### Where this is heading — and the seam that never closes

Today the posture is **AI-assisted humans:** AI does the mechanical work, a person does the cognitive work and verifies everything. As an agent's track record builds on a given kind of work, the verification gate narrows — from *review everything* to *review the exceptions* (low confidence, key characteristics, novel parts). The end state is **human-supported AI:** the AI runs a department's routine loop end-to-end, and the human concentrates into verification, judgment, and ownership of AI-produced work.

The point that matters most, and the one to be most honest about: **human accountability is permanent — the verification *burden* is not.** As an agent earns its track record the burden narrows toward the exceptions, and where a machine becomes demonstrably safer than a person you are *obligated* to lean on it — autopilot, not the pilot. What never narrows is the signed, auditable seam where a named human takes ownership of the outcome ([§5](#5-the-ontology--domain-made-canonical), provenance substrate). In AS9100 / ITAR / CMMC work that seam is *structural*: it answers to a regulator and a court, not to model capability — which is why it is the last construct standing as intelligence dissolves the rest. What changes is not *whether* a human owns the work; it's that they move to the *top* of the loop. The architecture is built so that seam is always present and always inspectable.

A concrete example at the front of the thread: a customer sends a 3D model and a drawing. The AI recognizes features, reads the GD&T, and proposes a routing — every item stamped with how it knows and how confident it is, dimensions measured off the model and never guessed. The engineer reviews and signs; the thread the AI couldn't read off geometry is *surfaced*, not buried. That signed review is the record. That is CAM-programming becoming a human-supported-AI loop without losing a shred of traceability.

---

## 9. The department vertical — the unit of delivery

The four layers are the conceptual model. The **department vertical** is the thing you actually build, ship, and operate. It is a full-stack slice — Data + Software + AI + Human — scoped to one department's work: orders, quoting, purchasing, quality, shipping, finance, engineering.

This is the deployment unit because departments are how a shop already divides ownership, escalation, and expertise. A vertical has a canonical set of business objects it owns, deterministic systems that move them, an agent (or a few) that does the transactional work, and a human lead who owns the outcomes and evolves the knowledge.

### How a department gets brought online

The sequence is deliberate, and the pieces move *together* — requirements, SOPs, data model, vertical software, and evals are one coordinated push, not a relay:

![How a department gets brought online](diagrams/08-bring-department-online.svg)

The first concrete artifact a lead produces is the **granular state machine** for the objects their department owns. Coarse status fields (`received → acknowledged → in_production → shipped`) record what was *logged*, not what was *real*. Most of the lifecycle lived in human heads: "waiting on engineering to clear a tolerance question," "credit check pending," "drawing review outstanding." As agents take ownership of transitions, those hidden states get surfaced and recorded at the granularity the work actually has. Making them explicit isn't double duty — it's making visible what was always there.

### Worked example — inbound order intake under contract review

Here is the abstract model landing on a real workflow: an orders department processing an inbound customer purchase order under an AS9100-style contract-review requirement.

![Order-intake state machine under contract review](diagrams/09-order-intake-state-machine.svg)

Each transition is one bounded agent invocation, keyed by the CPO's canonical ID, producing provenance into the agent's invocation log. Three design points generalize beyond this example:

- **Confirmation is risk-informed, not threshold-based.** AS9100 prescribes graded, risk-informed decision-making — not binary if/then automation. The confirmation gate runs a *risk rubric* over signals (new customer, new part or revision, pricing variance from quote, flowdown changes, terms changes, customer track record) and routes accordingly: low-risk to the agent path, high-risk to human review with depth proportional to risk. The rubric is itself a knowledge artifact, lead-authored, revised as patterns surface.
- **Critical forks pull in other verticals.** A *new part or new revision* means non-recurring engineering (programming, fixturing, tooling, FAI plan) must complete before routing is finalizable; material must be confirmed before purchasing unlocks; scheduling blocks until NRE clears. This is a multi-vertical, multi-agent, multi-human sub-flow — and it coordinates entirely through shared business objects and their state machines, with no central work-task service.
- **The knowledge artifacts the example surfaces** — the contract-review checklist, escalation routing rules, the confirmation risk rubric, the quote-comparison rubric, the acknowledgment template — are each lead-authored and agent-consumed. Harvesting them from the QMS and the lead's head *is* the work of bringing the vertical online.

### "Lead my swarm" is a query, not a new system

The lead's view of work in flight is not a custom task store. It is a **query**: business objects joined with the relevant agent's recent invocation log, filtered to interesting states (`awaiting_drawing_review`, `customer_inquiry_outstanding`, `agent_blocked`). The data already exists across the canonical store and the agent's log; the UI just assembles the view. This is why the lead's dashboard is downstream of state-machine articulation — until the granular states are named, you don't know what view to assemble.

---

## 10. Operating discipline — Crew Resource Management for mixed crews

Aviation's lesson is the right frame for running this platform: the checklist is not there because pilots are dumb. It is there because *all agents in high-stakes systems are fallible*. As models reach or exceed human capability in a domain, the discipline of standardized procedures, briefings, cross-checks, and named escalation applies to the **entire crew — humans and agents together.**

This is **Crew Resource Management for mixed human+agent crews**, and the platform's operating discipline is built around defending against specific, named failure modes:

| Failure mode | Mitigation |
|---|---|
| **Agent drift from policy** — eval performance degrades silently | Continuous eval + shadow mode + scheduled re-runs against the live agent; eval ratings published |
| **Eval-set staleness** — agent passes evals but fails in production as the input distribution drifts | Eval set grows monotonically from production reclassifications; the Eval meta-agent flags drift |
| **Data-spine corruption** — chain breaks, idempotency violated | Chain hash + canonical-JSON conformance + replay-verify |
| **Skill atrophy** (the Air France 447 failure) — humans delegate so long they can't perform the task | Rotation; "manual mode" days where the agent is muted; "what would you have done" sampling to keep calibration |
| **Mode confusion** — humans don't realize what mode the agent is in | Explicit mode UI; agent-issued callouts ("approving in LIVE mode; last shadow regression 4 days ago"); distinct visual treatment per mode |
| **Over-trust calibration** — humans rubber-stamp because the agent is usually right | Forced sampling — every Nth "easy" case routed through human review regardless of confidence; audit-rate dashboard surfaces actual review depth |
| **Process freezing** — software crystallizes a v1 reality and never evolves | Exception volume is the leading indicator; the lead owns a scheduled process-review cadence with the exception queue as input |
| **Cascade failure** — agent A's bad output is agent B's confident input | Cross-checks at agent-to-agent boundaries; defense in depth (queues over direct RPC lean toward this) |
| **Customer-trust erosion** — the customer realizes an agent sent the ack and feels deprioritized | Transparency policy; visible human-takeover paths; the lead owns the relationship, agents handle the transactional substrate |

The list is not exhaustive; new failure modes earn entries as they're discovered. The Audit meta-agent is the natural home for this catalog in machine-readable form.

### Verifiable success criteria

An architecture without testable claims is just aesthetics. The platform is working if:

- **Time-to-disposition** for an inbound order from a known customer drops from N minutes (human) to seconds (agent, auto-actioned) for the large majority of straightforward cases.
- **Lead calendars measurably shift** from inbox-processing to customer calls, agent-eval review, and process iteration.
- **Every department's eval set grows monotonically;** shadow flags flip off only when pass rate clears the per-intent threshold.
- **Exception volume trends down or holds flat** as production volume grows. Rising exceptions on a flat process is a drift signal.
- **Audit-chain coverage is sampled and published** — the Audit meta-agent verifies end-to-end chains (inbound message → envelope → classification → agent decision → canonical write) on a regular cadence.
- **Customer-experience signal improves.** An AI-native shop is supposed to *feel* better to deal with, not worse.

---

## 11. Compliance as architecture — CMMC, CUI, ITAR

For a defense-adjacent precision manufacturer, CMMC is not a phase-2 concern bolted on after product-market fit. It is a property the architecture either has or doesn't. The good news: **most of what CMMC Level 2 asks for, this architecture produces as a byproduct of being built correctly.**

### The audit chain *is* the compliance substrate

CMMC L2 wants audit and accountability (the AU control family): records of what happened, who did it, and the ability to reconstruct events. The Data layer's append-only chain ([§4](#4-the-data-layer--the-canonical-spine)) and the AI layer's per-invocation provenance ([§7](#7-the-ai-layer--agents-as-first-class-principals)) are *already* that evidence — not a separate logging system you stand up to satisfy an assessor, but the same chain the platform runs on. "Every auto-action is undoable; every decision is inspectable" is an operating principle and an AU-2/AU-3/AU-11 evidence story at the same time.

Default-deny authorization with `access_granted` / `access_denied` events ([§4](#4-the-data-layer--the-canonical-spine), invariant 4) is the access-control story (the AC family) in the same breath. You don't reconstruct who could see what — it's in the chain.

### CUI-native, not CUI-gated

The cleanest posture for a small shop is to treat *everything in the controlled system as if it's CUI* and put the whole thing inside one accreditation boundary, rather than maintaining a classification gate and a dual data path. The cost of over-classification is near zero (the data stays in the boundary); the cost of under-classification is a finding. A workable classification spine:

| Data type | Typical classification |
|---|---|
| Source drawings, extracted dimensions, CAM files, in-process models, inspection measurements, FAI/cert packages | **CUI** (derivative of controlled geometry) — stays in the boundary |
| Job/operation/shipment records (IDs, quantities, dates, status, carrier) | **FCI** — schedulable/commerce data, exportable to commercial systems |
| Tool lists, machine-utilization metrics | **Uncontrolled** |

The rule of thumb: **when in doubt, treat it as CUI.** The architecture makes that affordable because the controlled boundary is the default home, not a special zone.

### File control as a first-class subsystem

Controlled artifacts (drawings, CAM, models, inspection data, certs) deserve their own discipline beyond "store them in a bucket":

- **Single source of truth.** All controlled files live in the accredited store. Period.
- **Leases, not copies.** Endpoints don't *download* files; they take tracked, time-limited *leases*. The system knows where every copy is at all times — which workstation, which job, which user.
- **Aggressive, confirmed cleanup.** Local copies auto-delete when jobs complete, leases expire, or a session is revoked. The endpoint agent must *confirm* deletion, not merely be told to delete — unconfirmed deletions raise alerts. This shrinks the CUI exposure footprint to operational need and makes "where is this controlled file right now" an answerable, dashboarded question.
- **Lightweight version control.** Draft → released → superseded, with one released version at a time and a required change note. Not PLM ceremony — the model a 50-person shop actually works in.

This subsystem is also where an **exposure report** lives: for a given program or customer, which controlled files exist on which endpoints, and a footprint that should *trend down* as jobs complete. That's both an operational hygiene tool and exactly the artifact an assessor wants to see.

### Substrate implications

CUI workloads ultimately want an accredited environment (a government-community cloud at the appropriate FedRAMP level). The architecture's stance on this is in [§12](#12-substrate-and-portability): the domain code is written to be **substrate-portable from day one**, so the move from a commercial edge platform to an accredited cloud is an infrastructure adapter swap, not a rewrite. You can build and prove the platform on a fast commercial substrate and carry it into the accredited boundary when CUI scope demands — without re-architecting.

---

## 12. Substrate and portability

A reference architecture that hard-codes a vendor is a brochure. This one is built so nearly every box in the diagram can be swapped, because the discipline that makes that possible is also the discipline that makes the platform testable and accreditation-portable.

### The infrastructure boundary

The rule: **domain code never touches infrastructure directly.** It talks to a small set of interfaces — a `Database`, a `BlobStore`, a `SecretStore`, a `Clock`, an `IdGenerator` — and the concrete implementations live behind an infrastructure boundary that a CI check enforces (no raw infra handles leak into domain modules). The payoff is threefold:

- **Testability.** Domain logic runs against in-memory fakes; no cloud round-trips in the unit suite.
- **Portability.** Swapping the backing store (an edge SQL database for a cloud one, one object store for another) is an adapter change, not a domain change.
- **Accreditation portability.** This is the one that matters for CMMC. The same domain code runs on a fast commercial substrate today and inside an accredited government-cloud boundary tomorrow. The CUI move ([§11](#11-compliance-as-architecture--cmmc-cui-itar)) becomes an infrastructure project, not a re-platforming.

### Why edge-serverless is a good default

For a shop-scale operation, a small-blast-radius, edge-serverless substrate (lightweight workers, an edge SQL store, object storage, queues) is a strong default: it is cheap at low volume, operationally simple, and globally fast for distributed shop floors and remote staff. The per-service footprint is small enough that "one service per department vertical" is affordable. The numbers are not the point — the point is that **the architecture doesn't depend on them.** A team that prefers a different cloud, a self-hosted Postgres, or an open-source ERP backend can adopt the model wholesale and change the substrate section.

### A note on portable canonical state

Because the Data layer is event-sourced with a normative serialization and chain hash ([§4](#4-the-data-layer--the-canonical-spine)), canonical state is *portable in the strongest sense*: the event log is the source of truth, projections are rebuildable anywhere, and conformance vectors let an independent implementation prove it agrees. Migrating substrates means replaying a verifiable log, not trusting a database dump.

---

## 13. Reference implementation

This architecture is generalized from a production system at **Final Frontier Manufacturing**, a precision aerospace contract manufacturer. The implementation is not open source, but the shape is exactly what this document describes, and naming the real pieces makes the abstraction concrete:

- **A canonical business-object store** implements the Data layer — event-sourced, chain-hashed, idempotent, default-deny, with types generated from the published ontology. It is the system of record, replacing a SaaS ERP's role over a deliberate drain period.
- **A published ontology** (Apache 2.0, separate repo) is the Layer-2 manufacturer data model — the contract-manufacturer entities, the provenance-and-verification substrate, and worked decomposition walks of real parts. The store's schemas are generated from it.
- **An email-intake substrate** is the canonical example of a four-faced service: object storage + ledger (Data), webhook/queue/router (Software), a classifier (AI), and a triage console (Human). It routes inbound work to department verticals over queues and holds no business logic itself.
- **Department verticals** are shipping and in progress along the [§9](#9-the-department-vertical--the-unit-of-delivery) pattern — orders (PO extraction, quote comparison, contract review, acknowledgment), quoting (estimating vs. pricing, deterministic vs. probabilistic cost), purchasing, quality, finance — each a full-stack Data/Software/AI/Human slice.
- **A scheduling / MES layer** consumes canonical job state and runs the capacity-management loop (readiness engine, pool utilization, the dispatch board), the deterministic Software face that the floor runs on.
- **A machine-telemetry pipeline** (open source, Apache 2.0) brings MTConnect data off the floor — the Layer-1 standards feed into the digital thread.
- **A continuous-compliance engine** turns the annual AS9100 audit into live exception monitoring — the operating-discipline and compliance-as-architecture ideas made into a running system.

The substrate today is edge-serverless, written behind the infrastructure boundary of [§12](#12-substrate-and-portability) so the CUI-scope move to an accredited government cloud is an adapter swap rather than a rewrite. The public artifacts — the ontology, the telemetry pipeline, this document — are the parts meant to be shared, forked, and improved by the field.

---

## 14. Operating principles

The invariants the platform commits to. New systems and agents must respect them. These are the one-page version of everything above.

1. **No record duplication.** If data has a canonical store, every other system references it by ID rather than copying.
2. **Each service writes only to its own canonical state + audit log.** Stay in your lane; cross-system reads are by reference.
3. **Confidence-gated automation.** Every probabilistic decision carries a calibrated confidence. High auto-acts, medium reviews, low/novel/conflicting escalates. **Recall over precision.**
4. **Shadow mode before live action.** Every new agent and new intent runs classify-only until evals clear threshold. Human corrections during shadow are eval feedstock.
5. **Every auto-action is undoable; every decision is inspectable.** Distributed audit chains stitch by canonical IDs. This is also the CMMC evidence story.
6. **Agents are first-class principals.** Identified, scoped, audited per-agent. No shared keys in steady state.
7. **Agents are invoked with discrete work items.** Bounded task, explicit provenance — what the system gave it, what it fetched, what it decided. Not auto-ranging (for now).
8. **Knowledge artifacts skew human-readable.** Authoring is the binding constraint, not consumption. Markdown beats YAML beats schema; tooling adapts prose afterward.
9. **The work is a state transition on a canonical business object.** No separate task system; the taxonomy is implicit in the state machines you already model.
10. **The human accountability seam is permanent; the verification burden is not.** Ownership and signature stay human — that answers to a regulator and a court, not to model capability. The verification burden narrows toward the exceptions as agents earn trust. Humans move to the top of the loop, not out of it.
11. **Domain code never touches infrastructure directly.** It talks to interfaces; concrete implementations live behind a boundary CI enforces. This is the portability and accreditation guarantee.
12. **Everything controlled is CUI by default.** When in doubt, treat it as CUI. The boundary is the default home, not a special zone.

---

## 15. What this is not, and open questions

### What this document does not cover

- **Per-system internals.** Each system has its own design of record.
- **Agent-specific business logic.** Lives in each vertical.
- **Deployment, infra, and secrets operations.** Substrate-specific.
- **A finished Knowledge-layer architecture.** By design — its shape is meant to emerge bottom-up from many department attempts ([§6](#6-the-software-layer--deterministic-systems-and-the-maturity-ladder)), not be specified top-down.

### Open questions worth arguing about

These are genuinely unsettled, and a reader who has built in this space will have opinions:

1. **Knowledge-layer shape.** Where does process knowledge live, in what form, and how is it published to humans, agents, and systems at once? The bet here is "harvest, don't design." That bet could be wrong for larger orgs.
2. **Agent-to-agent flows — direct vs. queued.** Cross-vertical handoffs (purchasing → quality, orders → quality for FAI scheduling) can be direct service calls or cross-agent queues. Queues lean toward cascade-failure defense; direct calls win on latency and simplicity. Both probably end up in use; the question is the rule for when each applies.
3. **Audit-chain unification.** Per-system logs stitched by canonical IDs and walked by an Audit meta-agent — versus a dedicated cross-system audit aggregator. CMMC traceability needs *across-system* chains; is periodic verification enough, or does the regulated case demand a real-time aggregator?
4. **Invocation-model relaxation.** "Agents are invoked, not auto-ranging" is right for today's capability. What is the principled trigger for relaxing it — and what new failure modes does that open?
5. **The maturity-ladder ratchet.** Graduating an AI face to a Software face is how knowledge compounds. What's the discipline that keeps a crystallized rule from quietly going stale as reality drifts out from under it? (Exception volume is the proposed signal — is it sufficient?)

---

*This is a living document. The argument matters more than the prose; if your experience contradicts a claim here, that contradiction is the most valuable thing you can send back.*
