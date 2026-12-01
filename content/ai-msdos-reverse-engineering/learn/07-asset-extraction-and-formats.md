# Phase 3: Asset Extraction & Proprietary Formats

MS-DOS games rarely store graphics, audio, or levels in standard `.PNG` or `.WAV` files. Instead, they pack everything into custom binary blobs (`.DAT`, `.PAK`, `.WAD`, `.VOL`) optimized for 1990s floppy disks and 640 KB RAM.

AI agents are extraordinarily effective at **Asset Reverse Engineering** because they can write a Python hypothesis script, render the output to `.PNG` or `.WAV`, and verify the result in seconds.

---

## Common MS-DOS Asset Patterns

| Asset Type | Typical Format | Key Signatures / Clues |
| :--- | :--- | :--- |
| **VGA Palette** | 768 bytes (`256 * 3`) | Values strictly in `0x00..0x3F` (6-bit DAC) |
| **Mode 13h Sprites** | Raw 8-bit indexed or RLE | Width/height `uint16` header + palette index bytes |
| **Planar EGA/VGA** | 4 bitplanes (16 colors) | Sequential bitplane strips, `0xA000` plane writes |
| **Tilemaps / Levels** | 2D `uint8`/`uint16` grids | Repeating tile IDs, header matching map dimensions |
| **Sound Blaster SFX** | Creative `.VOC` or raw PCM | `"Creative Voice File\x1A"` or 8-bit unsigned `0x80` silence |
| **AdLib Music** | `.IMF` / `.DRO` / custom | Pairs of `(OPL2_reg, value, delay)` |

---

## The Code-to-Asset Correlation Loop

Guessing a `.DAT` file format purely from hex bytes is slow and error-prone. Instead, link **Phase 2 (Static)** to **Phase 3 (Assets)**:

```text
  [1. Search routines.json for "SPRITES.DAT"]
                      │
                      ▼
  [2. Trace INT 21h/3Fh read sizes & buffer offsets]
     e.g., reads 6-byte header, then width * height bytes
                      │
                      ▼
  [3. AI writes Python decoder in tools/decode_sprites.py]
                      │
                      ▼
  [4. Render to PNG using extracted 6-bit->8-bit palette]
```

### Example: Converting a 6-Bit VGA Palette in Python
VGA hardware uses 6 bits per channel (`0..63`). To view extracted sprites cleanly on Linux, scale each channel to 8-bit RGB:

```python
def load_vga_palette(path):
    raw = open(path, "rb").read(768)
    # Scale 6-bit (0..63) to 8-bit (0..255)
    return [(b << 2) | (b >> 4) for b in raw]
```

---

## Handling Compression (RLE & LZSS)

Many DOS games compress levels and sprites with simple **Run-Length Encoding (RLE)** or **LZSS**:
- **Clue in disassembly:** A tight loop checking the high bit (`test al, 0x80` or `js repeat_run`) followed by `rep stosb` (repeat byte) vs. `rep movsb` (literal copy).
- **Verification:** Once the agent implements the decompressor in Python, it checks that the decompressed byte count matches the exact expected size (e.g., `320 * 200 = 64000` bytes for a full VGA screen).
