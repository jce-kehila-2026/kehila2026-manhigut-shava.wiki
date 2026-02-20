# Risk Assessment and Management

## Overview
The Graduate-to-Graduate Support Web Application enables program graduates to connect 
and assist each other based on professional specialties and areas of expertise. Because 
the system stores personal information and relies on user trust, structured risk management 
is required to ensure security, usability, and project success.

---

## Objectives
- Identify potential risks affecting system functionality and project success
- Evaluate risks using probability and impact analysis
- Prioritize risks based on severity
- Define mitigation and monitoring strategies
- Ensure traceability between risks and system use cases

---

## Risk Evaluation Methodology

Risk scores are calculated as:

> **Risk Score = Probability (%) × Impact Value**
> Scores ≥ 140 are considered High Priority

### Probability Scale
| Level | Range |
|-------|-------|
| Low | 10–29% |
| Medium | 30–59% |
| High | 60–79% |

### Impact Scale
| Level | Value | Description |
|-------|-------|-------------|
| Low | 1 | Minor inconvenience |
| Medium | 2 | Feature disruption |
| High | 3 | Core functionality affected |
| Very High | 4 | Privacy / security / system failure |

---

## Use Cases Reference

| Code | Use Case |
|------|----------|
| UC1 | Register / Login |
| UC2 | Create and Update Personal Profile |
| UC3 | Search Graduates by Specialty and Tags |
| UC4 | Send Help Request |
| UC5 | Approve or Reject Contact Information Sharing |
| UC6 | Admin Configuration of Registration Fields |

---

## Risk Register

| Rank | Code | Risk | Category | Cause | Use Cases | Probability | Impact | Score | Mitigation |
|------|------|------|----------|-------|-----------|-------------|--------|-------|------------|
| 1 | R1 | Personal data breach | Technical | Weak security or database exposure | UC1, UC2, UC5 | 45% | Very High (4) | 180 | HTTPS, password hashing, access control, secure database |
| 2 | R6 | Low platform usage | Operational | Graduates prefer WhatsApp groups or personal contacts | All | 50% | High (3) | 150 | NGO promotion, onboarding sessions, clear value messaging |
| 3 | R10 | Scope creep | Project Management | Adding features (chat, events, etc.) | All | 50% | High (3) | 150 | Freeze core scope, change approval process |
| 4 | R2 | Contact shared without approval | Technical | Backend logic failure | UC4, UC5 | 35% | Very High (4) | 140 | Server-side approval validation, audit logs |
| 5 | R9 | Users afraid to share information | Operational | Privacy concerns | UC1, UC4 | 45% | High (3) | 135 | Clear privacy explanation, approval-based sharing |
| 6 | R3 | Slow or inaccurate search results | Technical | No indexing or filtering optimization | UC3 | 40% | High (3) | 120 | Indexed specialty fields, optimized queries |
| 7 | R12 | Team workload conflicts | Project Management | Academic pressure and deadlines | All | 60% | Medium (2) | 120 | Sprint planning, GitHub tracking |
| 8 | R7 | Poor profile quality | Operational | Users skip details or tags | UC2, UC3 | 55% | Medium (2) | 110 | Required specialty field, dropdown tags |
| 9 | R11 | Requirement changes from NGO | Project Management | Evolving needs during development | All | 35% | High (3) | 105 | Regular demos, written confirmations |
| 10 | R4 | Login or session errors | Technical | Poor authentication handling | UC1 | 30% | High (3) | 90 | Secure session management, validation |
| 11 | R8 | Help requests receive no response | Operational | No obligation or incentive to respond | UC4, UC5 | 40% | Medium (2) | 80 | Send request to multiple matches, email notifications |
| 12 | R5 | System unavailable | Technical | Hosting/server failure | All | 25% | High (3) | 75 | Cloud hosting, monitoring, backups |

---

## Conclusion

The primary risks affecting the system are related to **data security**, **user trust**, 
and **platform adoption**. By implementing strong privacy controls, maintaining a clear 
project scope, and monitoring usage patterns post-launch, the system can operate securely 
and deliver long-term value to the NGO and its graduates.

The four highest-priority risks — **R1 (Data Breach)**, **R6 (Low Adoption)**, 
**R10 (Scope Creep)**, and **R2 (Unauthorized Contact Exposure)** — should be actively 
monitored and revisited at every project milestone.