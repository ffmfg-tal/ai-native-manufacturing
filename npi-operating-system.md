# The NPI Operating System

**Manufacturing graph · state-of-the-art part understanding · bounded AI · controlled-plane stack**

*2026-07-25 · Companion to [REFERENCE-ARCHITECTURE.md](REFERENCE-ARCHITECTURE.md) — this document makes §5 (ontology & provenance), §7 (bounded AI), and §11 (compliance as architecture) concrete for the hardest workflow a job shop runs: new-product introduction, from customer drawing to certified first article. Generalized from a production implementation. Claims about the research literature are cited in [Sources](#sources).*

---

## The position

**Build an NPI operating system, not an autonomous "AI machinist."** The durable asset is a structured digital thread tying customer intent → manufacturing intent → executable artifacts → measured results. Deterministic kernels compute the physical facts; bounded models reason over them; humans own decisions until each narrow capability earns autonomy with evidence. The moat is not the frontier model — it is the shop's owned mapping between design intent, manufacturing decisions, executable practice, and measured outcomes. Better models keep raising the value of that substrate instead of forcing a rewrite.

This is also what the evidence says works. Across the 2018–2026 research literature and the commercial landscape, the convergent production pattern is: *deterministic geometry interrogation for features, shop-tunable rules for manufacturability, and machine learning confined to three jobs — document extraction, similarity search, and regression on the shop's own historical outcomes.* Vision models must never *measure* geometry from pixels; language models must never invent a number; both are already spectacular at reading documents and reasoning over typed, structured facts — and getting better every model generation. Section [4](#4-what-the-state-of-the-art-actually-is) lays out the measured evidence and works it forward; section [5](#5-what-we-propose-that-is-new) states what this architecture adds to it.

## 1. The core object: a manufacturing graph

Every job becomes a versioned graph. Today the four things the graph ties together live in disconnected places — a PDF someone reads once, a programmer's head, an ERP routing, a stack of inspection reports — and the connective tissue is redrawn informally on every job. The graph writes that connective tissue down as data instead of losing it at every handoff.

| Node kind | What it captures |
|---|---|
| **Source** | A PDF region, a STEP face/entity, a PO clause, a customer spec paragraph — the exact place a fact came from |
| **Requirement** | Dimension, tolerance, material, finish, marking, certification |
| **Feature** | Hole, pocket, slot, bore, sealing face, thin wall — the geometry a requirement attaches to |
| **Process state** | Saw blank, Op10 result, heat-treated state, plated state, finished state — the part *as it exists* at a point in its routing |
| **Setup** | Machine, orientation, WCS, fixture, and which features are accessible from it |
| **Operation** | Rough, finish, drill, EDM, inspect, passivate — a step that transforms process state |
| **Resource** | Machine, tool assembly, holder, fixture, gage, CMM |
| **Characteristic** | Requirement + inspection method + frequency + result (AS9102-aligned) |
| **Decision** | The selected route, the rejected alternatives, and the engineer's rationale |
| **Risk** | Unreachable tolerance, distortion, tool access, finish buildup — a hazard named before it becomes a defect |
| **Outcome** | Actual cycle time, tool life, inspection results, NCR/rework |

Most of these already have partial homes in the [precision-manufacturing ontology](https://github.com/ffmfg-tal/precision-manufacturing-ontology). The graph's real contribution is making **Decision** and **Risk** first-class, attributed nodes — today they exist only as tribal knowledge or, at best, a comment in a routing.

### Assertion metadata — the load-bearing discipline

Every assertion in the graph, regardless of node kind, carries four things:

1. **Provenance** — the exact PDF box, STEP entity, database record, or human it traces to.
2. **Status** — one of `extracted | computed | proposed | approved`: a fact read from a source document, a deterministic calculation, an AI proposal, or an approved human decision.
3. **Confidence + assumptions** — how sure, conditioned on what.
4. **Revision/approval history** — who changed it, when, under what authority.

The rule this enforces: **an AI inference must never silently become authoritative customer intent.** Status transitions are explicit, attributed events — never an implicit upgrade from `proposed` to `approved` because nobody objected. This is the provenance-and-verification substrate of the reference architecture (§5) applied to a whole job's reasoning chain instead of individual facts.

## 2. Partitioned by classification

For a defense-adjacent shop, the graph is **partitioned by data classification, not unified** — a consequence of ITAR/CUI handling requirements, not a modeling choice:

- The **controlled technical-data plane** — sources, geometry, requirements, features, characteristics, callout↔face links, and the decisions made about them — lives in an isolated environment purpose-built for CUI (the reference stack in §3).
- The **uncontrolled operational plane** — job status, capacity, schedule, resources, cross-cutting registries — lives in the commercial canonical spine.
- Cross-partition references are **opaque IDs only**: navigation, not data. No permissive CORS, no cross-plane embeds, no server-side payload transfer between planes.
- **The ERP remains system of record** for routing, jobs, and actuals. The graph references those objects by ID and holds what an ERP structurally cannot: intent, rationale, provenance, rejected alternatives.

A controlled job's graph is therefore never one queryable object in one place. That is by design, not a gap to close later. Industry standards — QIF, STEP AP242 PMI, CMM program formats — are interchange formats at the boundary, never the internal data model.

## 3. The controlled-plane reference stack

A concrete, running shape for the controlled plane: an AWS GovCloud (US) file-and-AI plane **designed against NIST SP 800-171 (CMMC Level 2) controls**, buildable by a small team, with the audit trail as the system rather than a report generated from it. Everything below is serverless-managed — there is no fleet to patch and no VPN to babysit.

| Layer | Shape |
|---|---|
| **Partition** | AWS GovCloud (US). The boundary is the partition itself: controlled data, the compute that processes it, and the AI lane that reads it all live inside; nothing outside ever holds payloads. |
| **Object store** | S3, versioned, KMS customer-managed key, TLS-only bucket policy. The **S3 version-id is the universal immutable reference** — every derived artifact records exactly which bytes it came from. Archive-never-delete retention posture. |
| **Metadata + audit** | DynamoDB tables for file metadata and an **append-only events table: one event per access decision — allow *and* deny — with dual attribution** (service principal + authenticated human) on every write (SP 800-171 §3.3 / AU-2, AU-3, AU-11). CloudTrail S3 data events land in a separate audit bucket. |
| **Identity** | Enterprise IdP (e.g., Entra ID) via OIDC, **fail-closed** middleware — the app never has in-house login. Device-compliance and **US-persons group claims** gate every request (ITAR); a missing claim is a deny, and the deny is an event. |
| **Data path** | Presigned URLs move bytes browser↔S3 directly — **application compute never touches file payloads**. The web UI is served from inside the partition; DNS points at the partition with no commercial CDN or proxy in the data path. Downloads are attributable checkouts (soft-lock awareness, not hard locks). |
| **AI lane** | **In-partition Bedrock is the only model lane that ever sees controlled technical data.** Commercial AI tools never do. Model IDs are pinned by configuration, not code — the pipeline is model-agnostic by design. |
| **Pipelines** | SQS-driven workers per capability: the print lane and model lane of §5, each emitting typed, provenance-tagged JSON into the graph. |
| **Hygiene** | **Logs are CUI-free by construction** — IDs, counts, timings, never payloads or geometry. No third-party telemetry, error reporting, or log shipping in-partition. Derived artifacts carry CUI banners and provenance. Secrets live in the platform secret store, validated at the boundary; never in repos. |

> **Honest scope note.** "Designed against controls" is not "assessed." A stack like this generates the objective evidence CMMC Level 2 asks for as a byproduct of operating — that is the point of compliance-as-architecture (§11) — but certification is an assessment outcome, not an architecture property. Claim the architecture; earn the certificate.

## 4. What the state of the art actually is

New-product introduction begins with two artifacts: a 2D print (still the contract document across the aerospace supply chain) and a 3D model that usually carries no tolerances. Understanding the part means reading both and joining them. Here is what the measured literature says about each leg, as of mid-2026.

### 4.1 Reading the print

The published record traces a steep capability curve — read it as a trajectory, not a verdict:

- **2024-generation** frontier models reading a whole sheet zero-shot missed most of a dense drawing: GPT-4o measured at **25.4% recall** (F1 35.5) on GD&T extraction, Claude 3.5 Sonnet at a **56% hallucination rate** ([Khan et al. 2024](https://arxiv.org/abs/2411.03707)). Those numbers date the *models*, not the task.
- The same task run **detect-then-parse** (localize every callout with an OBB detector or vector-PDF coordinates, then read each crop) reached **F1 93–97 with ~5–11% hallucination** with the same generation of models ([2505.01530](https://arxiv.org/abs/2505.01530), [2506.17374](https://arxiv.org/abs/2506.17374)) — proof the gap was engineering, not physics.
- **Current-generation** frontier models (the Claude Opus 5 / Fable class, late 2026) routinely one-shot clean prints end-to-end; in our production pipeline, a two-pass frontier extraction reads a complete aerospace drawing — dimensions, feature control frames, datums, notes, threads, finishes — without error. Public benchmarks lag frontier capability by roughly a model generation; expect the raw-accuracy motivation for cropping to keep fading.
- What does **not** fade: **location anchoring as evidence.** A characteristic without a sheet anchor can be *correct* but not *cheaply verifiable* — the anchor is what makes ballooning, AS9102 characteristic accounting, revision-to-revision diffs, and the two-second human confirm possible, and what makes an extraction *repeatable* across model versions. Anchor because the QMS demands durable evidence, not because the model needs help. At sufficient capability the detector and the reader collapse into one model call — the anchored output contract survives either way.
- Structured *numeric* content parses far better than free text (**F1 0.963 vs 0.672** in same-era pipelines, [2510.21862](https://arxiv.org/abs/2510.21862)), and no large public dataset of annotated drawings exists — a shop's own logged corrections remain a genuinely scarce asset regardless of how good models get.

### 4.2 Reading the model

For machining-feature recognition from CAD, the production-grade answer is still **deterministic B-rep interrogation** — classify each face's surface type, build the face-adjacency graph with edge convexity, recognize holes/pockets/bosses by rule, cluster access directions for setup signals. The learned alternatives are impressive on paper and brittle in practice:

- B-rep neural networks (graph networks and transformers over faces/edges) score **97–99%** on the standard benchmarks — which are synthetic parts, features boolean-subtracted from rectangular stock. Measured on real, human-designed parts the same class of model drops to **51–80%** ([BRepGAT 2023](https://academic.oup.com/jcde/article/10/6/2384/7453688); cross-dataset reproductions in [BRepFormer 2025](https://arxiv.org/abs/2504.07378)). Under arbitrary part orientation, benchmark accuracy can collapse from >95% to **~10%** ([FoV-Net 2026](https://arxiv.org/abs/2602.24084)).
- The 2026 counter-trend is label efficiency, not bigger nets: a calibrated gradient-boosting pipeline over B-rep adjacency features matches graph networks on the benchmark while training in seconds on CPU from **~250 labeled parts** ([FeatureFox 2026](https://arxiv.org/abs/2604.26770)); masked-autoencoder pretraining reaches **97% accuracy with 1% of labels** ([2603.14927](https://arxiv.org/abs/2603.14927)). Both point the same way: rules first, then learned components trained on *your own* parts — never a synthetic-benchmark model deployed as-is.
- When a customer ships STEP AP242 with **semantic PMI**, tolerance-to-face association is already in the file and can be read with open tooling (OCCT/XDE; NIST's freely licensed PMI test models are the validation fixtures). Build that reader — it is days of work and defines the target schema — but do not plan around receiving MBD; 2D prints remain the contract document.

### 4.3 What language and vision models can and cannot do

The benchmarks here are 2024–25-generation and capability has visibly moved since — but the *shape* of the failure modes is the durable finding. Distinguish two tasks that look similar and are not: **reading a printed value** (transcribing the callout text on a drawing — approaching solved at the frontier) and **measuring unprinted geometry from pixels** (inferring a dimension nobody wrote down, from a render or photo — still unreliable):

- **Don't let a vision model *measure*.** VLMs systematically fail at indicator localization — judging *where* a value sits relative to a scale or feature — and wrap wrong numbers in plausible reasoning ([MeasureBench 2025](https://arxiv.org/abs/2510.26865)); frontier models scored **61%** on multiple-choice questions about rendered mechanical parts ([CAD-VQA 2024](https://arxiv.org/abs/2409.02253)). Reading callout text is a different, easier task and today's models are excellent at it. Renders verify topology; the B-rep measures.
- **LLMs over a typed geometry API barely fail.** In the closest published benchmark, essentially all errors came from perceptual grounding (which faces constitute "the part"); across 111 questions the LLM made **one reasoning error and zero syntax errors** once it worked against typed geometry properties ([QueryCAD 2024](https://arxiv.org/abs/2409.08704)). A pipeline whose features come from deterministic B-rep analysis rather than segmentation of renders sidesteps the failing component entirely.
- **The field converged on the neurosymbolic split from both directions**: geometry facts + graph features feeding an LLM reasoning agent, with renders used only as a verification check ([AgentsCAD 2026](https://arxiv.org/abs/2607.02448)); knowledge-grounded retrieval beating frontier models by ~25 points on machining Q&A precisely because numeric process parameters must come from evidence, not the model ([ARKNESS 2025](https://arxiv.org/abs/2506.13026)). Setup-dependent reasoning is measurably the hardest tier even for trained models ([BenDFM 2026](https://arxiv.org/abs/2603.13102)) — rank hypotheses with evidence attached; let humans sequence and approve.

### 4.4 The join is green field

Associating each print callout with the model faces it governs — the thing that makes a requirement *inspectable* and a feature *priced* — is where the state of the art runs out:

- Commercial FAI tooling automates sheet ballooning (balloons live on the PDF) and MBD ballooning (PMI already attached to faces). **No commercial tool cross-walks a 2D print onto a bare 3D model's faces.**
- Exactly one published recipe exists (Feb 2026): deterministic candidate scoring (type gate, dimensional agreement, multiplicity) with LLM escalation on ambiguous cases and single human review — **F1 0.86**, against **F1 0.41 for the deterministic pass alone**; the LLM stage participated in 96% of decisions ([2602.18296](https://arxiv.org/abs/2602.18296)). The LLM is load-bearing here — but only *after* both sides have been reduced to typed candidates.
- There is no public dataset for this task at all.

### 4.5 Designing for the capability curve

Assume every number in this section improves — the frontier already moved between the papers above being written and this document being published. The architecture's job is to make that improvement *consumable* rather than disruptive:

- **A new model is an eval run, not a rewrite.** The model gateway (§6) shadow-replays the approved-outcome corpus against each new frontier model; adoption is a comparison, days after release.
- **Authority rides the curve with evidence.** The autonomy registry re-baselines each capability per model version — as models strengthen, capabilities climb from `suggest` toward `closed loop` on measured performance, not vibes.
- **The deterministic lanes migrate roles, they don't retire.** As one-shot extraction saturates, computed geometry shifts from accuracy-critical scaffolding to *independent verification*: a second derivation of the same fact, exact and nearly free, is what makes increasingly-capable model output cheap to trust — and what catches the errors that are in the *documents*, which no amount of model intelligence fixes.
- **The fixed points don't move with intelligence:** provenance and assertion status (evidence is a QMS requirement, not a model crutch), cross-lane validation (a drawing/model conflict is a customer RFI at any IQ), numbers-from-source, and human release authority.

Don't architect around today's model weaknesses; architect for verifiable delegation at any capability level.

## 5. What we propose that is new

No published system runs the whole loop. The closest precedents each validate one leg — code-over-geometry-API ([QueryCAD](https://arxiv.org/abs/2409.08704)), facts-plus-LLM DfM reasoning ([AgentsCAD](https://arxiv.org/abs/2607.02448)), scored-candidates-plus-LLM callout mapping ([2602.18296](https://arxiv.org/abs/2602.18296)) — and none combines them under an assertion-status discipline with the outcome loop closed. The architecture this document proposes is:

**Two deterministic lanes first.**
- *Print lane:* region detection (or vector-PDF coordinates) → per-crop transcription → classification into AS9102-style characteristics. Software localizes; the LLM reads crops it was pointed at, in multiple passes with distinct jobs (transcribe, then classify) rather than one omnibus prompt.
- *Model lane:* B-rep interrogation → typed geometry facts (surface census, holes with axis/⌀/depth/L-D, pocket depths and corner radii, access-direction clustering, thin walls) — computed, never inferred.

**Then iterative LLM passes over the two lanes' structured outputs**, each pass with a narrow contract and each output written as a `proposed` assertion:

1. **Reconcile** — map each extracted characteristic to candidate features via deterministic gates (type, value, multiplicity, datum priors); escalate only ambiguous cases to the LLM with the callout crop plus candidate JSON.
2. **Cross-validate** — residual extraction error is caught against computed geometry (a ⌀.250 callout with no ⌀.250-compatible cylinder anywhere is a flag), and model/drawing disagreement is **surfaced as an RFI, never resolved silently by the model**. This pass matters *more*, not less, as extraction saturates: a perfect reader faithfully extracts a wrong drawing — cross-lane checks catch document errors, not just model errors.
3. **Reason** — only over the fused, provenance-tagged record: manufacturability risks against shop-tunable thresholds, setup hypotheses ranked with geometric evidence attached, cost drivers narrated while regression on the shop's own actuals computes the numbers.

**Humans approve; the deltas compound.** Every confirmation or correction is an attributed event promoting `proposed` → `approved`. That stream is simultaneously the audit trail, the evaluation corpus for shadow-replaying new models, and — because no public dataset exists for either the drawing side or the join — a training asset competitors cannot download.

The claim, stated carefully: each component above has precedent; the *system* — dual deterministic-first lanes, iterative narrow-contract LLM passes, cross-lane validation, assertion-status governance, and an outcome loop feeding back from the shop floor — does not appear in the published literature or any commercial product we could document as of mid-2026. It is also, not coincidentally, the shape the failure evidence in §4 forces you into.

## 6. Bounded AI: the operating rules

- **Feed models typed, structured facts — never raw geometry, never pixels-for-measurement** (§4.3).
- **Numbers come from retrieval or deterministic computation, cited.** Feeds, speeds, tolerances, prices: the model narrates, flags risk, explains outliers; a kernel or a regression on the shop's own actuals computes. Evidence-linked answers double as AS9100 objective evidence.
- **Setup and workholding output is ranked hypotheses with geometric evidence attached.** Humans sequence and approve.
- **G-code and CMM motion always come from the CAM/CMM system plus an approved post — never from a language model.** AI generates *CAM intent* (setup, stock state, workholding concept, feature-to-operation allocation, verification requirements); the deterministic toolchain generates paths.

### The autonomy registry — no global trust setting

"AI planning" never gets one trust dial. Every narrow capability has a registry record — scope, model version, validation set and measured performance, consequence-of-failure class, current authority — and advances independently through five rungs:

`observe` → `suggest` → `draft` → `exception review` → `closed loop`

Promotion is earned per task, material family, machine class, part/process class, customer/quality level, and model version — hole recognition may reach closed-loop while five-axis workholding stays advisory indefinitely. A model swap re-validates authority. Every promotion is an attributed event with the evidence attached: default-deny, applied to AI capability. New capabilities start at `observe`.

### The model gateway

Every model integration sits behind versioned prompts, typed input/output contracts, and configuration-pinned model IDs; every proposal is recorded with model ID, prompt version, and input hash. When a better model appears, **replay historical jobs in shadow mode against the approved-outcome corpus** and compare before switching. Nothing downstream cares which model generated a proposal — which is exactly what makes the substrate, not the model, the asset.

## 7. Human authority

| Domain | AI initially | Human owner |
|---|---|---|
| Requirement extraction | Extract and reconcile | Manufacturing / quality engineer |
| Feature recognition | Propose groups and relationships | Manufacturing engineer |
| Route planning | Generate alternatives, with risks | Manufacturing engineer |
| Setup / workholding | Propose and analyze | Engineer / programmer |
| Tool selection | Rank qualified assemblies from the shop's crib | Programmer |
| Toolpaths | Prepare templates / skeletons | Programmer |
| Inspection coverage | Generate characteristic plan | Quality engineer |
| CMM execution | Generate skeleton | CMM programmer |
| Commercial estimate | Calculate from approved assumptions | Estimator |
| **Release** | **Never unilateral** | **Authorized human** |

The interface is a part-centric engineering workbench — print, model, plan, requirements, risks, and approvals on one screen, with humans editing structured decisions rather than rewriting generated reports. The accountability seam is permanent (§8 of the reference architecture); the verification burden is what narrows.

## 8. How it improves without training models

Capture the delta between the AI proposal, the engineer-approved plan, the CAM implementation, shop-floor execution, and the inspection outcome. That single habit yields: better retrieval examples, updated deterministic rules, better standard process recipes, better estimates and risk priors, a permanent evaluation corpus, and automatic shadow-replay whenever a better model ships. No fine-tuning required to start — and if fine-tuning ever pays (§4.2 says ~250 labeled parts is the entry ticket), the labeled dataset already exists.

### Build posture

This document is a north star, not a build plan. Implementation grows **one consumer-driven vertical slice at a time** — each slice adds only the graph objects it consumes, in the system that needs them. No big-bang graph schema, no upfront unification of the planes, no node types built before something writes to them. The first real nodes are the ones NPI touches first: extracted requirements and computed geometry facts, joined into characteristic↔feature links a human can confirm in seconds.

## Sources

Key citations for the claims in §4–5 (arXiv/publisher links; a longer bibliography lives with the underlying survey):

- Khan et al., *Fine-tuning VLMs for engineering-drawing extraction* — [arXiv:2411.03707](https://arxiv.org/abs/2411.03707); detect-then-parse pipelines [arXiv:2505.01530](https://arxiv.org/abs/2505.01530), [arXiv:2506.17374](https://arxiv.org/abs/2506.17374), [arXiv:2510.21862](https://arxiv.org/abs/2510.21862)
- 2D annotation → 3D feature mapping (the one published join recipe) — [arXiv:2602.18296](https://arxiv.org/abs/2602.18296)
- BRepGAT (real-part transfer collapse) — [JCDE 2023](https://academic.oup.com/jcde/article/10/6/2384/7453688); BRepFormer — [arXiv:2504.07378](https://arxiv.org/abs/2504.07378); FoV-Net (rotation collapse) — [arXiv:2602.24084](https://arxiv.org/abs/2602.24084)
- FeatureFox (label-efficient, CPU-only feature recognition) — [arXiv:2604.26770](https://arxiv.org/abs/2604.26770); masked B-rep pretraining — [arXiv:2603.14927](https://arxiv.org/abs/2603.14927); AAGNet (open multi-task baseline, MIT) — [github.com/whjdark/AAGNet](https://github.com/whjdark/AAGNet)
- QueryCAD (LLM-over-geometry-API error profile) — [arXiv:2409.08704](https://arxiv.org/abs/2409.08704); AgentsCAD (facts + LLM reasoning + render verify) — [arXiv:2607.02448](https://arxiv.org/abs/2607.02448); ARKNESS (retrieval-grounded machining Q&A) — [arXiv:2506.13026](https://arxiv.org/abs/2506.13026); BenDFM (setup-dependence is hardest) — [arXiv:2603.13102](https://arxiv.org/abs/2603.13102)
- MeasureBench (VLMs can't read instruments) — [arXiv:2510.26865](https://arxiv.org/abs/2510.26865); CAD-VQA — [arXiv:2409.02253](https://arxiv.org/abs/2409.02253)
- NIST MBE PMI test models & STEP File Analyzer — [nist.gov](https://www.nist.gov/ctl/smart-connected-systems-division/smart-connected-manufacturing-systems-group/mbe-pmi-0), [github.com/usnistgov/SFA](https://github.com/usnistgov/SFA); OCCT XDE GD&T reading — [dev.opencascade.org](https://dev.opencascade.org/doc/overview/html/occt_user_guides__xde.html)

---

*Provenance of this document: synthesized 2026-07-25 by Final Frontier Manufacturing from an external architecture memo (reconciled against production constraints: the CUI partition, ERP as system of record, small-team sequencing) and a five-thread survey of the feature-recognition, LLM/CAD, and drawing-understanding literature plus the commercial landscape. Drafted with Claude; direction and approval by FFMFG engineering. Published under the repository's Apache-2.0 license. Practice what §1 preaches: this page is an `approved` assertion, and its sources are named.*
