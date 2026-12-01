# The Linux Reverse Engineering Toolchain

Linux is an ideal host OS for AI-driven MS-DOS reverse engineering. Every major disassembler, emulator, and binary inspection utility on Linux can be invoked **headlessly from the command line**, piped into JSON/text logs, and orchestrated by AI agents without clicking through GUI dialogs.

---

## Core Linux Tool Stack

| Layer | Recommended Tools | Role in Autonomous Pipeline |
| :--- | :--- | :--- |
| **Binary Triage** | `file`, `strings`, `xxd`, `sha256sum` | Hashing, magic bytes, ASCII/UTF-16 string extraction |
| **Unpacking** | `dosbox-x` (dump), `unp` / Python | Decompressing PKLITE, LZEXE, or UPX stubs |
| **Disassembly** | Ghidra (`analyzeHeadless`), `rizin`/`r2` | Batch disassembly, call graphs, x86 decompilation |
| **Emulation** | `dosbox-x`, `qemu-system-i386`, `dosemu2` | Running the game, logging interrupts, dumping RAM |
| **Scripting** | Python 3 (`struct`, `capstone`, `unicorn`) | Custom header parsers, asset decoders, micro-emulation |
| **Headless Display** | `Xvfb`, `imagemagick`, `ffmpeg` | Capturing VGA frames without a physical monitor |

---

## Why Headless CLI Matters for AI Agents

An AI agent operating in a terminal cannot reliably click menus in a GUI debugger. Every tool in your Linux stack must support **scriptable, non-interactive execution**:

### 1. Ghidra Headless (`analyzeHeadless`)
Ghidra runs on Linux without X11 and executes Java/Python post-scripts to export functions, strings, and cross-references as JSON:

```bash
analyzeHeadless ./ghidra_proj DosGame \
  -import ./unpacked/GAME.EXE \
  -processor x86:LE:16:Real \
  -postScript ExportFunctionsJson.py \
  -deleteProject
```

### 2. Radare2 / Rizin (`r2pipe`)
`rizin` (or `radare2`) opens 16-bit MZ binaries in milliseconds and lets an agent query instructions via Python:

```python
import r2pipe

r2 = r2pipe.open("unpacked/GAME.EXE", flags=["-b", "16"])
r2.cmd("aaa")
funcs = r2.cmdj("aflj")
print(f"Discovered {len(funcs)} functions")
```

### 3. Unicorn Engine (Micro-Emulation)
When an agent finds a suspicious 30-instruction decryption or checksum loop, it does not need to boot the whole game. Using `unicorn` in Python, the agent can emulate just those 30 bytes of 16-bit x86 against test inputs and verify its hypothesis in 10 milliseconds.

---

## Installing & Verifying the Environment

Before starting an autonomous RE campaign, verify that your Linux environment has deterministic versions of your tools:

```bash
# Check core utilities and Python bindings
which sha256sum strings xxd objdump rizin dosbox-x Xvfb
python3 -c "import capstone, unicorn, PIL; print('OK')"
```

Keeping tool outputs in structured JSON or CSV inside a dedicated `evidence/` directory ensures every subsequent AI agent reads exact facts rather than re-running expensive scans.
