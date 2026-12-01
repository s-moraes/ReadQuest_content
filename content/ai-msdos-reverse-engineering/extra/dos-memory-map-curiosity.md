# Inside the 1MB Real-Mode Memory Map & Segment:Offset Traps

One of the fastest ways to trip up an AI coding agent during MS-DOS reverse engineering is **real-mode memory aliasing**. Unlike modern 64-bit Linux where pointers are flat virtual addresses, the Intel 8086 used 16-bit registers to reach 1 MB (`2^20` bytes) of memory.

---

## The 1 MB Real-Mode Map

```text
0x00000 - 0x003FF : Interrupt Vector Table (IVT, 256 vectors x 4B)
0x00400 - 0x004FF : BIOS Data Area (BDA)
0x00500 - 0x9FFFF : Conventional RAM (~640 KB: DOS, TSRs, Game)
0xA0000 - 0xBFFFF : Video RAM (0xA000:0000 = VGA Mode 13h)
0xC0000 - 0xFFFFF : Video BIOS, Expansion ROMs, System BIOS
```

---

## Why `1000:0200` == `1020:0000`

Because physical address = `(Segment << 4) + Offset`, shifting the segment up by `1` adds `16` bytes (`0x10`) to the physical address:

| Logical `seg:off` | Calculation | Physical Address |
| :--- | :--- | :--- |
| `1000:0200` | `(0x1000 << 4) + 0x0200` | `0x10200` |
| `1010:0100` | `(0x1010 << 4) + 0x0100` | `0x10200` |
| `1020:0000` | `(0x1020 << 4) + 0x0000` | `0x10200` |

### How DOS Games Exploit This
- **Normalized Huge Pointers:** A game allocating >64 KB arrays normalizes `seg:off` so `offset` stays `< 16`, letting it index huge buffers without 16-bit wrap-around.
- **Static Xref Blindness:** If Routine A writes to `1000:0200` and Routine B reads `1020:0000`, a naive static analyzer thinks they touch **unrelated memory**. Always normalize addresses to 20-bit physical offsets in your Python analysis scripts!
