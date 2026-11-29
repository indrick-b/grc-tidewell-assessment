# Which Rules Actually Apply to Tidewell?

> Practice worksheet. Fill in the last two columns yourself using the evidence. Some of these apply, and some don't. Knowing which ones **don't** apply is part of the job, because it stops a company from spending money on the wrong thing.

A **framework** is a list of good practices a company chooses to follow (or a customer asks for). A **regulation** or **contract clause** is something the company *must* follow, with penalties. Mark which is which.

| Rule | Type | What it requires (short) | Applies to Tidewell? | Why? (point to evidence) |
| --- | --- | --- | --- | --- |
| DFARS 252.204-7012 | Contract clause (federal) | Protect CUI with NIST SP 800-171; report cyber incidents to DoD within 72 hours; flow the clause down to subcontractors that handle CUI | Yes | It's in the Northstar subcontract and Tidewell handles CUI. |
| CMMC Level 2 (32 CFR Part 170; DFARS 252.204-7021) | Contract requirement (federal) | Prove NIST SP 800-171 is in place, by self-assessment or by an outside assessor (C3PAO). Phase 2 began **November 10, 2026**: new contracts can now require a C3PAO certification | Yes | It's in the contract (SPRS self-assessment now). Phase 2 began Nov 10, 2026, so new or renewed contracts may require a C3PAO certification |
| NIST SP 800-171 Rev. 2 | Framework required by contract | 110 security requirements for CUI | Yes | Required by DFARS 7012 |
| Florida Information Protection Act (Fla. Stat. § 501.171) | State law | Take reasonable steps to protect Floridians' personal information. If it's breached, notify the people affected within 30 days, and notify the Attorney General's office if 500 or more Floridians are affected | Yes | Tidewell holds Florida employees' SSNs and bank info (through PayNest, its third-party agent). Whether the September incident triggered notice depends on whether personal information was in Dana's mailbox. Flag for legal review |
| SOC 2 | Attestation a customer asked for (not a law) | An independent CPA report on security controls | It is not a law, but the customer requires it | Brightwater wants it within 12 months |
| PCI DSS v4.0.1 | Industry contract rule | Protect credit card data | No | No card payments since 2020 (Dana). I confirmed no old card data is stored. |
| HIPAA | Federal law | Protect health information held by health plans, health care providers, and their business associates | No | Not a health plan, provider, or business associate. |
| GDPR | EU law | Protect personal data of people in the EU | No | No evidence of EU customers or EU personal data. |
| SOX (Sarbanes-Oxley) | Federal law | Internal controls over financial reporting for public companies | No | Private company. But the SOX idea of separation of duties is exactly what's missing in LedgerPoint. |
| Cyber insurance policy terms | Contract | Controls listed in the Harborline renewal letter | Yes (contract) | 8 controls; a false attestation can void coverage. |

**Interview tip:** When asked "What frameworks do you know?", don't just list them. Say what each one is *for*, then give one example of when it does **not** apply. That shows judgment, not memorization.

> Legal summaries here are simplified for study. Real applicability decisions belong to legal counsel.
