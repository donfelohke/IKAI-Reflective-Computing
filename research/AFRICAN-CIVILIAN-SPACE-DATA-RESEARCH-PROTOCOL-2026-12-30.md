# IKAI — Civilian Space-Data and Autonomous Systems Research Protocol

**Date:** 30 December 2026  
**Status:** Proposed research protocol; no experiment has been conducted or validated by this document.  
**Programme authority:** [Black-Afrika — African Civilian Aerospace & Space Capability Baseline](https://github.com/donfelohke/Black-Afrika/blob/main/programmes/african-civilian-aerospace-space-autonomous-systems/RESEARCH-BASELINE-AND-SOURCE-REGISTER-2026-12-30.md).

## 1. IKAI's bounded contribution

IKAI may investigate reflective interfaces and reproducible research methods for civilian space-derived data, geospatial information, scientific visualisation and human-centred autonomy. It does not own the programme's historical, legal, institutional or engineering conclusions.

## 2. Candidate research questions

1. How can a researcher trace a geospatial observation from original provider through processing steps to a published map?
2. How should interfaces expose sensor limitations, temporal gaps, spatial resolution, uncertainty and transformations?
3. Can local/offline interfaces help users inspect public datasets without uploading sensitive information to a remote service?
4. How should human operators review, correct and reject automated interpretations?
5. What provenance information is necessary to reproduce a scientific result across institutions?

## 3. First experiment proposal: provenance-aware EO viewer

**State:** PROPOSAL ONLY.

Use a public, openly licensed, non-personal sample dataset selected after rights review. Do not use high-resolution imagery of identifiable individuals, homes or sensitive sites. Do not infer personal attributes or expose sensitive facility locations.

### Protocol
- Record provider, dataset title, version, acquisition date, licence, spatial and temporal coverage, resolution and known limitations.
- Preserve original data checksums and metadata.
- Document every transformation, software version, parameter and output.
- Display source and uncertainty alongside the result.
- Provide visible user controls to inspect source, compare layers, correct labels and reject automated interpretations.
- Process locally where feasible; do not silently transmit data.
- Use synthetic data for interface and failure testing where real data are unnecessary.

### Evaluation criteria
- Provenance completeness.
- Reproduction of the documented transformation.
- Correct display of dates, coverage, resolution and missing-data states.
- Clear uncertainty and limitation communication.
- User ability to inspect, correct and stop automated processing.
- Privacy and network-egress verification.
- Accessibility and usability evaluation with appropriate consent.

No accuracy, privacy or usability result may be claimed before tests are performed and recorded.

## 4. Autonomous systems boundary

Research may address human oversight, explainability, uncertainty, safe interaction and operator workload in civilian contexts. Do not conduct flight tests or control real aircraft through this protocol. Do not develop targeting, combat autonomy, weapons delivery, covert surveillance, biometric identification, emotion inference or person-scoring.

## 5. Data and human research safeguards

- Prefer public, non-personal or synthetic datasets.
- Verify licence and provider terms before use.
- Do not collect personal or community data without a justified purpose, lawful basis, informed consent where required, ethics review and documented retention/deletion controls.
- Never commit raw identifiable sensor data, recordings, precise personal locations or credentials.
- Document processing location, external service calls, access controls and deletion.
- Provide a stop condition and a route for participants to withdraw where applicable.

## 6. Experiment record

Each experiment must include question, hypothesis, protocol, data and model provenance, licence, hardware/software versions, environment, metrics, calibration, uncertainty, results, negative findings, limitations, privacy assessment, reproducibility instructions, reviewer and decision.

## 7. Maturity language

IDEA; PROPOSAL; SIMULATION; BENCH EXPERIMENT; CONTROLLED TEST; FIELD STUDY; INDEPENDENTLY REPLICATED; VALIDATED FOR A SPECIFIED USE.

Validation is always tied to a specified task, dataset, population and operating environment. No general-purpose or aviation safety claim follows from a narrow research result.

**Current status:** no code, dataset, field study, prototype or operational service is represented as completed.
