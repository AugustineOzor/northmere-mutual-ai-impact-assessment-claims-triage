# 06 · Testable Conditions

Each condition can be checked as pass or fail from evidence. Conditions marked **stop** suspend part of the system if they fail.

| ID | Condition | Measure and threshold | Evidence | Frequency | Due | Owner | If it fails |
|---|---|---|---|---|---|---|---|
| C-01 | Older claimants get a timely handler review | ≥ 95% of non-fast-tracked claims from members aged 75+ reviewed by a handler, and the member phoned, within 2 working days | Monthly report from the claims system | Monthly | From 15 Jan 2027 | Director of Claims | Escalate to the CRO within 5 working days |
| C-02 | Fairness for older claimants restored | Fast-track rate ratio for members aged 75+ against the most favoured age band **≥ 0.80** | Fairness test report after retraining | Monthly from 31 Mar 2027 | 31 Mar 2027 | Director of Claims | **Stop:** auto-settlement for members aged 75+ suspended until ≥ 0.80 |
| C-03 | Older homes no longer over-routed | Complex routing rate for pre-1930 homes ≤ **1.5×** other homes, and average extra settlement time ≤ **5 days** | Routing and settlement-time report | Quarterly | 30 Jun 2027 | Head of Data Science | Escalate to the AI Governance Committee |
| C-04 | Deprivation ratio stays above threshold | Fast-track ratio for the most deprived postcode decile **≥ 0.80** in every monthly test | Fairness test report | Monthly | From 15 Jan 2027 | Director of Claims | Escalate to the CRO; root-cause analysis within 20 working days |
| C-05 | Vulnerable members are never auto-settled | **100%** of claims from members with a vulnerability marker routed to the standard queue with a handler call | Monthly exception report (target: zero auto-settlements) | Monthly | 31 Jan 2027 | Director of Claims | **Stop:** auto-settlement suspended for all claims until the routing rule is fixed |
| C-06 | Members understand settlement letters | New letter tested with 30 members, including at least 10 aged 75+: **≥ 90%** correctly explain how to add losses and challenge the amount. Complaints about letters **< 1 per 1,000** auto-settlements | Usability test report; complaint log | Test once; complaints quarterly | 28 Feb 2027 | Director of Member Services | Letter revised and retested within 30 days |
| C-07 | Auto-settled amounts are accurate | Auto-settled claims reopened because the amount was too low **≤ 0.5%** | Reopened-claims report | Quarterly | 30 Jun 2027 | Head of Data Science | Escalate to the AI Governance Committee |
| C-08 | Human review is meaningful | QA of 50 accepted routings a month finds the routing wrong in **≤ 5%**; **100%** of handlers trained on overriding; override reasons recorded for **100%** of overrides | QA results; training records; override log | Monthly | 30 Apr 2027 | Director of Claims | Escalate to the CRO |
| C-09 | Repairers paid on time | **≥ 95%** of approved repairers on complex claims receive an interim payment within 10 working days of completed work | Payments report | Monthly | 31 Mar 2027 | Head of Claims Operations | Escalate to the Director of Claims |
| C-10 | Members told about AI and their right to a human review | Privacy notice, claims web pages and all claims letters updated; requests for human review answered within **10 working days** in ≥ 95% of cases | Published pages; letter templates; request log | Check once; requests quarterly | 28 Feb 2027 | Data Protection Officer | Escalate to the DPO and CRO |

## What makes these conditions testable

| Weak condition | Testable condition |
|---|---|
| "Improve fairness for older members" | C-02: ratio ≥ 0.80 by 31 March 2027, measured monthly, with a stated consequence |
| "Make letters clearer" | C-06: ≥ 90% comprehension in a test with 30 members, at least 10 aged 75+ |
| "Ensure human oversight" | C-08: ≤ 5% wrong routings in a monthly sample of 50, plus training and override logging at 100% |

## Monitoring and review

- The Director of Claims reports C-01 to C-10 to the AI Governance Committee every month until all are met, then quarterly.
- Internal Audit tests a sample of conditions in its 2027 AI audit.
- A full re-assessment is due by **31 July 2027**, or earlier if the model is retrained with new features, a condition fails, or complaints about claims speed rise by more than 25% in a quarter.

<!-- nav -->
---

[← Decision](01-decision.md) · [Home](../README.md) · [Approval Record →](03-approval-record.md)
<!-- /nav -->
