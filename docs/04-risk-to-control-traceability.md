# 04. Risk to Control Traceability

Each risk maps to controls and tests, so nothing sits in the register without something that treats it and something that proves it.

| Risk | Mapped controls | Tests | Ongoing assurance |
|---|---|---|---|
| R-01 Fairness and ranking bias | DATA-01, FAIR-01, VAL-01, HUM-01, COMP-01, IMP-01, MON-01 | T-03, T-10 | Monthly subgroup monitoring, pause trigger |
| R-02 Purpose limitation | DATA-01, PRIV-01, TRANS-01, RET-01, COM-01, IMP-01 | T-11 | Purpose, retention and candidate notice review |
| R-03 Supplier access and data exposure | SUP-01, SEC-01, PRIV-01, INC-01, RET-01, IMP-01 | T-07, T-12 | Supplier access logs, masking, incident assessment |
| R-04 Recruiter over-reliance | HUM-01, FAIR-01, COMP-01, IMP-01 | T-06, T-09 | Human review and override sampling |
| R-05 Poor or incomplete CV data | DATA-01, VAL-01 | T-01, T-04 | Input quality and low-confidence handling |
| R-06 Model drift | MON-01, VAL-01, CHG-01, BCP-01 | T-05, T-12 | Monthly monitoring, change-triggered validation |
| R-07 Regulatory classification | REG-01, AIMS-01, LIFE-01, XFR-01, PRIV-01, IMP-01 | T-08, T-11 | Counsel review before use or expansion |
| R-08 Supplier evidence gaps | SUP-01, AIMS-02, CHG-01, MON-01, GOV-01 | T-07, T-12 | Independent supplier verification, contract escalation |
| R-09 Unauthorised access or manipulation | SEC-01, INC-01, BCP-01 | T-07, T-09, T-12 | Access review, incident response, fallback |
| R-10 Transparency and contest route | TRANS-01, PRIV-01, COM-01, DATA-01, IMP-01 | T-08, T-11 | Notice, complaint and correction route |
| R-11 Cross-border transfer | XFR-01, PRIV-01, REG-01, RET-01, IMP-01 | T-11 | Transfer assessment, remote access and retention review |
| R-12 Material model or configuration change | CHG-01, VAL-01, MON-01 | T-05, T-12 | Change approval and revalidation |
| R-13 Service outage or failed fallback | BCP-01, INC-01, SEC-01 | T-12 (live exercise) | Manual fallback and recovery exercise |

Control IDs are short project codes (each control has an objective, owner, frequency, evidence and test). Examples: FAIR-01 fairness, HUM-01 human oversight, SEC-01 access and logging, SUP-01 supplier, CHG-01 change, MON-01 monitoring, XFR-01 cross-border transfer, INC-01 incident, BCP-01 continuity.
