# 12. Technical Method Notes

How the technical work on an AI governance programme is specified, performed and challenged. On this engagement my specialists carried out the risk scoring and control tests. I owned the technical standard: I set it, briefed the testers, reviewed the evidence and challenged weak results. I know every step well enough to take over any workstream if a specialist is unavailable. This page records the method.

## 1. Framework mapping

| Framework | How it was used |
|---|---|
| ISO/IEC 42001 | Management system structure: context (cl. 4), leadership and policy (5), planning, risk and impact assessment (6), resources and competence (7), operation (8), performance evaluation and internal audit (9), improvement and corrective action (10). Annex A controls selected through a Statement of Applicability. |
| NIST AI RMF | Govern, Map, Measure, Manage used as the working language for roles, context, test metrics and treatment. |
| EU AI Act | Employment AI sits in Annex III, so treated as high-risk. Requirements tracked: risk management (Art. 9), data governance (10), technical documentation (11), record-keeping (12), transparency (13), human oversight (14), accuracy, robustness and cybersecurity (15), deployer duties (26). |
| GDPR Art. 22 and DPIA (Art. 35) | Limits on solely automated decisions with significant effect; DPIA for profiling at scale. |
| India DPDP Act 2023 and Rules | Notice, consent and purpose limitation for candidate data. |
| NYC Local Law 144 | Bias audit and candidate notice for automated employment decision tools. |

Legal reading belongs to the client's counsel. I make sure counsel's answer is traced to a control.

## 2. Risk assessment: what I require from the assessors

- An **AI system inventory** first: model, version, data sources, inputs, outputs, users, affected people, suppliers.
- An **impact assessment** separate from the risk register: who can be harmed, how, and how badly.
- Risks scored on **likelihood x impact**, inherent and residual, with the scoring scale written down before scoring starts.
- Every risk carries an **owner, treatment (mitigate, avoid, transfer or accept), linked control and a review date**.
- Residual risk is **accepted only by a named owner or the governance committee**, never by the project team.

Questions I ask when reviewing a risk score: What evidence supports this likelihood? Is the control counted as reducing the score actually tested? Who accepted the residual risk, and when?

## 3. Control design and testing: what I require from the testers

For each control: **objective, owner, frequency, evidence, test procedure, sample basis, pass criteria.**

| Area | Technical expectation |
|---|---|
| Extraction accuracy | Field-level accuracy against a manually checked sample. |
| Ranking validity | Blinded expert scoring against a job-related rubric, with independent adjudication of disagreements. |
| Subgroup fairness | Selection-rate ratios and error rates (false negative, true positive) by group. Not one metric alone. Sample size and data limits recorded. |
| Robustness | Incomplete and non-standard inputs, score stability on repeat runs, adversarial input including prompt injection in CV text. |
| Human oversight | Reviewer can see reasons, override and escalate. No rejection on an AI score alone. Override and escalation logged. |
| Security and access | Role and privileged-access review, supplier access, logging. |
| Resilience | Live outage exercise and manual fallback. |
| Transparency | Candidate notice and recruiter guidance checked against the legal requirement. |

Questions I ask when reviewing a test: Is the sample large and varied enough for the conclusion drawn? What would make this test fail, and did it have a chance to? Does the evidence prove the control operated, or only that it exists?

## 4. Fairness: how I read the numbers

- A selection-rate ratio below the commonly used four-fifths threshold is a **signal to investigate**, not a verdict. A ratio above it is not proof of fairness.
- I ask for the feature list, whether each feature is job-related, proxy risk (for example location or institution standing in for a protected trait), and monitoring after release.
- Where data cannot support a conclusion, the **limit is written into the report**.

## 5. Evidence standard

Evidence must be **dated, attributable, reproducible and tied to one control**. Screenshots without context, undated exports and verbal assurance are not accepted as proof of operation.

## 6. Findings and closure

- Classified as evidence gap, design gap or operating gap, and by severity.
- Closure is recommended only when the corrective action is complete and the evidence matches the finding. The independent auditor retests.
- A closed finding does not mean the underlying risk is gone.

## 7. Traceability

One chain: **risk, control, test, evidence, finding, corrective action, residual risk decision.** If a link is missing, the control is not treated as proven.

## 8. What I do not do

I do not act as independent auditor, give legal opinions, or certify a system. I specify, review, challenge, decide what needs rework and escalate, and I can cover a specialist workstream when needed.
