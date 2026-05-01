# Flash a Prebuilt Release

The fastest way to try the device — no source-build, no toolchain, just
download a `.bin` and write it to the board.

## You'll need

- A **Tuya T5AI Dev Board** with the 3.5" LCD + camera sub-board attached
- A **USB-C cable** (data + power, not power-only)
- A computer with Python 3 + `pip` (Linux, macOS, or Windows with WSL2)
- ~10 minutes
- A network and a place to run the [proxy](Proxy-Setup) (or a Tuya Cloud
  setup — see [Cloud Options](Cloud-Options))

## 1. Download the binary

Grab the latest release from <https://github.com/Techposts/tuya-t5-blind-navigator/releases>.

You're looking for the `blind_navigator_QIO_*.bin` asset. Each release also
publishes a **SHA-256 checksum** in the release notes — verify it matches:

```bash
shasum -a 256 blind_navigator_QIO_*.bin
```

## 2. Install Tuya's flashing tool

The tool ships with the TuyaOpen SDK:

```bash
git clone --depth 1 https://github.com/tuya/TuyaOpen.git ~/TuyaOpen
```

Or use the official **web flasher** (no install): <https://tuyaopen.ai/tools>
(Chrome / Edge with WebSerial).

## 3. Connect the board

Plug the board in via USB-C.

| OS | Port name |
|---|---|
| Linux | `/dev/ttyUSB0` (flash) + `/dev/ttyUSB1` (debug) |
| macOS | `/dev/cu.usbmodem*` |
| Windows | `COMx` |

If `/dev/ttyUSB*` doesn't show on Linux:
```bash
sudo apt install linux-modules-extra-$(uname -r)
sudo modprobe ch341 cdc_acm
sudo usermod -aG dialout $USER   # log out and back in
```

## 4. Flash (use 460800 baud)

⚠ **Use 460800 baud, not 921600.** Higher baud rates corrupt writes silently.

```bash
python3 ~/TuyaOpen/tools/tyutool/tyutool_cli.py write \
    -d t5ai \
    -p /dev/ttyUSB0 \
    -b 460800 \
    -f ./blind_navigator_QIO_*.bin
```

When you see `[INFO]: Waiting Reset ...`, **press the RST button** on the
board. The flasher then erases, writes, CRC-checks, and reboots:

```
[INFO]: sync baudrate 460800 success
[INFO]: Erase flash success
[INFO]: Write flash success
[INFO]: CRC check success
[INFO]: Reboot done
[INFO]: Flash write success.
```

⚠ **Don't pipe the flasher output through `head` / `tail` / `grep`.** A
SIGPIPE from the early-closed consumer will kill the flasher mid-write
and corrupt the chip. Always redirect to a file:

```bash
python3 ~/TuyaOpen/tools/tyutool/tyutool_cli.py write ... > flash.log 2>&1
tail -8 flash.log
```

## 5. Configure your secrets

The release binary is pre-built with placeholder values for Wi-Fi and the
proxy IP. To make it actually work:

**Option A — Tuya Cloud** ([Cloud Options A](Cloud-Options)) — uses Tuya's
device cloud + free developer license. Requires a Tuya developer account
and product registration. Best for production; this firmware doesn't
implement Option A directly (it's an Option B build).

**Option B — Local proxy** ([Cloud Options B](Cloud-Options)). You'll need
to:

1. Run [`openai_proxy.py`](Proxy-Setup) on a machine on your Wi-Fi.
2. Rebuild from source ([Build and Flash](Build-and-Flash)) with your
   actual SSID / password / API key / proxy IP in `nav_config.h`.

> **Why rebuild?** The release binary has placeholder Wi-Fi creds and a
> placeholder proxy IP. There's no over-the-air config flow yet (planned
> as a v0.2 feature — captive-portal Wi-Fi setup + nav_config via touch
> screen).

## 6. First boot

Right after a successful flash, the board reboots and shows:

| Element | Initial state |
|---|---|
| Top-left | `📶 offline` (grey) |
| Top-right | (blank IP) |
| Bionic eye | rotating cyan rings + glowing pupil |
| State label | `BOOTING` then `CONNECTING` then `READY` |
| Bottom panel | `Press button or tap screen` |

When Wi-Fi attaches, the top-left turns **green** and shows the IP.

Press **KEY** (next to RST) — state cycles
`LOOKING` → `ANALYZING` → `SPEAKING` → `READY` and the response appears
in the bottom panel + plays through the speaker.

If you see `ERROR` (red), the most common cause is the proxy isn't
reachable — see [Lessons Learned §2](Lessons-Learned) for the subnet-
isolation trap.

## Watching debug logs

```python
import serial, time, re
s = serial.Serial("/dev/ttyUSB1", 460800, timeout=0.3)
t = time.time()
while time.time() - t < 30:
    d = s.read(8192)
    if d: print(re.sub(r"\x1b\[[0-9;]*m", "", d.decode("utf-8", errors="replace")), end="")
s.close()
```

What to look for:

| Log line | Meaning |
|---|---|
| `Wi-Fi try: ...` / `Wi-Fi OK ip=...` | Wi-Fi attaching (good) |
| `JPEG frame captured, len: 56787` | Camera capture working |
| `Sending HTTP POST request to <PROXY>` | Proxy reach attempt |
| `proxy POST ... failed: st=2 http=0` | Proxy unreachable — fix network |
| `MemFault` | Crash; decode with `addr2line` (see Build and Flash) |

## Need to build from source

That's [Build and Flash](Build-and-Flash). Takes ~3 minutes after toolchain
is set up. Recommended for any actual use because it bakes your Wi-Fi +
proxy IP + API key into the firmware.

## Related pages

- [Cloud Options](Cloud-Options) — Tuya Cloud vs. local proxy
- [Proxy Setup](Proxy-Setup) — how to run the local Flask proxy
- [Use Cases](Use-Cases) — what each gesture does
- [Lessons Learned](Lessons-Learned) — TLS, subnet, MemFault, SIGPIPE
