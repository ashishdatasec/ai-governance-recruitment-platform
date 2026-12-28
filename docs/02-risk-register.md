# 02. AI Risk Register (sanitized)

Scoring is Likelihood × Impact (1 to 5 each). Bands: 1 to 6 Low, 7 to 11 Medium, 12 and above High, matching the register used on the project.

| ID | Risk | Inherent | Residual |
|---|---|---|---|
| R-01 | Unfair ranking outcomes across candidate groups | 4×4 = 16 High | 3×3 = 9 Medium |
| R-02 | Candidate data used beyond stated purpose | 4×4 = 16 High | 2×3 = 6 Medium |
| R-03 | Candidate data exposed through supplier support access | 4×5 = 20 High | 3×4 = 12 High |
| R-04 | Recruiter over-reliance on the AI score | 3×3 = 9 Medium | 2×3 = 6 Medium |
| R-05 | Poor or incomplete CV and job data | 3×2 = 6 Medium | 2×2 = 4 Low |
| R-06 | Model drift or degraded performance | 4×4 = 16 High | 3×4 = 12 High |
| R-07 | Incorrect regulatory role or classification | 4×5 = 20 High | 3×4 = 12 High |
| R-08 | Supplier fails to provide complete model evidence | 4×4 = 16 High | 3×4 = 12 High |
| R-09 | Unauthorised access or manipulation | 4×5 = 20 High | 3×4 = 12 High |
| R-10 | Unclear candidate transparency or contest route | 2×3 = 6 Medium | 1×2 = 2 Low |
| R-11 | Cross-border transfer or remote access not covered by a transfer assessment | 4×5 = 20 High | 2×4 = 8 Medium |
| R-12 | Material model or configuration change deployed without impact review and revalidation | 4×4 = 16 High | 2×3 = 6 Medium |
| R-13 | Recruitment service outage or failed manual fallback | 3×4 = 12 High | 3×4 = 12 High |

## Closure position

R-09 and R-13 stayed High after treatment. Both were formally accepted by the AI Governance Committee at closure on 2 December 2026, after the CV manipulation test (T-09) and the live fallback exercise (T-12) passed. Project closure confirms completion of the agreed implementation scope. It does not mean unconditional acceptance of every residual risk.

The same register is available as data in `../data/risk-register.csv`.
