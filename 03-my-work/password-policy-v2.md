# Tidewell Logistics — Password and Authentication Policy (DRAFT v2.0)

| Field | Value |
| --- | --- |
| Policy number | IT-004 |
| Version | 2.0 (draft) |
| Policy owner | Kevin Doyle, IT Manager |
| Approved by | Priya Natarajan, CFO |
| Effective date | On approval |
| Next review | 2027-12-15 |
| Replaces | IT-004 v1.0 (March 1, 2016) |

## 1. Purpose
This policy sets how Tidewell protects the passwords and logins that give access to its systems and data, including CUI and employee personal data. It replaces the 2016 policy with rules that follow NIST SP 800-63B-4.
  
## 2. Scope
This policy applies to:
- People: all employees, contractors, temporary workers, and vendors with access to Tidewell systems (such as Bayside IT)
- Accounts: personal user accounts, admin accounts, shared accounts, and service accounts
- Systems: Microsoft 365 email, the VPN, LedgerPoint, PayNest, and every system that holds CUI

## 3. Password requirements
1. Passwords must be at least 15 characters.
2. Systems must allow passwords of at least 64 characters, including spaces.
3. Passwords are not required to include symbols, numbers, or capital letters.
4. Every new password is checked against a list of common, expected, and known-stolen passwords. A password on the list is rejected.
5. Passwords are not changed on a schedule. A password must be changed right away if there is evidence it was stolen or shared.
6. Employees use the company password manager to store passwords. Passwords must not be written where others can see them.

## 4. Multi-factor authentication (MFA)
1. All users must use MFA to sign in to Microsoft 365 (email), the VPN, LedgerPoint, and PayNest.
2. All admin accounts must use MFA, with no exceptions. This includes the shared admin account and vendor accounts such as Bayside's.
3. Vendors get named accounts with MFA. Shared vendor logins are not allowed.
4. Rollout order: admin accounts first, then Finance, Government Programs, and Operations, then all other users (see POAM-02).

## 5. Admin, shared, and service accounts
- Every service and shared account has a named owner and a long, random password kept in the company password vault. Its password is changed when anyone who knew it leaves, or if there is evidence it was stolen. Admins use a separate named admin account, not their daily account.

## 6. Account lockout
- Accounts lock after 10 failed attempts in a row. To unlock an account, the help desk confirms the person's identity first, for example with a call back to the number on file.

## 7. Exceptions
1. Exceptions are requested through an IT ticket that states the reason, the risk, the extra protection used in the meantime, and an end date.
2. The IT Manager reviews the request, and the CFO approves or denies it. No one approves their own exception.
3. Exceptions last up to 90 days, then expire unless approved again. Each one is recorded in the risk register.

## 8. Compliance mapping
| Requirement | Framework reference |
| --- | --- |
| Section 3: 15-character minimum, 64-character maximum, blocklist check, no composition rules, change only on evidence of compromise | NIST SP 800-63B-4 §3.1.1.2 |
| Sections 3 and 4: password rules and MFA for all users and admin accounts | NIST SP 800-53 IA-5(1), IA-2(1), IA-2(2) |
| Sections 4 and 5: MFA, and no reuse of shared or stolen passwords | NIST SP 800-171 3.5.3, 3.5.7, 3.5.8 |
| Sections 2 to 6: who must log in, and how | SOC 2 CC6.1 |

## 9. Enforcement
1. Employees who don't follow this policy may face disciplinary action.
2. Vendors and contractors who don't follow it may lose access, and it may be treated as a breach of their contract.
3. Users get reminders before a deadline. After the deadline, accounts that don't meet this policy (for example, no MFA) are blocked from signing in until they do.
4. IT checks compliance each month (MFA report, password settings) and reports gaps to the policy owner.

## 10. Revision history
| Version | Date | Author | Change |
| --- | --- | --- | --- |
| 1.0 | 2016-03-01 | R. Sutter | Original policy |
| 2.0 | 2026-11-30 | Indrick Bodkin | Rewritten to follow NIST SP 800-63B-4 |
