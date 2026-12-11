# 04 · Mitigations

Each negative impact has at least one mitigation. Residual severity is re-scored on the same five factors, assuming the mitigation works as designed.

## Mitigation plan

| ID | Mitigation | Addresses | What changes | Owner | Due |
|---|---|---|---|---|---|
| M-01 | **Interim handler review for older claimants.** Any claim from a member aged 75+ that is not fast-tracked is reviewed by a handler within 2 working days, and the member is phoned to explain next steps | N-01 | Lowers likelihood and vulnerability | Director of Claims | In place from 15 Jan 2027 |
| M-02 | **Retrain the model with claim complexity features** (damage type, number of rooms affected, contractor quote) so property age and tenure stop acting as proxies; re-test fairness by age band, property age and area deprivation | N-01, N-02 | Lowers likelihood at the source | Head of Data Science | 31 Mar 2027 |
| M-03 | **Cap the effect of property age.** Property age alone cannot send a claim to complex; a surveyor need or damage type must also apply | N-02 | Lowers likelihood | Head of Data Science | 28 Feb 2027 |
| M-04 | **Rewrite the auto-settlement letter** in plain English: what was paid, what it covers, how to add further losses, how to challenge the amount, and a phone number. Test with members, including members aged 75+ | N-03, N-06 | Lowers vulnerability and reversibility | Director of Member Services | 28 Feb 2027 |
| M-05 | **Exclude vulnerable members from auto-settlement.** Claims from members with a vulnerability marker go to the standard queue with a handler call | N-04 | Removes the impact for G5 | Director of Claims | 31 Jan 2027 |
| M-06 | **Strengthen human review.** Monthly QA of 50 accepted routings; training on when and how to override; override reasons recorded; volume targets adjusted for flagged claims | N-05 | Lowers vulnerability and likelihood | Director of Claims | 30 Apr 2027 |
| M-07 | **Check auto-settled amounts against the submitted quote.** If the payment is more than 10% below a submitted quote, route to a handler instead of auto-settling | N-06 | Lowers likelihood | Head of Data Science | 31 Mar 2027 |
| M-08 | **Interim payments to repairers** on complex claims: approved repairers paid 50% within 10 working days of completed work | N-07 | Lowers seriousness and likelihood | Head of Claims Operations | 31 Mar 2027 |
| M-09 | **Tell members.** Update the privacy notice, claims web pages and letters to say that AI helps route and settle claims, and how to ask for a person to review | N-08 | Lowers vulnerability; supports UK GDPR transparency and Article 22 safeguards | Data Protection Officer | 28 Feb 2027 |

## Residual severity

| Impact | Before | Mitigations | Residual factors (S / Se / R / V / L) | Residual | Residual severity |
|---|---|---|---|---|---|
| N-01 Older claimants wait longer | 13 High | M-01, M-02 | 2 / 2 / 1 / 2 / 1 | 8 | Medium |
| N-02 Older homes wait longer | 13 High | M-02, M-03 | 2 / 2 / 2 / 2 / 1 | 9 | Medium |
| N-03 Letters misunderstood | 11 High | M-04 | 2 / 2 / 1 / 1 / 1 | 7 | Low |
| N-04 Vulnerable members missed | 12 High | M-05 | 1 / 3 / 2 / 1 / 1 | 8 | Medium |
| N-05 Weak human review | 11 High | M-06 | 2 / 2 / 1 / 2 / 1 | 8 | Medium |
| N-06 Settlement too low | 9 Medium | M-04, M-07 | 1 / 2 / 1 / 1 / 1 | 6 | Low |
| N-07 Repairers paid late | 10 Medium | M-08 | 2 / 1 / 1 / 1 / 2 | 7 | Low |
| N-08 Members not told | 10 Medium | M-09 | 3 / 1 / 1 / 1 / 1 | 7 | Low |

**After mitigation:** 0 High, 4 Medium, 4 Low.

## Options rejected

| Option | Why rejected |
|---|---|
| Remove property age from the model entirely | Some older homes genuinely need surveyors (for example lath-and-plaster ceilings). M-03 limits its effect without losing useful information |
| Stop auto-settlement for everyone | Would remove the largest benefit (P-01) for 46,000 members a year to fix problems affecting smaller groups that targeted mitigations can address |
| Add age as a model input to "correct" the ratio | Would make age an explicit factor in claims handling, creating direct discrimination risk. Fix the proxies instead |

<!-- nav -->
---

[← Impact Assessment](../02-assessment/02-impact-assessment.md) · [Home](../README.md) · [Decision →](../04-decision/01-decision.md)
<!-- /nav -->
