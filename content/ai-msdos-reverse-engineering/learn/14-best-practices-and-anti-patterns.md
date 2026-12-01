# Best Practices & Anti-Patterns for Autonomous RE

After dozens of autonomous reverse engineering runs on Linux, clear patterns separate pipelines that produce **clean, reproducible specs** from those that collapse into hallucinated noise.

---

## Best Practices vs. Anti-Patterns

| Area | Best Practice | Anti-Pattern |
| :--- | :--- | :--- |
| **Binary Reading** | Write Python `struct` / `r2pipe` scripts | Paste raw `xxd` hex dumps into prompt |
| **Claim Rigor** | Tag `PROVEN` / `INFERRED` / `UNRESOLVED` | State guesses as confirmed facts |
| **Verification** | Fresh `@verifier` re-derives from bytes | Analyst approves its own findings |
| **Context** | Index JSON (`routines.json`), load 1 func | Dump 50,000 lines of `.asm` at once |
| **Storage** | Append-only `registry/` + `evidence/` | Overwrite shared Markdown notes |
| **Runtime** | Headless `dosbox-x` + input scripts | Manual GUI clicking or no runtime |

---

## Five Golden Rules for Antigravity RE Operators

### 1. Keep Scripts Small, Deterministic, and Committed
Every parser (`tools/unpack_dat.py`, `tools/dump_pal.py`) should live in `tools/`, take explicit CLI paths, and emit deterministic JSON or PNGs. When an agent improves a decoder, commit or version it.

### 2. Separate "Discovery" from "Specification"
Never let an exploratory agent edit `registry/spec.md` directly. Exploratory agents produce **candidate Finding Records**; only the Knowledge Integrator writes to the canonical spec after Independent Verification passes.

### 3. Use Unicorn for Micro-Verification
Whenever an agent claims *"This 25-instruction function computes a 16-bit XOR checksum,"* require it to run those exact machine bytes in `unicorn` with 3 test vectors and attach the output.

### 4. Preserve `UNRESOLVED` Honestly
A specification that transparently lists *"3 overlay routines in `LEVEL9.OVR` remain `UNRESOLVED` due to missing runtime trigger"* is **10x more valuable** than one that fabricates plausible-sounding behavior.

### 5. Human-in-the-Loop at Phase Gates
Even in `/goal` autonomous mode, schedule a quick human review after **Phase 1 (Triage)** and **Phase 3 (Assets)**: confirming the unpacked binary and decoded sprites early prevents hours of wasted downstream analysis.
