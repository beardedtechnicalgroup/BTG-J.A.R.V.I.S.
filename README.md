# (BTG) J.A.R.V.I.S.

<p align="center">
  <strong>Local-First Windows AI Companion · Dual Personas (J.A.R.V.I.S. &amp; J.A.N.E.T.) · Three.js Holographic HUD &amp; Desktop Overlay</strong>
</p>

<p align="center">
  <img src="https://img.shields.io/badge/version-1.0.5-00b8d9?style=for-the-badge" alt="Version 1.0.5" />
  <img src="https://img.shields.io/badge/platform-Windows%2010%2F11%20x64-0f172a?style=for-the-badge&logo=windows" alt="Windows x64" />
  <img src="https://img.shields.io/badge/backend-Python%203.12%20%7C%20FastAPI-2563eb?style=for-the-badge&logo=python" alt="Python FastAPI" />
  <img src="https://img.shields.io/badge/frontend-React%2019%20%7C%20Three.js%20%7C%20WebGL2-7c3aed?style=for-the-badge&logo=threedotjs" alt="React Three.js" />
  <img src="https://img.shields.io/badge/AI-Ollama%20%7C%20Faster--Whisper%20%7C%20Kokoro%20TTS-10b981?style=for-the-badge" alt="Local AI Stack" />
  <img src="https://img.shields.io/badge/license-BTG%20Ed25519%20Licensed-d97706?style=for-the-badge" alt="BTG Ed25519 Licensed" />
</p>

---

## Overview

**(BTG) J.A.R.V.I.S.** is a local-first Windows AI desktop companion built around **sub-10ms offline command execution**, **hands-free British neural voice**, a **Three.js / WebGL2 holographic HUD**, and a **click-through transparent desktop overlay & Mini Corner Orb**.

Powered by a hybrid local architecture—combining a deterministic **Fast-Path Intent DB (<10ms)**, local **Ollama** LLMs & Vision (`gemma4:e4b`), offline **Faster-Whisper** STT with echo-suppression and voiceprint gating, multi-engine **Kokoro / Piper** British neural TTS, **Native MCP Tool Hosting**, **Windows Phone Link**, and **20+ modular Omni-Suite capabilities**—J.A.R.V.I.S. (and its dual persona **J.A.N.E.T.**) turns your PC into a responsive, privacy-respecting command center.

---

## Screenshot Gallery

| Main Holographic HUD (`J.A.R.V.I.S.`) | Autonomous Missions & Semantic Neural Graph |
| :---: | :---: |
| ![Main Holographic HUD](screenshots/01-main-hud.png) | ![Chat, Mission & Neural Graph Blades](screenshots/02-chat-and-blades.png) |
| *3D Neural Matrix Sphere, live CPU/RAM/GPU/Disk telemetry, SMTC media bar, and chat log.* | *Multi-step autonomous mission checklist and interactive SVG semantic knowledge graph.* |

| Configuration — Core & Display | Configuration — Omni Suite (20+ Modules) |
| :---: | :---: |
| ![Settings Modal — Core & Display](screenshots/03-settings-modal.png) | ![Settings Modal — Omni Suite](screenshots/04-omni-suite-settings.png) |
| *Configure Ollama models, Kokoro neural voices, personas, hotkeys, and health watchdogs.* | *Toggle Screen Lasso, 3D Core styles, Polymorphic upgrades, MCP host, and forensics tools.* |

| Dual Persona (`J.A.N.E.T.`) & Polymorphic Avatar | BTG Ed25519 Hardware-Bound Activation |
| :---: | :---: |
| ![J.A.N.E.T. Polymorphic Hologram HUD](screenshots/05-janet-polymorphic-hud.png) | ![License Activation Gate](screenshots/06-license-activation.png) |
| *Instant transformation to J.A.N.E.T. with 3D Polymorphic hologram, weather blade, and captions.* | *Hardware-bound offline-capable Ed25519 license activation via `license.beardedtechnicalgroup.ca`.* |

---

## Key Capabilities

