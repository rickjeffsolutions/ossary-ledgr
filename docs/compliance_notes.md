# OssaryLedgr — FDA 21 CFR Part 1271 Compliance Notes

**Status:** draft / do not distribute until Priya reviews
**Last updated:** 2026-06-18 (me, 1:47am, third coffee)
**Ticket:** CR-0881 / audit prep sprint

---

## Why This Document Exists

Because Marcus sent me a slack at 11pm on a Wednesday asking "do we have anything written down about 1271" and the answer was no, we had nothing written down, we had a notion page with three bullet points and a broken link to the eCFR. So here we are.

This is a plain-English summary of what 21 CFR Part 1271 requires of us as a software platform used by Human Tissue Establishments (HTEs). It is not legal advice. I am not a lawyer. Run everything past whoever we're using for regulatory counsel before the audit. I think it's still Feldman & Associates but check with Priya.

---

## What Is 21 CFR Part 1271

Federal regulation governing Human Cells, Tissues, and Cellular and Tissue-Based Products (HCT/Ps). Went into effect 2005. FDA enforces it. The regulation covers the entire lifecycle of human tissue: recovery → processing → storage → distribution → implantation.

Bone banks fall squarely under this. Cortical bone, cancellous bone, demineralized bone matrix — all covered. This is not a gray area.

The three big obligations that matter for us:

1. **Donor eligibility determination** — documented, traceable, must be retained
2. **Good Tissue Practice (GTP)** — §1271.200 through §1271.440, basically the full chain-of-custody requirements
3. **Adverse reaction / recall reporting** — §1271.350, deadlines are tight and non-negotiable

---

## What OssaryLedgr Is (For Audit Purposes)

We are a **records management and chain-of-custody tracking system**. We are not an HCT/P establishment ourselves. We are software used *by* establishments.

This distinction matters. The establishments are the regulated entities. We are a tool they use to *demonstrate compliance*. BUT — and this is the part that keeps me up at night more than the coffee — if our software produces inaccurate records, or loses data, or has an audit trail gap, we become their problem during an FDA inspection. And then they become our problem in a very different way.

So we need to treat our audit trail as if *we* are the regulated entity. Act like a 483 observation could land in our lap tomorrow.

---

## Key Requirements We Touch

### §1271.55 — Donor Eligibility

Each donor record must be traceable to:
- The recovery organization
- The date and location of recovery
- The screening and testing results
- The person who made the eligibility determination

OssaryLedgr stores all of this in the `donor_case` schema. The `eligibility_determination` field is required and non-nullable as of schema version 4.2.0. If you're reading this and it's nullable somewhere, that is a bug, please file it, ticket prefix is BONE-.

### §1271.265 — Tracking

This is our core feature. Every allograft unit must be traceable from donor to recipient (or disposal). The regulation calls this "tracking" — forward (donor → consignee) and backward (consignee → donor).

The 10-year retention requirement lives here. **Ten years.** Not "until the client cancels their subscription." We have an obligation to make sure they understand this at onboarding. TODO: add explicit language to the MSA, blocked since April, ask legal.

### §1271.290 — Records

Records must be:
- Legible and accurate (duh, but it's written down)
- Indelible or stored in a way that prevents alteration without detection — **this is why our edit history is append-only, do not let anyone "optimize" this away**
- Retained for 10 years from date of distribution, or 10 years after expiration, whichever is later

The "prevents alteration without detection" part is what justifies our immutable audit log. If anyone asks why we don't just do soft deletes with a `modified_at` column like normal people, point them here.

### §1271.350 — Adverse Reaction Reporting

This is the one with teeth.

- **7-day reporting** for unexpected serious adverse reactions that may be related to the HCT/P
- **15-day reporting** for other adverse reactions

Our platform surfaces an alert workflow for this but we do NOT submit the MedWatch form ourselves — the establishment does. We just make sure they have the data in front of them in time.

Viacheslav raised a good point in the March retrospective: should we be sending reminder pings if an adverse event is logged and no report-submitted status is recorded within 5 days? Answer is yes, we should, and it's still in the backlog (BONE-441). Someone please prioritize this before the Q3 audit season starts.

---

## What We Are NOT Responsible For

Just to be completely clear for auditors who will 100% try to expand scope:

- We do not perform donor screening
- We do not process tissue
- We do not make eligibility determinations
- We do not submit adverse event reports to FDA (we facilitate, we don't submit)
- We are not an establishment registration database — establishments register directly with FDA via FURLS

If an auditor asks "so you're the system of record for donor eligibility" the answer is "we are the system of record for *what the establishment entered and attested to*." There is a difference and it matters.

---

## Data Retention Technical Notes

Relevant config for whoever is doing the infrastructure review:

- Soft-delete is disabled on `donor_case`, `allograft_unit`, `distribution_record`, `adverse_event` tables
- Archive tier kicks in at 3 years, moves to cold storage, but records remain queryable — verified this with the data team in May
- Backup retention: 10 years, stored in us-east-1 and eu-west-1, encrypted at rest (AES-256)
- We do NOT delete data when a client churns — this caused a billing argument with someone last year and the answer is still no, we legally cannot purge it

---

## Open Questions / Things I Haven't Figured Out

- Do we need to be listed as a *contract service provider* in our clients' 1271.37 registrations? I think no but I am not confident. Feldman should know.
- The new FDA guidance on electronic records and 21 CFR Part 11 — does it apply to us independently, or only through our clients? This came up in a HDA webinar in February and I wrote it down and then lost the notes. 파악해야 함.
- §1271.160(c) quality program documentation — are we supposed to help clients satisfy this or is that fully out of scope for a SaaS vendor? Genuinely unclear.
- ISBT 128 barcode compliance — we support it, but is there somewhere in 1271 that requires it explicitly or is that just industry convention? I keep forgetting to look this up. #BONE-512

---

## For The Auditor Reading This

Hello. Yes, this document was written by a person. Yes, the system has a full immutable audit log. Yes, we have SOC 2 Type II (cert is in the shared drive under /legal/certifications, last renewed March 2026). Yes, you can have a read-only export of whatever chain-of-custody records you need — talk to your account manager.

Please do not ask me to explain the database schema at 4pm on a Friday. I will explain the database schema at any other time.

---

*— Rennick*
*if something here is wrong please tell me before the auditors do*