# Digital Sovereignty: Model, Data & Federated-System Evaluation Protocol

**Protocol ID:** IKAI-DS-001  
**Domain authority:** IKAI-Reflective-Computing — Research & Experimentation  
**Status:** RESEARCH PROTOCOL / EXPERIMENT DESIGN · validation required  
**Shared research authority:** [Black-Afrika GNU Philosophy & African Digital Sovereignty Dossier](https://github.com/donfelohke/Black-Afrika/blob/main/docs/GNU-PHILOSOPHY-AND-AFRICAN-DIGITAL-SOVEREIGNTY-RESEARCH-DOSSIER-2026-12-30.md)  
**Boundary:** No participant-data collection, product release, diagnostic authority, surveillance system or deployment is authorised by this protocol.

## 1. Purpose

Evaluate whether a computational system provides meaningful control over data, models, software, infrastructure and decisions. Compare local-only, centrally hosted and federated approaches without treating any architecture as inherently sovereign or private.

The protocol applies to research prototypes and controlled experiments. Use public, synthetic or otherwise non-sensitive data by default. Any proposed use of personal, sensitive or community-held data requires a separate documented legal, ethics, consent and community-authority review before access or processing.

## 2. Research questions

1. Who determines the purpose, permitted use, access and retention of each dataset?
2. Can participants inspect, correct, export or withdraw their data where applicable?
3. Who owns or controls model weights, code, training data rights and deployment infrastructure?
4. What external services, APIs, firmware, identity providers and vendor contracts are required?
5. Can the workload operate locally or offline, and what functionality is lost?
6. Does federation reduce raw-data movement, and what update, inference and metadata leakage remains?
7. Who controls the coordinator, aggregation process, participant selection and release decision?
8. What are the energy, compute, network, latency, maintenance and lifecycle costs?
9. Can another operator reproduce, audit, migrate and maintain the system?
10. Who benefits, who bears risk and who can stop the experiment?

## 3. Comparison design

Where technically meaningful, compare the same bounded task and evaluation data across:

- **Local-only:** processing and storage remain within a defined local environment.
- **Centralised:** data or processing is managed by a defined central service.
- **Federated:** computation occurs across participants while selected updates or summaries are coordinated.

State where comparison is not fair because the architectures have different task, data or operational constraints. Do not claim a federated system is private merely because raw records remain local.

## 4. Mandatory experiment record

Every experiment records:

- question, hypothesis and intended public or research benefit;
- baseline and comparator architectures;
- dataset name, provenance, licence, sensitivity and permitted uses;
- model, code, dependency and configuration revisions;
- hardware, operating system, energy source and network assumptions;
- processing locations, operators, access roles and retention;
- threat model, adversary assumptions and trust boundaries;
- metrics, sampling method, seeds where relevant and analysis plan;
- stop conditions, rollback, withdrawal and incident response;
- limitations, negative results, deviations and unresolved risks;
- reviewer and decision record.

## 5. Threat model

At minimum, consider:

- compromised coordinator or central operator;
- malicious or compromised participant;
- model poisoning and data poisoning;
- membership inference and model inversion;
- gradient or update leakage;
- metadata and traffic analysis;
- insecure aggregation or transport;
- dependency, package and supply-chain compromise;
- insider access and excessive privileges;
- insecure backup, logs, caches and temporary files;
- jurisdictional, contractual and vendor-access risks.

Secure aggregation, differential privacy, encryption and federation are separate controls with distinct assumptions and utility costs. Record the exact mechanism and threat it addresses; do not use them as general privacy guarantees.

## 6. Evaluation dimensions

| Dimension | Minimum observation |
|---|---|
| Utility | Task performance against a declared baseline |
| Data governance | Authority, provenance, access, retention, deletion and portability |
| Model rights | Training-data rights, model terms, weights and downstream restrictions |
| Privacy | Threat model, leakage tests and limitations |
| Security | Authentication, authorisation, transport, dependency and incident controls |
| Reproducibility | Code/data/model/configuration versions and repeatability evidence |
| Compute | Hardware, runtime, memory and accelerator use |
| Energy | Measured or clearly modelled energy use and measurement boundary |
| Network | Bytes transferred, latency, outage behaviour and backhaul assumptions |
| Resilience | Failure recovery, participant withdrawal and service continuity |
| Maintainability | Local skills, documentation, patching, support and migration |
| Economic distribution | Costs, value capture, local participation and long-term funding |

Do not invent universal pass thresholds. Derive acceptance criteria from the use case, affected people, risk and competent review.

## 7. Research sequence

1. Define the use case and reject unnecessary data collection.
2. Establish rights, provenance and permitted uses.
3. Draw data-flow, trust-boundary and dependency diagrams.
4. Pre-register hypothesis, baseline, metrics and stop conditions.
5. Implement the smallest controlled prototype using synthetic or public data.
6. Run local, centralised and federated comparisons where appropriate.
7. Evaluate utility, leakage, security, reproducibility, cost and energy.
8. Review limitations and adverse outcomes independently.
9. Publish a redacted, source-linked report; never publish protected data or secrets.
10. Archive experiment metadata and preserve correction history.

## 8. Acceptance and stop conditions

An experiment is not accepted for further development unless its purpose, rights, provenance, threat model, method, baseline, metrics, limitations and rollback are reviewable. Stop when authority or consent is unclear, unexpected sensitive data appears, access controls fail, leakage exceeds the declared risk tolerance, provenance is missing, or the experiment cannot be safely recovered.

A successful run is not proof of scientific validity, legal compliance, privacy, fairness, safety or production readiness.

## 9. Relationship to IKAI and FELOH

- **Black-Afrika** owns shared philosophical, African policy, historical and community-governance research.
- **IKAI** owns model/data experiments, evaluation protocols, privacy analysis and results.
- **WARENA** owns infrastructure engineering, reproducible environments, security qualification and operational tests.
- **GENJE** owns creative expression and human-facing communication where relevant.
- **NAKEBUSEN** remains independent; no customer data or commercial process is in scope.

The protocol complements IKAI's existing programme adoption rules for Flower and federated intelligence. Flower is an upstream framework candidate, not a privacy guarantee or a sovereignty certification.

## 10. Core references

- [GNU philosophy](https://www.gnu.org/philosophy/philosophy.en.html) and [Free Software Definition](https://www.gnu.org/philosophy/free-sw.html).
- [Black-Afrika: GNU Philosophy & African Digital Sovereignty Research Dossier](https://github.com/donfelohke/Black-Afrika/blob/main/docs/GNU-PHILOSOPHY-AND-AFRICAN-DIGITAL-SOVEREIGNTY-RESEARCH-DOSSIER-2026-12-30.md).
- [CARE Principles for Indigenous Data Governance](https://www.gida-global.org/care).
- [Flower documentation](https://flower.ai/docs/).
- [NIST Privacy Framework](https://www.nist.gov/privacy-framework).
- [NIST AI Risk Management Framework](https://www.nist.gov/itl/ai-risk-management-framework).

Record source versions and access dates in each experiment. This protocol is a research instrument, not legal advice or a substitute for ethics review.
