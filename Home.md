# IRIS — Vision Co-Pilot · Wiki

> **Powered by [TuyaOpen](https://tuyaopen.ai/).** AI-powered visual navigation aid for blind and low-vision users on the [**Tuya T5AI Dev Board**](https://www.aliexpress.us/item/3256808428198925.html?pdp_npi=6%40dis%21USD%21US%20%24106.78%21US%20%2442.19%21%21%21755.13%21298.33%21%402101ceb717615579575237212d11be%2112000045956265390%21sh%21US%216281805244%21X%211%210%21&spm=a2g0o.store_pc_home.allitems_choice_2005577011180.1005008614513677&gatewayAdapt=glo2usa) ($42 hardware).

> Tap the screen → camera captures the scene → OpenAI vision emits a structured 5-line response (PATH STATUS / WHERE / ACTION / WHY / SPOKEN) → on-screen structured display + descriptive TTS audio.

## Latest release

🎉 **[v0.2.0 — IRIS UI redesign](https://github.com/Techposts/tuya-t5-blind-navigator/releases/tag/v0.2.0)** (2026-05-02). Full retina-scanner UI per Claude Design + per-state screens + custom typography + structured response display.

- Boot splash with eye revealed underneath, slowly rotating
- Idle: bionic eye + READY · LISTENING + Tap to navigate + ▲ ● ▼ mode hints
- Tap → CAPTURE (4 amber corner brackets + tech metadata) → THINK (4 magenta data bars: OBJECTS / DEPTH / OCR / HAZARDS) → SPEAK (compact eye + 21-bar green waveform + structured 4-field response)
- Double-tap to repeat last response (cached, no LLM call)
- Swipe up = IDENTIFY · Swipe down = READ · Tap = NAVIGATE
- 4-second linger on speaking screen, dynamic vertical layout when ACTION wraps

[Prebuilt binary attached to the release.](https://github.com/Techposts/tuya-t5-blind-navigator/releases/download/v0.2.0/iris_v0.2.0_QIO.bin)

## Pages

- **[Flash a Prebuilt Release](Flash-Prebuilt)** — fastest way to try the device, no source build (~10 min)
- **[Architecture](Architecture)** — data flow, threading, state machine, layered UI structure
- **[Hardware](Hardware)** — T5 board pinout, GC2145 camera, ILI9488 display, GT1151QM touch
- **[Build and Flash](Build-and-Flash)** — toolchain setup, common gotchas
- **[Cloud Options](Cloud-Options)** — Tuya Cloud (Option A) vs. local proxy (what v0.2.0 ships)
- **[Proxy Setup](Proxy-Setup)** — Flask proxy install + systemd
- **[Use Cases](Use-Cases)** — gesture-to-prompt map (currency, MRP, medication, etc.)
- **[Sensors Roadmap](Sensors-Roadmap)** — mmWave + ToF + haptic plan for v0.4.0
- **[Lessons Learned](Lessons-Learned)** — TLS handshake dive, MemFault crash, SIGPIPE flash failure, GT1151QM gesture quirk, and other rabbit holes
- **[Roadmap](Roadmap)** — 6-phase plan to $50 OrCam-class device

## Roadmap snapshot

| Version | Theme | Status |
|---|---|---|
| v0.1.0 | Initial Pro track — bionic eye + 3 modes + cloud round-trip | ✅ Released |
| **v0.2.0** | **IRIS UI redesign — retina-scanner aesthetic** | ✅ **Released 2026-05-02** |
| v0.3.0 | Setup-without-rebuild — captive-portal AP-mode + web UI + mDNS + time display | 🔜 Next |
| v0.4.0 | Sensors stack — LD2450 mmWave + Hi Tuya wake word + follow-up | 📋 Planned |
| v0.5.0 | Battery + 3D enclosure | 📋 Planned |
| v0.6.0 | Multi-language prompts (Hindi, Spanish, Mandarin, Arabic, Bengali) | 📋 Planned |
| v0.7.0 | Caregiver mini-app + community release | 📋 Planned |

Full plan: [docs/PLANNED.md](https://github.com/Techposts/tuya-t5-blind-navigator/blob/main/docs/PLANNED.md).

## Quick links

- **Source code:** https://github.com/Techposts/tuya-t5-blind-navigator
- **Get the hardware:** [T5AI Board on Aliexpress](https://www.aliexpress.us/item/3256808428198925.html?pdp_npi=6%40dis%21USD%21US%20%24106.78%21US%20%2442.19%21%21%21755.13%21298.33%21%402101ceb717615579575237212d11be%2112000045956265390%21sh%21US%216281805244%21X%211%210%21&spm=a2g0o.store_pc_home.allitems_choice_2005577011180.1005008614513677&gatewayAdapt=glo2usa) (~$42)
- **TuyaOpen SDK:** https://tuyaopen.ai/ · https://github.com/tuya/TuyaOpen
- **Reference video:** [Cursor + TuyaOpen — Voice-Interactive AI Device](https://www.youtube.com/watch?v=-OsmPXq4Zx4)
- **Builder's channel:** [@ravis1ngh on YouTube](https://youtube.com/@ravis1ngh)
- **OpenAI API:** https://platform.openai.com/

## Partnership disclosure

This project was built as part of a paid Tuya partnership for [@ravis1ngh on YouTube](https://youtube.com/@ravis1ngh). Tuya provided the T5AI dev board and 30-day right of use of the resulting video. The accessibility framing, software architecture, and design choices are the author's own.
