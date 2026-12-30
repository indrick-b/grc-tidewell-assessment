# Findings — Tidewell Logistics Security Assessment

**Assessment date:** November 2, 2026
**Assessor:** Indrick Bodkin, GRC Analyst

Each finding uses the standard audit format:

- **Condition:** what I found (facts and numbers)
- **Criteria:** what the rule says should be true
- **Cause:** why the gap exists
- **Effect:** what could go wrong because of it
- **Recommendation:** what to do about it

---

## F-01: Password policy is outdated and not enforced consistently

| Field | Detail |
| --- | --- |
| Control | TW-01 |
| Frameworks | NIST CSF PR.AA-01 · NIST 800-53 IA-5(1) · NIST 800-171 3.5.7, 3.5.8 · SOC 2 CC6.1 · ISO 27001 A.5.17 · CIS 5.2 |
| Risk rating | Medium (Likelihood 4 × Impact 3 = 12) — see R-01 |
| Status | Not met |

**Condition.** Tidewell's password policy (IT-004) was written in 2016 by an IT manager who left in 2019. It has never been reviewed or approved. It requires 8-character passwords with forced complexity and a change every 90 days. The IT Manager said employees get around the rotation by adding a number to the same word (for example, "Summer2026!" then "Fall2026!"). The AD export shows 7 accounts set to never expire, including the shared `admin` account (password last set June 2019) and the CEO's account (last set April 2021).

**Criteria.** NIST SP 800-63B-4 (2025), section 3.1.1.2, says passwords used alone must be at least 15 characters (at least 8 when used with MFA). Systems must allow at least 64 characters, must not require composition rules or scheduled changes, and must check new passwords against a list of common and breached passwords. Passwords must be changed when there is evidence of compromise.

**Cause.** The policy has no owner and no review schedule.

**Effect.** Short, predictable passwords are easier to guess. Passwords that never change on admin accounts stay valid for years if they leak. The shared `admin` password is also written on a sticky note (see F-04).

**Recommendation.**
1. Replace IT-004 with a policy based on NIST SP 800-63B-4 (draft: [`password-policy-v2.md`](password-policy-v2.md)).
2. In Active Directory, set a 15-character minimum, remove the complexity requirement and the 90-day expiration, and turn on a banned-password list.
3. Remove "password never expires" from user accounts. Move service accounts to managed service accounts, or document why each one is an exception.
4. Assign the IT Manager as policy owner, with a yearly review.

**Note for the SSP:** NIST 800-171 Rev. 2 requirement 3.5.7 still uses the word "complexity." Tidewell should explain in its System Security Plan how the length and blocklist rule meets 3.5.7, and confirm that approach with Northstar.

> **Lesson learned:** A stronger password would **not** have stopped the September phishing attack, because Dana typed her real password into a fake page. MFA would have. That's why MFA (F-02) is rated higher than this finding.

---

## F-02: Most accounts don't have MFA

| Field | Detail |
| --- | --- |
| Control | TW-02 |
| Frameworks | NIST 800-171 3.5.3; NIST 800-53 IA-2(1), IA-2(2); SOC 2 CC6.1; ISO 27001 A.8.5; CIS 6.3–6.5 |
| Risk rating | High (Likelihood 5 × Impact 5 = 25) — see R-02 |
| Status | Not met |

**Condition.** 62 of 69 enabled M365 accounts (90%) have MFA turned off. Only 7 have it on: kdoyle, acoleman, mhale, pnatarajan, lbrooks, cjames, and the shared admin account (M365 MFA report). This matches the IT Manager interview: Kevin turned on MFA for leadership only. The msp_tech account (Bayside IT Partners), a Global Administrator, has MFA off. The VPN is password-only (IT Manager interview).

**Criteria.** MFA is required for all users on email, remote access (VPN), and admin accounts (NIST 800-171 3.5.3; NIST 800-53 IA-2(1), IA-2(2); SOC 2 CC6.1; ISO 27001 A.8.5; CIS 6.3–6.5). Harborline Mutual requires MFA on all email, remote access, and admin accounts by January 15, 2027 (insurance renewal letter).

**Cause.** The IT Manager turned MFA on only for leadership and didn't roll it out to everyone, because he was worried about help desk calls. The VPN was never set up for MFA (IT Manager interview).

**Effect.** In September, Dana typed her password into a fake login page. With MFA, the attacker would very likely have needed a second step they didn't have. Without it, the password alone was enough, and Tidewell lost $48,500. The same risk applies to the other 61 accounts without MFA, including msp_tech, a Global Administrator. If MFA isn't in place by January 15, Tidewell's cyber insurance is at risk.

**Recommendation.**

1. Turn on MFA for all admin accounts first, including msp_tech and the shared admin account.
2. Then Finance and Government Programs (they handle money and CUI), then everyone else.
3. Require MFA on the VPN.
4. Finish by January 15 to meet the insurer's deadline. Give the help desk a short guide to cut down calls.

> **Lesson learned:** MFA is the control most likely to have stopped the September attack. A strong password can't help once someone types it into a fake page. Turning MFA on only for leadership leaves out accounts like AP, which can move money.

---

## F-03: Accounts are not consistently disabled promptly when people leave or company equipment returned

| Field | Detail |
| --- | --- |
| Control | TW-03 |
| Frameworks | NIST CSF PR.AA-01, NIST 800-171 3.9.2; NIST 800-53 AC-2, PS-4; SOC 2 CC6.2; ISO 27001 A.5.18, A.6.5, A.5.11; CIS 6.2, 5.3 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-03 |
| Status | Not met |

**Condition.** 4 of 9 terminated users are still enabled in AD (bwalsh, lpratt, jmercer, tnguyen), and none of those 4 had an IT ticket (HR terminations list, AD export). This matches the HR Director interview. Lena said she sometimes forgets the ticket and has no checklist. jmercer logged in on Sept 22, 5 weeks after his Aug 14 termination (AD export). His laptop was never returned, has BitLocker off, and may contain CUI (laptop inventory). hreyes is disabled in AD but still active in LedgerPoint, where she logged in on Mar 2, 3 days after her Feb 27 termination (LedgerPoint access list). She also still has a PayNest portal account (PayNest SOC 2 summary).

**Criteria.** When someone leaves, all of their accounts are disabled promptly and company equipment is returned (NIST 800-171 3.9.2; NIST 800-53 AC-2, PS-4; SOC 2 CC6.2; ISO 27001 A.5.18, A.6.5, A.5.11; CIS 5.3, 6.2).

**Cause.** There's no offboarding checklist. The HR Director said she sometimes forgets the IT ticket when there's "a lot going on that day," and that it's "mostly from memory" (HR Director interview). When IT does get a ticket, it only disables the AD account. Separate apps like LedgerPoint and PayNest have their own logins and aren't included.

