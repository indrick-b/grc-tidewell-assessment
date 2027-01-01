# FIPS 199 Security Categorization — Tidewell CUI Environment

> Practice document. Complete each blank section.

## What this is
FIPS 199 asks three questions about a system's information. For each one, the answer is **Low**, **Moderate**, or **High**:

| Security objective | The question | Low means… | Moderate means… | High means… |
| --- | --- | --- | --- | --- |
| **Confidentiality** | How bad if the wrong people **see** it? | Limited harm | Serious harm | Severe or catastrophic harm |
| **Integrity** | How bad if someone **changes** it? | Limited | Serious | Severe or catastrophic |
| **Availability** | How bad if it's **unavailable**? | Limited | Serious | Severe or catastrophic |

**NIST SP 800-60** is the helper book. It lists common types of government information and suggests a starting level for each one. Volume II lists the types.

## Step 1: List the information types
*Find each information type in NIST SP 800-60 Vol. II and write its ID and suggested levels. Then decide whether Tidewell's situation changes the level, and explain why.*

| # | Information at Tidewell | Closest 800-60 information type (ID + name) | Suggested C / I / A | Your C / I / A | Why you changed it (or didn't) |
| --- | --- | --- | --- | --- | --- |
| 1 | Northstar shipping manifests marked CUI (item lists, quantities, pickup/delivery points, dates) | C.3.4.3 Logistics Management Information Type | {(confidentiality, Low), (integrity, Low), (availability, Low)} | {(confidentiality, Moderate), (integrity, Moderate), (availability, Moderate)} | C raised to Moderate: CUI Basic must be protected at no less than Moderate confidentiality (32 CFR 2002.14), and the manifests show where and when military equipment moves. I raised to Moderate: a changed quantity, address, or date could send military equipment to the wrong place. A raised to Moderate: if manifests are unavailable, defense shipments are delayed, which is serious harm to the Northstar contract. |
| 2 | Customer invoices and payment records | C.3.2.5 Payments Information Type | {(confidentiality, Low), (integrity, Moderate), (availability, Low)} | {(confidentiality, Low), (integrity, Moderate), (availability, Low)} | C stays Low: invoices aren't secret. I stays Moderate: a changed payment destination caused a $48,500 loss in September. A stays Low: a short delay in billing doesn't cause serious harm. |
| 3 | Employee records (SSNs, bank accounts, via PayNest) | C.3.3.4 Compensation Management Information Type | {(confidentiality, Low), (integrity, Low), (availability, Low)} | {(confidentiality, Moderate), (integrity, Moderate), (availability, Low)} | C raised to Moderate: SSNs and bank account numbers are covered by Florida's breach law, so a leak would require notifying every employee. I raised to Moderate: a changed bank account in payroll sends a paycheck to a thief. A stays Low: a short payroll system delay doesn't cause serious harm. |
| 4 | Shipment schedules in the dispatch app (APP01/SQL01, RouteLine) | C.3.4.3 Logistics Management Information Type | {(confidentiality, Low), (integrity, Low), (availability, Low)} | {(confidentiality, Moderate), (integrity, Low), (availability, Low)} | C raised to Moderate: schedules for Northstar shipments show when and where military equipment moves. I stays Low: a wrong schedule would be noticed quickly at pickup. A raised to Moderate: if dispatch is down for a day, Operations stops for every customer, including Northstar. |

## Step 2: Apply the "high-water mark"
The system's category is the **highest** level in each column. If one information type is Moderate for confidentiality and the rest are Low, confidentiality is Moderate for the whole system.

**Security category:**

`SC Tidewell CUI Environment = {(confidentiality, Moderate), (integrity, Moderate), (availability, Moderate)}`

**Overall impact level:** ____ *(the highest of the three)*

## Step 3: What this means
NIST SP 800-171, which Northstar's contract requires, is based on the 800-53 Moderate baseline, adjusted for companies like Tidewell. So the Moderate category confirms that Tidewell needs the full set of 110 NIST 800-171 requirements in its CUI environment, not a lighter version, and it explains why the gaps in this assessment matter.

## Step 4: Approval
| Role | Name | Date |
| --- | --- | --- |
| Prepared by (GRC Analyst) | Indrick Bodkin | 2026-11-20 |
| Reviewed by (System Owner) | Shauna Owens, Government Programs Manager | |
| Approved by (Authorizing Official equivalent) | Marcus Hale, CEO | |

