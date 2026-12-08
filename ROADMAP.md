<!-- active-globs: bundle/**, docs/ROADMAP.md, tools/verify_lsc1_ulx3s_reproduction.py -->
# `lean-silicon` Roadmap & Non-Overlapping Contribution Targets

_Layer 3 — Traceable Hardware Assurance Chain for `leanVM-b` (`LSC-1` / `LSC-1µ`)_

> Architectural & milestone specifications: [`docs/ROADMAP.md`](docs/ROADMAP.md).

This file maps **what is actively in flight** (so contributors do not collide with ongoing waves) and **self-contained targets that are safe to grab right now** via the fast-tracked `tier:mechanical-only` PR lane (see [`CONTRIBUTING.md`](CONTRIBUTING.md)).

---

## 1. Active Tracks (In-Flight — Avoid Overlapping Here)

PRs touching the active path globs below are automatically tagged `warn:active-overlap` by `.github/workflows/triage.yml`.

| Active Track | Active Path Globs | Current Scope |
| :--- | :--- | :--- |
| SKY26c `LSC-1µ` v0.1 Release Bundle & ULX3S Harness (`#19`, `#22`, `#23`) | `bundle/**`, `docs/ROADMAP.md`, `tools/verify_lsc1_ulx3s_reproduction.py` | Phase C2 full-release equivalence, ULX3S bring-up packet, and SKY26c freeze |

---

## 2. Open & Safe-to-Grab Contribution Targets (`tier:mechanical-only`)

These targets sit outside `[verify] protected_paths` in [`turbo-lean.toml`](turbo-lean.toml), so clean PRs get instant mechanical verification and fast-track review/merge:

| Target | Scope (Outside Protected Paths) | Local Verification | Win Metric |
| :--- | :--- | :--- | :--- |
| **`LeanVMBMinCore` proof golf & auxiliary arithmetic lemmas** | `lean/**` *(outside `*Spec*.lean` & `check_*_mutations.py`)* | `cd lean && lake build` | Smaller proofs while keeping all mutation-sensitivity gates green |
| **Python cycle-accurate simulator & boundary unit tests** | `sim/**`, `test/**` | `make python` | Expanded opcode sequence & hazard test coverage |
| **Protocol & verification-ladder walkthrough documentation** | `docs/**` *(excluding `docs/ROADMAP.md`)* | `python3 tools/repo_consistency.py` | Clearer Lean-to-RTL traceability notes |

### Claim Hygiene (No Permanent Locks)

- Comment on an existing issue (or open a short issue) linking your branch when starting a target.
- **Claims expire automatically after 7 days** without an open draft or ready PR so tasks never stay permanently locked.
