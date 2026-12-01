# Josh Stevenson · RecursiveIntell

**Independent AI systems engineer | Agent runtimes, Rust infrastructure & reliable automation**

I build local-first AI systems that make model-driven work **bounded, inspectable, and recoverable**. My focus is the infrastructure around the model: execution, authority, persistent memory, evaluation, and the evidence needed to distinguish a proposed action from a verified result.

**Rust · Python · C · Go · TypeScript**  
Alabama, USA · Open to remote U.S. engineering roles and focused systems consulting.

[Portfolio](https://www.recursiveintell.com/josh) · [Selected work](https://recursiveintell.com/work) · [LinkedIn](https://www.linkedin.com/in/josh-stevenson-063a4118b) · [Email](mailto:j.stevenson.cs@gmail.com) · [crates.io](https://crates.io/users/RecursiveIntell)

---

## Start here

| Project | What to look at |
| :--- | :--- |
| **[Ares](https://github.com/RecursiveIntell/Ares)** | Flagship AI agent workbench: managed releases, governed execution, continuity, and evidence-oriented integrations. |
| **[Libraries](https://github.com/RecursiveIntell/Libraries)** | The reusable Rust substrate: memory, context governance, orchestration, verification, tool contracts, and compression. |
| **[recursive-agent](https://github.com/RecursiveIntell/recursive-agent)** | Experimental Rust execution kernel and authenticated local daemon for bounded operations and verification. |

These projects share one engineering principle: **models propose; deterministic mechanisms enforce boundaries; retained evidence supports conclusions.**

## Upstream contributions

Two contributions to **[NVIDIA Personal AI Router (PAIR)](https://github.com/NVIDIA/Personal-AI-Router)** have been merged upstream:

| Contribution | Engineering result |
| :--- | :--- |
| [NVIDIA PAIR #62](https://github.com/NVIDIA/Personal-AI-Router/pull/62) · Go | Trust-change notifications occur only after endorsement persistence succeeds. Regression coverage addresses failed writes, duplicate endorsements, re-pins, and concurrent submissions. |
| [NVIDIA PAIR #139](https://github.com/NVIDIA/Personal-AI-Router/pull/139) · Go | Bounded TCP buffers in a proxy regression test so paced streaming reliably reaches backpressure within the test budget. |

I also develop against [Nous Research's Hermes Agent](https://github.com/NousResearch/hermes-agent). My earlier enhanced Hermes demonstration was [highlighted by Teknium](https://x.com/Teknium/status/2084892532392276364). Upstream proposals are distinct from merged contributions; Ares is an independent downstream project, not an official Nous Research product.

## Flagship · Ares Agent Workbench

[Ares](https://github.com/RecursiveIntell/Ares) is where my independent infrastructure projects converge into an operator-controlled AI workbench. It preserves the Hermes-compatible agent experience while adding its own runtime control plane, isolated `ares` launcher, and `~/.ares` home.

| Architectural layer | Ares-owned contribution |
| :--- | :--- |
| **Release custody** | Immutable materialized releases, activation grants, health checks, and atomic rollback. [Runtime source](https://github.com/RecursiveIntell/Ares/tree/main/ares_runtime) |
| **Authority & effects** | Monotone attenuation of tool, target, time, and use-count authority; typed receipts; reserved, committed, released, or indeterminate effects. [Authority source](https://github.com/RecursiveIntell/Ares/blob/main/ares_runtime/authority.py) |
| **Collaboration & continuity** | Owner-preserving collaboration contracts, rebuildable projections, versioned context contracts, specialist routing, and budgeted checkpoints. [Collaboration](https://github.com/RecursiveIntell/Ares/blob/main/ares_runtime/collaboration.py) · [Continuity](https://github.com/RecursiveIntell/Ares/tree/main/ares_runtime/continuity) |
| **Native integration** | Installer-built PyO3 wheels for LLM Pipeline, Agent Graph, and Poly KV; Context Governor's native import is optional and not built by that installer. [Installer](https://github.com/RecursiveIntell/Ares/blob/main/install.sh) · [Native loader](https://github.com/RecursiveIntell/Ares/blob/main/agent/transports/ri_autoload.py) |
| **Governed tool execution** | Semantic Memory, ClaimLedger, Context Governor, and Agent Graph MCP registration (Agent Graph disabled by default); separate operator-managed Recursive Agent daemon. [Integration boundaries](https://github.com/RecursiveIntell/Ares#capability-map) |

Hermes supplies the compatible CLI/TUI, desktop, gateway, provider routing, tools, skills, MCP client, and scheduling surfaces. Ares adds the control plane and integration boundaries; it does not claim ownership of the inherited implementation.

### Current R&D · governed recursive improvement

I am building a bounded software-improvement loop across Ares, Libraries, and recursive-agent: propose a candidate change, bind it to explicit inputs and approval, execute and evaluate it, retain the evidence, and allow the promotion owner to decide whether it is eligible.

```text
Candidate + frozen inputs
          |
          v
Approval / policy / execution permit
          |
          v
Bounded execution -> evaluation -> retained evidence
                                      |
                                      v
                             Promotion decision
```

The aim is repeatable improvement without letting the proposing model redefine success, silently widen its authority, or turn an unverified result into accepted evidence.

**Selected engineering evidence** (November 30, 2026; links retain the historical details):

| Case study | Reported result / status |
| :--- | :--- |
| [Libraries #113 — fixed-candidate campaign qualification](https://github.com/RecursiveIntell/Libraries/pull/113) | Merged. Real executor qualification with known-good and known-bad candidates, cold reopen, and refusal of bad-candidate promotion. PR reports 403 passing Forge tests and 57 targeted mutants killed. |
| [Ares #291 — behavior-preserving matcher refactor](https://github.com/RecursiveIntell/Ares/pull/291) | Merged. PR reports zero differences across 14,114 equivalence-probe cases. |
| [Ares #292 — stale-line overwrite prevention](https://github.com/RecursiveIntell/Ares/pull/292) | Open at this snapshot. PR reports elimination of reproduced unsafe applies in synthetic probes while preserving 2,400 recoverable cases; similarity-based staleness remains a limitation. |

These are scoped, PR-reported tests and experiments, not independent production benchmarks or proof of sustained autonomous self-improvement.

## Selected systems & libraries

### Memory, knowledge & orchestration

| Project | Purpose |
| :--- | :--- |
| [semantic-memory-mcp](https://github.com/RecursiveIntell/semantic-memory-mcp) · [npm](https://www.npmjs.com/package/@recursiveintell/semantic-memory-mcp) | Local-first MCP memory: SQLite/FTS5, vector retrieval, reciprocal rank fusion, in-process Candle embeddings, witnessed retrieval, and governed tool profiles. |
| [mnemes](https://github.com/RecursiveIntell/mnemes) | Multi-device memory control plane with device-owned shards, idempotent envelopes, and Ed25519-signed fact-create journal replication. |
| [ri-agent-graph](https://github.com/RecursiveIntell/ri-agent-graph) | Rust graph execution with parallel branches, checkpoint/resume, HITL interrupts, engine digests, and signed receipts at the MCP adapter boundary. |
| [context-governor](https://github.com/RecursiveIntell/Libraries/tree/main/context-governor) | Context compaction with explicit budgets, loss reports, receipts, and exact fallback references. |
| [claim-ledger](https://github.com/RecursiveIntell/Libraries/tree/main/claim-ledger) | Deterministic, hash-chained claim and provenance events; evidence and authority remain separate from candidate search. |
| [forge-pilot](https://github.com/RecursiveIntell/Libraries/tree/main/forge-pilot) | Closed-loop orchestration over existing evidence, verification, and policy owners. |

### Inference, compression & edge AI

| Project | Purpose |
| :--- | :--- |
| [turbo-quant](https://github.com/RecursiveIntell/turbo-quant) | Experimental Rust/C vector-compression sidecars using PolarQuant, TurboQuant-family and QJL techniques, packed formats, exact-rerank receipts, and KV shadow experiments. No paper-parity or universal speedup claim. |
| [proveKV](https://github.com/RecursiveIntell/proveKV) | Content-addressed shared-prefix KV-cache experiments. The N=8 aggregate continuation fixture reports +236.44% perplexity versus the f32 oracle; PPL neutrality is not established. |
| [esp32-reusable](https://github.com/RecursiveIntell/esp32-reusable) | Reusable `no_std` Rust crates for embedded inference, fixed-capacity escalation payloads, deterministic sensor policy, and board/display utilities. |
| [ESP32-S3 LSTM experiment](https://github.com/RecursiveIntell/esp32-s3-lstm-proof) | Repository-reported 39.52 characters/sec on an H256 all-int8 character LSTM. Character throughput is not measured LLM tokenizer throughput. |

### Applied software

**[Gloss](https://github.com/RecursiveIntell/Gloss)** — Local-first Rust/Tauri desktop notebook for source-grounded research and chat, with explicit retrieval scope and source receipts. Source-distributed and under active development; no tagged end-user binary release is claimed.

## Engineering approach

- **Local-first by design:** explicit provider and data boundaries; local storage where appropriate.
- **Deterministic control:** typed contracts, bounded effects, fail-closed admission, and authority that cannot silently expand.
- **Provenance:** canonical records with append/supersession where applicable; rebuildable projections rather than competing sources of truth.
- **Verification:** regression tests, comparative experiments, targeted mutation tests, and scope-specific receipts.
- **Recoverability:** explicit uncertain outcomes, reproducible state, release rollback, and operator control.

I distinguish source implementation, installation, activation, exercised behavior, and operational qualification. A passing test suite or an available tool is not proof that every deployment or workflow succeeds.

---

**Interested in working together?** I am particularly interested in AI agent infrastructure, Rust systems engineering, evaluation and reliability, local inference, and memory/knowledge systems.

[Contact](mailto:j.stevenson.cs@gmail.com) · [Portfolio & crate library](https://www.recursiveintell.com/portfolio) · [GitHub repositories](https://github.com/RecursiveIntell?tab=repositories) · [crates.io packages](https://crates.io/users/RecursiveIntell)