- **Dual Personas & Holographic Engines:**
  - Switch on the fly between **J.A.R.V.I.S.** (British Male · Blue/Gold HUD · wake word `"Jarvis"`) and **J.A.N.E.T.** (British Female · Purple/Pink HUD · wake word `"Janet"`), or train a custom wake phrase.
  - Choose between **High Performance** orb, **High Quality** 3D Neural Matrix Sphere, **Polymorphic Holographic Avatar** (with phoneme lip-sync, mouse gaze tracking, hair/armor finishes, 360° orbit, FFT EQ), or import your own `.glb` / `.vrm` 3D character.
  - Float over apps and games via **Full Interactive Transparent Overlay** (`UpdateLayeredWindow` or live WebGL2 WebView2) or shrink to a draggable **Mini Corner Orb** with scroll-wheel volume control.
- **Offline Voice Pipeline & Sub-10ms Fast-DB:**
  - Always-on **Faster-Whisper** speech recognition with barge-in interruption, owner voiceprint gating, live voice dictation into any Windows text box, and **Kokoro → Piper → Edge → SAPI** British neural TTS with automatic audio ducking.
  - **Fast-Path Local Intent DB** answers system diagnostics, math, conversions, volume/brightness/media/window controls, and custom user rules in **under 10ms**—even when Ollama is stopped.
- **"Impossible Suite" Visual & Agentic Automation:**
  - **Holographic Laser Screen Targeting & Visual Desktop Pilot** (Windows UIA + offline WinRT OCR + `gemma4:e4b` Vision AI) to locate and click controls anywhere on screen.
  - **Screen Time Machine** photographic recall (auto-skipping password managers & InPrivate windows), **Circle-to-Ask Screen Lasso** (`Ctrl+Alt+S`), **Guided "Show Me How" Tutorial Arrows**, **Autonomous Multi-Step Missions**, and **Procedural Neural Soundscapes**.
- **Native MCP Host, CDP Browser Pilot & Omni-Suite (20+ Modules):**
  - Connects to external **Model Context Protocol (MCP)** servers (Stdio & HTTP) and local **Chromium CDP** (`port 9222`) for live browser inspection and form/click automation.
  - Includes **Multi-Monitor Workspaces**, **Zero-Code Macro Recorder**, **Process Network Map & Firewall Blocker**, **Startup Optimizer**, **Crash Detective**, **PDF/Doc Co-Reader**, **Local Documents RAG**, **Windows Phone Link Bridge**, **Home Assistant / OBS / IMAP / ICS / WLED / MQTT / OpenRGB**, and **Windows DPAPI Secrets Vault**.
- **Anywhere Internet Mobile PWA (`/?mobile=1`):**
  - Installable HTTPS mobile companion over **Cloudflare Tunnel / Tailscale Funnel / LAN QR** with Push-to-Talk Whisper STT → spoken Kokoro TTS replies, Touchpad remote, live MJPEG desktop viewer, and two-way clipboard/file sync.

> For the complete categorized breakdown of every capability, see **[FEATURES.md](FEATURES.md)** and [Features/FEATURE_LIST_CHART.md](Features/FEATURE_LIST_CHART.md).

---

## Architecture

```text
┌────────────────────────────────────────────────────────────────────────────┐
│            Native Windows Desktop Shell (desktop/launcher.py)              │
│  • PyWebView (Edge WebView2) Main HUD   • System Tray (pystray)            │
│  • Native UpdateLayeredWindow Overlay   • Single-Instance Mutex            │
└───────────────────────────────┬────────────────────────────────────────────┘
                                │ HTTP + WebSocket (/ws) on 127.0.0.1
┌───────────────────────────────▼────────────────────────────────────────────┐
│                   FastAPI Core Backend (backend/main.py)                   │
│  ┌─────────────────────┐  ┌─────────────────────┐  ┌────────────────────┐  │
│  │ Voice & Audio       │  │ AI & Agentic Core   │  │ Windows & Omni     │  │
│  │ • Faster-Whisper    │  │ • Fast-DB (<10ms)   │  │ • WASAPI / UIA     │  │
│  │ • Kokoro / Piper    │  │ • Ollama / OpenAI   │  │ • WinRT OCR / CDP  │  │
│  │ • Voiceprint Gate   │  │ • Semantic Memory   │  │ • Phone Link / RAG │  │
│  │ • Soundscapes / FFT │  │ • MCP Host (Stdio)  │  │ • DPAPI Vault      │  │
│  └─────────────────────┘  └─────────────────────┘  └────────────────────┘  │
└───────────────────────────────┬────────────────────────────────────────────┘
                                │ Static Bundle (frontend/dist)
┌───────────────────────────────▼────────────────────────────────────────────┐
│            React 19 + TypeScript + Three.js / R3F Hologram UI              │
│  • 3D Volumetric Core / Neural Matrix / Polymorphic Avatar / Custom GLB    │
│  • Live Telemetry Rail, SMTC Now Playing, HUD Blades, Settings & Omni Tab  │
└────────────────────────────────────────────────────────────────────────────┘
```

