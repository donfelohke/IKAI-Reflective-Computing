# IKAI Research Agenda

**Governing proposition:** IKAI = NAKEBUSEN + WARENA.  
**Status:** Candidate research questions; no completed findings are implied.

## Research thesis

How can NAKEBUSEN's human practice and WARENA's sovereign technical capability meet in physical environments while preserving human authority, craft knowledge, participant agency and technological inspectability?

Every proposed capability must identify both its practice need and the WARENA engineering capability required. A technology without a demonstrated practice need is not a requirement.

## P0 — Foundations and systems literacy

Establish the shared concepts required to reason consistently across IKAI programmes before committing to implementation-specific abstractions.

1. Which fundamentals govern the physical, informational, computational and human dimensions of each research problem?
2. Which primitives are genuinely reusable, and which are specific to one implementation?
3. Which shared models are needed for boundaries, interfaces, data flow, coordinate frames, time, state, resources, authority and evidence?
4. How should units, uncertainty, provenance, clock domains and coordinate conventions be represented?
5. Which existing standards and concepts should be reused rather than redefined?
6. How can the learning path connect mathematical and scientific basics to practical engineering exercises?
7. Which invariants must hold across all implementations, and how can each be tested?

**Foundational records:** [IKAI Foundations](FOUNDATIONS.md), [Systems Fundamentals](fundamentals.md), [System Primitives](primitives.md), [System Models](system-models.md) and [Foundations Learning Path](foundations-learning-path.md).

## Priority programmes and questions

### P1 — Human practice and experience (NAKEBUSEN-grounded)
1. What do practitioners and participants actually do, communicate, negotiate and decide?
2. Which parts of practice depend on touch, material knowledge, conversation, trust or tacit craft?
3. Where would references, visualisation, documentation or continuity genuinely help?
4. What should remain physical, interpersonal, unrecorded or deliberately uncomputed?
5. How do participants control records, retention, access and deletion?

### P2 — Reflective surfaces and physical interfaces
1. Which human task benefits from a reflective or spatial interface?
2. Does an ordinary mirror plus adjacent display outperform an integrated optical surface?
3. How do lighting, luminance, contrast, colour, viewing angle, distortion, heat, safety and serviceability compare?
4. Can the task be served better by a physical object, printed reference or conventional display?

### P2 — Passive-first Compute Mirror

**Governing operation:** CLASSIC passive reflection must remain fully usable with all digital power physically disconnected. Optional digital operation is additive, independently controllable and must never make the classic mirror dependent on compute.

The research distinguishes three optical-output architectures:

- **A — Mirror-surface output:** digital light is coupled into or emitted at the mirror surface. Investigate reflectance/transmission trade-offs, haze, ghosting, viewing angle, brightness, optical efficiency, heat and safety.
- **B — Reflected-scene / virtual-image output:** the mirror reflects a separately generated image or optical scene. Investigate virtual-image geometry, eye-box, focus, parallax, aberration and alignment.
- **C — Surrounding-space projection:** a projector illuminates a nearby surface or environment while the mirror remains passive. This is the proposed first demonstrator path because it isolates projection research from mirror-surface integration; it does not validate A or B.

Core questions:
1. What physical mirror construction preserves the best passive baseline for the intended use?
2. Which optical output architecture produces a useful result without compromising CLASSIC operation?
3. Which camera/projector calibration method applies to the actual bench geometry?
4. How do reflectance, transmission, haze, distortion, spectral response, luminance, ambient light, thermal drift and viewing geometry affect performance?
5. What can be measured with synthetic targets and non-person scenes before any participant-facing experiment?
6. Which physical interlocks and power-isolation arrangements make digital-off behaviour unambiguous?
7. What is the smallest experiment that can falsify the current architecture hypothesis?

