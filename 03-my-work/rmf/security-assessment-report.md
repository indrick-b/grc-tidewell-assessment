# Security Assessment Report (SAR) — Tidewell CUI Environment

> Practice document. The SAR is written **after** testing. It says what was found. The executive summary is the one-page version for leadership; this is the full version for Northstar, auditors, and the IT team.

| Field | Value |
| --- | --- |
| Assessment | See [`security-assessment-plan.md`](security-assessment-plan.md) |
| Assessment date | November 2, 2026 |
| Report date | 2026-11-30 |
| Assessor | Indrick Bodkin, GRC Analyst |

## 1. Summary of results
| Result | Number of controls |
| --- | --- |
| Met | 4 |
| Partially met | 1 |
| Not met | 21 |
| **Total tested** | **26** |

## 2. Results by control
*Copy the status and evidence notes for each control from the checklist. Link each Partially met or Not met to its finding.*

| Control | Requirement (short) | Status | Finding | Risk rating |
| --- | --- | --- | --- | --- |
| TW-01 | Password policy follows current NIST guidance | Not met | F-01 | Medium |
| TW-02 | MFA is required for all users on email, remote access (VPN), and admin accounts | Not met | F-02 | High |
| TW-03 | Accounts are disabled promptly when people leave, and company equipment is returned | Not met | F-03 | High |
| TW-04 | Admin rights are limited to people who need them; every admin uses their own named account (no shared accounts) | Not met | F-04 | High |
| TW-05 | User access is reviewed at least once a year | Not met | F-05 |  Medium |
| TW-06 | | Not met | F-06 | High |
| TW-07 | | Partially met | F-07 | Medium |
| TW-08 | | Not met | F-08 | High |
| TW-09 | | Not met | F-09 | High |
| TW-10 | | Not met | F-10 | High |
| TW-11 | | Not met | F-11 | High |
| TW-12 | | Not met | F-12 | High |
| TW-13 | | Not met | F-13 | High |
| TW-14 | | Not met | F-14 | High |
| TW-15 | | Not met | F-15 | High |
| TW-16 | | Not met | F-16 | High |
| TW-17 | | Not met | F-17 | High |
| TW-18 | | Not met | F-18 | High |
| TW-19 | | Not met | F-19 | High |
| TW-20 | | Met  | | |
| TW-21 | | Met  | | |
| TW-22 | | Met  | | |
| TW-23 | | Met  | | |
| TW-24 | | Not met | F-20 | High |
| TW-25 | | Not met | F-21 | High |
| TW-26 | | Not met | F-22 | High |

## 3. Findings
Full write-ups are in [`../findings.md`](../findings.md).

## 4. Things that needed immediate action
*List anything you reported the same day under the rules of engagement (SAP section 6), who you told, and when.*

## 5. SPRS score estimate (NIST SP 800-171 DoD Assessment Methodology)
*How the score works: every company starts at **110**. For each requirement that is **not** fully implemented, you subtract its weight (5, 3, or 1 point) from the DoD Assessment Methodology. The score can go below zero (the lowest possible is -203).*

*Use the SPRS Calculator sheet in [`../Tidewell-GRC-Workbook.xlsx`](../Tidewell-GRC-Workbook.xlsx). Look up each weight in the DoD Assessment Methodology (version 1.2.1) and record your source.*

| Item | Value |
| --- | --- |
| Starting score | 110 |
| Points subtracted (tested requirements only) | |
| Estimated score | |

**Important:** *An SPRS score can only be submitted once an SSP exists (requirement 3.12.4). Explain in one or two sentences what that means for Tidewell's February 1 deadline, and why a partial estimate must be labeled as an estimate.*

## 6. Recommendation to the risk acceptance authority
*In the federal world, this section helps the Authorizing Official decide whether to grant an Authority to Operate (ATO). At Tidewell, it's the recommendation to the CEO on whether the CUI environment's risk is acceptable as-is, acceptable with a POA&M, or not acceptable until certain fixes are made. Pick one and explain why in 3–5 sentences.*

- [ ] Acceptable as-is
- [ ] Acceptable with the POA&M, with these conditions:
- [ ] Not acceptable until these items are fixed:
