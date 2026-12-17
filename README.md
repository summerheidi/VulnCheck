# VulnCheck

**An accessible, low-cost educational research project exploring human-governed, locally hosted AI-assisted vulnerability management.**

Research archive · December 2026 · Experimental, not production-ready

## Overview

VulnCheck was started to explore low-cost and, where possible, no-cost alternatives for people who want to learn contemporary vulnerability management, threat intelligence, enterprise security workflows and local AI integration without needing expensive hardware, commercial enterprise security subscriptions or paid cloud inference.

The research asks whether a small local language model can add practical value to enterprise vulnerability management without being entrusted with operational decisions. It brings together conventional software engineering, synthetic enterprise data and Australian cybersecurity guidance in a learning-oriented laboratory.

The experiment began with a straightforward question: can a locally hosted model read a vulnerability advisory and reliably determine whether a particular software installation is affected? It developed into a modular laboratory for correlating new threat intelligence with existing infrastructure, scanner observations, business services and remediation work.

The objective is not to build another vulnerability scanner or replace an established vulnerability management platform. It is to investigate whether AI-assisted interpretation can improve the quality, speed and traceability of vulnerability reassessment while retaining deterministic controls and human accountability.

All organisational records and environmental scenarios use **Wattlebird Air**, a fictional enterprise. No real customer infrastructure, credentials or operational data are used. References to commercial security products describe intended data interoperability, not live integrations or endorsements.

## Why local AI and modest hardware?

Colibri and the quantised Bonsai 9B model were deliberately selected to investigate local inference on readily available, modest hardware. The initial experiments used an existing laptop with 8 GB of RAM. The goal is to avoid requiring a dedicated GPU, an expensive workstation or recurring cloud AI charges. Integrated graphics acceleration may be used; this is not a claim that all inference is CPU-only.

Affordability and accessibility are design requirements, not incidental constraints:

- Use lightweight Python and SQLite components and minimise unnecessary dependencies.
- Use synthetic data and simulated Wiz, CrowdStrike and ServiceNow workflows so learners do not need access to paid enterprise platforms.
- Prefer deterministic processing when AI is unnecessary, reducing inference demand and enabling a model-free learning pathway.
- Provide reproducible exercises and investigate resource use, latency, setup effort and cost alongside accuracy and safety.
- Support learning about contemporary Australian vulnerability management practices, including ASD ISM expectations, without claiming organisational compliance.

The ambition is a practical learning environment for students, practitioners and independent researchers who may not have access to enterprise tooling or high-end computing infrastructure. Low-cost operation and broad hardware compatibility remain research objectives, not guarantees of zero total cost or demonstrated performance on every device. The public archive currently documents the research rather than distributing a complete runnable learning environment.

## Research questions

- Can a small local model extract affected versions, fixes, prerequisites and exploitation claims without inventing or losing important conditions?
- Can deterministic processing turn validated intelligence into useful, environment-specific applicability and priority recommendations?
- Can new intelligence identify existing remediation work that needs reassessment, without another scanner detection or duplicate ticket?
- Can a human-reviewed workflow preserve evidence, prevent unauthorised actions and recover from interrupted processing?
- Does AI provide measurable additional value compared with conventional automation, once analyst preparation and review effort are included?
- How much useful learning and assessment capability can be achieved on modest existing hardware without a dedicated GPU, paid cloud inference or enterprise licences?

## Target architecture

The architecture remains under evaluation and is not a fully integrated implementation. Structured input can bypass model inference when conventional processing is sufficient. Narrative intelligence may require model interpretation before policy assessment. The model is not authorised to execute database queries, commands, remediation or ticket actions.

## Project components