**Effect.** Former employees can still get into company systems and data without anyone noticing. One account was used 5 weeks after an involuntary termination. That person's unencrypted laptop may hold CUI and was never returned. If CUI on it is exposed, Tidewell may owe an incident report to the DoD and Northstar. A former finance employee could still view customer billing data. This also fails a requirement Northstar's contract depends on (NIST 800-171 3.9.2).

**Recommendation.**
1. Today: disable bwalsh, lpratt, jmercer, and tnguyen in AD and M365. Disable hreyes in LedgerPoint and PayNest.
2. Today: ask HR and legal to recover jmercer's laptop, and review what his account accessed after Aug 14.
3. Create an offboarding checklist that lists every system (AD, M365, VPN, LedgerPoint, PayNest) plus equipment return, signed off by HR and IT.
4. Automate it: when HR enters a termination, an IT ticket opens automatically, and access is removed by end of day.
5. Every month, compare the HR terminations list to active accounts in every system.

> **Lesson learned:** Offboarding has to cover every system, not just Active Directory. Every account that stayed on was missing an IT ticket, so the fix is the HR-to-IT handoff, not just the 4 accounts.

---

## F-04: Some people have admin rights that do not require them for their role.

| Field | Detail |
| --- | --- |
| Control | TW-04 |
| Frameworks | NIST CSF PR.AA-05, NIST 800-171 3.1.5, 3.5.1; NIST 800-53 AC-2, AC-6, IA-2; SOC 2 CC6.3; ISO 27001 A.5.16, A.8.2; CIS 5.4 |
| Risk rating | High (Likelihood 4 × Impact 5 = 20) — see R-04 |
| Status | Not met |

**Condition.** 9 Domain Admins, but only 2 need it for their jobs: kdoyle and acoleman (Domain Admins export). This matches the IT Manager interview ("Me and Andre, obviously"). Problems:
- Shared accounts. admin is used by everyone, and its password is on a sticky note in the server closet (IT Manager interview). msp_tech is one Bayside vendor account. tempuser is shared, last logged in Dec 2025, and its password never expires. You can't tell who did what with any of these.
- People who shouldn't have it. bwalsh was terminated Mar 20 and is still enabled. mhale and rkhan don't need admin for their jobs (IT Manager interview).
- Service account. svc_sql only needs rights on the database server, not the whole domain.

(Sources: Domain Admins export, AD export, IT Manager interview.)

**Criteria.** Admin rights are limited to people whose jobs need them, and every admin uses their own named account, not a shared one (NIST 800-171 3.1.5, 3.5.1; NIST 800-53 AC-2, AC-6, IA-2; SOC 2 CC6.3; ISO 27001 A.5.16, A.8.2; CIS 5.4).

**Cause.** Admin rights were given out on request or for one-time tasks, like the CEO asking for it and the Sales Director installing software once, and they were never taken back. The IT Manager said, "We've never really gone back and cleaned it up" (IT Manager interview). There is no regular access review (see F-05). Shared accounts are used because they're convenient: one password for emergencies, and one login for all of Bayside's technicians.

**Effect.** A Domain Admin can open every file, including CUI, create accounts, turn off security tools, and push ransomware to every computer. If an attacker gets any one of the 9 admin passwords, they control the whole network. One password is on a sticky note, and several admin accounts have no MFA (see F-02). With shared accounts, Tidewell can't tell who did what, which breaks NIST 800-171 3.5.1, a requirement in the Northstar contract.

**Recommendation.**
1. Today: disable bwalsh (terminated Mar 20). Remove admin rights from mhale and rkhan. IT will install software for Sales when needed.
2. Today: change the shared admin password, take down the sticky note, and lock it in a password vault as an emergency-only ("break-glass") account.
3. Disable tempuser. Replace msp_tech with a named account for each Bayside technician, each with MFA.
4. Give svc_sql only the rights it needs on the database server.
5. Give kdoyle and acoleman separate admin accounts for admin work, and use their regular accounts for email and web.
6. Review the Domain Admins group every quarter (see F-05).

> **Lesson learned:** Admin rights pile up because adding access is easy and removing it is nobody's job. Every extra admin account is one more password that unlocks the whole network.

---

## F-05: User access is not reviewed on schedule.

| Field | Detail |
| --- | --- |
| Control | TW-05 |
| Frameworks | NIST CSF PR.AA-05, NIST 800-171 3.1.1; NIST 800-53 AC-2; SOC 2 CC6.3; ISO 27001 A.5.18; CIS 5.1, 5.3 |
| Risk rating | Medium (Likelihood 4 × Impact 3 = 12) — see R-05 |
| Status | Not met |

**Condition.** There's no record of a formal access review. The IT Manager said the last one was "maybe 2023" and that there's no schedule for it (IT Manager interview).

**Criteria.** User access is reviewed at least once a year, and admin access at least every quarter (NIST 800-171 3.1.1; NIST 800-53 AC-2; SOC 2 CC6.3; ISO 27001 A.5.18; CIS 5.1, 5.3).

**Cause.** No one is assigned to do access reviews, and there's no schedule. None of Tidewell's policies require one.

**Effect.** Access piles up and nobody notices. That's how 4 former employees kept working accounts (F-03), one of them used 5 weeks after he was fired, and how 7 accounts kept Domain Admin rights they don't need (F-04). Without reviews, Tidewell can't prove to Northstar or Brightwater that only the right people can reach CUI and company data.

**Recommendation.**
1. This month: do a full access review of AD, M365, LedgerPoint, PayNest, and the GovPrograms CUI folder. Each manager confirms who on their team needs access. IT removes the rest.
2. Review admin accounts every quarter and all users once a year.
3. Make the IT Manager the owner, with the GRC Analyst tracking completion.
4. Keep a signed record of each review as audit evidence.

> **Lesson learned:** Several access problems in this report (F-03, F-04, F-21) come from the same gap: nobody checks. A scheduled review catches them before an attacker does.

---

## F-06: Not all systems run software the vendor still supports. 5 devices are running software that is EOSL.

| Field | Detail |
| --- | --- |
| Control | TW-06 |
| Frameworks | NIST CSF PR.PS-02, NIST 800-171 3.14.1; NIST 800-53 SA-22; SOC 2 CC7.1; ISO 27001 A.8.8; CIS 2.2 |
| Risk rating | High (Likelihood 4 × Impact 4 = 16) — see R-06 |
| Status | Not met |

**Condition.** FS01 runs Windows Server 2012 R2, which lost standard support on 10/10/2023, and even paid Extended Security Updates ended in October 2026. FS01 holds CUI, and the IT Manager confirmed it "doesn't get updates anymore." 4 laptops run Windows 10 (support ended 10/14/2025): acoleman, xrhodes, odelgado, mmarsh. Watch item: BACKUP01 runs Server 2016, which loses support 1/12/2027. (Server inventory, laptop inventory, IT Manager interview, Microsoft lifecycle pages)

