# 01 · System and Evidence

> **Fictional case study.** Northmere Mutual, its people, systems, figures and complaints are invented for this portfolio. Laws and frameworks referenced are real. Nothing here is legal advice.

| Field | Value |
|---|---|
| Assessment | AI system impact assessment, NM-AIA-001 |
| System | AI-01 Claims triage model |
| Tier | 1 (from the [AI system inventory](https://github.com/AugustineOzor/northmere-mutual-ai-system-inventory-classification)) |
| Why now | Tier 1 systems need an impact assessment before approval (AI policy REQ-02 and REQ-07). AI-01 went live in 2024, before the policy, and its fairness test failed in September 2026 (risk R-02, escalated) |
| Assessor | AI Governance Lead (author of this repository) |
| Period of evidence | January – November 2026 |
| Aligned to | ISO/IEC 42001 clause 6.1.4 and Annex A.5, ISO/IEC 42005, NIST AI RMF MAP 5.1, FCA Consumer Duty, UK GDPR Articles 22 and 35, Equality Act 2010 |

## 1. System documentation

| Item | Detail |
|---|---|
| Purpose | Route home and motor claims to one of three queues: **fast-track**, **standard** or **complex** |
| Volume | About 210,000 claims a year |
| Fast-track | Claims under £1,500 that meet the fast-track profile are **settled automatically** and a settlement letter is sent. About 46,000 a year |
| Standard and complex | Assigned to claims handlers. Complex claims go to senior handlers and may need a surveyor or loss adjuster |
| Inputs | Claim type and description, claim amount, policy and claim history, property age and construction, postcode, vehicle details |
| Not used | Age, sex or other protected characteristics are not model inputs |
| Model | Gradient-boosted classifier, retrained every 6 months |
| Built by | Northmere data science team, in-house |
| Business owner | Director of Claims, Helen Morgan |
| Human involvement | Fast-track: none before payment. Standard and complex: a handler decides the outcome |

## 2. Test results (September – November 2026)

| Test | Result |
|---|---|
| Fast-track rate by age band | Members aged 75+ fast-tracked at **28%**, against **37%** for the most favoured band (35–54). Ratio **0.76**, below the policy threshold of 0.80 |
| Routing by property age | Homes built before 1930 routed to complex **2.1 times** as often as other homes, taking **11 days longer** to settle on average |
| Routing by area deprivation | Most deprived postcode decile fast-tracked at a ratio of **0.83** to the least deprived. Above threshold, but close |
| Speed for simple claims | Fast-track claims settled in a median of **1.5 days**, against **9 days** before the model |
| Auto-settled amounts | **1.1%** of auto-settled claims (about 500 a year) reopened after the member challenged the amount |
| Handler overrides | Handlers changed the model's queue in **1.2%** of standard and complex claims |
| Vulnerability | 6% of auto-settled claims came from members with a vulnerability marker on their record. None had human contact before settlement |

## 3. Complaints (January – October 2026)

| Theme | Complaints | Example (paraphrased) |
|---|---|---|
| Long waits on claims routed to complex | 102 | "My ceiling came down in March and I'm still waiting for someone to visit." |
| of which from members aged 75+ | 63 | "Nobody explained why my claim was 'complex'." |
| Confusion about auto-settlement letters | 41 | "The letter said my claim was settled, so I didn't think I could add the damaged carpet." |
| Repairers and garages waiting for payment | 18 | "We fitted the replacement boiler six weeks ago and still haven't been paid." |
| Auto-settled amount too low | 9 | "The payment didn't cover the cost of the repair quote I sent." |
| **Total** | **170** | |

## 4. Benefits recorded

- Simple claims paid **7.5 days faster** on average.
- About **46,000 members a year** receive payment without having to speak to anyone.
- Senior handlers spend more time on complex and high-value claims.
- Claims satisfaction for fast-track claims: **4.6 out of 5**, against 3.9 for all claims.

<!-- nav -->
---

[Home](../README.md) · [Who Is Affected →](../02-assessment/01-affected-groups.md)
<!-- /nav -->
