# Zivana Protocol Roadmap

**Last updated:** 14 May 2026  
**Status:** Phase 0 — active  

---

## The Five Protocol Primitives

All Zivana infrastructure serves five core primitives. Every phase of the roadmap advances one or more of them.

| # | Primitive | Repository | Purpose |
|---|-----------|------------|---------|
| 1 | Identity | `zivana-identity` | W3C DIDs, verifiable credentials, jurisdiction configs |
| 2 | Trust | `zivana-midnight` + `zivana-core` | Shielded trust scores, ZK proof-of-threshold |
| 3 | Covenant | `zivana-midnight` + `zivana-core` | Shielded covenant state machine, profit-share terms |
| 4 | Distribution | `zivana-core` + `zivana-oracle` | Multi-output distribution validator, oracle attestations |
| 5 | Intelligence | `zivana-intelligence` | AI-powered market benchmarking, anomaly detection, multilingual interface |

---

## Phase 0 — Protocol Stack Validation

**Objective:** Prove that every major technology in the Zivana protocol stack works individually and integrates correctly, using minimal end‑to‑end code slices. De‑risk all five primitives before building them in full.

**Timeline:** 3 weeks (14 May – 4 June 2026)

**Success criteria:**  
- All six validation packages compile, deploy, and run on public testnets or sandboxes.  
- A contributor can follow the README of any package and reproduce the result independently.  
- Integration points confirmed:
  - Cardano eUTxO settlement (Distribution, Covenant)
  - Midnight ZK proofs (Trust)
  - Identus W3C credentials (Identity)
  - Orcfax COOP fact statements (Distribution, Intelligence bridge)
  - Fetch.ai uAgent + ASI Cloud (Intelligence)
  - Celo stablecoin payments (Distribution execution)
- All code committed to the `zivana-validation` monorepo and later migrated to the respective primitive repositories.

**Out of scope:**  
- Full primitive implementations  
- Mainnet deployment  
- Production security auditing

### Deliverables (6 tasks)

| ID | Task | Primitives Exercised | Complexity |
|----|------|---------------------|------------|
| VAL-001 | Aiken Distribution Validator Stub | Distribution, Covenant | Medium |
| VAL-002 | Midnight Proof‑of‑Threshold Circuit | Trust | High |
| VAL-003 | Identus DID & Credential Issuance | Identity | Medium |
| VAL-004 | Orcfax Revenue Event Fact Statement | Distribution, Intelligence | Medium |
| VAL-005 | Fetch.ai uAgent + ASI Cloud | Intelligence | High |
| VAL-006 | Celo MiniPay Stablecoin Simulation | Distribution | Medium |

### Task Dependencies

- VAL-001 and VAL-002 can run in parallel (independent chains).
- VAL-003 can run in parallel with VAL-001/002.
- VAL-004 depends on VAL-001 (needs Cardano query tooling).
- VAL-005 can run independently.
- VAL-006 can run independently.

---

## Phase 1 — Core Primitive Implementation

*Detailed planning will be published after Phase 0 completion. Each primitive repository will be populated with working code stubs validated in Phase 0.*

**Identity Primitive** — Full credential schemas, USSD/SMS credential flow, jurisdiction configurations for Nigeria and supported jurisdictions.

**Trust Primitive** — Shielded trust score accumulator (Midnight), production-ready proof-of-threshold, reputation decay logic.

**Covenant Primitive** — Shielded covenant state machine, profit-share schema templates, multi-party signing.

**Distribution Primitive** — Multi-output distribution validator (Aiken), oracle integration for revenue attestation, payment instruction generation.

**Intelligence Primitive** — Market benchmarking models, covenant viability scoring, anomaly detection (LSTM + Isolation Forest), multilingual interface fine-tuning, Fetch.ai uAgent orchestration.

---

## Phase 2 — Sovela Integration & Mobile Payments

*Placeholder — to be defined after Phase 1.*

---

## Phase 3 — Decentralization & Mainnet

*Placeholder — to be defined after Phase 2.*
