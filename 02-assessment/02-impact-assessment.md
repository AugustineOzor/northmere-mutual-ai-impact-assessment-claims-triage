# 03 · Impact Assessment

## 1. How severity is assessed

Each negative impact is scored on five factors. Each factor is rated **1 (low)**, **2 (medium)** or **3 (high)**.

| Factor | 1 · Low | 2 · Medium | 3 · High |
|---|---|---|---|
| **Scale** | A few people | Hundreds of people a year | Thousands of people, or a whole group |
| **Seriousness** | Inconvenience | Money, time or access to a service | Livelihood, health, safety or legal rights |
| **Reversibility** | Easy to correct in full | Can be remedied, but not fully (for example lost time) | Permanent or very hard to remedy |
| **Vulnerability** | Affected people can easily detect and contest it | Some can detect and contest it | Affected people cannot detect or contest it |
| **Likelihood** | Rare edge cases | Happens sometimes | Follows from normal operation |

**Severity** = sum of the five factors (5–15).

| Total | Severity |
|---|---|
| 14–15 | **Critical** |
| 11–13 | **High** |
| 8–10 | **Medium** |
| 5–7 | **Low** |

**Override rule:** if Seriousness and Vulnerability are both 3, severity is at least High.

## 2. Negative impacts

| ID | Impact | Group | Scale | Serious | Revers. | Vulner. | Likely | Total | Severity |
|---|---|---|---|---|---|---|---|---|---|
| N-01 | Older claimants are fast-tracked less often and wait longer for payment | G2 | 3 | 2 | 2 | 3 | 3 | **13** | **High** |
| N-02 | Claimants in older homes wait about 11 days longer, often living with damage such as leaks or no heating | G3, G4 | 3 | 2 | 2 | 3 | 3 | **13** | **High** |
| N-03 | Auto-settlement letters lead members to believe the claim is closed, so they do not add further losses or challenge the amount | G1, G2 | 2 | 2 | 1 | 3 | 3 | **11** | **High** |
| N-04 | Vulnerable claimants are settled without human contact, so their needs are not identified | G5 | 2 | 3 | 2 | 3 | 2 | **12** | **High** |
| N-05 | Handlers rarely question the model's routing, so human review on standard and complex claims is weak | G6, G8 | 2 | 2 | 2 | 3 | 2 | **11** | **High** |
| N-06 | Auto-settled amounts are sometimes too low | G1 | 2 | 2 | 1 | 2 | 2 | **9** | Medium |
| N-07 | Repairers and small contractors are paid weeks late on complex claims, straining their cash flow | G7 | 2 | 2 | 2 | 1 | 3 | **10** | Medium |
| N-08 | Members are not told that AI routes and auto-settles claims, or how to ask for a person to review | G1–G6 | 3 | 1 | 1 | 2 | 3 | **10** | Medium |

**Summary:** 0 Critical, 5 High, 3 Medium, 0 Low.

### Reasoning for the highest-rated impacts

**N-01 (older claimants).** Scale is high because the effect falls on a whole age group (about 19,000 claims a year). Vulnerability is high because claimants cannot see that a model routed their claim, and age is not an input, so the effect is hidden even from staff unless someone tests for it. It follows from normal operation, so likelihood is high. Seriousness is medium, not high: payment is delayed, not refused.

**N-02 (older homes).** The model treats property age as a sign of complexity. Some older-home claims really are more complex, but the 2.1× rate is far above the difference in actual claim cost (1.3×). Members wait longer while living with damage. Because older homes are concentrated in poorer areas and among older members, N-02 overlaps with N-01 and with deprivation.

**N-04 (vulnerable claimants).** Seriousness is high because missing a member's illness, bereavement or financial hardship can affect their health and wellbeing, and the Consumer Duty expects firms to identify and respond to vulnerability. The override rule would also make it at least High.

## 3. Positive impacts

| ID | Impact | Group | Evidence |
|---|---|---|---|
| P-01 | Simple claims paid 7.5 days faster | G1 (~46,000 a year) | Median 1.5 days against 9 days |
| P-02 | Members with simple claims do not need to phone or send documents | G1 | Satisfaction 4.6 / 5 |
| P-03 | Senior handlers focus on complex and high-value claims | G6, G8 | Complex claims handled by senior staff rose from 61% to 88% |

The positive impacts are real and large. The decision in this assessment aims to keep them while fixing the groups who are worse off.

## 4. Interaction with other systems

| System | Interaction |
|---|---|
| AI-05 Claims document reader | Feeds extracted invoice amounts into AI-01; extraction errors could contribute to N-06 |
| AI-02 Fraud detection | Runs after triage. A fraud flag moves a claim out of fast-track. Assessed separately |

## 5. Links to the risk register

| Impact | Risk register entry |
|---|---|
| N-01, N-02 | R-02 (score 15, escalated) |
| N-05 | R-14 (score 9, treated) |
| N-03, N-04, N-06, N-07, N-08 | New risks to be added: R-17 to R-21 |

<!-- nav -->
---

[← Who Is Affected](01-affected-groups.md) · [Home](../README.md) · [Mitigations →](../03-mitigation/01-mitigations.md)
<!-- /nav -->
