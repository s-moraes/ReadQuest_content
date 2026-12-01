# Packers, Disk Overlays & Copy-Protection Traps

Before an AI agent can build a clean call graph of an MS-DOS game, it must clear three classic 1990s obstacles: **executable compression**, **disk overlays**, and **anti-piracy checks**.

---

## 1. Executable Packers (PKLITE, LZEXE, EXEPACK)

To save expensive floppy-disk space, publishers compressed `.EXE` files with runtime packers. A packed binary wraps the original code in a tiny decompression stub:

```text
  [Disk: GAME.EXE] ──► [Decompression Stub] + [Compressed Payload]
                                │ (runs at startup)
                                ▼
  [RAM: Unpacked]  ──► [Original Game Code] ──► Jumps to OEP
```

### Why Packers Break AI Static Analysis
If an agent feeds a packed `.EXE` directly into Ghidra or Rizin, `routines.json` will contain **only 3 to 5 functions** (the unpacker loop) and zero game strings.

**Autonomous Fix:** In Phase 1, check entropy and packer signatures. Use Linux unpackers (`unp`, `unlzexe`) or boot the game in DOSBox-X until the stub jumps to the **Original Entry Point (OEP)**, then dump the clean image from RAM.

---

## 2. Disk Overlays (`.OVR`)

When a game's code exceeded 640 KB, compilers like Borland Turbo C split modules into **overlays** (`GAME.OVR` or appended to `GAME.EXE`).
- At runtime, calls to overlay functions trigger **`INT 3Fh`** (Borland's overlay interrupt).
- The overlay manager checks if the target segment is in RAM; if not, it loads the chunk from disk into a shared overlay buffer.
- **RE Impact:** Static tools see `INT 3Fh` followed by a module ID and offset instead of normal `CALL` targets. Agents must parse the overlay header table and map each overlay chunk separately.

---

## 3. Copy-Protection & Anti-Debug Traps

Many classic DOS games include obstacles that stall naive automated runs:
- **Manual / Codewheel Prompts:** The game halts at startup asking *"Enter word 4 on page 12."* An autonomous DOSBox-X runner will sit on this screen forever unless a scripted input or patched bypass is provided.
- **Raw Floppy Sector Reads (`INT 13h`):** Checking intentional bad sectors on physical floppies—which fail inside emulators unless disk images are mounted properly.
- **Anti-Debug Vector Clearing:** Overwriting `INT 01h` (single-step) or `INT 03h` (software breakpoint) to crash interactive debuggers.

Recognizing these patterns in Phase 1 prevents hours of debugging "why the game exited immediately" in Phase 4.
