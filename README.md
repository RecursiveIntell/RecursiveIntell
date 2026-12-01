# Josh Stevenson (`RecursiveIntell`)

Independent AI systems engineer building local-first agent runtimes, persistent memory, quantized storage, and `no_std` edge-AI crates for ESP32-S3 in **Rust, Python, C, Go, and TypeScript**.

Based in Alabama, USA · Open to remote U.S. engineering roles and focused systems consulting · [recursiveintell.com](https://www.recursiveintell.com/josh) · [crates.io (114 crates)](https://crates.io/users/RecursiveIntell) · [npm](https://www.npmjs.com/package/@recursiveintell/semantic-memory-mcp) · [LinkedIn](https://www.linkedin.com/in/josh-stevenson-063a4118b)

---

## Flagship: Ares Agent Workbench

**[Ares](https://github.com/RecursiveIntell/Ares)** (*1,191 commits ahead of upstream `main`, measured 2026-11-30*) is the unifying host runtime where my Rust crate ecosystem comes together. Ares is an evidence-native downstream workbench built to stay Hermes-compatible while adding an isolated `ares` launcher, `~/.ares` home, and four Ares-owned architectural layers:

- **Immutable Release Custody ([`ares_runtime/`](https://github.com/RecursiveIntell/Ares/tree/main/ares_runtime)):** Materialized runtime releases (`MaterializedRelease`, `RuntimeImage`), `ActivationGrant` contracts, `doctor`/status checks, and atomic rollback.
- **Monotone Authority & Effect Settlement ([`authority.py`](https://github.com/RecursiveIntell/Ares/blob/main/ares_runtime/authority.py)):** Structural authority attenuation across `(tool, target, time, use_count)` with typed receipts and four-state effect settlement (`reserved`, `committed`, `released`, `indeterminate`).
- **Owner-Preserving Collaboration & Continuity ([`collaboration.py`](https://github.com/RecursiveIntell/Ares/blob/main/ares_runtime/collaboration.py), [`continuity/`](https://github.com/RecursiveIntell/Ares/tree/main/ares_runtime/continuity)):** Immutable collaboration contracts and rebuildable projections (`BlindWitness`, `ClosureProjector`, `ContextPacketV1`, `ResolvedPolicyBasisV1`), specialist routing, and budgeted continuity checkpoints.
- **In-Process PyO3 Rust Wheels + Governed MCP Stack ([`ri_autoload.py`](https://github.com/RecursiveIntell/Ares/blob/main/agent/transports/ri_autoload.py)):** Auto-loads the four native Rust extensions when installed (`llm-pipeline`, `context-governor`, `agent-graph` read-only SQLite accelerator, and `poly-kv` compressed-domain scoring) alongside the default MCP servers its installer wires up (**Semantic Memory**, **Agent Graph**, **ClaimLedger**, **Context Governor**) and an authenticated local **Recursive Agent** IPC daemon that stays operator-managed — the installer places the payload, execution is gated by the operator.

---

## Upstream Contributions & Recognition

- **[NVIDIA Personal AI Router (PAIR)](https://github.com/NVIDIA/Personal-AI-Router)** — Two merged upstream PRs in Go: [PR #62](https://github.com/NVIDIA/Personal-AI-Router/pull/62) (*shipped in [v1.0.0](https://github.com/NVIDIA/Personal-AI-Router/releases)*), fixing cluster-manager trust notifications so peer-endorsement refreshes only fire after persistence succeeds, with regression coverage for duplicate endorsements, failed endorsement writes, same-cert re-pins, and concurrent submissions, and [PR #139](https://github.com/NVIDIA/Personal-AI-Router/pull/139), a proxy regression test bounding TCP buffers so a paced stream reaches backpressure inside the test budget.
- **[NousResearch / Hermes Agent](https://github.com/nousresearch/hermes-agent)** — My RecursiveIntell-enhanced Hermes demonstration was [highlighted](https://x.com/Teknium/status/2084892532392276364) and reposted by Teknium, whose early support shaped the direction this work took. Three upstream PRs are currently open, none merged yet, alongside 1,191 commits ahead of upstream `main` in [Ares](https://github.com/RecursiveIntell/Ares) (measured 2026-11-30).

---

## Core Systems & Crates Powering the Stack

| Project | Stack | Role in the Ecosystem |
| :--- | :--- | :--- |
| **[semantic-memory-mcp](https://github.com/RecursiveIntell/semantic-memory-mcp)** | Rust · SQLite · Candle | Local-first MCP server (also on [npm](https://www.npmjs.com/package/@recursiveintell/semantic-memory-mcp)) providing SQLite/FTS5 + vector search + RRF fusion, in-process Candle embeddings, bitemporal validity and date-scoped search, hash-chained claim ledgers, and bounded tool profiles (`lean`, `stable`, `standard`, `agent`, `full`). |
| **[mnemes](https://github.com/RecursiveIntell/mnemes)** | Rust · SQLite · Ed25519 | Multi-device memory control plane over `semantic-memory` with per-device shards, sparse shard routing, idempotent operation envelopes, and Ed25519-signed fact-create journal replication. |
| **[ri-agent-graph](https://github.com/RecursiveIntell/ri-agent-graph)** | Rust · Tokio · MCP | Graph-based agent execution engine with `JoinSet` parallel fan-out (up to 16 nodes), checkpoint/resume, HITL interrupts, HMAC-signed receipts in the `agent-graph-mcp` adapter (the engine crate itself emits unsigned digests), and a 25-tool Unix-socket daemon/proxy MCP server. |
| **[esp32-reusable](https://github.com/RecursiveIntell/esp32-reusable)** | `no_std` Rust · ESP32-S3 | Eight published `no_std` crates (`ri-esp-*`) for physical-AI endpoints: INT4 weight packing, KV cache, RNN, and `CompressedAttentionCache` ([ri-esp-llm](https://docs.rs/ri-esp-llm)), `embedded-hal` 1.0 display drivers ([ri-esp-display](https://docs.rs/ri-esp-display)), fixed-capacity escalation payloads ([ri-esp-tiered](https://docs.rs/ri-esp-tiered)), deterministic sensor policy ([ri-esp-policy](https://docs.rs/ri-esp-policy)), and board pin guardrails. Paired with my [39.52 chars/s ESP32-S3 H256 character-LSTM fixture](https://github.com/RecursiveIntell/esp32-s3-lstm-proof). |
| **[turbo-quant](https://github.com/RecursiveIntell/turbo-quant)** | Rust + C kernels | Experimental vector-compression sidecars for TurboQuant-family, PolarQuant, and QJL sign-projection residual sketches (research primitives from the source literature — TurboQuant, ICLR 2026; PolarQuant, AISTATS 2026; QJL, AAAI 2025) with build-time C hot paths (`c-kernels/`), wire-header validation, and exact f32 rerank receipts. This is a research implementation, not a claim of paper parity or workload-independent speedups. |
| **[proveKV](https://github.com/RecursiveIntell/proveKV)** | Rust · Python · CUDA stubs | Two-tier content-addressed KV-cache pool (clean-room Rust FibQuant cold pool + batched TurboQuant hot shells) with BLAKE3 manifests, O(1) forkable pages, `fsync` crash recovery, and receipted compression and PPL measurements. The repo's N=8 aggregate PPL check is degraded (+236.44% vs. the f32 oracle), so PPL neutrality is explicitly **not claimed**. |

---

## Explore More

- **Selected Work:** [recursiveintell.com/work](https://recursiveintell.com/work)
- **Portfolio & Crate Library:** [recursiveintell.com/portfolio](https://www.recursiveintell.com/portfolio) · [crates.io/users/RecursiveIntell](https://crates.io/users/RecursiveIntell)
- **Contact:** [j.stevenson.cs@gmail.com](mailto:j.stevenson.cs@gmail.com)