**Criteria.** All systems run operating systems the vendor still supports with security fixes (NIST 800-171 3.14.1; NIST 800-53 SA-22; SOC 2 CC7.1; ISO 27001 A.8.8; CIS 2.2).

**Cause.** IT has known for years that FS01 needs replacing but hasn't done it. The IT Manager said, "We've been meaning to move the files off it for two years" (IT Manager interview). There's no plan, owner, or deadline for replacing old systems.

**Effect.** Unsupported systems never get fixes for newly found flaws, and attackers look for exactly these systems. FS01 is the worst one to leave unprotected, because it holds all of Tidewell's shared drives, including the GovPrograms CUI folder. Tidewell can't meet NIST 800-171 3.14.1 (fix flaws on time) on a system that can't be fixed, which puts the Northstar contract at risk.

**Recommendation.**
1. Right away: limit access to FS01 to only the people who need it (see F-21), until it's replaced.
2. Within 60 days: move the shared drives to a supported server or an approved cloud service that can hold CUI, test it, then shut FS01 down.
3. Before Jan 12, 2027: upgrade or replace BACKUP01.
4. Upgrade the 4 Windows 10 laptops to Windows 11, or replace them if the hardware can't run it.
5. Track every system's end-of-support date in the inventory, with an owner, so this doesn't happen again.

> **Lesson learned:** "Meaning to" isn't a plan. A known problem with no owner or deadline can sit for years, and here it sat on the server that holds CUI.

---

## F-07: Some devices have not had security patches in the last 30 days.

| Field | Detail |
| --- | --- |
| Control | TW-07 |
| Frameworks | NIST CSF PR.PS-02, NIST 800-171 3.14.1; NIST 800-53 SI-2; SOC 2 CC7.1; ISO 27001 A.8.8; CIS 7.3-7.4 |
| Risk rating | Medium (Likelihood 3 × Impact 4 = 12) — see R-07 |
| Status | Partially met |

**Condition.** As of the assessment date (11/2/26), anything patched before 10/3/26 is more than 30 days behind. 1 of 6 servers is behind: FS01, last patched 9/14/23. 9 of 48 laptops are behind: lbrooks, acoleman, cjames, xrhodes, xmarsh, odelgado, rmarsh, mmarsh, jmercer. Partially met, because the process exists and works for most systems. The IT Manager patches servers monthly, and laptops fall behind when people don't restart them. (Server inventory, laptop inventory, IT Manager interview)

**Criteria.** Security patches are applied within 30 days (NIST 800-171 3.14.1; NIST 800-53 SI-2; SOC 2 CC7.1; ISO 27001 A.8.8; CIS 7.3, 7.4).

**Cause.** Laptops install updates automatically but only finish when restarted, and some people never restart. The IT Manager said, "Some people never restart, so a few are probably behind" (IT Manager interview). No one tracks which laptops are behind, and there's no policy requiring patches within a set time.

**Effect.** Missing patches leave known flaws open, flaws attackers already know how to use. These laptops can reach employee personal data, billing systems, and CUI. 4 of the 9 late laptops (acoleman, xrhodes, odelgado, mmarsh) also run unsupported Windows 10 and have no encryption, which makes them the riskiest devices in the company (see F-06, F-08).

