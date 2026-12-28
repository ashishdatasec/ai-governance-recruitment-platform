# 03. Control Testing

The specialists on my team prepared and ran the tests. I set the test plan and acceptance criteria with them, challenged sample sizes, metrics and conclusions, reviewed every result and its evidence, decided what needed rework and reported outcomes to the committee. A client-appointed independent auditor separately audited and retested the controls.

## Core test areas

| Test | Area | Method | Result |
|---|---|---|---|
| T-01 | CV extraction | Field accuracy sample against manually reviewed CVs | Pass with minor exceptions |
| T-02 | Ranking relevance | Blinded recruiter panel scores a sample against an approved job-related rubric, with independent adjudication | Pass with limitations. Recommendation only. |
| T-03 | Subgroup fairness | Selection-rate ratios, false-negative and true-positive rates across legally reviewed groups | Conditional pass. Monthly monitoring and pause triggers required. |
| T-04 | Incomplete data | Incomplete CVs and non-standard formats | Pass with action. Flag missing data, never infer credentials. |
| T-05 | Score stability | Repeat scoring under controlled conditions | Pass |
| T-06 | Human oversight | Walkthrough of review, override and escalation | Pass |
| T-07 | Security and access | Role and privileged-access sample | Pass with minor actions |
| T-08 | Transparency | Candidate notice and recruiter guidance review | Pass subject to local legal review |

## Added tests

T-09 to T-12 were added for security, language, transfer and resilience. T-09 (CV manipulation and prompt-injection testing) and T-12 (live fallback exercise) were completed and passed before closure.

## Fairness interpretation

The fairness review did not treat one statistical metric as proof of fairness. It looked at group outcomes, data limits, job-relatedness of features, error patterns and hiring context. Where sample size or data quality limited what could be concluded, the limit was recorded.

## Human oversight rule

Recruiters must not reject a candidate only because of an AI score or rank. The recruiter reviews the application against job criteria, records the reason for the decision and escalates suspected bias, incorrect data or unexplained output. The hiring decision stays with an authorised human decision-maker.

## Limits

Testing shows the controls worked on the sampled evidence at the time of testing. It is not a guarantee of future performance. Ongoing monitoring covers that.
