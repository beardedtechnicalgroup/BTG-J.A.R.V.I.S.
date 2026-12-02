# (BTG) J.A.R.V.I.S. — Complete Feature List

> **Version:** `1.0.5` · **Platform:** Windows 10/11 x64 (Python 3.12 FastAPI + React 19 / Three.js / WebGL2 + PyWebView)

---

## 1. "Impossible Suite" Flagship Capabilities

- **Holographic Laser Screen Targeting:** Combines Windows UI Automation (UIA), offline WinRT OCR, and Vision AI (`gemma4:e4b`) to locate any live UI element and draw an Iron-Man style laser sweep & targeting reticle directly over it.
- **Visual Desktop Pilot (Zero-Coordinate Click):** Visually locates buttons, links, or text anywhere on screen—even inside custom or non-standard applications—flashes a laser lock, and clicks them automatically.
- **Screen "Time Machine" Photographic Recall:** Periodically captures compressed desktop snapshots indexed with offline Windows OCR for instant visual history search; automatically skips password managers and InPrivate/Incognito windows.
- **Semantic Neural Memory & Knowledge Graph:** Locally embeds notes, facts, and clipboard snippets via `nomic-embed-text`, recalls memories by semantic meaning, and renders an interactive SVG Knowledge Graph blade inside the HUD.
- **Autonomous Multi-Step Mission Engine:** Breaks complex multi-part requests into ordered steps, executes each live, and streams a real-time **Mission Checklist** blade with an instant **Abort** control.
- **Procedural Neural Soundscapes:** Zero-asset real-time stereo audio synthesizer generating *Starship Bridge*, *Cyber Rain*, *40Hz Binaural Focus*, and *Cyber Synth* ambiences that automatically duck whenever J.A.R.V.I.S. speaks.

---

## 2. Personas, Holographic 3D Engines & Desktop Overlays

- **Dual Built-In Personas:** Instantly switch between **J.A.R.V.I.S.** (British Male · Blue/Gold HUD · wake word `"Jarvis"`) and **J.A.N.E.T.** (British Female · Purple/Pink HUD · wake word `"Janet"`), or run **Dual-Persona Co-Host Debates** (`Jarvis + Janet`).
- **Four 3D Visual Sprite Engines:**
  - **High Performance:** Lightweight orbital holographic sphere.
  - **High Quality:** *Age of Ultron*-inspired 3D Neural Matrix Sphere with post-processing bloom.
  - **Polymorphic Holographic Avatar:** Anatomical 3D male/female hologram with multi-harmonic phoneme lip-sync visemes, real-time mouse cursor gaze tracking (`uGaze`), 360° drag orbit & wheel zoom, 4 surface materials (*Hologram*, *Chrome*, *Wireframe*, *Neon*), toggleable hair crown/bun and nanotech collar/shoulder armor, holographic wardrobes (*Stealth Suit*, *Tactical Exo*, *Valkyrie*), camera framing presets (*Full Bust*, *Portrait*, *Desk Peek*), 24-band circular audio FFT equalizer, and 6-second WebM hologram showcase clip recorder.
  - **Custom `.glb` / `.vrm` 3D Model Import:** Upload any custom `.glb` or `.vrm` character mesh directly in Settings.
- **Full Interactive Transparent Overlay & Mini Corner Orb:**
  - Click-through transparent desktop overlay (`UpdateLayeredWindow` or live WebGL2 WebView2) floating seamlessly over apps and games.
  - Draggable **Mini Corner Orb** with scroll-wheel master volume control, timer countdown arc, click-to-wake, double-click HUD restore, and right-click quick-action menu.
- **Multi-Monitor Display Switching & Theme Studio:** Enumerates all displays, moves HUD/overlay between monitors by voice, supports custom HEX accent colors, and optional idle screen-lock protection.
- **Conversation Styles:** Switch dynamically between *Chief Butler* (balanced), *Tactical Brief* (1-line ultra-short), and *Brainstorm* (creative/detailed).

---

## 3. Offline Voice Pipeline, Audio & Dictation