**Recommendation.**
1. This week: update the 9 laptops that are behind. (FS01 can't be patched. See F-06.)
2. Set Windows Update to force a restart after a short grace period (for example, 3 days), so updates can't wait forever.
3. Run a monthly report of every device more than 30 days behind, and follow up with each one.
4. Add a patching rule to policy: security patches within 30 days, critical ones sooner. Remind staff why restarting matters in training (see F-11).

> **Lesson learned:** Look for overlap. The same 4 laptops were behind on patches, on unsupported Windows 10, and unencrypted. Fixing those first removes the most risk for the least work.

---

## F-08: Not all laptops are encrypted, including ones that may hold CUI.

| Field | Detail |
| --- | --- |
| Control | TW-08 |
| Frameworks | NIST CSF PR.DS-01, NIST 800-171 3.13.16, 3.1.19; NIST 800-53 SC-28, AC-19(5); SOC 2 CC6.1; ISO 27001 A.8.1, A.8.24; CIS 3.6 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-08 |
| Status | Not met |

**Condition.** 11 of 48 laptops have BitLocker off (laptop inventory). 4 are in Operations, where staff keep CUI on their laptops (Government Programs interview): xmarsh, bjoyce, odelgado, and jmercer. jmercer's laptop was never returned. The other 7 are rmarsh, mmarsh (Sales), lbrooks, jnash (HR, which handles employee personal data), xrhodes (Finance), cjames (Executive), and acoleman (IT).

**Criteria.** All laptops are encrypted, especially any that may hold CUI (NIST 800-171 3.13.16, 3.1.19; NIST 800-53 SC-28, AC-19(5); SOC 2 CC6.1; ISO 27001 A.8.1, A.8.24; CIS 3.6).

**Cause.** BitLocker is only turned on when a laptop is first set up, and older laptops were set up before that started. The IT Manager said, "New ones get BitLocker turned on. Some older ones were set up before we started doing that. I'd have to check the inventory" (IT Manager interview). No one tracks which laptops are encrypted, and no policy requires it.

**Effect.** If an unencrypted laptop is lost or stolen, anyone who has it can read every file on it. That is already a real risk: jmercer's laptop was never returned, isn't encrypted, and may hold CUI, which could mean a report to the DoD and Northstar (see F-03, F-13). Two HR laptops hold employee personal data. Under Florida's breach law, encrypted data generally isn't treated as a breach, so encryption could decide whether Tidewell has to notify employees.

**Recommendation.**
1. This week: turn on BitLocker for the 10 unencrypted laptops Tidewell still has, starting with the Operations laptops (xmarsh, bjoyce, odelgado).
2. Recover jmercer's laptop (see F-03).
3. Require encryption in policy for every laptop, as part of the joiner-mover-leaver (JML) process: turned on before a laptop is handed out, and checked when it's returned.
4. Run a monthly report of any laptop without encryption, and fix it right away.

> **Lesson learned:** Encryption decides whether a lost laptop is a possible reportable breach or just a replacement cost. Under Florida's breach law, encrypted data generally isn't treated as a breach.

---

## F-09: CUI and company data are stored and shared on unapproved systems (Dropbox)

| Field | Detail |
| --- | --- |
| Control | TW-09 |
| Frameworks | NIST CSF PR.DS-01, NIST 800-171 3.1.20, 3.1.19; NIST 800-53 AC-3, AC-20; SOC 2 C1.1; ISO 27001 A.5.10, A.5.14; CIS 3.1, 3.3 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-09 |
| Status | Not met |

**Condition.** Staff share CUI manifests with Northstar through personal Dropbox accounts, because Tidewell doesn't have a company account (Government Programs interview). This breaks rule #2 of Tidewell's own acceptable use policy, which bans personal cloud storage such as Dropbox for company data (Acceptable Use Policy, 2021). The vendor list shows no contract with Dropbox and no IT approval (vendor list).

**Criteria.** CUI and company data are stored and shared only on approved systems (no personal cloud accounts)(NIST CSF PR.DS-01, NIST 800-171 3.1.20, 3.1.19; NIST 800-53 AC-3, AC-20; SOC 2 C1.1; ISO 27001 A.5.10, A.5.14; CIS 3.1, 3.3).

**Cause.** Tidewell has no company-approved way to share large files with Northstar, so staff use whatever is easiest. The Government Programs Manager said, "A few of us use our personal Dropbox accounts because the company doesn't have one" (Government Programs interview). The acceptable use policy bans this, but no approved option was ever provided.

**Effect.** CUI sits in personal accounts Tidewell doesn't control. Tidewell can't require MFA on them, can't see who opens the files, and has no logs. When employees leave, disabling their work account (see F-03) doesn't remove CUI from their personal Dropbox. DFARS 7012 requires cloud services that store CUI to meet the FedRAMP Moderate security standard, and personal Dropbox accounts aren't approved for that, which puts the Northstar contract at risk.

**Recommendation.**
1. This month: set up a company-owned file-sharing service approved for CUI (meets FedRAMP Moderate, with MFA and access logs), and agree with Northstar on how to exchange manifests through it.
2. Move all CUI out of personal Dropbox accounts into the approved service, and have each person confirm in writing that they've deleted their copies.
3. Block personal cloud storage on company devices.
4. Remind staff of rule #2 in the acceptable use policy, and explain the approved option in training (see F-11).

> **Lesson learned:** Banning a tool in a policy doesn't stop people from using it. Staff need an approved way to do the job, and someone has to check that they use it.

---

## F-10: Backups are untested, kept in the same room, and failures go unnoticed.

| Field | Detail |
| --- | --- |
| Control | TW-10 |
| Frameworks | NIST CSF PR.DS-11, NIST 800-53 CP-9, CP-9(1); NIST 800-171 3.8.9; SOC 2 A1.2, A1.3; ISO 27001 A.8.13; CIS 11.2, 11.4, 11.5 |
| Risk rating | High (Likelihood 3 × Impact 5 = 15) — see R-10 |
| Status | Not met |

**Condition.** FS01, SQL01, and APP01 back up every night to BACKUP01, which sits in the same server closet as the servers it protects (server inventory). No offsite copy exists (backup job log). FS01's backup failed 3 times in October (Oct 7, 8, and 23), and no IT ticket was opened. Failure emails go to a folder that the IT Manager doesn't always read, and he has never tested restoring from a backup (IT Manager interview).

**Criteria.** Backups are monitored, kept in a separate location, and test-restored at least once a year(NIST CSF PR.DS-11, NIST 800-53 CP-9, CP-9(1); NIST 800-171 3.8.9; SOC 2 A1.2, A1.3; ISO 27001 A.8.13; CIS 11.2, 11.4, 11.5).

**Cause.** No one is responsible for checking backups, and no policy requires it. Failure alerts go to an email folder the IT Manager doesn't always read, and restores have never been tested. As he put it, "I assume it works" (IT Manager interview).

**Effect.** A fire, flood, or ransomware attack in the server closet could destroy the servers and their only backup at the same time. Because BACKUP01 is on the same network, ransomware could lock it along with everything else. Failed backups go unnoticed, so FS01, which holds CUI and all the shared drives, is missing at least 3 nights of backups from October. Since restores have never been tested, Tidewell doesn't know whether it could recover at all. Harborline requires backups kept offline or in a separate location and tested yearly (insurance renewal letter, requirement #5), and Tidewell meets neither part.

**Recommendation.**
1. Today: re-run FS01's failed backup, then test restoring a few files to prove the backups work.
2. This month: keep a copy of the backups offsite or offline (for example, an approved cloud backup service), so a single event can't wipe everything out.
3. Set backup failures to automatically open an IT ticket, so none get missed.
4. Test a full restore at least once a year, and file the result as evidence for the insurer.
5. Write a short backup policy: what gets backed up, where copies are kept, who checks failures, and how often restores are tested.

> **Lesson learned:** A backup that has never been restored is a guess, not a backup. A backup in the same room and on the same network as the servers can be lost in the same event.

---

## F-11: Not all employees complete security awareness training every year and not all CUI handlers complete CUI training

| Field | Detail |
| --- | --- |
| Control | TW-11 |
| Frameworks | NIST CSF PR.AT-01, NIST 800-53 AT-2; NIST 800-171 3.2.1, 3.2.2; SOC 2 CC2.2; ISO 27001 A.6.3; CIS 14.1, 14.2 |
| Risk rating | High (Likelihood 4 × Impact 4 = 16) — see R-11 |
| Status | Not met |

**Condition.** 39 of 62 employees (63%) completed annual security awareness training. Of the 25 employees who handle CUI, only 7 (28%) completed the CUI module, which is optional (training completion report). The HR Director sent one reminder and didn't follow up with people who hadn't finished (HR Director interview). Dana, who entered her password into the fake login page in September, never finished the training and said "Nobody ever showed me what a fake page looks like" (AP Clerk interview).

**Criteria.** All employees complete security awareness training every year; CUI handlers also complete CUI training (NIST CSF PR.AT-01, NIST 800-53 AT-2; NIST 800-171 3.2.1, 3.2.2; SOC 2 CC2.2; ISO 27001 A.6.3; CIS 14.1, 14.2).

**Cause.** There's no deadline and no follow-up. The HR Director sent one reminder and didn't follow up with people who hadn't finished (HR Director interview). The CUI module is optional, so most CUI handlers skipped it.

**Effect.** Staff who haven't been trained may not recognize a fake login page, which is how the September attack began. The employee who entered her password had never finished the training and said, "Nobody ever showed me what a fake page looks like" (AP Clerk interview). NIST 800-171 3.2.2 requires CUI training for anyone who handles CUI, so 72% of CUI handlers being untrained puts the Northstar contract at risk. Harborline also requires yearly training, including phishing, for all employees (insurance renewal letter, requirement #6).

**Recommendation.**
1. This week: make the CUI module required for everyone in Operations and Government Programs.
2. Set a hard due date (30 days), with weekly reminders. Managers follow up with anyone not done by the deadline.
3. Run short phishing practice tests every quarter, and give extra training to anyone who clicks.
4. HR tracks completion and reports it to leadership each quarter. Keep the records as evidence for the insurer and Northstar.

> **Lesson learned:** Optional training doesn't get done. The CUI module was optional, and only 28% of CUI handlers finished it. The employee who was phished said nobody had ever shown her a fake page.

---

## F-12: The incident response plan is from 2019, has never been tested, and names someone who left

| Field | Detail |
| --- | --- |
| Control | TW-12 |
| Frameworks | NIST CSF ID.IM-04; NIST 800-53 IR-3, IR-8; NIST 800-171 3.6.1, 3.6.3; SOC 2 CC7.4; ISO 27001 A.5.24, A.5.26; CIS 17.4, 17.7 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-12 |
| Status | Not met |

**Condition.** Tidewell's Incident Response Plan was written in February 2019 by R. Sutter, the former IT Manager, and has never been reviewed or tested. Its first contact is R. Sutter, who left in 2019, and its backup is "the office manager," a role not listed in the company profile (Incident Response Plan; company profile). The plan wasn't used during the September 2026 phishing incident (the-incident.md).

**Criteria.** A current incident response plan exists, is reviewed yearly, and is tested (NIST CSF ID.IM-04; NIST 800-53 IR-3, IR-8; NIST 800-171 3.6.1, 3.6.3; SOC 2 CC7.4; ISO 27001 A.5.24, A.5.26; CIS 17.4, 17.7).

**Cause.** When the former IT Manager left in 2019, no one took ownership of the plan. There's no schedule to review or test it (see F-16).

**Effect.** When the September phishing attack happened, there was no working plan to follow. The 2019 plan only covers "a virus, a hacked computer, or a lost laptop," so it doesn't address a stolen password or payment fraud. Its first contact left in 2019, and its backup is a role Tidewell doesn't have. As a result, key steps were missed: the attacker had access for 8 days, nobody checked whether CUI was exposed, and Northstar was never notified (see F-13). Without a clear plan, a newer team member wouldn't know what to do or who to call.

**Recommendation.**
1. This month: replace the 2019 plan with a new one (draft: incident-response-plan-v2.md) that includes:
    * incident types, including phishing and payment fraud
    * current contacts, with a backup for each role
    * notification deadlines: DoD and Northstar within 72 hours, Florida within 30 days, and the insurer
    * steps that follow a standard lifecycle (NIST SP 800-61 or SANS 6 steps)
2. Name the IT Manager as the plan's owner.
3. Run a practice drill (tabletop exercise) once a year with IT, leadership, HR, and Government Programs.
4. Review the plan every year and after every real incident.

> **Lesson learned:** An outdated plan can be worse than no plan, because it sends people to someone who left. A plan only works if it's current and people have practiced it.

---

## F-13: Incidents are not documented or reported to everyone who must be told (DFARS: 72 hours)

| Field | Detail |
| --- | --- |
| Control | TW-13 |
| Frameworks | NIST CSF RS.CO.02; NIST 800-53 IR-6; NIST 800-171 3.6.2; SOC 2 CC2.3; ISO 27001 A.6.8, A.5.26, A.5.31; CIS 17.2, 17.3 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-13 |
| Status | Not met |

**Condition.** DFARS 7012 requires reporting cyber incidents that affect CUI to the DoD and Northstar within 72 hours of discovery (Northstar letter). The incident was discovered 9/16/26, so a report would have been due by 9/19/26. As of the assessment date (11/2/26), nothing has been reported. Dana's inbox held Northstar invoices with manifests attached (AP Clerk interview), but nobody checked whether the attacker reached them (the-incident.md). The Government Programs Manager was never told the incident might need reporting (Government Programs interview).

**Criteria.** Incidents are documented and reported to everyone who must be told (DFARS: 72 hours) (NIST CSF RS.CO.02; NIST 800-53 IR-6; NIST 800-171 3.6.2; SOC 2 CC2.3; ISO 27001 A.6.8, A.5.26, A.5.31; CIS 17.2, 17.3).

**Cause.** The people involved didn't know about the 72-hour DFARS rule. The Government Programs Manager said, "Nobody told me it was something we had to report" (Government Programs interview). There was also no working incident response plan to tell anyone to check for CUI or report it (see F-12).

**Effect.** 47 days passed between discovery and this assessment, and nobody has determined whether the attacker reached CUI or reported anything. Missing a DFARS reporting deadline puts the Northstar contract at risk, and that contract is about 30% of Tidewell's revenue. DFARS also requires keeping logs and evidence for 90 days after a report. Because security logs are only kept for 30 days (see F-14), some of that evidence may already be gone.. 

**Recommendation.**
1. This week: review the Microsoft 365 sign-in and audit log to determine whether the attacker opened any emails with CUI. Involve legal, and if CUI was reached, report to the DoD and Northstar right away, explaining why the report is late.
2. Get the DoD-approved certificate needed to report through DIBNet now, so a future report isn't delayed.
3. Add DFARS, Florida, and insurer reporting steps and deadlines to the new incident response plan (see F-12).
4. Train everyone who handles CUI on the 72-hour rule and who to tell (see F-11).
5. Stop keeping manifests in email inboxes. Move them to the approved CUI location (see F-09).

> **Lesson learned:** The DFARS 72-hour clock starts when the incident is discovered. If nobody checks whether CUI was touched, the company can't even know whether it owes a report.

---

## F-14: Security logs are not kept long enough or reviewed regularly

| Field | Detail |
| --- | --- |
| Control | TW-14 |
| Frameworks | NIST CSF DE.AE.02; NIST 800-53 AU-6, AU-11; NIST 800-171 3.3.1, 3.3.5; SOC 2 CC7.2; ISO 27001 A.8.15, A.8.16; CIS 8.2, 8.10, 8.11 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-14 |
| Status | Not met |

**Condition.** Security logs on the domain controller are kept for about 30 days and only reviewed "unless something breaks." There is no SIEM (IT Manager interview). 30 days is below the 90-day minimum in CIS Controls 8.10. Domain controller logs from the September 8 attack would have rolled over by early October, before this assessment.

**Criteria.** Security logs are kept long enough and reviewed regularly (NIST CSF RS.DE.AE.02; NIST 800-53 AU-6, AU-11; NIST 800-171 3.3.1, 3.3.5; SOC 2 CC7.2; ISO 27001 A.8.15, A.8.16; CIS 8.2, 8.10, 8.11).

**Cause.** Windows was left on its default setting, which keeps about 30 days of logs. There's no SIEM to collect and watch logs, and no one is assigned to review them. The IT Manager said, "Nobody reviews them unless something breaks. We don't have a SIEM" (IT Manager interview).

**Effect.** Attacks go unnoticed. In September, the attacker had access for 8 days, and it was a customer's phone call, not a log alert, that ended it. Domain controller logs from the September attack had already been deleted by early October, so that evidence is gone. NIST 800-171 3.3.1 requires keeping logs long enough to investigate, and DFARS requires keeping incident evidence for 90 days after reporting. Tidewell can't meet either.

**Recommendation.**
1. This week: increase log retention to at least 90 days (CIS 8.10).
2. Send domain controller and Microsoft 365 logs to a SIEM (such as Splunk) that alerts on warning signs, like sign-ins from other countries, many failed logins, new inbox rules, and admin account changes.
3. Name an owner who reviews alerts every business day.
4. When an incident happens, save all related logs for at least 90 days, as DFARS requires (add this to the incident response plan, F-12).

> **Lesson learned:** Logs that aren't kept can't help an investigation. The September attack was ended by a customer's phone call, not an alert, and the evidence was deleted after 30 days.

---

## F-15: Vendors with access to sensitive data are not reviewed for security before or during the contract

| Field | Detail |
| --- | --- |
| Control | TW-15 |
| Frameworks | NIST CSF GV.SC-07; NIST 800-53 SA-9, SR-6; SOC 2 CC9.2; ISO 27001 A.5.19, A.5.20, A.5.22; CIS 15.1, 15.4, 15.5 |
| Risk rating | High (Likelihood 3 × Impact 5 = 15) — see R-15 |
| Status | Not met |

**Condition.** 3 of 6 vendors have never had a security review: Bayside (Domain Admin and Global Admin access), PayNest (employee SSNs and bank accounts), and Dropbox (personal accounts with no contract or IT approval). The other 3 were last reviewed in 2021–2024, so none in the past year. RouteLine handles defense shipment data, and its SOC 2 report expired in 2024 (vendor list). The CFO said vendors are chosen on price and references, and "We don't ask vendors security questions" (CFO interview).

**Criteria.** Vendors with access to sensitive data are reviewed for security before and during the contract (NIST CSF GV.SC-07; NIST 800-53 SA-9, SR-6; SOC 2 CC9.2; ISO 27001 A.5.19, A.5.20, A.5.22; CIS 15.1, 15.4, 15.5). 

**Cause.** There is no security review policy, procedure, or process for picking, vetting, or managing access for vendors. The CFO said vendors are chosen on price and references, and "We don't ask vendors security questions" (CFO interview). Decisions are made based on cost rather than IT approval.

**Effect.** A vendor's breach becomes Tidewell's breach. Bayside has Domain Admin and Global Admin access, so if Bayside is compromised, an attacker would effectively control Tidewell's network. PayNest holds every employee's SSN and bank account, and under Florida law, Tidewell would still have to notify employees if PayNest is breached. DFARS 7012 must be passed down to any vendor that handles CUI, and no one has checked whether Bayside or RouteLine can meet it, which puts the Northstar contract at risk.

**Recommendation.**
1. This month: review the two highest-risk vendors first, Bayside and PayNest. Send a security questionnaire and request a current SOC 2 report from each.
2. Rank all vendors by risk (what data they can see and what they can access). Review critical vendors every year and others less often.
3. Work with legal and procurement to add security terms to contracts: how fast a vendor must report an incident, a right to audit, and DFARS 7012 requirements for any vendor that touches CUI.
4. Require a security review and IT approval before any new vendor is hired.
5. Replace personal Dropbox with an approved service (see F-09).

> **Lesson learned:** Rank vendors by what they can access, not by what they cost. The two vendors with the most access, Bayside and PayNest, were the ones never reviewed.

---

## F-16: Not all security policies have an owner, approval, or annual review  

| Field | Detail |
| --- | --- |
| Control | TW-16 |
| Frameworks | NIST CSF GV.PO-02; NIST 800-53 PL-1; SOC 2 CC5.3; ISO 27001 A.5.1 |
| Risk rating | High (Likelihood 5 × Impact 3 = 15) — see R-16 |
| Status | Not met |

**Condition.** None of Tidewell's 3 security policies has ever been reviewed. The password policy (2016) and incident response plan (2019) were both written by R. Sutter, a former IT Manager who left in 2019, and neither has a recorded approval. The acceptable use policy (2021) was approved by the CEO but never reviewed since (all three policies). The CFO said policies have no owner ("Nobody, really") and have "never been formally approved or reviewed." The AUP record shows one was approved (CFO interview).

**Criteria.** Security policies have an owner, are approved, and are reviewed every year (NIST CSF GV.PO-02; NIST 800-53 PL-1; SOC 2 CC5.3; ISO 27001 A.5.1). 

**Cause.** When the former IT Manager left in 2019, no one took over his policies, and until now no one at Tidewell was responsible for security policy. Asked who owns the policies, the CFO said, "Nobody, really" (CFO interview).

**Effect.** Policies without owners fall out of date and stop being followed. The 2016 password policy follows guidance NIST has since replaced (F-01). The 2019 incident response plan didn't help during the September attack (F-12). The acceptable use policy bans personal Dropbox, but staff use it anyway (F-09). Northstar and any SOC 2 auditor will expect current, approved policies, and Tidewell can't show them.

**Recommendation.**
1. This month: assign an owner to each policy, such as the IT Manager for password and incident response, and HR for acceptable use.
2. Update all 3 policies and have the CEO or CFO approve them, with the approval date and next review date on each.
3. Write the new policies these findings call for: backups (F-10), access reviews (F-05), vendor reviews (F-15), and data classification (F-22).
4. Review every policy once a year, tracked on a calendar by the GRC Analyst.

> **Lesson learned:** Many findings in this report trace back to one cause: nobody owns security. Naming an owner with a review schedule fixes the root, not just the symptoms.

---

## F-17: There is no System Security Plan (SSP) that describes the systems that handle CUI and how each requirement is met

| Field | Detail |
| --- | --- |
| Control | TW-17 |
| Frameworks | NIST CSF GV.OC-03; NIST 800-53 PL-2; NIST 800-171 3.12.4 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-17 |
| Status | Not met |

**Condition.** No System Security Plan exists. When asked about one, the Government Programs Manager said "A what?" and that she forwarded Northstar's request to Kevin (Government Programs interview). Kevin's interview doesn't mention an SSP. Northstar requires an SSP, POA&M, SPRS score, and a named cybersecurity contact by February 1, 2027 (Northstar letter). Without an SSP, Tidewell can't produce an SPRS score.

**Criteria.** A System Security Plan (SSP) describes the systems that handle CUI and how each requirement is met (NIST CSF GV.OC-03; NIST 800-53 PL-2; NIST 800-171 3.12.4). 

**Cause.** No one took ownership of Northstar's request. The Government Programs Manager forwarded it to the IT Manager, and his interview doesn't mention it (Government Programs and IT Manager interviews). Until now, no one at Tidewell was responsible for contract security requirements like DFARS and CMMC.

**Effect.** Northstar needs an SSP, a POA&M, an SPRS score from a CMMC Level 2 self-assessment, and a named cybersecurity contact by February 1, 2027 (Northstar letter). An SPRS score is calculated from the SSP, so without one, Tidewell can't meet any of these requests. Missing them puts the Northstar contract at risk, and that contract is about 30% of Tidewell's revenue.

**Recommendation.**
1. This week: name the cybersecurity contact for the Northstar subcontract, and confirm to Northstar that the work is underway.
2. By January 15, 2027: the GRC Analyst and IT Manager complete the SSP and POA&M, then calculate the SPRS score (drafts: rmf/system-security-plan.md and poam.csv).
3. Have leadership approve the SSP, enter the score in SPRS, and send everything to Northstar before February 1.
4. Make one person responsible for tracking every customer security requirement and its deadline, and review them every quarter.

> **Lesson learned:** The SSP comes first. The SPRS score is calculated from it, so a missing SSP blocks every request in the Northstar letter.

---

## F-18: Known security gaps are not tracked in a Plan of Action and Milestones (POA&M) or risk register

| Field | Detail |
| --- | --- |
| Control | TW-18 |
| Frameworks | NIST CSF ID.RA-06, NIST 800-53 CA-5; NIST 800-171 3.12.2; SOC 2 CC4.2; ISO 27001 Clause 6.1.3, 10.2; CIS 7.2 |
| Risk rating | High (Likelihood 5 × Impact 3 = 15) — see R-18 |
| Status | Not met |

**Condition.** Tidewell has no POA&M or risk register. The Government Programs Manager said there's no list of open security gaps for the Northstar contract (Government Programs interview). The CFO confirmed there's no risk register or list of known risks, and said "That's part of why we hired you" (CFO interview). Northstar requires a POA&M by February 1, 2027 (Northstar letter).

**Criteria.** Known security gaps are tracked in a Plan of Action and Milestones (POA&M) or risk register (NIST CSF ID.RA-06, NIST 800-53 CA-5; NIST 800-171 3.12.2; SOC 2 CC4.2; ISO 27001 Clause 6.1.3, 10.2; CIS 7.2 ). 

**Cause.** No one was responsible for tracking known risks, so they were never written down. Known problems lived in people's heads. The CFO said a risk register is "part of why we hired you" (CFO interview).

**Effect.** Problems that everyone knows about don't get fixed, because nothing gives them an owner or a deadline. The IT Manager has been "meaning to move the files off" FS01 for two years (F-06), and admin access was "never really" cleaned up (F-04). Without a ranked list of risks, leadership can't decide "what gives us the most protection for the money," as the CFO asked. NIST 800-171 3.12.2 requires plans to fix known gaps, and Northstar expects a POA&M by February 1, 2027.

**Recommendation.**
1. By January 15, 2027: the GRC Analyst builds the risk register and POA&M from the 22 findings in this report, with an owner, steps, due date, and status for each.
2. The GRC Analyst updates the POA&M every month, and leadership reviews it every quarter.
3. Send the POA&M to Northstar with the SSP before February 1 (see F-17).
4. Add every new risk found (from audits, incidents, or vendor reviews) to the register as it comes up.

> **Lesson learned:** Writing a problem down with an owner and a due date is what gets it fixed. Problems that live in people's heads stay open for years.

---

## F-19: The inventory doesn't show where CUI is stored.

| Field | Detail |
| --- | --- |
| Control | TW-19 |
| Frameworks | NIST CSF ID.AM-01, ID.AM-07, NIST 800-53 CM-8; NIST 800-171 3.4.1; SOC 2 CC6.1; ISO 27001 A.5.9; CIS 1.1, 3.2 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-19 |
| Status | Not met |

**Condition.** The server inventory marks which servers hold CUI: FS01, APP01, SQL01, and BACKUP01. The laptop inventory has no CUI column, and when asked which laptops have CUI, Tom Alvarez said "Not exactly. Anyone in Operations or Government Programs might" (Government Programs interview). CUI also sits in places neither inventory tracks: personal Dropbox accounts, which aren't approved (see F-09), and email inboxes, like Dana's, which hold manifests (AP Clerk interview). Only servers are tracked, so Tidewell can't say which laptops hold CUI or make sure they're protected.

**Criteria.** An accurate inventory shows every device and where CUI is stored (NIST CSF ID.AM-01, ID.AM-07, NIST 800-53 CM-8; NIST 800-171 3.4.1; SOC 2 CC6.1; ISO 27001 A.5.9; CIS 1.1, 3.2 )

**Cause.** There's no rule about where CUI is allowed to be stored, so staff keep copies wherever it is convenient: laptops, personal Dropbox, and email. There's no way to label data as CUI (see F-22), and no one is responsible for tracking where it goes.

**Effect.** Tidewell can't protect what it doesn't know it has. It can't make sure every laptop holding CUI is encrypted (F-08). It can't write an accurate SSP, which must list every place CUI is stored (F-17). If a laptop is lost, Tidewell can't tell whether it's a reportable CUI incident (F-13).

**Recommendation.**
1. This month: set a rule that CUI may only be stored in approved places: the GovPrograms folder and the new approved file-sharing service (see F-09). Ban copies on laptops unless a laptop is approved and encrypted.
2. Add a "holds CUI" column to the laptop inventory, and check Operations and Government Programs laptops to fill it in.
3. Move CUI out of personal Dropbox and email into the approved places (see F-09, F-13).
4. Review the inventory every quarter, and use it to keep the SSP's list of CUI locations current (see F-17).

> **Lesson learned:** You can't protect what you don't know you have. Finding where CUI lives comes before encrypting it, restricting it, or deciding whether a loss must be reported.

---

## F-20: One person can change a vendor's bank account and pay that vendor alone.

| Field | Detail |
| --- | --- |
| Control | TW-24 |
| Frameworks | NIST CSF PR.AA-05; NIST 800-53 AC-5; NIST 800-171 3.1.4; SOC 2 CC5.1; ISO 27001 A.5.3 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-20 |
| Status | Not met |

**Condition.** One person can change a vendor's bank account and pay that vendor with no one else checking. Dana can create vendors, change bank details, and enter, approve, and release payments up to $10,000 on her own. kdoyle and the shared bayside_support account can do all of it with no limit (LedgerPoint access list). Dana said bank changes are accepted by email with no callback, and her LedgerPoint password is the same as her email password, with no MFA (AP Clerk interview). On Oct 14, SecureShred's bank account was changed after an email from billing@secureshred-tampa.example, but the contract lists billing@secureshredtampa.example. The change wasn't verified by phone, and Dana both entered and approved it. The next payment, $2,180, is due Nov 14 (vendor bank change log, vendor list).

**Criteria.** No single person can both change vendor bank details and approve or release payments (separation of duties), and bank changes are verified by calling a known phone number (NIST CSF PR.AA-05; NIST 800-53 AC-5; NIST 800-171 3.1.4; SOC 2 CC5.1; ISO 27001 A.5.3)

**Cause.** Dana's LedgerPoint role was set up to do every step, so she can approve and release her own payments up to $10,000. Nothing requires a phone callback for bank changes. Dana said, "If it's a big vendor, I sometimes call them, but there's no rule that says I have to" (AP Clerk interview). No one reviews LedgerPoint access (see F-05).

**Effect.** Anyone who gets into one of these accounts can change where a vendor's money goes and send the payment, with no one else checking. Dana's account has no MFA and shares her email password, which was already stolen once in September (see F-02). The SecureShred change shows the risk may be happening now: it came from a look-alike email domain, wasn't verified, and was entered and approved by the same person. If it's fraud, the $2,180 payment due Nov 14 goes to an attacker, the same kind of fake-email fraud that cost Tidewell $48,500 in September.

**Recommendation.**
1. Today: hold the Nov 14 SecureShred payment. Call SecureShred at the phone number on the contract to confirm whether the bank change is real. If it isn't, reverse it and treat it as an incident (see F-12).
2. This month: split duties in LedgerPoint. The person who changes vendor bank details can't also approve or release payments, and every payment needs a second approver.
3. Require a phone callback, using a number already on file, for every vendor bank change.
4. Remove the shared bayside_support account and kdoyle's payment rights.
5. Turn on MFA for all LedgerPoint users, with no shared passwords (see F-02).

> **Lesson learned:** Some findings can't wait for the report. A suspicious payment about to go out gets escalated the same day. Separation of duties means fraud would need two people, not one.

---

## F-21: Access to CUI folders is not limited to the people whose jobs need it

| Field | Detail |
| --- | --- |
| Control | TW-25 |
| Frameworks | NIST CSF PR.AA-05; NIST 800-53 AC-3, AC-6; NIST 800-171 3.1.1, 3.1.2, 3.1.5; SOC 2 CC6.3; ISO 27001 A.5.15, A.8.3; CIS 3.3, 6.8 |
| Risk rating | High (Likelihood 5 × Impact 4 = 20) — see R-21 |
| Status | Not met |

**Condition.** Far more people can open the CUI folder than need to. Only the 5 current Government Programs employees, and possibly some Operations staff, need it. Instead, Everyone (all 77 accounts) has Read access, including the 4 terminated users who are still enabled. Sales-Team (14), Operations-All (27), GovPrograms-Staff (6), and tempuser (a dormant shared account) have Modify access. Domain Admins and msp_tech (Bayside) have Full Control. GovPrograms-Staff has 6 members, but only 5 current employees (GovPrograms share permissions, AD export, HR terminations list).

**Criteria.** Access to CUI folders is limited to the people whose jobs need it (least privilege) (NIST CSF PR.AA-05; NIST 800-53 AC-3, AC-6; NIST 800-171 3.1.1, 3.1.2, 3.1.5; SOC 2 CC6.3; ISO 27001 A.5.15, A.8.3; CIS 3.3, 6.8)

**Cause.** Access was added over the years and never taken away. Sales-Team was added in 2022 and Operations-All in 2024 (GovPrograms share permissions). "Everyone" has been inherited from the parent folder since 2017, a default no one changed. No one reviews who has access. The IT Manager said, "We haven't done a formal review. Maybe 2023? There's no schedule for it" (IT Manager interview).

**Effect.** Any stolen password can open CUI. In September, one stolen password gave an attacker Dana's email (see F-02). Under these permissions, a stolen password from any of the 77 accounts, including the 4 terminated accounts still enabled (see F-03), could read the CUI manifests. More than 40 people can change or delete them, by mistake or on purpose. This fails the basic NIST 800-171 requirement Northstar will check: only authorized users get access to CUI (3.1.1).

**Recommendation.**
1. Today: remove "Everyone" and the tempuser account from the GovPrograms folder.
2. This week: remove Sales-Team and Operations-All. Give access only to the 5 Government Programs employees and any named Operations staff that the Government Programs Manager approves. Find out who the 6th GovPrograms-Staff member is, and remove them if they don't need access.
3. Limit Full Control to named IT admins, and give msp_tech access only when Bayside needs it for a ticket (see F-15).
4. The Government Programs Manager reviews this folder's access every quarter, as part of the access reviews in F-05.

> **Lesson learned:** One gap makes another worse. Open folder permissions, plus former employees' accounts that were never turned off, give a stolen password more ways to reach CUI.

---

## F-22: Information is not classified, and systems that hold CUI are not identified or given a security category

| Field | Detail |
| --- | --- |
| Control | TW-26 |
| Frameworks | NIST CSF ID.AM-05; NIST 800-53 RA-2; SOC 2 C1.1; ISO 27001 A.5.12; CIS 3.7 |
| Risk rating | High (Likelihood 5 × Impact 3 = 15) — see R-22 |
| Status | Not met |

**Condition.** Tidewell has no way to classify its own data, and no security category for its CUI systems. The only labels come from Northstar, whose manifests arrive "stamped CUI at the top" (Government Programs interview). None of Tidewell's 3 policies sets labels like Confidential, Internal, or Public (password policy, IR plan, AUP). No FIPS 199 categorization exists for the systems that hold CUI.

**Criteria.** Information is classified, and systems that hold CUI are identified and given a security category (NIST CSF ID.AM-05; NIST 800-53 RA-2; SOC 2 C1.1; ISO 27001 A.5.12; CIS 3.7)

**Cause.** Before the Northstar contract, Tidewell had no data that seemed to need labels, and no one is responsible for security policy. When CUI started arriving, the policies were never updated to say how to handle it (see F-16).

**Effect.** Staff can't tell which data needs protecting, so sensitive data gets handled like everyday files. CUI has already ended up in personal Dropbox accounts (F-09) and in email inboxes (F-13), and no one knows which laptops hold it (F-19). Without a security category for each system that holds CUI, Tidewell can't choose the right level of protection or write its SSP (F-17).

**Recommendation.**
1. This month: write a one-page data classification policy with 4 labels (CUI, Confidential, Internal, Public) and a short handling rule for each: where it can be stored, who can see it, and how it can be shared.
2. Complete a FIPS 199 categorization for each system that holds CUI (see 03-my-work/rmf/fips199-categorization.md).
3. Add the classification rules to the annual security training (see F-10).
4. Review the policy and the system categories every year, or when a new contract brings in new kinds of data.

> **Lesson learned:** A label someone else puts on your data isn't a classification scheme. If staff can't tell which data is sensitive, they can't handle it correctly.

---

## Controls that are working

| Control | Evidence |
| --- | --- |
| TW-20 EDR | 48 of 48 laptops have the EDR agent installed, and servers were confirmed in the EDR console |
| TW-21 Background checks | 5 of 5 sampled files had completed checks. Watch item: hires before 2018 may not be covered |
| TW-22 Physical security | Badges, locked front door, and a visitor log, confirmed by observation. Open question: server closet access |
| TW-23 Firewall reviews | September 2026 quarterly review report received, within 90 days |

---
