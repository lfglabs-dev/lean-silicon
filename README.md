# lean-silicon

`lean-silicon` is building a traceable assurance chain for a physical scalar
coprocessor for [leanVM-b](docs/SEMANTICS.md). The long-term target is **LSC-1**:
the complete leanVM-b host/FPGA coprocessor. Its small on-chip counterpart is
**LSC-1µ** (ASCII: `LSC-1u` / `lsc1u`), the Tiny Tapeout SKY130 profile.

The intended chain is: Lean model, handwritten SystemVerilog RTL, synthesis and
netlist, physical design, FPGA validation, and eventually fabricated silicon.
It is not yet an end-to-end proof.

## Profiles

- **LSC-1** is the complete profile. The host manages memory, instruction
  fetch, witnesses, and commit; the FPGA coprocessor implements a broader
  opcode set. See the [architecture](docs/ARCHITECTURE.md) and
  [transaction protocol](docs/LSC1_TRANSACTION_PROTOCOL.md).
- **LSC-1µ** is the reduced on-chip profile for Tiny Tapeout SKY130. It focuses
  on SET, XOR, and MUL; the other responsibilities remain off-chip. See the
  [LSC-1µ architecture contract](docs/LSC1U_ARCHITECTURE.md) and
  [tapeout notes](docs/TAPEOUT.md).

## Status

The [v0.1 release candidate](https://github.com/lfglabs-dev/lean-silicon/releases/tag/v0.1)
exists. Core arithmetic and protocol work, plus LSC-1µ wrapper composition,
have formal evidence within their stated boundaries. These are important
milestones, not an end-to-end proof; the release artifacts and their claim
boundary are in [`release/v0.1/`](release/v0.1/).

## What is proven / What remains

| What is established | What remains |
| --- | --- |
| Core arithmetic/protocol and LSC-1µ wrapper composition have formal evidence within their stated boundaries. | Lean-to-RTL correspondence remains future work. |
| The fixed v0.1 LSC-1µ netlist-to-RTL check is bounded. | Unbounded netlist equivalence is roadmap work. |
| The release candidate includes RTL, gate-level, and physical-flow evidence within its stated scope. | Physical FPGA validation, full LSC-1 equivalence, and fabricated-silicon bring-up are future work. |

Read the [proof-boundary matrix](docs/PROOF_BOUNDARIES.md),
[status ledger](docs/STATUS.md), [validation record](docs/VALIDATION.md), and
[roadmap](docs/ROADMAP.md) before relying on any result.

The [realistic workload-validation lane](docs/WORKLOAD_VALIDATION.md) records a
separate, bounded leanVM-b/zkDSL functional study with explicit failures. It is
not a release or SKY26c gate and contains no RTL/FPGA or ASIC workload evidence.

## Build and check

```sh
make check
make sim
make lean
make formal
```

Run the commands for which the corresponding tools are installed. `make
consistency` checks source/top consistency; `make checksum-check` verifies the
tracked checksum inventory.

## Layout

- `asic_core/` — LSC-1 RTL and packet boundary
- `fpga_harness/` — ULX3S harness and host-side checks
- `host/` — host runtime and transaction preparation
- `conformance/` — immutable corpus and schemas
- `formal/` — formal properties and harnesses
- `release/v0.1/` — release-candidate manifest, pinout, reproducibility record,
  claims, and artifacts

## The Verity Lean Stack

`lean-silicon` is part of **[The Verity Lean Stack](https://veritylabs.dev/tools)** — an open-source Lean 4 toolchain, runtime, compiler, and verified application ecosystem:

### Core Toolchain & Runtimes

| Repository | Role |
| --- | --- |
| [`Th0rgal/turbo-lean`](https://github.com/Th0rgal/turbo-lean) | Content-addressed incremental Lean 4 build DAG engine, rolling GitHub Release CAS sync (`turbo-lean cache pull` / `push`), shared-RAM CoW Zygote MCP workers, sandboxed `pr-verify` / `ci-verify` with `[verify] protected_paths`, and `audit-spec --proved-runs` / `spec-card` / CPU `fast-check` |
| [`Th0rgal/lean-native`](https://github.com/Th0rgal/lean-native) | Standalone formally verified optimizing compiler backend (`Lean.Compiler.LCNF` → `LNIR0` → `LLVMAst`, `--backend=lnir\|lake-llvm\|hybrid`, offline `lean-native optimize` with `@[csimp]` certs, plus opt-in Metal/CUDA/TPU/MCU targets) |
| [`Th0rgal/lean-sys`](https://github.com/Th0rgal/lean-sys) | Standalone `0 import Lean`, `libleanrt.a`-only verified systems & wire runtime (crash-atomic WAL/CAS/LSM storage, `ShmRing` IPC, zero-copy JSON/JSON-RPC 2.0, HTTP/1.1 Keep-Alive, Landlock sandboxing, and unboxed C-ABI safety gates) |
| [`Th0rgal/lean-ui`](https://github.com/Th0rgal/lean-ui) | Pure Lean 4 GPU-accelerated native UI engine (Wayland, Vulkan 1.3 SDF pipeline, HarfBuzz/FreeType) with `233/233` kernel-checked layout, damage, focus, glyph-atlas, and Shared Verified Widget Kit specifications |

### Verified Compilers, Platforms & Applications

| Repository | Role |
| --- | --- |
| [`Th0rgal/orb`](https://github.com/Th0rgal/orb) | Multi-agent orchestration platform (`OrbCore`, `OrbNode`, `OrbLocald`) backed by a formal Lean 4 decision kernel (`Orb/Kernel.lean`), native desktop shell, and Jetpack Compose Android client |
| [`lfglabs-dev/verity`](https://github.com/lfglabs-dev/verity) | Formally verified EVM smart-contract compiler and embedded DSL in Lean 4 with Solidity import and differential validation |
| [`Th0rgal/lean-ffmpeg`](https://github.com/Th0rgal/lean-ffmpeg) | Standalone in-process Lean 4 multimedia engine (`lffmpeg` / `LeanAV`) with formally verified demuxing, decoding, filters, and muxing |
| [`Th0rgal/folio-photos`](https://github.com/Th0rgal/folio-photos) + [`Th0rgal/fuji-bridge`](https://github.com/Th0rgal/fuji-bridge) | Sovereign local-first photo library and Fujifilm X-series camera bridge built on `lean-sys`, `lean-ui` desktop shells, and Jetpack Compose Android clients |
| [`Th0rgal/scribe`](https://github.com/Th0rgal/scribe) | Local-first Markdown, LaTeX, and multi-speaker voice notes app with hybrid Lean 4 / `lean-ui` desktop chrome (`ScribeDesktop`), `scribe-locald`, and Android client |
| [`lfglabs-dev/lean-silicon`](https://github.com/lfglabs-dev/lean-silicon) *(this repo)* | Traceable Lean 4-to-RTL hardware assurance chain for a physical scalar coprocessor for `leanVM-b` (`LSC-1` and Tiny Tapeout SKY130 `LSC-1µ`) |

<!-- thin-repo-kit:contributing -->
## Contributing

Pull requests are mechanically triaged into `tier:docs-only`, `tier:mechanical-only` (fast-tracked), and `tier:spec-or-tcb-delta` (30-second Spec Brief + `CODEOWNERS` review):

```bash
cd lean && lake build && turbo-lean pr-verify
```

See [**`CONTRIBUTING.md`**](CONTRIBUTING.md) for the PR lanes & rules, and [**`ROADMAP.md`**](ROADMAP.md) for active tracks to avoid overlapping and self-contained targets ready to grab.
