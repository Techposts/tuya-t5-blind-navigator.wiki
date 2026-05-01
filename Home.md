# Tuya T5 AI Blind Navigator — Wiki

AI-powered navigation aid for blind users on the [Tuya T5AI Dev Board](https://developer.tuya.com/en/docs/iot-device-dev/T5-E1-IPEX-development-board?id=Ke9xehig1cabj).

> Press button → camera captures the scene → OpenAI vision describes what's ahead → spoken aloud + streamed on the LCD as readable text.

## Pages

- **[Roadmap](Roadmap)** — 6-phase plan to $50 OrCam-class device
- **[Flash a Prebuilt Release](Flash-Prebuilt)** — fastest way to try the device (no source build)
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

## TuyaOpen resources (official)

| What | URL |
|---|---|
| TuyaOpen home | <https://tuyaopen.ai> |
| Source code (GitHub) | <https://github.com/tuya/TuyaOpen> |
| Documentation | <https://tuyaopen.ai/docs/about-tuyaopen> |
| Quick-start | <https://tuyaopen.ai/docs/quick-start/enviroment-setup> |
| `tos.py` CLI guide | <https://tuyaopen.ai/docs/tos-tools/tos-guide> |
| **AI Agent Platform** | <https://tuyaopen.ai/docs/cloud/tuya-cloud/ai-agent/ai-agent-dev-platform> |
| **T5AI Board overview** | <https://tuyaopen.ai/docs/hardware-specific/tuya-t5/t5-ai-board/overview-t5-ai-board> |
| Pricing (free tier) | <https://tuyaopen.ai/pricing> |
| Where to buy | <https://tuyaopen.ai/get-hardware> |
| Discord | <https://discord.com/invite/yPPShSTttG> |
| Issues | <https://github.com/tuya/TuyaOpen/issues> |
