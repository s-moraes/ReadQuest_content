# Hardware I/O Ports, VGA Modes & Interrupt Vectors

In modern OSes, user-space games talk to graphics and audio through high-level drivers (Vulkan, ALSA). On MS-DOS, games had **bare-metal access** to hardware I/O ports and the CPU's Interrupt Vector Table (IVT).

For an AI reverse engineer, `IN` and `OUT` instructions are **high-signal landmarks**: they immediately pinpoint the renderer, input handler, and audio engine without needing any symbol names.

---

## 1. Graphics: Mode 13h vs. Planar Mode X

| Mode | Resolution | Memory Layout | Key Signature |
| :--- | :--- | :--- | :--- |
| **Mode 13h** | `320x200` (256 colors) | Linear 64 KB at `0xA000:0000` | `INT 10h` (`AX=0013h`), `rep movsb` |
| **Mode X** | `320x240` (256 colors) | 4 planar banks (page flipping) | `OUT 0x3C4` / `0x3C5` (Sequencer) |
| **Text Mode** | `80x25` (16 colors) | `0xB800:0000` (char + attr) | `INT 10h` (`AX=0003h`) |

### Key VGA Hardware Ports
- **`0x3C8` / `0x3C9` (DAC Palette):** Writing index to `0x3C8` followed by three 6-bit RGB values to `0x3C9` sets colors—used for fade-ins, damage flashes, and palette cycling.
- **`0x3DA` (Input Status #1):** Bit 3 (`test al, 0x08`) polls **Vertical Retrace (VBlank)** so frame updates sync to 70 Hz without screen tearing.

---

## 2. Audio: AdLib (OPL2) & Sound Blaster

- **AdLib / OPL2 FM Synth (`0x388` / `0x389`):** Port `0x388` selects a register (0–255); port `0x389` writes the value, with mandatory micro-delays (`in al, dx` loops) between writes.
- **Sound Blaster DSP (`0x220`–`0x22E`):** Base address `0x220` (configurable via `BLASTER` env var) + DMA channel (usually DMA 1) + IRQ (usually IRQ 5 or 7) for digitized `.VOC`/PCM sound effects.

---

## 3. Hooking the Interrupt Vector Table (`0x0000:0000`)

The first 1,024 bytes of RAM hold **256 4-byte `seg:off` pointers** for hardware and software interrupts. Games routinely hook three vectors via `INT 21h / AH=25h` (Set Vector):

| Vector | Hardware Event | Why Games Hook It |
| :--- | :--- | :--- |
| **`INT 08h`** | System Timer (IRQ0) | Reprogram PIT (`0x40`/`0x43`) for 60/70/140 Hz ticks |
| **`INT 09h`** | Keyboard (IRQ1) | Track simultaneous multi-key presses (BIOS misses them) |
| **`INT 1Ch`** | User Timer Tick | Lightweight per-tick music/animation callback |

**RE Tip:** Always check `INT 21h / AH=35h` (Get Vector) and `AH=25h` (Set Vector) in `routines.json`—they lead straight to the game's core timing and input loops.
