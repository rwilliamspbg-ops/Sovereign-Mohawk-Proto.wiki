# 🛡️ Sovereign Mohawk Proto Wiki: Home

Welcome to the official documentation hub for **[Sovereign Mohawk Proto](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto)** (**MOHAWK**: *Mobile Offloading Heterogeneous Adaptive Weights for Knowledge*), a theorem-guided, post-quantum-ready runtime for large-scale *Federated Learning (FL)*.

Built to counter "Harvest Now, Decrypt Later" threats and Byzantine adversaries in decentralized AI, Sovereign Mohawk Proto pairs a Go orchestrator and node-agent runtime with a Python SDK (`v2.1.0`), TPM-backed hardware attestation, zk-SNARK/STARK verification paths, and machine-checked **Lean 4** protocol models.

> **Verification Scope Note:** "Theorem-guided" is not "theorem-proved end to end." The Lean 4 formalization is axiom-free and sorry-free, but theorems apply to stated mathematical models (with empirical Go↔Lean correspondence). Check the [Formal Traceability Matrix](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto/blob/main/proofs/FORMAL_TRACEABILITY_MATRIX.md) before relying on any single claim.

---

## 📊 Quick Status (`v2.2.0-rc1`)

| Metric | Current Value | Status |
| :--- | :--- | :--- |
| **Release / Stage** | `v2.2.0-rc1` (Python SDK `v2.1.0`, Go `1.27.4+`) | 🚀 v1.0.0 GA Closure |
| **PQC Enforcement** | `x25519-mlkem768-hybrid` + `XMSS` (Default: ON) | ✅ Active |
| **Node Scale** | 10M Architecture Target (`500–1.5k` CI Swarm / `10k` Smoke) | 📈 Validated |
| **Byzantine Resilience** | Single-tier `5/9` Guard + Chernoff Probabilistic Bound | 🛡️ Lean 4 Modeled |
| **zk-SNARK Verification** | `0.675 ms` measured (`BN254 Groth16` + `SHA-256` STARK) | ⚡ Benchmarked |

---

## 🧭 Documentation Map

### 🚀 [Getting Started](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto#run-sovereign-fl-in-under-5-minutes)
* **Installation:** Build the Go `1.27.4+` runtime or install the Python SDK (`pip install mohawk[flower]`).
* **Quick-Start Sandbox:** Spin up Mini-Mohawk (`make sandbox-up`) with an orchestrator, shard, two node agents, and a bundled WASM FL task.
* **Genesis Testnet & 3-Node Stack:** Launch regional or full local stacks (`./scripts/genesis-launch.sh --all-nodes` or `./scripts/launch_full_stack_3_nodes.sh --no-build`) with Prometheus and Grafana observability.

### 🔐 [Security & Quantum-Readiness](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto#quantum-ready-defaults)
* **Hybrid KEX:** Policy-enforced `x25519-mlkem768-hybrid` transport key exchange with keyshare-size validation.
* **XMSS Attestation:** TPM 2.0-backed node identity quotes bound to XMSS attestation metadata (`MOHAWK_TPM_IDENTITY_SIG_MODE=xmss`) and fail-closed mTLS control plane.
* **Post-Quantum Ledger:** Epoch-gated dual-signature (`legacy_*` + `pqc_*`) migration controls (`POST /ledger/migration/digest` and `POST /ledger/migration/migrate`).

### 🏗️ [Architecture & Formal Verification](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto#formal-verification-status)
* **Formal Verification (Lean 4):** Explore the axiom-free, sorry-free Lean modules (`proofs/LeanFormalization/`), including the single-tier BFT arithmetic (`Theorem1BFT.lean`), probabilistic Chernoff repair (`chernoff_hierarchical_bound_deployment_scale`), and experimental Ed25519 UF-CMA reduction.
* **Multi-Tier Federation & Streaming:** Regional → Continental → Global gRPC aggregation (`internal/federation`), non-blocking streaming chunk reassembly (`internal/streaming_aggregator.go`), and MRC multi-path transport.
* **Zero-Knowledge & Hybrid Proofs:** Runtime policy selection across BN254 Groth16 zk-SNARK weight proofs (`0.675 ms` verified) and SHA-256 commitment-backed STARK transcripts.

### 🛠️ [Developer & Audit Resources](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto#documentation-index)
* **Python SDK v2 (`v2.1.0`):** Gradient compression (`fp16`), Multi-Krum aggregation, hybrid proof verification, and utility coin ledger helpers (`sdk/python/README.md`).
* **Go-Live & Compliance Gates:** Run `make go-live-gate-strict`, `make mainnet-one-click`, or review EU AI Act Articles 8–15 readiness (`COMPLIANCE.md`).
* **External Formal Review:** Open scope and zero-budget audit targets in `docs/EXTERNAL_AUDIT_SCOPE.md` and `AUDITS.md`.

---

## 🤝 Community & Support

* **Main Repository:** [rwilliamspbg-ops/Sovereign-Mohawk-Proto](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto)
* **Issues & Audit Help:** Report bugs, track open review items (`audit-help-wanted`), or propose features via [Issues](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto/issues).
* **Discussions:** Join architectural discussions on Federated Learning, PQC migration, and formal verification in [Discussions](https://github.com/rwilliamspbg-ops/Sovereign-Mohawk-Proto/discussions).

> **Important Notice:** Sovereign Mohawk Proto is in **v1.0.0 GA Closure** (`v2.2.0-rc1`). Production deployments enforce fail-closed proof verification, strict host network preflight checks (`MOHAWK_HOST_PREFLIGHT_MODE=strict`), and hardware TPM attestation by default.