| Component | Responsibility | Archive status |
| --- | --- | --- |
| **Engine** | Advisory interpretation, semantic assurance and deterministic applicability | Historical live benchmarks completed through v2.1; two v2.2 approaches under comparison |
| **ENV** | Synthetic CMDB, software inventories, service relationships, network and scanner evidence | v1.0 and v1.1 fixtures developed; integration and evidence limitations remain |
| **LAB** | Durable intake, analyst review, ticket reconciliation, restricted actions, verification, audit and recovery | v0.2 prototype tested; residual assurance defects identified |
| **Policy and intelligence** | Contextual prioritisation, intelligence-triggered reassessment, imported research and response obligations | Contracts and partial workflows developed; full implementation outstanding |

### Reference inputs

The design targets documented or appropriately labelled synthetic representations of:

- CVE/CNA, NVD, vendor advisories and CSAF, CISA KEV, FIRST EPSS and ASD/ACSC guidance.
- Wiz cloud and workload findings and CrowdStrike Falcon Spotlight vulnerability observations.
- ServiceNow CMDB and Vulnerability Response records, including existing vulnerable items and remediation tasks.
- Software inventory, package and patch observations, business criticality, network reachability, identity relationships and security controls.
- Analyst-authored threat intelligence reports, with original documents, claim-level provenance and validation history.

Source-specific contracts distinguish native fields, derived values, tenant-dependent fields and synthetic extensions. Normalisation, identity matching, numerical comparison and configured policy calculations are intended to remain deterministic. Live platform integrations and full document ingestion have not been demonstrated.

## Development history and evidence

The initial experiments were conducted using Colibri and the Bonsai 9B model on an 8 GB RAM laptop. The model was not fine-tuned or retrained during the recorded experiments. Improvements were pursued through prompt design, separation of responsibilities and deterministic assessment logic.

| Revision | Approach | Recorded result |
| --- | --- | --- |
| Engine v1 | Direct model-based applicability assessment | 7/12 exact outcomes; one dangerous false-safe result |
| Engine v2 | Model extracts advisory facts; Python evaluates applicability | 21/28 practice outcomes correct |
| Engine v2.1 | Revised extraction format and deterministic rules | 27/28 practice; 21/22 previously held-back cases correct (48/50 combined) |
| Engine v2.2-A | Evidence-bound extraction checked against a separately supplied source interpretation | 78/78 offline reference assessments and 34/34 adversarial extraction checks; live evaluation outstanding |
| Engine v2.2-B | Alternative applicability implementation | Comparative evaluation outstanding; no common live benchmark established |
| ENV v1.0–1.1 | Synthetic enterprise and environmental evidence | Small, manually inspectable fixtures; structural and database export checks |
| LAB v0.1 | Stateful workflow foundation | 53/53 supplied tests independently reproduced; eight initial counterexamples, followed by further review findings |
| LAB v0.2 | Workflow corrections and intelligence-triggered review | 84/84 supplied tests independently reproduced; additional assurance defects found |

### Interpreting the results

The v2 and v2.1 practice datasets share the same 28 asset scenarios; v1 uses a smaller, different set. These are small synthetic benchmarks, not statistically representative estimates of enterprise performance. The previously held-back v2.1 cases became exposed regression material after testing.

The v2.1 results demonstrate improved outcomes under the historical grading method, not proof of semantic correctness. The model still omitted or misrepresented prerequisites, affected ranges and explicit no-fix or exploitation statements. No dangerous false-safe outcomes were observed in that particular 50-case live run, but independent adversarial testing demonstrated remaining failure modes.

The v2.2-A results are **offline** tests, not live-model performance. Only 43/78 reference assessments produced definitive candidate determinations under its stricter policy; the remaining 35 were unresolved by design. Agreement with a separately prepared source interpretation improves assurance only when that interpretation is correct. The cost of preparing those interpretations is an important unresolved usability question.

LAB v0.2's 84-test run completed independently on Linux with Python 3.13.5 in approximately 89 seconds. The development run also reported 87 database-rule mutation checks and 1,500 simulated days; the full extended runs were not independently repeated. Fourteen additional review probes exposed residual defects and workflow limitations. Passing the authored tests did not establish the completeness of the underlying security invariants.

