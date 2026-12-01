# DOS Extenders & 32-Bit Protected Mode (DOS/4GW, PMODE/W)

By 1993, classic 16-bit Real Mode (with its 640 KB conventional RAM ceiling and 64 KB segment limit) could no longer hold 3D textures, digitized audio, and complex AI. Game studios adopted **DOS Extenders**—allowing games to boot in 16-bit Real Mode and immediately switch the 386/486 CPU into **32-bit Protected Mode**.

For an AI reverse engineering pipeline, mistaking a DOS-extended binary for a standard 16-bit `MZ` game is a classic failure mode.

---

## Anatomy of a DOS-Extended Executable

Most 32-bit DOS games (`DOOM.EXE`, `DUKE3D.EXE`, `WC2.EXE`) start with a small 16-bit `MZ` stub that loads the extender (often `DOS4GW.EXE` or an embedded `PMODE/W` stub), followed by a **Linear Executable (`LE` or `LX`)** payload:

```text
+---------------------------------------+  Offset 0x0000
| 16-bit MZ Stub (loads DOS/4GW)        |
+---------------------------------------+  Offset e_lfanew (0x3C) -> LE offset
| LE / LX Header ("LE" = 4C 45)         |
|  - Flat 32-bit Objects (Code, Data)   |
|  - Fixup / Relocation Tables          |
+---------------------------------------+
| 32-bit Protected-Mode Game Code/Data  |
+---------------------------------------+
```

---

## Real Mode vs. 32-Bit Protected Mode

| Feature | 16-Bit Real Mode (`MZ`) | 32-Bit Protected Mode (`LE` / `LX`) |
| :--- | :--- | :--- |
| **Address Space** | 1 MB (`(seg << 4) + off`) | Up to 4 GB flat (`EAX`, `EBX`, `ESP`) |
| **Default Registers** | 16-bit (`AX`, `SI`, `BP`) | 32-bit (`EAX`, `ESI`, `EBP`) |
| **Pointer Math** | Segment wrap-around traps | Flat linear offsets (`0x00010000+`) |
| **DOS / BIOS Calls** | Direct `INT 21h` / `INT 10h` | DPMI (`INT 31h`) translation thunks |
| **Ghidra Processor** | `x86:LE:16:Real` | `x86:LE:32:default` |

---

## How AI Pipelines Detect & Handle `LE`/`LX` Binaries

1. **Header Check in Phase 1:** Your Python triage script reads `uint32` at offset `0x3C` (if `hdr_para >= 4`). If it points to `"LE"` (`4C 45`) or `"LX"` (`4C 58`), or if `strings` finds `"DOS/4GW"` or `"PMODE/W"`, flag the binary as **32-bit Protected Mode**.
2. **Switch Disassembler Profile:** Pass `-processor x86:LE:32:default` to Ghidra `analyzeHeadless` (or `-b 32` to `rizin`). Disassembling a `LE` payload in 16-bit mode produces garbage instructions.
3. **Watch for DPMI Thunks:** Protected-mode games cannot pass 32-bit pointers directly to 16-bit DOS `INT 21h`. They use `INT 31h` (`0x0300` Simulate Real Mode Interrupt) and low-memory transfer buffers—key landmarks for locating file I/O.
