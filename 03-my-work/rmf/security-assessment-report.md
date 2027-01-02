# Security Assessment Report (SAR) — Tidewell CUI Environment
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
| Control | Requirement (short) | Status | Finding | Risk rating |
| --- | --- | --- | --- | --- |
| TW-01 | Passwords follow current NIST guidance (length over complexity, no forced rotation, block common/breached passwords) | Not met | F-01 | Medium |
| TW-02 | MFA is required for all users on email, remote access (VPN), and admin accounts | Not met | F-02 | High |
| TW-03 | Accounts are disabled promptly when people leave, and company equipment is returned | Not met | F-03 | High |
| TW-04 | Admin rights are limited to people who need them; every admin uses their own named account (no shared accounts) | Not met | F-04 | High |
| TW-05 | User access is reviewed at least once a year | Not met | F-05 | Medium |
| TW-06 | All systems run software the vendor still supports | Not met | F-06 | High |
| TW-07 | Security patches are applied on time (within 30 days) | Partially met | F-07 | Medium |
| TW-08 | Laptops are encrypted, especially any that may hold CUI | Not met | F-08 | High |
| TW-09 | CUI and company data are stored and shared only on approved systems (no personal cloud accounts) | Not met | F-09 | High |
| TW-10 | Backups are monitored, kept in a separate location, and test-restored at least once a year | Not met | F-10 | High |
| TW-11 | All employees complete security awareness training every year; CUI handlers also complete CUI training | Not met | F-11 | High |
| TW-12 | A current incident response plan exists, is reviewed yearly, and is tested | Not met | F-12 | High |
| TW-13 | Incidents are documented and reported to everyone who must be told (DFARS: 72 hours) | Not met | F-13 | High |
| TW-14 | Security logs are kept long enough and reviewed regularly | Not met | F-14 | High |
| TW-15 | Vendors with access to sensitive data are reviewed for security before and during the contract | Not met | F-15 | High |
| TW-16 | Security policies have an owner, are approved, and are reviewed every year | Not met | F-16 | High |
| TW-17 | A System Security Plan (SSP) describes the systems that handle CUI and how each requirement is met | Not met | F-17 | High |
| TW-18 | Known security gaps are tracked in a Plan of Action and Milestones (POA&M) or risk register | Not met | F-18 | High |
| TW-19 | An accurate inventory shows every device and where CUI is stored | Not met | F-19 | High |
| TW-20 | EDR or antivirus runs on every laptop and server | Met | — | — |
| TW-21 | New hires are background-checked before they start | Met | — | — |
| TW-22 | Physical access to the office is controlled and visitors are logged | Met | — | — |
| TW-23 | Firewall rules are reviewed on a schedule | Met | — | — |
| TW-24 | No single person can both change vendor bank details and approve or release payments (separation of duties), and bank changes are verified by calling a known phone number | Not met | F-20 | High |
| TW-25 | Access to CUI folders is limited to the people whose jobs need it (least privilege) | Not met | F-21 | High |
| TW-26 | Information is classified, and systems that hold CUI are identified and given a security category | Not met | F-22 | High |

## 3. Findings
Full write-ups are in [`../findings.md`](../findings.md).

## 4. Things that needed immediate action
| Date | What was found | Who was told | Action taken |
| --- | --- | --- | --- |
| 2026-11-02 | A vendor bank change came from a look-alike email domain, was not verified by phone, and was entered and approved by one person; a $2,180 payment was scheduled for November 14 (F-20) | CFO and IT Manager | Recommended holding the payment and calling the vendor at the number on the contract |
| 2026-11-02 | 4 former employees still had working accounts, one used 5 weeks after termination; one unencrypted laptop that may hold CUI was never returned (F-03) | CFO and IT Manager | Recommended disabling all 4 accounts the same day and asking for the laptop back |
| 2026-11-02 | The September incident was never checked for CUI access, and the DFARS 72-hour reporting deadline had passed (F-13) | CFO and IT Manager, for the CEO | Recommended checking the email logs for CUI access right away and getting legal advice on reporting to DoD and Northstar |

## 5. SPRS score estimate (NIST SP 800-171 DoD Assessment Methodology)
| Item | Value |
| --- | --- |
| Starting score | 110 |
| Points subtracted (tested requirements only) | 79 |
| Estimated score | 31 |

**Important:** Because a valid SPRS score cannot be submitted without an approved System Security Plan (3.12.4), Tidewell must finalize its SSP before February 1 to meet the deadline with a compliant filing. Any score calculated from only the tested controls must be labeled as an estimate because the remaining untested NIST SP 800-171 requirements could deduct additional points once assessed.

## 6. Recommendation to the risk acceptance authority
- [ ] Acceptable as-is
- [x] Acceptable with the POA&M, with these conditions:
   1. All former employees' accounts disabled, in every system, by 2026-11-02 (POAM-03)
   2. The September email logs checked for CUI access, with a report to DoD and Northstar if required, by 2026-11-13 (POAM-13)
   3. MFA on all admin accounts, including the outside IT provider's, by 2026-11-02, and on the VPN by 2026-11-06 (POAM-02)
   4. Access to the CUI folder limited to authorized staff by 2026-11-06 (POAM-21)
   5. CUI moved out of personal Dropbox accounts by 2026-11-27 (POAM-09)
- [ ] Not acceptable until these items are fixed:

The CUI environment can keep operating only if these five conditions are met on time. Former employees' accounts, missing MFA, an open CUI folder, and CUI in personal Dropbox accounts create an immediate risk of unauthorized access, and the September incident may already require a federal report. Stopping the environment would halt the Northstar contract, so the safer path is to close these gaps first and track the rest, like replacing FS01, through the POA&M. With an estimated SPRS score of 31, the SSP must also be finished and approved before February 1. If any condition is missed, this recommendation should be revisited.
