# Tuya T5 AI Blind Navigator — Wiki

AI-powered navigation aid for blind users on the [Tuya T5AI Dev Board](https://developer.tuya.com/en/docs/iot-device-dev/T5-E1-IPEX-development-board?id=Ke9xehig1cabj).

> Press button → camera captures the scene → OpenAI vision describes what's ahead → spoken aloud + streamed on the LCD as readable text.

## Pages

- **[Architecture](Architecture)** — data flow, threading, state machine
- **[Cloud Options](Cloud-Options)** — Tuya Cloud vs. local proxy vs. direct OpenAI
- **[Hardware](Hardware)** — T5 board pinout, GC2145 camera, ILI9488 display
- **[Build and Flash](Build-and-Flash)** — toolchain setup, common gotchas
- **[Proxy Setup](Proxy-Setup)** — Flask proxy install + systemd
- **[Use Cases](Use-Cases)** — gesture-to-prompt map (currency, MRP, medication, etc.)
- **[Sensors Roadmap](Sensors-Roadmap)** — mmWave + ToF + haptic plan for v2.5
- **[Lessons Learned](Lessons-Learned)** — TLS handshake dive, MemFault crash, SIGPIPE flash failure, and other rabbit holes

## Quick links

- Source code: https://github.com/Techposts/tuya-t5-blind-navigator
- TuyaOpen SDK: https://github.com/tuya/TuyaOpen
- T5AI Board reference: [Tuya developer docs](https://developer.tuya.com/en/docs/iot-device-dev/T5-E1-IPEX-development-board?id=Ke9xehig1cabj)
- OpenAI API: https://platform.openai.com

## Project status

**Prototype**, not production. See the README for known limitations.
What works end-to-end today: button + touch trigger, camera capture,
OpenAI vision (gpt-4o-mini), text response on screen, audio response
via gpt-4o-mini-tts. What's planned next: mmWave + ToF + haptic for
always-on obstacle detection, voice wake word, and an on-device fallback
for offline scenarios.
