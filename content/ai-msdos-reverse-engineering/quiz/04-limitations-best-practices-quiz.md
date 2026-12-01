## Q1
Which of the following is a hard limitation where LLMs consistently fail without deterministic tooling?

### Option A
Generating Python `struct.unpack` boilerplate from a documented header.

### Option B
Summarizing the high-level role of an `INT 21h` file-open routine.

### Option C [CORRECT]
Computing exact 20-bit segment wrap-around and carry flags mentally across multi-step assembly chains.

### Option D
Formatting Markdown tables comparing asset formats.

### Explanation
LLMs do not execute x86 ALU flags deterministically. Arithmetic, checksums, and pointer math must be offloaded to Python or `unicorn` micro-emulation.

===

## Q2
Why does static disassembly alone often fail to explain VGA raster effects or Sound Blaster DMA audio?

### Option A
DOS games never use hardware ports for video or audio.

### Option B [CORRECT]
Hardware timing, VBlank polling (`0x3DA`), and asynchronous IRQ callbacks depend on cycle-accurate runtime behavior.

### Option C
Ghidra deletes all `IN` and `OUT` instructions during import.

### Option D
VGA hardware only works in 64-bit Protected Mode.

### Explanation
Static code shows which I/O ports are accessed, but exact visual timing, PIT timer frequencies, and IRQ-driven DMA transfers require controlled runtime observation in an emulator.

===

## Q3
What is the recommended way to verify an AI agent's claim about a 25-instruction checksum or decryption loop?

### Option A
Ask the agent to re-read the assembly twice and vote on its own answer.

### Option B [CORRECT]
Run those exact machine-code bytes in `unicorn` micro-emulation against concrete test vectors.

### Option C
Assume the claim is `PROVEN` if the function name sounds plausible.

### Option D
Skip verification if the binary is smaller than 100 KB.

### Explanation
Micro-emulating the isolated machine bytes with `unicorn` executes the real x86 instructions in milliseconds and provides deterministic input/output proof.

===

## Q4
How should an autonomous RE specification handle routines in an overlay or late-game level that were never reached during runtime?

### Option A
Fabricate plausible behavior based on similar games from the same era.

### Option B
Delete those routines from `routines.json` so coverage looks like 100%.

### Option C [CORRECT]
Preserve them honestly as `UNRESOLVED` (or `HYPOTHESIS` if partially analyzed) with the exact blocker documented.

### Option D
Mark them as `PROVEN` so the pipeline can finish without warnings.

### Explanation
Honest completeness reporting is a core best practice. Explicitly documenting `UNRESOLVED` gaps prevents downstream engineers from building on unverified assumptions.

===

## Q5
Which anti-pattern most commonly ruins multi-agent autonomous reverse engineering runs?

### Option A
Using `Xvfb` with `dosbox-x` for headless memory dumps.

### Option B
Keeping `original/` read-only and tagging findings with epistemic confidence.

### Option C [CORRECT]
Dumping tens of thousands of raw assembly lines into one shared context without an index or verification gate.

### Option D
Running human-in-the-loop checkpoints after Phase 1 and Phase 3.

### Explanation
Context pollution and lack of verification cause agents to forget early constraints, confuse segment offsets, and compound hallucinations across phases.
