# CHANGELOG

All notable changes to OssaryLedgr will be documented here.

---

## [2.4.1] - 2026-05-30

- Hotfix for chain-of-custody timestamp drift when a tissue transfer spans midnight UTC — auditors were seeing gaps in the provenance log that looked worse than they were (#1337)
- Fixed the cross-institution clearing queue getting stuck when two facilities submitted a competing exchange request for the same allograft unit within the same 400ms window. Rare but bad.
- Minor fixes

---

## [2.4.0] - 2026-04-11

- Overhauled the donor provenance tracker to store AATB accreditation metadata alongside each unit record, so the full traceability chain is actually exportable in the format FDA inspectors want to see (#892)
- Real-time exchange clearing now supports partial lot fulfillment — if a receiving facility requests 6 femoral heads and the sending bank only has 4 available, the system will clear what it can and hold the remainder as a pending requisition instead of rejecting the whole request
- Rewrote the freezer zone assignment logic; it was doing way too many round-trips to the DB on large inventories (#441)
- Performance improvements

---

## [2.3.2] - 2026-01-08

- Patched a 21 CFR Part 1271.290 compliance edge case where quarantine hold records weren't being written atomically — if the app crashed mid-write the unit could appear available for release, which is obviously not acceptable
- The Post-it import wizard (yes, the one that scans handwritten binder notes via OCR) now handles crossed-out entries more gracefully instead of treating them as valid lot numbers

---

## [2.2.0] - 2025-08-19

- First pass at multi-network hospital federation support — institutions can now be grouped into a clearing consortium with shared tissue visibility and internal transfer pricing rules, while keeping donor records siloed per facility (#774)
- Added expiration forecasting dashboard; shows projected waste by tissue type based on current turnover rates so coordinators can prioritize outbound offers before units age out
- Standardized all internal audit log entries to use ISO 8601 with explicit timezone offsets after running into problems with a facility in the Mountain timezone that shall remain nameless
- Minor fixes