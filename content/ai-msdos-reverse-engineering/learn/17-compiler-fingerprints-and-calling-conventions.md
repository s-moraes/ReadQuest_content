# Compiler Fingerprints & 16-Bit Calling Conventions

MS-DOS games were rarely written 100% in assembly. Most were compiled in **C or C++** (Borland Turbo C, Microsoft C, Watcom C) with hand-written assembly only for tight inner loops (sprite blitters, audio mixers).

Teaching an AI agent to recognize the **compiler fingerprint** immediately reveals calling conventions, stack layouts, and standard library routines (`malloc`, `fread`, `memcpy`).

---

## Common MS-DOS Compiler Fingerprints

| Compiler | Typical Runtime Strings / Clues | Default Calling Convention |
| :--- | :--- | :--- |
| **Borland Turbo C / C++** | `"Borland C++ - Copyright..."` | `cdecl` (caller cleans stack) |
| **Microsoft C (MSC 6/7)** | `"MS Run-Time Library"` | `cdecl` or `pascal` (callee cleans) |
| **Watcom C/C++ (16/32)** | `"WATCOM C/C++"` or `WSTUB` | **Register-based** (`AX/DX/BX/CX`) |
| **Pure MASM / TASM** | No CRT startup; custom `INT 21h` | Ad-hoc register passing |

---

## Reading 16-Bit Stack Frames

In standard 16-bit `cdecl`, arguments are pushed **right-to-left** onto the stack, and the callee sets up a `BP` frame:

```asm
push bp
mov  bp, sp
sub  sp, 0x08        ; 8 bytes of local variables
mov  ax, [bp + 0x04] ; 1st argument (NEAR call)
; Note: for FAR calls (RETF), CS is also pushed,
; so the 1st argument is at [bp + 0x06]!
```

### The `NEAR` vs. `FAR` Memory Model Trap
DOS compilers supported multiple memory models (`Tiny`, `Small`, `Compact`, `Medium`, `Large`, `Huge`).
- **`RET` (`0xC3`):** Near return—pops 2 bytes (`IP`). Arguments start at `[BP+4]`.
- **`RETF` (`0xCB`):** Far return—pops 4 bytes (`IP` + `CS`). Arguments start at `[BP+6]`.

If an AI agent misidentifies a `FAR` function as `NEAR`, every parameter offset (`[BP+6]`, `[BP+8]`) will be off by 2 bytes!

---

## Watcom's Register Calling Convention

Watcom C (famous for powering *Doom*, *Duke Nukem 3D*, and *Descent*) passes the first four integer/pointer arguments in **registers** rather than on the stack:
- **1st arg:** `EAX` (or `AX`)
- **2nd arg:** `EDX` (or `DX`)
- **3rd arg:** `EBX` (or `BX`)
- **4th arg:** `ECX` (or `CX`)
- **5th+ args:** Pushed on the stack.

When an AI agent sees a function reading `EAX` and `EDX` before writing to them—with no `push`/`pop` argument setup at the call site—it is almost certainly **Watcom register calling convention**.
