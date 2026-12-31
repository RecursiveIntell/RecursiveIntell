# Josh Stevenson · RecursiveIntell

**AI Systems Engineer** — Local-first agent runtimes, Rust infrastructure, and deterministic execution  
`Rust` · `Python` · `C` · `Go` · `TypeScript` | Alabama, USA · Open to remote U.S. engineering roles and focused systems consulting

[Portfolio](https://www.recursiveintell.com/josh) · [Selected Work](https://recursiveintell.com/work) · [crates.io](https://crates.io/users/RecursiveIntell) · [LinkedIn](https://www.linkedin.com/in/josh-stevenson-063a4118b) · [Email](mailto:j.stevenson.cs@gmail.com)

I build local-first AI systems where **models propose, deterministic code enforces boundaries, and retained evidence backs every result**. My work spans governed agent runtimes, Rust memory and verification crates, vector/KV compression, and `no_std` embedded inference.

## Upstream & Open-Source Track Record

- **[NVIDIA Personal AI Router (PAIR)](https://github.com/NVIDIA/Personal-AI-Router)** — Merged Go pull requests: [PR #62](https://github.com/NVIDIA/Personal-AI-Router/pull/62) (trust-change notifications after endorsement persistence) and [PR #139](https://github.com/NVIDIA/Personal-AI-Router/pull/139) (bounded TCP buffers in proxy regression tests).
- **[Nous Research Hermes Agent](https://github.com/NousResearch/hermes-agent)** — Built downstream runtime extensions and demonstrations [highlighted by Teknium](https://x.com/Teknium/status/2084892532392276364). *(Ares is an independent downstream project, not an official Nous Research product.)*
- **Published Packages** — Active Rust crate ecosystem on [crates.io](https://crates.io/users/RecursiveIntell) and npm packages including [`@recursiveintell/semantic-memory-mcp`](https://www.npmjs.com/package/@recursiveintell/semantic-memory-mcp).

## Start Here

| Project | Stack | What It Does |
| :--- | :--- | :--- |
| **[Ares](https://github.com/RecursiveIntell/Ares)** | Python, Rust (PyO3) | Flagship Hermes-compatible local AI workbench adding sealed [release custody](https://github.com/RecursiveIntell/Ares/tree/main/ares_runtime), [monotone authority & effect settlement](https://github.com/RecursiveIntell/Ares/blob/main/ares_runtime/authority.py), [context continuity](https://github.com/RecursiveIntell/Ares/tree/main/ares_runtime/continuity), and [native Rust wheels](https://github.com/RecursiveIntell/Ares/blob/main/agent/transports/ri_autoload.py). |
| **[Gloss](https://github.com/RecursiveIntell/Gloss)** | Rust, Tauri 2, React | Local-first, privacy-preserving alternative to Google NotebookLM for source-grounded research and chat over Ollama. *(Source-distributed; Linux x86_64 primary target.)* |
| **[turbo-quant](https://github.com/RecursiveIntell/turbo-quant)** | Rust, Python, C | Vector-compression sidecars implementing TurboQuant (ICLR 2026), PolarQuant, and QJL primitives with exact reranking and workload-scoped benchmark receipts. |
| **[semantic-memory-mcp](https://github.com/RecursiveIntell/semantic-memory-mcp)** | Rust, SQLite, npm | Local-first MCP knowledge server (SQLite + FTS5 + vector search) with evidence-scored retrieval, contradiction detection, and adaptive routing ([npm](https://www.npmjs.com/package/@recursiveintell/semantic-memory-mcp)). |
| **[esp32-s3-lstm-proof](https://github.com/RecursiveIntell/esp32-s3-lstm-proof)** & **[esp32-reusable](https://github.com/RecursiveIntell/esp32-reusable)** | Rust (`no_std`) | Reusable ESP32-S3 embedded AI crates and an H256 all-int8 character LSTM running at `39.52 chars/sec` on device. |
| **[Libraries](https://github.com/RecursiveIntell/Libraries)** & **[recursive-agent](https://github.com/RecursiveIntell/recursive-agent)** | Rust | Shared Rust substrate ([context-governor](https://github.com/RecursiveIntell/Libraries/tree/main/context-governor), [claim-ledger](https://github.com/RecursiveIntell/Libraries/tree/main/claim-ledger), [forge-pilot](https://github.com/RecursiveIntell/Libraries/tree/main/forge-pilot), [mnemes](https://github.com/RecursiveIntell/mnemes), [ri-agent-graph](https://github.com/RecursiveIntell/ri-agent-graph)) and execution daemon powering Ares. |

## Current R&D · Governed Recursive Improvement

Across [Ares](https://github.com/RecursiveIntell/Ares), [Libraries](https://github.com/RecursiveIntell/Libraries), and [recursive-agent](https://github.com/RecursiveIntell/recursive-agent), I am building a fail-closed loop for testing and promoting model-proposed code changes under explicit budgets and frozen evaluation inputs:

```text
Candidate + frozen inputs -> Policy & execution permit -> Bounded run + eval -> Retained evidence -> Promotion decision
```

Recent PR-verified milestones (scoped test harnesses, not independent production benchmarks):

- **[Libraries #113](https://github.com/RecursiveIntell/Libraries/pull/113)** *(Merged)* — Fixed-candidate campaign qualification (403 passing Forge tests, 57 targeted mutants killed).
- **[Ares #291](https://github.com/RecursiveIntell/Ares/pull/291)** *(Merged)* — Behavior-preserving matcher refactor with zero diffs across 14,114 equivalence-probe cases.
- **[Ares #292](https://github.com/RecursiveIntell/Ares/pull/292)** *(Merged)* — Stale-line overwrite prevention eliminating reproduced unsafe applies while preserving 2,400 recoverable cases.

## How I Build

- **Local-first & inspectable:** Software runs on user-owned hardware with explicit state, cryptographic receipts, and replayable boundaries.
- **Deterministic guardrails:** Typed tool contracts, monotone authority limits, and fail-closed defaults wrap stochastic models.
- **Honest measurements:** Benchmarks stay scoped to exact workloads, and negative results stay public alongside wins—for example, [proveKV](https://github.com/RecursiveIntell/proveKV) explicitly documents a `+236.44%` perplexity regression on its N=8 shared-prefix fixture rather than hiding it.
- **Full-stack systems depth:** Comfortable moving from Python agent orchestration and PyO3 bridges down to `no_std` Rust firmware.

---

Interested in working together or discussing agent infrastructure? Reach out by [email](mailto:j.stevenson.cs@gmail.com) or browse the full [portfolio & crate library](https://www.recursiveintell.com/portfolio) and [GitHub repositories](https://github.com/RecursiveIntell?tab=repositories).