**Research records:** [Master dossier](IKAI-COMPUTE-MIRROR-MASTER-RESEARCH-2026-12-26.md), [optical architectures](IKAI-COMPUTE-MIRROR-OPTICAL-ARCHITECTURES-2026-12-26.md), [camera/projector calibration](IKAI-COMPUTE-MIRROR-CAMERA-PROJECTION-DOSSIER-2026-12-26.md), [MK1 preliminary specification](IKAI-COMPUTE-MIRROR-MK1-SPECIFICATION-2026-12-26.md), [experimental protocol](IKAI-COMPUTE-MIRROR-EXPERIMENTAL-PROTOCOL-2026-12-26.md) and [M1 reconciliation ADR](IKAI-COMPUTE-MIRROR-ADR-RECONCILIATION-WITH-M1-2026-12-26.md).

**Maturity:** RESEARCH / WORK IN PROGRESS. Architecture C is a proposed demonstrator path, not a validated prototype. No procurement, assembly, calibration accuracy, tracking performance or participant study is claimed. Preserve earlier M1 records as historical research; do not silently rewrite them.

### P3 — Sovereign systems and spatial computation (WARENA-grounded)
1. Which Linux-native device, media, graphics and networking interfaces meet the requirements?
2. What compute, power, storage and thermal envelope is actually necessary?
3. How are calibration, uncertainty, timing, failure and recovery represented?
4. Which components are maintainable, reproducible, licensed appropriately and locally procurable?

### P4 — Movement, notation and embodied representation (GENJE collaboration)
1. What do Laban Movement Analysis, Kinetography Laban/Labanotation, Motif, Language of Dance, video annotation and pose estimation each represent or omit?
2. How can authored notation be distinguished from machine-estimated movement?
3. How are performer authorship, context, uncertainty, rights and revision preserved?
4. What interoperability problem would justify a new representation?

GENJE remains an independent creative practice and collaborator, not an IKAI subsystem. Study existing notation and practitioners before proposing a new intermediate representation.

### P5 — Reflection, knowledge and governance
1. How can observation, reflection, knowledge and action retain provenance and human authorship?
2. What is the minimum data required for each interaction?
3. How are access, export, correction, retention and deletion verified?
4. How do the system and interface communicate unavailable, stale, uncertain or failed states?

## Experiment sequence

| Gate | Research activity | Required evidence |
|---|---|---|
| G0 | Map NAKEBUSEN practice and non-digital baseline | Task map, stakeholder authority, unmet need and explicit non-goals |
| G1 | Compare physical-only and interface alternatives | Task-based comparison; no technology selected by novelty |
| G2 | Optical/display bench research | Exact components, repeatable measurements, safety and serviceability |
| G3 | Synthetic spatial/system validation | Known-answer geometry tests, timing, uncertainty, failure and recovery |
| G4 | Tangible interaction research | Task performance, accessibility, comfort and non-camera alternatives |
| G5 | Participant study | Appropriate review, consent, stop/withdrawal path, privacy and method |
| G6 | Interoperability research | Demonstrated exchange, documented information loss and limits |

A gate may conclude that no technology is needed. Negative results and no-build decisions are valid outcomes.

## Experiment record

For each experiment, record:
- ID, date, programme, contributors and decision sought.
- Practice need and corresponding technical requirement.
- Question and hypothesis, clearly distinguished.
- Sources, system boundary and maturity status.
- Hardware/software, firmware, drivers, licences and exact revisions.
- Participants or synthetic data, consent basis and withdrawal route.
- Data collected, processing location, access, retention, export and deletion.
- Method, environment, instruments, calibration and repeatability.
- Predefined success/failure criteria, observations and non-results.
- Limitations, uncertainty and alternative explanations.
- Privacy, safety, accessibility and rights review.
- Reproduction steps, reviewer and next decision.

## Evaluation boundary

Do not identify people, diagnose them, score or rank them, infer sensitive traits, or build covert profiles. Do not infer identity, emotion, health, personality or capability from movement or sensor data. Claims about effectiveness require a stated method and evidence; do not infer success from an appealing demonstration.

## Current status

This agenda defines candidate questions and proposed gates, not completed research findings. Each experiment remains `RESEARCH` until its evidence supports a more specific status. See the [Convergence Research Programme](IKAI-NAKEBUSEN-WARENA-CONVERGENCE-RESEARCH-PROGRAMME-2026-12-24.md) for full scope and authority boundaries.