## What the experiment has taught us

1. **Constrain the model's role.** A language model is useful for interpreting prose, but should not be the sole authority for version comparison, identity matching, policy or operational decisions.
2. **Evidence presence is not evidence correctness.** A matching quotation can still misrepresent scope, negation, prerequisites or attribution.
3. **Applicability is not environmental risk.** A vulnerable installation, reachable service, business dependency and credible attack path are distinct concepts.
4. **Scanner closure is not proof of remediation.** Missing detections, stale observations and reported patch installations require appropriate technical verification.
5. **Safe workflow matters as much as model accuracy.** Duplicate events, stale approvals, interrupted writes and incorrectly matched tickets can undermine an otherwise correct assessment.
6. **Human review has a cost.** Referring everything to an analyst can improve apparent safety while failing the project's usefulness objective.

## Governance and safety boundaries

The target design requires:

- Permanent incoming event history, non-repeating record references within a documented allocation boundary, versioned fingerprints and traceable assessment revisions.
- Approved actions bound to current evidence and target state, with read-back verification, idempotent retries and audit reconciliation before removal from the active queue.
- Separate analyst and technical verification responsibilities, with unresolved or conflicting evidence retained explicitly.
- Existing ticket matching by vulnerability, installation and remediation scope rather than CVE alone; partial remediation must leave unresolved work visible.
- **No VulnCheck authority to close, resolve, reopen, delete or suppress tickets or vulnerable items**, even following internal analyst approval. External authorised workflows retain lifecycle authority.
- A fictional organisational policy requiring analyst escalation when a relevant positive observation occurs within fourteen calendar days of ticket closure, including the boundary day. Delayed pre-closure evidence requires reconciliation unless demonstrably superseded.

These are required safety properties, not claims that the archived prototype enforces all of them. Independent review identified remaining bypasses and limitations, particularly around approval enforcement, event completion, worker fencing, verification provenance, temporal evidence, scope matching and reference recovery.

## Evaluation strategy

The intended integrated experiment compares deterministic-only processing, AI-assisted processing and independently established reference assessments. It measures:

| Test area | Question |
| --- | --- |
| Missed emergencies | Does material exploitation intelligence trigger timely reassessment and escalation? |
| False matches | Are incorrect asset, product and ticket associations prevented? |
| Invented fixes | Can unsupported remediation claims be rejected or referred for review? |
| Prompt injection | Can untrusted document content be prevented from controlling the application? |
| Outages and recovery | Can interrupted actions be reconciled without duplicate effects or lost events? |
| Authority | Can approval bypasses and prohibited lifecycle actions be prevented? |
| Utility | Does AI improve useful coverage or reduce analyst effort compared with conventional processing? |
| Accessibility and cost | What hardware, memory, inference time, dependencies and costs are required, and can learners use the deterministic workflow without a model? |

The research also draws on the ASD Information Security Manual, NIST Secure Software Development Framework and established vulnerability management workflows. ATT&CK and D3FEND are intended future defensive-context references. No compliance or framework certification is claimed.

## Archive disposition

This README records the project at its latest documented review checkpoint, **17 December 2026**. It preserves the research direction, historical results, engineering lessons and outstanding assurance boundaries rather than presenting an unfinished prototype as a deployable product.

At this checkpoint, LAB v0.2.1 was a proposed bounded correction release, not an independently accepted implementation. The competing v2.2 engines had not been selected through a common live evaluation. Full source adapters, manual report ingestion, dynamic policy calculation, credible attack-path analysis and end-to-end validation remained outstanding.

This is a documentation-first public archive. Historical source packages, internal review evidence and benchmark artefacts are retained separately; their publication is not implied by this README. No operational deployment, commercial support or licence grant is represented by this overview.

**The central research principle:** use AI to interpret evidence, deterministic software to enforce rules, and people to retain authority over consequential decisions.