### Repository Layout

| Path | Description |
| :--- | :--- |
| `backend/` | FastAPI server, voice pipeline (`stt_engine.py`, `tts_engine.py`, `voice_pipeline.py`), Fast-DB, Ollama/OpenAI LLM engine, MCP host, CDP web pilot, Phone Link, Omni-Suite (`omni_suite.py` – `omni_v4.py`), DPAPI vault, Ed25519 `license_guard.py`, and IIS `auto_updater.py`. |
| `desktop/` | PyWebView Windows shell (`launcher.py`), multi-monitor manager, system tray, and native transparent `UpdateLayeredWindow` overlay (`layered_overlay.py`). |
| `frontend/` | React 19 + Vite + Three.js (`@react-three/fiber`, `@react-three/drei`, `postprocessing`) + Zustand holographic HUD and Mobile PWA (`/?mobile=1`). |
| `installer/` | PyInstaller spec (`btg_jarvis.spec`), Inno Setup 6 single-file installer script (`btg_jarvis_setup.iss`), prerequisite installers (VC++ Redistributable, WebView2, Ollama setup), and IIS update deployment scripts. |
| `models/` | Bundled offline models (`faster-whisper tiny.en`, `Kokoro ONNX int8`, `Piper en_GB-alan-medium`). |
| `Features/` | Complete feature chart (`FEATURE_LIST_CHART.md`) and printable PDF User Manual (`BTG_JARVIS_User_Manual.pdf`). |

---

## Single-File Installer, Licensing & Auto-Updates

- **Single Standalone Installer (`BTG-JARVIS-V1.0.5.exe`):**
  - Compiled via **PyInstaller** + **Inno Setup 6** with `lzma2/fast` solid compression, automatically checking/installing **Microsoft Visual C++ x64 Runtime**, **Edge WebView2 Runtime**, and optional **Ollama + starter model** setup, while preserving `%LOCALAPPDATA%\BTG_JARVIS` user data across upgrades.
- **BTG Ed25519 Hardware-Bound Licensing (`btg-jarvis`):**
  - Activates online against `https://license.beardedtechnicalgroup.ca/api/activate` and binds a signed offline lease (default 14-day offline continuity) verified cryptographically with an obfuscated/sharded embedded Ed25519 public key and in-memory HMAC integrity tag.
- **Automated IIS Background Updates:**
  - Checks `https://beardedtechnicalgroup.ca/downloads/Jarvis/latest.yml` 8 seconds after startup and every 4 hours thereafter, downloads updates in the background with live HUD progress, verifies **SHA-512 / SHA-256** integrity hashes, and supports one-click **Restart & Update** or silent install on quit.

---

## Building from Source

### Prerequisites
- **Windows 10/11 (x64)**
- **Python 3.12** with virtual environment at `E:\Jarvis\.venv`
- **Node.js 20+** and **npm**
- **Inno Setup 6** (`C:\Program Files (x86)\Inno Setup 6\ISCC.exe`) for compiling the standalone installer

### One-Command Full Build Pipeline

```powershell
cd E:\Jarvis
.\build_all.ps1
```

`build_all.ps1` runs the entire verified release pipeline:
1. Compiles the React + Three.js frontend (`cd frontend && npm run build`)
2. Runs the automated backend test suite (`pytest -v`)
3. Bundles the application, frontend, and offline voice models via PyInstaller (`installer\btg_jarvis.spec`)
4. Compiles the standalone Windows installer (`dist\BTG-JARVIS-V1.0.5.exe`) via Inno Setup 6
5. Generates the SHA-512 IIS auto-update manifest (`dist\latest.yml` + `dist\web.config`)

### Development Mode

```powershell
# Start the desktop shell directly from source
& E:\Jarvis\.venv\Scripts\python.exe E:\Jarvis\desktop\launcher.py
```

---

<p align="center">
  <strong>Built by Bearded Technical Group (BTG)</strong><br />
  <a href="https://beardedtechnicalgroup.ca">beardedtechnicalgroup.ca</a>
</p>
