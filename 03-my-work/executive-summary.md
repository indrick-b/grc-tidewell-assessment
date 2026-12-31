# Executive Summary — Tidewell Logistics Security Assessment

**To:** Marcus Hale (CEO), Priya Natarajan (CFO)
**From:** Indrick Bodkin, GRC Analyst
**Date:**

> Keep this to one page. Leaders read the first paragraph and the table. Use plain words: no control IDs in the main text.

## Bottom line
Tidewell is highly exposed: 19 of the 22 risks I found are rated High, and several are already happening. In September, one stolen password led to a $48,500 fraudulent payment. The single most important fix is turning on MFA for every account by December 2. It would most likely have stopped September's attack, and our insurer requires it by January 15. Fixing these protects our cyber insurance renewal (January 15), our Northstar defense contract (about 30% of revenue, due February 1), and our Brightwater customer review.

## What we tested
*One sentence: how many controls, which frameworks, what evidence (interviews, policies, system exports, sign-in logs, vendor documents).*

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
*Paste or describe the heat map from the workbook. How many risks are in the red zone?*

## Top 5 fixes, in order
| # | Fix | Why it's first | Protects | Rough cost | Owner | Target date |
| --- | --- | --- | --- | --- | --- | --- |
| 1 | Turn on MFA (a code on your phone at login) for every account and the VPN | One stolen password cost $48,500 in September; MFA would most likely have stopped it | One stolen password cost $48,500 in September; MFA would most likely have stopped it | Staff time; confirm license cost | IT Manager | Dec 2, 2026 |
| 2 | Turn on MFA (a code on your phone at login) for every account and the VPN | One stolen password cost $48,500 in September; MFA would most likely have stopped it | Insurance, Northstar, Brightwater | Staff time; confirm license cost | Government Programs Manager | Jan 15, 2027 |
| 3 | Turn off former employees' accounts and get the missing laptop back | One former employee logged in 5 weeks after he left; his unencrypted laptop may hold CUI | Northstar, insurance | Staff time | HR Director | Dec 2, 2026 |
| 4 | Encrypt the 11 unencrypted laptops, Operations first | A lost unencrypted laptop with CUI could mean a federal report and breach notices | Northstar, Brightwater | Staff time | IT Manager | Dec 2, 2026 |
| 5 | Require two people for every vendor payment, and a phone check for bank changes | One person can change where money goes and pay it alone, which is how the September fraud worked | Company money, insurance | Staff time | CFO | Dec 2, 2026 |

## Deadlines we're working against
| Date | Who | What they need | On track? |
| --- | --- | --- | --- |
| 2026-12-15 | Brightwater Retail | Questionnaire answers + SOC 2 plan | |
| 2027-01-15 | Harborline Mutual | MFA, tested backups, training, current IR plan | |
| 2027-02-01 | Northstar Defense | SSP, POA&M, SPRS score, security contact | |

## Decisions needed from leadership
*What do you need them to approve? For example, budget, a policy sign-off, or whether to report the September incident to Northstar now.*

## What's working
*One or two sentences. Give credit where it's due.*
