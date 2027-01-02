# System Security Plan (SSP) — Tidewell CUI Environment

| Field | Value |
| --- | --- |
| System name | Tidewell CUI Environment |
| Contract | Northstar Defense Services Subcontract NDS-2024-117 (DFARS 252.204-7012) |
| Security category | Moderate (C: Moderate, I: Moderate, A: Moderate) |
| SSP version | 0.1 (draft) |
| Prepared by | Indrick Bodkin, GRC Analyst |
| Date | 2026-12-18 |

## 1. System description
Tidewell's CUI environment supports its work as a subcontractor to Northstar Defense Services, planning shipments of military equipment. It runs on an on-premises Active Directory domain, a file server (FS01), a backup server (BACKUP01), the dispatch application (APP01 and SQL01), Windows laptops, VPN access, and Microsoft 365, and it shares shipment data with the freight tracking service RouteLine. About 25 employees in Government Programs and Operations handle CUI, supported by two IT staff and an outside IT provider, Bayside. The environment receives, stores, and sends CUI shipping manifests, mainly by Microsoft 365 email, on FS01, and on assigned laptops.

## 2. Roles
| Role | Name | Responsibility |
| --- | --- | --- |
| System Owner | Shauna Owens, Government Programs Manager | Accountable for the Northstar work and its CUI |
| Information System Security Officer (ISSO) / security contact for Northstar | To be named by leadership (POAM-17) | Cybersecurity contact for the subcontract (Northstar letter, item 4) |
| System Administrator | Kevin Doyle, IT Manager (with Bayside IT) | Runs and maintains the servers, accounts, and laptops |
| Risk acceptance authority | Marcus Hale, CEO | Accepts remaining risk for the company |
| GRC / compliance | Indrick Bodkin, GRC Analyst | Maintains the SSP and POA&M |

## 3. Authorization boundary (what's "inside" the system)

| Component | Type | Holds/sends CUI? | Notes |
| --- | --- | --- | --- |
| FS01 (GovPrograms share) | Server | Yes | Windows Server 2012 R2, unsupported (see F-06); all 77 accounts can read it (see F-21) |
| BACKUP01 | Server | Yes | Nightly backups of FS01, SQL01, and APP01; same closet, no offsite copy (see F-10) |
| APP01 and SQL01 (dispatch app) | Servers | Yes | Shipment schedules, including Northstar shipments |
| Microsoft 365 email | Cloud service | Yes | Northstar sends manifests by email; manifests also found in inboxes outside Government Programs (see F-19) |
| Employee laptops | Endpoints | Some | Unknown which; Operations and Government Programs staff may keep CUI; 11 of 48 unencrypted (see F-08, F-19) |
| VPN | Remote access | Sends | Password-only, no MFA (see F-02) |
| RouteLine | Outside service | Yes | Freight tracking software that holds shipment data, including defense shipments; SOC 2 report expired (see F-15) |
| Personal Dropbox accounts | Outside service | Yes | Unauthorized — see F-09 |
| Active Directory | Server | No | Controls access to the systems above |
| Bayside IT (msp_tech) | Outside provider | Access | Admin access to all systems (see F-15) |

## 4. Data flow diagram
```mermaid
flowchart LR
    N[Northstar Defense] -->|email with manifest| M[Microsoft 365 email]
    M --> GP[Government Programs inboxes]
    M --> AP[Other inboxes, such as AP]
    GP --> L[Some employee laptops]
    GP --> F[FS01 GovPrograms share]
    L --> F
    L --> D[Personal Dropbox - UNAUTHORIZED, see F-09]
    F --> APP[Dispatch app APP01/SQL01]
    APP -->|shipment details| R[RouteLine freight tracking]
    F -->|nightly backup| B[BACKUP01]
    APP -->|nightly backup| B
    D -->|files shared back| N
    GP -->|email replies| N
```

Red flags in this flow: manifests reach inboxes outside Government Programs, some laptops (not all identified), and personal Dropbox accounts used to share files back to Northstar (see F-09, F-19).

## 5. Interconnections and outside services