- **Hands-Free Faster-Whisper STT:** Bundled offline speech-to-text (`tiny.en` + downloadable models) with WebRTC VAD, echo-suppression, open follow-up conversation window, instant spoken interruption (*barge-in*), and custom wake-word trainer.
- **Multi-Speaker Voiceprint Gate:** Enroll named speaker profiles so background voices or media don't falsely trigger commands.
- **Multi-Engine British Neural TTS:** Offline-first fallback chain (`Kokoro ONNX int8` → `Piper ONNX` → `Edge Neural` → `Windows SAPI`), including a **Kokoro Custom Voice Blender**, procedural sci-fi UI soundpacks (*Orbital Bridge*, *Cyber Noir*, *Minimal Studio*), and automatic WASAPI audio ducking.
- **Live Voice Dictation (Voice Typing):** Streams spoken words directly into whichever Windows application or text field is currently focused.
- **Speakers Override & Windows Audio Switcher:** One-click room-speaker routing (bypassing headphones for alerts) and `IPolicyConfig` COM default playback device switching.
- **Live Captions & Translator HUD Strip:** Floating bottom captions strip showing live speech and optional real-time translations.

---

## 4. Sub-10ms Fast-DB, Local AI & Agentic Tooling

- **Fast-Path Local Intent DB (<10ms):** Executes diagnostics, math, percentages, temperature conversions, timers, system controls, and custom user trigger rules in under 10ms without invoking an LLM.
- **Local-First LLM & Vision (`Ollama` + OpenAI-Compatible):** Defaults to local Ollama (`gemma4:e4b`) with one-click Model Manager downloads, plus optional OpenAI-compatible endpoints.
- **Native MCP Client Host (Stdio & HTTP):** Connects external Model Context Protocol servers (`mcp_<server>__<tool>`) directly into the agentic planner.
- **Edge/Chrome CDP Browser Action Pilot:** Connects to local Chromium CDP (`port 9222`) to inspect live DOM elements, fill fields, and click controls with explicit confirmation gates on sensitive actions.
- **Async Deep Research, Python Sandbox & Code Co-Pilot:** Dispatches background research to an interactive HUD blade, executes restricted math/CSV Python scripts in an isolated `python -I` sandbox, renders inline SVG bar charts, and inspects watched Git repositories (`git status`, colorized `git diff` blade, `pytest` checks).
- **HUD File Dropzone:** Drag and drop any image, screenshot, PDF, CSV, log, or code file directly onto the HUD for instant analysis.
- **Drop-In Python Plugin System:** Automatically loads custom `.py` plugins (`INTENTS` + `TOOLS`) from `%LOCALAPPDATA%\BTG_JARVIS\plugins\`.

---

## 5. Windows System Control, Vision & Productivity

- **Installed App Scanner & Learned System Defaults:** Indexes Start Menu, Registry, and Windows default apps for instant launches.
- **WASAPI Master & Per-App Volume Mixer:** Adjusts master volume or individual apps (`Spotify`, `Discord`, `Chrome`, etc.) by voice or chat.
- **Brightness, Power & Multi-Monitor Window Snapping:** WMI/DDC brightness control, lock/sleep/restart/shutdown, and snap/focus/move windows across monitors.
- **Physical Keyboard/Mouse Pilot & Smart Media Controls:** Keystrokes, shortcuts, UIA clicks, scrolling, and native Windows **SMTC Now Playing** bar in the HUD left rail.
- **Screen Vision, 100% Offline WinRT OCR & Webcam Look:** Analyze charts/errors on screen with Vision AI, extract desktop text offline via WinRT OCR, or capture webcam snapshots.
- **File Finder, Smart Folder Organizer (+ Undo), Bulk Renamer & Duplicate Hunter:** Search user folders, auto-sort messy Downloads with one-click Undo, preview bulk renames, and hunt SHA-256 duplicate files.
- **Windows Phone Link Bridge:** Access synced mobile contacts, SMS threads, notifications, missed calls, recent phone photos, initiate calls, and confirm-to-send SMS.
- **Persistent Reminders, Timers, Schedules & Morning Briefings:** SQLite-backed reminders/schedules surviving reboots, Open-Meteo weather briefings, and downloadable offline `.wav` morning audio digests.
- **Local Documents RAG, Voice Notes & Editable User Dossier:** Watch `.md`/`.txt` folders (Obsidian-ready) for cited answers, save timestamped Markdown voice notes, and edit the structured "What Jarvis Knows About Me" dossier.
- **Secret-Safe Clipboard History & Transformers:** Rolling clipboard history (auto-filtering passwords/tokens) with URL tracker stripping, JSON prettifying, and Markdown table conversion.
- **Web/YouTube Summarizer, IMAP Email Triage & ICS Calendar:** Summarize URLs/YouTube captions, triage unread IMAP emails, and read upcoming ICS events.

---

## 6. Omni-Suite 20+ Modules, Smart Home & Anywhere Mobile PWA

- **Guided "Show Me How" Tutorial Arrows & Circle-to-Ask Screen Lasso (`Ctrl+Alt+S`).**
- **Multi-Monitor Project Workspaces & Zero-Code Workflow Macro Recorder.**
- **Scene Profiles & Context Suggestion Chips:** One-click `Work`, `Gaming`, `Stream`, `Late Night`, and `Default` profiles plus foreground-app context chips and telemetry threshold triggers (`event_triggers_json`).
- **Proactive System Health Watchdog, Crash Detective & Startup Optimizer:** Monitors CPU/RAM/Disk/Battery/GPU temps, diagnoses Windows Application crash events, displays 60s telemetry Sparklines + `powercfg` power plan switching, and audits Windows Startup items in plain English.
- **Live Process Network Map & One-Click Windows Firewall Blocker.**
- **Auto Game-Mode & Gaming Co-Pilot:** Detects fullscreen games, shrinks to Mini-Orb, optionally frees Ollama GPU VRAM, assists via OCR, and triggers OBS Replay Buffers.
- **Smart Home, Hardware & Streaming Integrations:** Home Assistant, OBS Studio, direct WLED HTTP/UDP & MQTT 3.1.1 room lighting, OpenRGB LED sync (`127.0.0.1:6742`), drive SMART/ACPI thermal sensors, Discord mute/deafen hotkeys, live Twitch IRC chat reader, 12-pad Stream Deck, and desktop wallpaper sync.
- **Meeting Co-Pilot, Live Translator, PDF Co-Reader, Pomodoro Coach & Receipt/Package Vault:** Opt-in meeting transcripts with action items, multi-language speech translation, cited PDF/Doc Q&A, deep-work Pomodoro timer, receipt/courier tracker (UPS/FedEx/USPS/Amazon) with CSV tax ledger export, and optional USB incremental backup.
- **Multi-PC Mesh Hive Mind & Wake-on-LAN (Opt-In):** Send WoL magic packets and dispatch commands across LAN J.A.R.V.I.S. peers.
- **Webcam Presence / Shoulder-Surfer Guard & Phone Proximity Auto-Lock (Opt-In).**
- **Anywhere Internet Mobile PWA (`/?mobile=1`):** Installable HTTPS mobile companion over Cloudflare Quick/Named Tunnel, Tailscale Funnel, or LAN QR code with PBKDF2 PIN lock, Phone Mic PTT → Whisper STT → Kokoro TTS audio reply, Touchpad cursor/scroll remote, live MJPEG screen stream, and two-way clipboard/file uploads.

---

## 7. Security, BTG Licensing, Installer & Auto-Updates

- **Windows DPAPI Secrets Vault:** Encrypts API keys, Home Assistant tokens, OBS/IMAP passwords, and remote pairing tokens at rest via `CryptProtectData`.
- **BTG Ed25519 Hardware-Bound Licensing (`btg-jarvis`):** Online activation/deactivation via `https://license.beardedtechnicalgroup.ca`, signed offline lease continuity (14-day default), sharded/masked embedded Ed25519 public key verification, and in-memory HMAC integrity checks.
- **Automated IIS Background Updater:** Checks `https://beardedtechnicalgroup.ca/downloads/Jarvis/latest.yml` on startup and every 4 hours, downloads new releases with live HUD progress, verifies SHA-512/SHA-256 hashes, and supports one-click **Restart & Update** or silent install on exit.
- **Single-File Standalone Installer (`BTG-JARVIS-V1.0.5.exe`):** PyInstaller + Inno Setup 6 installer bundling offline voice models, User Manual PDF, VC++ x64 & WebView2 prerequisite checks, and optional Ollama setup.
