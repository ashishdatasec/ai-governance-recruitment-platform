# 08. Roles and RACI

R = does the work, A = accountable, C = consulted, I = informed.

## Who was on the programme

| Role | Side | Main job |
|---|---|---|
| Programme lead (me) | Delivery | Plan, scope, schedule, cost, stakeholders, governance, reviews, escalation, closure |
| Process and requirements lead | Delivery | Workshops, process maps, procedures |
| ISO/IEC 42001 lead | Delivery | Management system, policies, control mapping, audit readiness |
| AI risk and model governance specialist | Delivery | AI inventory, impact and risk assessment, treatment |
| Cybersecurity specialist | Delivery | Threats, access, logging, supplier security, incident controls |
| Data and AI testing analyst | Delivery | Data quality, performance and fairness tests |
| PMO and documentation coordinator | Delivery | RAID log, minutes, evidence store, document control, training records |
| Executive sponsor | Client | Scope, budget, closure, escalations |
| Head of Talent Acquisition | Client | Business owner of the hiring process |
| CTO | Client | Technical release recommendation, supplier escalation, fallback exercise |
| CISO and Application Security Lead | Client | Security exceptions, CV manipulation test |
| CIO | Client | Technology priorities. Cannot waive assurance gates. |
| Procurement | Client | Supplier contracts and evidence rights |
| Privacy and legal counsel | Client | Legal interpretation, notices, notification decisions |
| Control owners | Client | Run their controls day to day |
| AI Governance Committee | Client | Approves AI use, accepts or rejects risks and change requests |
| Independent auditor | Client-appointed, separate | Tests controls and retests after fixes |

## RACI for the main activities

| Activity | Programme lead | Specialists | Control owners | Committee | Sponsor | Auditor |
|---|---|---|---|---|---|---|
| Charter and plan | A | R | C | I | A (approve) | I |
| AI risk assessment | A (direct and review) | R | C | I | I | I |
| Risk treatment | A | R | R | C | I | I |
| Control implementation | A | R | R | I | I | I |
| Specialist testing | A | R | C | I | I | I |
| Audit and retest | C | C | R (provide evidence) | I | I | R |
| Finding closure | R (recommend) | R | R (fix) | I | I | R (verify) |
| Risk acceptance | C | C | C | A | C | I |
| Change requests | R | C | C | A | I | I |
| Final handover | R | R | R | A | A | I |
