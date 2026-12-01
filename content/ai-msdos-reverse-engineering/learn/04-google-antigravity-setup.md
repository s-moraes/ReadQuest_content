# Setting Up Google Antigravity on Linux for RE

Google Antigravity provides the orchestration layer—terminal execution, subagents, custom skills, `/swarm` multi-agent boards, and `/goal` autonomous loops—that turns standalone Linux RE tools into a coordinated reverse engineering system.

---

## 1. Workspace Structure for Clean-Room RE

Organize your Linux workspace so raw binaries, generated scripts, and verified knowledge never mix uncontrollably:

```text
dos-re-workspace/
├── original/          # Read-only original game files + SHA-256 manifest
├── tools/             # Deterministic Python/bash analysis scripts
├── extracted/         # Unpacked binaries, assets, memory dumps
├── evidence/          # Disassembly exports, traces, Finding Records
├── registry/          # Append-only canonical specs & verified facts
└── AGENTS.md          # Project rules, clean-room & tool conventions
```

**Rule of Thumb:** Treat `original/` as immutable. Agents should only read from `original/` and write all unpacked binaries, scripts, and logs to `extracted/` and `evidence/`.

---

## 2. Modularizing RE Phases with Antigravity Skills

Instead of writing a 5,000-word mega-prompt, encode each reverse engineering discipline into an Antigravity **Skill** (`SKILL.md`). Skills load on demand, keeping the agent's context window clean:

| Skill Name | Responsibility | Key Outputs |
| :--- | :--- | :--- |
| `msdos-re-source-inventory` | Hash files, classify EXE/OVR/assets | `inventory.json` |
| `msdos-re-x86-binary-analysis` | Parse MZ headers, segments, interrupts | `binary_arch.json` |
| `msdos-re-static-analysis` | Headless disassembly & call graphs | `routines.json` |
| `msdos-re-asset-analysis` | Decode sprites, palettes, audio, maps | `assets_spec.md` |
| `msdos-re-runtime-observation` | Headless DOSBox-X traces & RAM dumps | `runtime_log.json` |
| `msdos-re-independent-verification` | Re-derive claims from primary bytes | `verification.json` |

---

## 3. Sandboxing & Safety Controls

Reverse engineering untrusted or vintage binaries requires clear boundaries:

- **No Network Access Needed:** Standard Antigravity sandbox mode (`BypassSandbox: false`) blocks outbound network calls while allowing full read/write access inside the workspace. Keep RE agents sandboxed.
- **Emulation Inside Sandbox:** Run `dosbox-x` and `unicorn` strictly against the workspace directory. Never mount `/home` or `/` as a DOS `C:\` drive—mount only a dedicated `./dos_run/` folder so a buggy or self-modifying DOS binary cannot touch host files.
- **Deterministic Tooling:** Prefer invoking `python3 tools/parse_mz.py` directly rather than complex shell pipelines so commands remain predictable and auditable.

---

## 4. Configuring `AGENTS.md` for Rigor

Place a concise `AGENTS.md` in the workspace root to enforce non-negotiable rules across every subagent and swarm worker:

```markdown
# Project RE Rules
1. Never guess file offsets or opcodes from memory.
2. Every technical claim must cite: file, offset, tool output.
3. Tag all findings: PROVEN, INFERRED, HYPOTHESIS, or UNRESOLVED.
4. Keep `original/` strictly read-only.
```
