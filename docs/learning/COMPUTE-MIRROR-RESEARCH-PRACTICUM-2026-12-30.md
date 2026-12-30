# Compute Mirror Research Practicum

**Programme ID:** IKAI-CM-001  
**Domain authority:** IKAI-Reflective-Computing — Research & Experimentation  
**Status:** RESEARCH LEARNING DESIGN · PAPER EXERCISES FIRST · NO PROTOTYPE CLAIM  
**Maintainer:** IKAI research maintainer (appointment not implied)  
**Review cadence:** Before each experimental revision and after each pilot; otherwise six-monthly.  
**Shared design contract:** [FELOH Subject Design & Knowledge Progression Standard](https://github.com/donfelohke/Black-Afrika/blob/main/docs/FELOH-SUBJECT-DESIGN-AND-KNOWLEDGE-PROGRESSION-STANDARD-2026-12-30.md)

## Purpose

Teach the research method for evaluating a passive-first Compute Mirror architecture: system boundaries, optical paths, energy/data flows, assumptions, safety, privacy and falsifiable tests. The first stage is paper-based. It does not authorise hardware procurement, participant sensing, face recognition, biometric inference, beauty scoring, diagnosis, profiling or public deployment.

## Learning outcomes

A learner should be able to:
- explain the difference between a mirror surface, reflected scene and projected/augmented output;
- draw a system boundary and trace power, data and control paths;
- distinguish passive optical behaviour from powered computation;
- state assumptions, risks and failure modes before an experiment;
- define measurable acceptance criteria and record uncertainty;
- evaluate privacy and participant authority before any human-facing test.

## Concepts

1. Optical reflection, transmission, projection and viewing geometry.
2. System boundaries, energy budgets, signal paths and failure states.
3. Passive versus active components and fail-safe behaviour.
4. Calibration, measurement uncertainty, repeatability and confounding.
5. Human factors, accessibility, privacy, consent and data minimisation.
6. Research maturity: hypothesis, paper model, bench experiment, prototype and validated system are different states.

## Materials

Start with [IKAI Foundations](../FOUNDATIONS.md), [Systems Fundamentals](../fundamentals.md), the [Compute Mirror Master Research Dossier](../IKAI-COMPUTE-MIRROR-MASTER-RESEARCH-2026-12-26.md), the [optical architecture and calibration records](../README.md), and the local [privacy model](../privacy-model.md). Use the documentation index to locate the current ADR and experiment protocol. Do not treat a proposed MK1 direction as a built device.

## Tools

- Paper, pencil or a vector/diagram editor for boundary and optical-path drawings.
- Spreadsheet or notebook for assumptions, dimensions and uncertainty budgets.
- A reference light source and non-human test objects only if a later bench exercise is separately approved.
- Git for protocol versions and review diffs.
- No camera, biometric sensor, cloud service or participant dataset is required for the starter practicum.

## Guided practice

### Exercise 1 — Three architecture sketches

Draw three separate diagrams: (A) ordinary reflective surface; (B) reflected scene with passive optical additions; (C) powered projection/display path. Mark each component as passive or powered and label all energy inputs.

**Output:** three annotated diagrams and a comparison table.

### Exercise 2 — Data and power boundary

For each architecture, trace whether any data exists, where it originates, whether it leaves the device and what happens when all digital power is disconnected. Identify every assumption that needs measurement.

**Output:** data-flow and power-flow diagrams plus assumptions register.

### Exercise 3 — Pre-register a safe bench question

Write one narrow, non-human test question. Define apparatus, controlled variables, measurement method, calibration requirement, acceptance criterion, stop condition and expected uncertainty before any run. If the apparatus or safe method is not available, keep the exercise at paper-design stage.

**Output:** pre-registered protocol, not an experimental result.

### Exercise 4 — Failure and privacy review

Run a tabletop review: power loss, network loss, component failure, unintended capture, accidental data retention and a participant withdrawing consent. Specify a safe default and evidence needed to demonstrate it.

**Output:** failure-mode table and privacy review.

## Assessment and independent review

A reviewer checks:
- diagrams distinguish passive and active paths;
- all power, data and control paths are explicit;
- assumptions are testable and uncertainty is not concealed;
- acceptance criteria and stop conditions precede any experiment;
- the protocol can be repeated by another researcher;
- no human sensing or personal data is introduced without a separate approved protocol;
- results, null results, failures and deviations are retained;
- conclusions remain within the maturity actually demonstrated.

A diagram or protocol is not proof of optical performance. A paper exercise is not a prototype. A successful bench test is not product validation.

## Progression

- **Curiosity:** explain the three architecture classes and draw one system boundary.
- **Competence:** complete the four exercises and pass independent protocol review.
- **Independent work:** conduct a separately approved, non-human bench experiment and publish raw observations, calibration, uncertainty and limitations.
- **Institutions:** maintain a reproducible research archive, instrument calibration, safety review, privacy oversight, succession and independent replication. No such institutional capacity is claimed here.

## Real-world application

The research may inform reflective interfaces and spatial computing only if it preserves human agency, local control, accessibility and privacy. IKAI remains a research function; NAKEBUSEN remains the sole commercial and customer transaction interface.

## Review record and open work

Every experiment record must include programme ID, protocol version, researcher, reviewer, apparatus, calibration, materials, source revision, pre-registered criteria, raw observations, uncertainty, failures, deviations, privacy/safety decision and disposition. The first pilot should validate the learning design on paper before any physical test is proposed.
