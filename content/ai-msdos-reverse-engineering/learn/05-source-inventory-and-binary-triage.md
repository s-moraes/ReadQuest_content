# Phase 1: Source Inventory & Binary Triage

Every autonomous reverse engineering pipeline must begin with **Source Inventory & Triage**. Before disassembling a single instruction, an Antigravity agent should catalog every file in `original/`, verify cryptographic integrity, and determine the exact binary topology.

---

## Step 1: Cryptographic Hashing & File Classification

An agent writes a small Python script (`tools/inventory.py`) to scan `original/` and emit `evidence/inventory.json` containing:
- Relative path, byte size, and **SHA-256 hash** (to detect duplicate or patched versions).
- First 16 magic bytes (`4D 5A` for `MZ`, `52 49 46 46` for `RIFF`, etc.).
- Shannon entropy (high entropy $\approx 7.5\text{–}8.0$ flags compressed/encrypted packs or packed `.EXE`s).

---

## Step 2: Parsing the `MZ` Header Deterministically

Never let an AI "eyeball" an `MZ` header from `xxd`. Have the agent parse the 28-byte standard `MZ` header with Python's `struct` module:

```python
import struct

with open("original/GAME.EXE", "rb") as f:
    hdr = f.read(28)

magic, last_pg, pages, relocs, hdr_para, min_alloc, \
    max_alloc, init_ss, init_sp, csum, init_ip, \
    init_cs, reloc_off, ovl = struct.unpack("<14H", hdr)

exe_img_size = (pages - 1) * 512 + (last_pg or 512)
hdr_bytes = hdr_para * 16
print(f"CS:IP = {init_cs:04X}:{init_ip:04X}, "
      f"Header={hdr_bytes}B, ImageEnd={exe_img_size}B")
```

### What `ImageEnd` Reveals
If the actual file size on disk is **larger** than `exe_img_size`, the trailing bytes are either:
1. **Embedded overlays** or appended asset packs (very common in DOS games).
2. **DOS extender payload** (e.g., `LE`/`LX` linear executable appended to a 16-bit `MZ` stub).

---

## Step 3: Detecting & Unpacking Compressors

Before static analysis, the triage script checks entry-point bytes (`hdr_bytes + (init_cs << 4) + init_ip`) against known packer signatures:

| Packer | Typical Signature / Clue | Linux Unpacking Strategy |
| :--- | :--- | :--- |
| **PKLITE** | `"PKLITE Copr."` at offset `0x1E` | `unp` or DOSBox-X dump at OEP |
| **LZEXE** | `"LZ91"` or `"LZ09"` in header | `unlzexe` or emulator OEP dump |
| **EXEPACK** | `"RB"` at end of stub | `exepack` Python unpacker |
| **Custom Stub** | High entropy + tight `rep movsb` loop | Breakpoint after stub in DOSBox-X |

**OEP (Original Entry Point) Dumping:** When no standalone Linux unpacker exists, the agent runs the binary in DOSBox-X, lets the decompression stub finish in RAM, and dumps the clean, unpacked 16-bit image from memory into `extracted/GAME_unpacked.exe`.
