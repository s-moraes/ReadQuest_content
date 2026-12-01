# MS-DOS Architecture & Real-Mode Challenges

Before an AI agent can reverse engineer an MS-DOS game, it must contend with an architecture designed in the late 1970s and stretched to its absolute limits by 1990s game developers. Unlike modern ELF or PE binaries with clean symbol tables and flat virtual memory, DOS games are full of hardware tricks.

---

## 1. Executable Formats & Packers

MS-DOS games do not use a single binary format:

| Format | Magic / Signature | Typical Era | Key RE Challenge |
| :--- | :--- | :--- | :--- |
| **`.COM`** | None (raw flat binary) | Early 1980s | Loaded at `CS:0100h`; code and data freely mixed |
| **`MZ` `.EXE`** | `4D 5A` (`MZ`) | 1981–1994 | Relocation table, multiple segments, `SS:SP` setup |
| **Packed `MZ`** | PKLITE, LZEXE, EXEPACK | 1988–1995 | Real code is compressed; decompressed at runtime |
| **DOS Extender** | `LE` / `LX` (DOS/4GW) | 1992–1997 | 16-bit stub switches CPU to 32-bit Protected Mode |

If an agent runs static disassembly on a **PKLITE-packed** executable without unpacking it first, it will only analyze the 2 KB decompression stub and miss 99% of the game.

---

## 2. 16-Bit Segmented Addressing (`seg:off`)

In 8086 Real Mode, the CPU addresses 1 MB of RAM using 20-bit physical addresses computed from two 16-bit registers:

```text
Physical Address = (Segment * 16) + Offset
                 = (Segment << 4) + Offset
```

### Why This Breaks Naive Static Analysis
- **Aliasing:** `0x1000:0x0020` and `0x1002:0x0000` refer to the exact same physical byte (`0x10020`).
- **Dynamic `DS` / `ES`:** A routine might access `[BX+04]` without ever loading `DS` itself—meaning the caller sets `DS` dynamically. Static disassemblers often fail to resolve these cross-references (`xrefs`) automatically.
- **Near vs. Far Calls:** `CALL NEAR` pushes only `IP` (2 bytes); `CALL FAR` pushes `CS` and `IP` (4 bytes). Misidentifying a function's calling convention corrupts stack-frame analysis.

---

## 3. Overlays, Self-Modifying Code & Interrupts

### Disk Overlays (`.OVR`)
To fit a 1.5 MB game into 640 KB of conventional RAM, games swap code modules off disk into the same memory region on demand. Static tools cannot analyze overlay code unless the overlay loader is mapped first.

### Hardware & DOS Interrupts
Instead of shared libraries (`libc.so`), DOS games talk to the OS and hardware via software interrupts and direct I/O ports:

| Interface | Purpose | Example |
| :--- | :--- | :--- |
| **`INT 21h`** | DOS file I/O, memory alloc, exit | `AH=3Dh` (open file), `AH=3Fh` (read) |
| **`INT 10h`** | Video BIOS mode switching | `AX=0013h` (320x200, 256-color VGA) |
| **`INT 33h`** | Mouse driver API | `AX=0003h` (get position & buttons) |
| **`INT 08h`/`09h`** | Timer IRQ0 & Keyboard IRQ1 | Custom ISR hooks for smooth game loops |
| **`OUT 3C8h/3C9h`** | Direct VGA DAC palette writes | Bypassing BIOS for fast fade-ins |
| **`OUT 388h/389h`** | AdLib / OPL2 FM synthesis | Direct register writes for music/SFX |

### Self-Modifying Code & Copy Protection
Some games patch their own jump targets in RAM (e.g., for unrolled sprite blitters or anti-piracy checks). Static disassembly alone will show nonsense instructions until you observe the patched bytes in emulator memory.
