## Q1
During Phase 1 (Source Inventory & Triage), what does it indicate if an `MZ` `.EXE` file on disk is larger than the image size calculated from its header?

### Option A
The file is corrupted and cannot execute under MS-DOS.

### Option B [CORRECT]
The binary likely contains trailing overlays, appended asset packs, or a DOS extender payload.

### Option C
The binary is actually a `.COM` file disguised with an `MZ` signature.

### Option D
The Linux filesystem added extra padding bytes to align the executable.

### Explanation
The `MZ` header specifies the exact size of the loadable 16-bit image (`pages` and `last_page_bytes`). Extra bytes past `ImageEnd` commonly hold disk overlays, appended `.DAT` archives, or a 32-bit DOS/4GW (`LE`) payload.

===

## Q2
Why does Phase 2 export a compact `routines.json` index instead of feeding the full disassembly into the AI's context?

### Option A
Ghidra cannot export assembly text on Linux.

### Option B
JSON files run faster inside DOSBox-X than `.asm` files.

### Option C [CORRECT]
It lets the agent scan hundreds of functions cheaply and load full disassembly only for high-value targets.

### Option D
`routines.json` automatically converts 16-bit x86 into playable Python code.

### Explanation
This index-first pattern prevents context window exhaustion. An agent inspects the compact JSON index (callers, callees, interrupts, string refs) and requests detailed disassembly one routine at a time.

===

## Q3
How do AI agents typically detect whether a 768-byte block is a raw Mode 13h VGA palette?

### Option A
All 768 bytes must be ASCII characters between `A` and `Z`.

### Option B [CORRECT]
Values represent 256 RGB triplets where every byte falls in the 6-bit DAC range `0x00..0x3F`.

### Option C
The block always starts with the string `"PALETTE256"`.

### Option D
Every fourth byte is an alpha transparency channel fixed to `0xFF`.

### Explanation
Standard VGA DAC hardware uses 6 bits per color channel (`0..63`, or `0x00..0x3F`). A 768-byte (`256 * 3`) table whose bytes never exceed `0x3F` is a strong signature of a raw VGA palette.

===

## Q4
In Phase 4, how does differential memory analysis locate an unknown variable like player X-coordinate?

### Option A
By running `strings` on the unpacked `.EXE` file.

### Option B
By recompiling the `.EXE` with GCC `-g` debug symbols.

### Option C [CORRECT]
By diffing two DOSBox-X RAM snapshots taken before and after a controlled movement input.

### Option D
By inspecting the `MZ` relocation table for variable names.

### Explanation
Capturing `ram_t0.bin` while still and `ram_t1.bin` after pressing Right Arrow lets a Python script filter for integers that changed monotonically, then cross-reference those RAM offsets back to static code.

===

## Q5
What is the purpose of linking Phase 2 (`INT 21h` static calls) to Phase 3 (Asset Extraction)?

### Option A
To replace DOSBox-X with a web browser.

### Option B [CORRECT]
Tracing file read sizes and buffer loops in code reveals exact asset header structures without blind guessing.

### Option C
`INT 21h` automatically converts `.DAT` files into `.PNG` images.

### Option D
It removes the need to verify decoded sprites visually.

### Explanation
Code-to-asset correlation shows the exact byte counts, struct fields, and decompression loops the game itself uses to load `.DAT` or `.PAK` files, eliminating trial-and-error guessing.
