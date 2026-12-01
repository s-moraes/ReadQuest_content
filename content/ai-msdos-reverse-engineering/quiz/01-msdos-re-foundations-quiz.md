## Q1
Why should an AI agent never be asked to parse a raw 64 KB hex dump directly in its prompt?

### Option A
Hex dumps are encrypted by Linux terminals before reaching the model.

### Option B [CORRECT]
LLMs hallucinate offsets and arithmetic over large raw byte streams instead of computing deterministically.

### Option C
MS-DOS executables cannot be represented in hexadecimal format.

### Option D
Ghidra refuses to run if hex dumps are present in the workspace.

### Explanation
LLMs are pattern-recognition systems, not deterministic CPUs. Having an agent write a Python `struct` or `r2pipe` script to extract exact offsets prevents hallucinated addresses and math errors.

===

## Q2
What happens if you run static disassembly on a PKLITE-packed MS-DOS `.EXE` without unpacking it first?

### Option A
Ghidra automatically decrypts every custom packer in real time.

### Option B
The CPU switches into 64-bit Long Mode during static analysis.

### Option C [CORRECT]
You only disassemble the small decompression stub and miss the actual game code.

### Option D
The `MZ` header is permanently deleted from the original file.

### Explanation
Packed executables (PKLITE, LZEXE, EXEPACK) store the real game code compressed inside the binary. Static analysis before unpacking only sees the ~2 KB decompression stub.

===

## Q3
In 8086 Real Mode, what physical address does `1020:0000` resolve to?

### Option A
`0x01020`

### Option B
`0x10020`

### Option C [CORRECT]
`0x10200`

### Option D
`0x20000`

### Explanation
Physical address in 16-bit Real Mode is `(Segment << 4) + Offset`. Here `(0x1020 << 4) + 0x0000 = 0x10200`, which is the exact same physical byte as `1000:0200`.

===

## Q4
Why is headless CLI tooling (`analyzeHeadless`, `r2pipe`, `Xvfb` + `dosbox-x`) essential for AI-driven RE on Linux?

### Option A
GUI tools cannot open 16-bit `MZ` binaries on Linux.

### Option B
Headless tools bypass copyright protections automatically.

### Option C
`dosbox-x` only compiles on Linux when X11 is uninstalled.

### Option D [CORRECT]
AI agents operate in a terminal and need scriptable, non-interactive commands that emit structured logs and JSON.

### Explanation
Terminal-based AI agents cannot reliably click GUI menus. Scriptable CLI tools allow deterministic automation, batch exports (`routines.json`), and reproducible verification.

===

## Q5
In a clean-room Google Antigravity RE workspace, how should the `original/` directory be treated?

### Option A [CORRECT]
Strictly read-only, with SHA-256 hashes recorded so primary artifacts are never modified or contaminated.

### Option B
As a scratch folder where agents overwrite `.EXE` files during unpacking.

### Option C
Mount it directly as `/` inside DOSBox-X with full write access.

### Option D
Delete it immediately after Phase 1 so agents save disk space.

### Explanation
Keeping `original/` strictly read-only preserves cryptographic provenance and ensures unpacked binaries, scripts, and logs in `extracted/` and `evidence/` can always be traced back to untouched source files.

===

## Q6
If a DOS game's `MZ` stub points to an `LE` header (`4C 45`) and references `DOS/4GW`, which Ghidra processor profile should your pipeline select?

### Option A
`x86:LE:16:Real`

### Option B [CORRECT]
`x86:LE:32:default`

### Option C
`ARM:LE:32:v7`

### Option D
`x86:LE:16:Protected`

### Explanation
DOS/4GW and PMODE/W switch the CPU into 32-bit Protected Mode and execute a 32-bit Linear Executable (`LE`) payload. Disassembling it with a 16-bit Real Mode profile produces corrupted instructions.

===

## Q7
In Watcom C/C++'s default register calling convention, where are the first four integer arguments passed?

### Option A
Pushed right-to-left on the stack above `[BP+4]`.

### Option B
Stored in the VGA palette ports `0x3C8` and `0x3C9`.

### Option C [CORRECT]
In registers `EAX`, `EDX`, `EBX`, and `ECX` (or 16-bit `AX`, `DX`, `BX`, `CX`).

### Option D
Written to a temporary file via `INT 21h`.

### Explanation
Watcom C/C++ passes up to four arguments in `EAX`, `EDX`, `EBX`, `ECX` before spilling additional arguments onto the stack—a key fingerprint when analyzing 1990s DOS games.

===

## Q8
Why do classic MS-DOS action games hook `INT 09h` (Keyboard IRQ1) via `INT 21h / AH=25h` instead of polling BIOS `INT 16h`?

### Option A
BIOS `INT 16h` only works in 32-bit Protected Mode.

### Option B
`INT 09h` automatically unpacks PKLITE executables.

### Option C [CORRECT]
A custom `INT 09h` ISR tracks simultaneous multi-key presses and key-release scancodes in real time.

### Option D
`INT 16h` disables the VGA Mode 13h framebuffer.

### Explanation
Standard BIOS keyboard routines only buffer one keystroke at a time and cannot detect held keys simultaneously (such as Move Right + Jump). Hooking `INT 09h` gives direct access to raw make/break scancodes.
