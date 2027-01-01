# Executive Summary — Tidewell Logistics Security Assessment

**To:** Marcus Hale (CEO), Priya Natarajan (CFO)
**From:** Indrick Bodkin, GRC Analyst
**Date:** 2026-11-30

## Bottom line
Tidewell is highly exposed: 19 of the 22 risks I found are rated High, and several are already happening. In September, one stolen password led to a $48,500 fraudulent payment. The single most important fix is turning on MFA for every account by December 2. It would most likely have stopped September's attack, and our insurer requires it by January 15. Fixing these protects our cyber insurance renewal (January 15), our Northstar defense contract (about 30% of revenue, due February 1), and our Brightwater customer review.

## What we tested
We tested 26 security controls against 6 frameworks (including NIST 800-171, which Northstar requires), using interviews, policies, system exports, sign-in logs, and vendor documents.

## Results at a glance
| Result | Count |
| --- | --- |
| Controls met | 4 |
| Partially met | 1 |
| Not met | 21 |
| High-risk findings | 19 |
| Medium-risk findings | 3 |
| Low-risk findings | 0 |

After the planned fixes, no risks stay High: 15 become Medium and 7 become Low.

## Risk picture
19 of 22 risks sit in the red (High) zone of the heat map. The highest is MFA, scored 25 out of 25.

## Top 5 fixes, in order
Do this week: hold the November 14 SecureShred payment and confirm the bank change by phone; check the September email logs for any CUI access.

| # | Fix | Why it's first | Protects | Rough cost | Owner | Target date |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Turn on MFA (a code on your phone at login) for every account and the VPN | One stolen password cost $48,500 in September; MFA would most likely have stopped it | Insurance, Northstar, Brightwater | Staff time; confirm license cost | IT Manager | Dec 2, 2026 |
| 2 | Write the security plan Northstar requires, the fix list, and our compliance score | Northstar requires all of it by February 1, and none of it exists yet | Northstar contract (about 30% of revenue) | Staff time | Government Programs Manager | Jan 15, 2027 |
| 3 | Turn off former employees' accounts and get the missing laptop back | One former employee logged in 5 weeks after he left; his unencrypted laptop may hold CUI | Northstar, insurance | Staff time | HR Director | Dec 2, 2026 |
| 4 | Encrypt the 11 unencrypted laptops, Operations first | A lost unencrypted laptop with CUI could mean a federal report and breach notices | Northstar, Brightwater | Staff time | IT Manager | Dec 2, 2026 |
| 5 | Require two people for every vendor payment, and a phone check for bank changes | One person can change where money goes and pay it alone, which is how the September fraud worked | Company money, insurance | Staff time | CFO | Dec 2, 2026 |

## Deadlines we're working against
| Date | Who | What they need | On track? |
| --- | --- | --- | --- |
| 2026-12-15 | Brightwater Retail | Questionnaire answers + SOC 2 plan | Yes. Answers are drafted; CFO review needed before December 15. |
| 2027-01-15 | Harborline Mutual | MFA, tested backups, training, current IR plan | At risk. All 4 are planned for December 2, but none has started. MFA must begin this week. |
| 2027-02-01 | Northstar Defense | SSP, POA&M, SPRS score, security contact | At risk. No security plan exists yet. A contact must be named this week, and the plan finished by January 15 to leave a buffer. |

## Decisions needed from leadership
1. Budget (CFO): approve funding for MFA licenses, a log monitoring tool (SIEM), a replacement file server, and a CUI-approved file-sharing service. Costs to be confirmed; MFA and file sharing are needed first.
2. Policy sign-off (CFO): approve the new password policy by December 15, 2026; the other 2 policies follow.
3. September incident (CEO): approve a check of the September email logs and a legal review this week. If CUI was reached, the CEO approves reporting to the DoD and Northstar right away.

## What's working
Tidewell does several things well: every laptop and server has active threat protection (EDR), new hires are background-checked, the office has badge access and a visitor log, and the firewall rules are reviewed every quarter. Servers are patched monthly (except the old file server being replaced).
