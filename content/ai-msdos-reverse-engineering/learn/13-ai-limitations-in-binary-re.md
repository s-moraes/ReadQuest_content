# Hard Limitations of AI in Binary Reverse Engineering

Even the strongest frontier models paired with Google Antigravity face **structural limits** when reverse engineering MS-DOS binaries. Recognizing these limits upfront prevents wasted tokens and false confidence.

---

## 1. Context Window Exhaustion on Large Binaries

A modest 300 KB DOS executable expands to **100,000+ lines of assembly**. No LLM can hold an entire game's disassembly in active context at once.
- **Symptom:** The agent loses track of global variables (`DS:[0x4210]`) defined in an earlier file and invents conflicting meanings.
- **Mitigation:** Index-first JSON catalogs (`routines.json`) + per-subsystem subagents.

---

## 2. Hallucinated Math & Pointer Arithmetic

LLMs predict probable tokens; they do not natively execute x86 carry flags (`CF`), `ADC` instructions, or 20-bit segment wrap-around.
- **Symptom:** An agent reads `mov ax, 0x1000; add ax, 0x0240` and misstates the resulting segment or byte offset in a 10-step chain.
- **Mitigation:** Offload **100% of arithmetic, CRC, and decompression** to Python or `unicorn` micro-emulation.

---

## 3. Timing-Sensitive Hardware & Interrupt Races

Classic DOS games often rely on cycle-exact hardware tricks:
- **Vertical Retrace (`0x3DA`):** Polling `IN AL, DX` for VGA VBlank or mid-frame palette splits (raster effects).
- **PIT Timer (`INT 08h` / `0x40-0x43`):** Reprogramming the Programmable Interval Timer to 120 Hz or 1193 Hz for AdLib/PC Speaker music.
- **DMA Sound Blaster Transfers:** Asynchronous IRQ5/IRQ7 callbacks.

Static disassembly shows *what* ports are written, but an AI cannot easily deduce exact visual timing without frame-by-frame emulator observation.

---

## 4. Obfuscation, Anti-Debug & Disk Copy Protection

Early 1990s games frequently included:
- **Manual/Codewheel Checks:** Prompts asking for word X on page Y, or encrypted checksums over `INT 13h` raw floppy sectors.
- **Anti-Debug Tricks:** Overwriting `INT 01h` (single-step) or `INT 03h` (breakpoint) vectors, or checking BIOS CRC bytes.
- **Custom VM Bytecode:** Some engines (like Sierra SCI or LucasArts SCUMM) compile game logic into a proprietary interpreter bytecode; you must first reverse engineer the **VM** before the game scripts make sense.

---

## 5. Missing Coverage on Unreachable Paths

Autonomous runtime bots rarely reach **Level 12's final boss** or secret cheat menus in a 60-second headless run. Without human save-states or scripted level-warps, late-game routines remain `HYPOTHESIS` or `UNRESOLVED`.
