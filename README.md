# OssaryLedgr
> Chain-of-custody tracking for human bone banks because apparently Excel is still the industry standard

OssaryLedgr manages surgical bone bank inventory across hospital networks with full FDA 21 CFR Part 1271 chain-of-custody compliance. It tracks donor provenance, cross-institution tissue exchange clearing, and audit trails that don't fall apart when an FDA inspector walks in. The current state of the art at most facilities is a literal binder next to a freezer with Post-it notes on it — this replaces that binder.

## Features
- Full chain-of-custody ledger from donor recovery through implantation with cryptographic event signing
- Real-time cross-institution tissue exchange clearing with sub-400ms settlement across up to 340 concurrent hospital nodes
- Native integration with HHS TIEDI reporting pipeline and AATB accreditation audit exports
- FDA 21 CFR Part 1271 compliance baked into the data model, not bolted on afterward
- Donor provenance trees that survive a real audit. Not a mock audit. A real one.

## Supported Integrations
Epic EHR, Cerner Millennium, LifeNet Health Exchange, AATB AccreditLink, HHS TIEDI, OmniTrace Lab, VaultBase Cryo, MediClear Logistics API, Salesforce Health Cloud, BoneSync Pro, FDA DSCSA Gateway, TissueVault EDI

## Architecture
OssaryLedgr is built as a microservices system — each domain (provenance, clearing, audit, inventory) runs as an independently deployable service behind a shared event bus. The ledger itself is backed by MongoDB, which handles the high-throughput transactional write patterns at scale better than anything else I evaluated. Hot session state and active custody locks live in Redis as the permanent source of truth for in-flight transfers. Everything communicates over a hardened internal gRPC mesh with mTLS, and the audit log is append-only by architectural contract, not by convention.

## Status
> 🟢 Production. Actively maintained.

## License
Proprietary. All rights reserved.