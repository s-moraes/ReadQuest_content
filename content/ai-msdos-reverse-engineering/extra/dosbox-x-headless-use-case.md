# Scripted DOSBox-X Memory Dumping on Linux

When static disassembly hits a wall—such as packed code or dynamic jump tables—**DOSBox-X** gives your Antigravity agents a deterministic way to capture live RAM snapshots on Linux without manual GUI interaction.

---

## 1. Minimal Headless `run_trace.conf`

Create a dedicated config in `evidence/run_trace.conf` that disables audio output, sets fixed CPU cycles (for deterministic timing), and mounts **only** `./dos_run`:

```ini
[dosbox]
memsize=16

[cpu]
cycles=fixed 10000

[mixer]
nosound=true

[autoexec]
mount c ./dos_run
c:
```

---

## 2. Capturing Screenshots & RAM Under `Xvfb`

Run DOSBox-X inside a virtual X display (`Xvfb`) and drive inputs with `xdotool`:

```bash
Xvfb :99 -screen 0 640x480x24 &
XVFB_PID=$!
export DISPLAY=:99

dosbox-x -conf evidence/run_trace.conf -c "GAME.EXE" &
sleep 3
xdotool key Return
sleep 1
import -window root evidence/title_screen.png
kill $XVFB_PID
```

---

## 3. Diffing Memory Snapshots in Python

Once DOSBox-X's debugger or save-state dumps two 1 MB conventional RAM files (`ram_a.bin`, `ram_b.bin`), an agent runs a 15-line Python script to locate changing 16-bit game variables:

```python
import struct

a = open("evidence/ram_a.bin", "rb").read()
b = open("evidence/ram_b.bin", "rb").read()

for off in range(0, min(len(a), len(b)) - 2, 2):
    va, vb = struct.unpack_from("<HH", a, off)[0], \
             struct.unpack_from("<HH", b, off)[0]
    if va != vb and 0 < vb < 640:
        print(f"0x{off:05X}: {va} -> {vb}")
```

This turns hours of blind guessing into a 2-second candidate list.