| Vendor / system | What it does | Touches CUI? | DFARS 7012 flowed down in contract? |
| --- | --- | --- | --- |
| Bayside IT Partners | Outside IT provider with Domain Admin and M365 Global Admin | Has access | No. Bayside said it would need to review DFARS 7012 with its attorney (questionnaire, Q12) |
| RouteLine Software | Freight tracking service (cloud) | Yes: shipment data, including defense shipments | Unknown. Confirm the contract and that the service meets FedRAMP Moderate; SOC 2 expired 2024 |
| Microsoft 365 | Email and file sharing (cloud) | Yes | Unknown. Confirm Tidewell's Microsoft 365 plan meets FedRAMP Moderate for CUI |
| Personal Dropbox accounts | Staff share manifests with Northstar | Yes | No. No contract at all; unauthorized (see F-09) |

## 6. Requirement implementation statements
*For each NIST SP 800-171 requirement, say what Tidewell does **today** and whether it is Implemented, Partially implemented, or Not implemented. If it's not implemented, point to the POA&M item. Never describe a plan as if it's already done.*

| Req | Requirement (short) | Status | How Tidewell meets it today | POA&M |
| --- | --- | --- | --- | --- |
| 3.5.7 | Enforce minimum password complexity | Implemented (change planned) | Active Directory enforces policy IT-004: an 8-character minimum with upper case, lower case, number, and symbol. This meets the wording of 3.5.7, but it does not follow current NIST guidance (SP 800-63B-4), which favors length and a banned-password list over composition rules. Tidewell plans a 15-character minimum and a banned-password list (POAM-01) and will confirm with Northstar that the new approach satisfies 3.5.7. | POAM-01 |
| 3.1.1 | Limit system access to authorized users | Not implemented | | POAM-03,  POAM-21 |
| 3.1.2 | Limit users to the transactions and functions they're allowed | Not implemented | | POAM-21 |
| 3.1.4 | Separate duties of individuals | Not implemented | | POAM-04 |
| 3.1.5 | Least privilege, including for privileged accounts | Not implemented | | POAM-04 |
| 3.1.19 | Encrypt CUI on mobile devices | Partially implemented | | POAM-08 |
| 3.1.20 | Control connections to external systems | Not implemented | | POAM-09 |
| 3.2.1 / 3.2.2 | Security awareness and role-based training | Partially implemented | | POAM-11 |
| 3.3.1 | Create and keep audit logs | Partially implemented | | POAM-14 |
| 3.3.5 | Correlate and review audit logs | Not implemented | | POAM-14 |
| 3.4.1 | Baseline configurations and inventories | Partially implemented | | POAM-19, POAM-06 |
| 3.5.3 | MFA for privileged accounts and network access | Not implemented | | POAM-02 |
| 3.5.8 | Prohibit password reuse | Implemented (per policy) | | POAM-01 |
| 3.6.1 | Incident handling capability | Not implemented | | POAM-12 |
| 3.6.2 | Track, document, and report incidents | Not implemented | | POAM-13 |
| 3.6.3 | Test the incident response capability | Not implemented | | POAM-12 |
| 3.8.9 | Protect backups that contain CUI | Partially implemented | | POAM-10 |
| 3.9.2 | Protect CUI during and after personnel actions (terminations) | Not implemented | | POAM-03 |
| 3.10.1 / 3.10.4 | Physical access and visitor logs | Implemented | | None |
| 3.12.2 | Plans of action to fix deficiencies | Not implemented | | POAM-18 |
| 3.12.4 | System Security Plan | Not implemented | | POAM-17 |
| 3.13.1 | Monitor and protect the network boundary | Partially implemented | | POAM-02, POAM-14 |
| 3.13.16 | Protect CUI at rest | Not implemented | | POAM-08, POAM-09 |
| 3.14.1 | Fix system flaws on time | Partially implemented | Servers are patched monthly except FS01, which runs unsupported Windows Server 2012 R2; 9 of 48 laptops are more than 30 days behind, and 4 run unsupported Windows 10 (F-06, F-07). | POAM-06, POAM-07 |
| 3.14.2 | Malicious code protection | Implemented | EDR is installed on all 48 laptops, and servers were confirmed in the EDR console. | None |

> **Lesson from the example row:** a control can meet the *wording* of a requirement and still be weak. "Compliant" and "secure" aren't the same thing. Say both in the SSP, honestly.

*Note: NIST SP 800-171 has 110 requirements. This draft covers the ones tested in this assessment. A complete SSP would address all 110.*

## 7. Approval
| Role | Name | Signature / date |
| --- | --- | --- |
| System Owner | | |
| Risk acceptance authority | | |
