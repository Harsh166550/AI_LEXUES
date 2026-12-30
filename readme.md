# JARVIS 
### A Personal AI Assistant for Your Desktop
**Developed by Harsh Mevada | 2+ Years of Continuous Development**

A real-time voice AI that can hear, see, speak, and control your computer — on Windows, macOS, and Linux. Built to deliver a powerful, personal, and customizable JARVIS-style assistant experience with real digital autonomy.

---

## Overview

**JARVIS (JARVIS)** is my long-running personal AI assistant project, developed and evolved by me, **Harsh Mevada**, over more than 2 years of hands-on work.

This project brings together voice interaction, desktop control, memory, automation, plugins, background tasks, routines, and a living HUD interface into one system. The goal has always been simple: build a real assistant that feels useful, fast, personal, and extensible.

JARVIS focuses on:
- choosing the **right tool** more reliably,
- controlling **windows and apps by name**,
- a refreshed **living HUD** experience,
- a flexible **plugin system**,
- and practical quality-of-life features like memory, undo, confirmations, and device selection.

---

## About the Developer

**Harsh Mevada**  
Creator & Developer of Mark JARVIS

I have been building and improving this project for 2+ years, iterating across many versions, features, and UI/UX improvements. Mark JARVIS reflects my work in:
- AI assistant design
- desktop automation
- voice-first interfaces
- plugin-based architecture
- real-time interaction systems
- personal productivity tooling

This repository and its direction represent my ongoing development vision for JARVIS.

---

## What's New in JARVIS 

### Smarter Tool Selection
- Improved tool-selection accuracy across real multi-language requests.
- Better handling of greetings, memory-saving behavior, app closing, video playback, and browser actions.
- Reduced wrong-tool calls so the assistant behaves more naturally and reliably.

### Window & App Control by Name
- Minimize, maximize, restore, snap, focus, move, and manage windows for a named app.
- Target the correct app window instead of accidentally acting on the assistant window.
- Open installed apps by real system names with better matching across languages.
- Read back actual system results instead of assuming success.

### Living HUD
- Refreshed command-center style interface.
- Arc Core centerpiece with reactive visuals.
- Dock-based navigation and cleaner panel behavior.
- One popup at a time for a more controlled UI experience.

### Appearance Controls
- Customize center style, colors, background, motion, glow, glass, and visible panels.
- Changes apply live and are saved locally.
- Existing user preferences are preserved across updates.

### Plugin-Friendly Architecture
- Supports drop-in plugins for extending capabilities.
- Designed so plugin files can be loaded without rewriting core logic.
- Missing plugin dependencies are reported clearly.

### Face Lock & PIN Unlock
- Supports locking flows through plugins.
- PIN-based fallback unlock option.
- PIN is stored only as a salted hash, never as plain text.

### Practical Fixes
- Better secret-file ignore handling.
- Improved safety around local config and sensitive files.
- More reliable behavior across platform-specific actions.

---

## Core Capabilities

| Feature | Description |
|---|---|
| Real-time Voice Assistant | Talk naturally with JARVIS using voice interaction |
| Desktop Control | Open apps, control windows, manage files, and automate desktop actions |
| Smart Tool Routing | Chooses the right tool/action based on intent |
| Memory System | Stores useful personal context and recalls it when needed |
| Undo Support | Reverses supported file/settings actions |
| Confirmation Gate | Sensitive actions require real confirmation |
| Audio Device Selection | Pick microphone and speaker devices by name |
| Session Continuity | Better recovery when sessions reconnect |
| Background Tasks | Run longer work without blocking the conversation |
| Routines | Schedule or trigger automated assistant behaviors |
| Quiet Hours | Prevent unprompted speech during selected times |
| HUD Interface | Visual command-center interface with live status panels |
| Plugin System | Extend JARVIS by adding plugin files |
| Video Playback | Play supported videos in the HUD or browser flow |
| Weather Info | Fetch real weather information for locations |
| Cross-Platform Support | Designed for Windows, macOS, and Linux |

---

## Project Structure

```text
Mark-LVIII/
├── main.py                 # Main runtime / voice session loop
├── ui.py                   # UI bridge and shared UI API
├── gui/                    # HUD, windows, panels, widgets, overlays
├── actions/                # Built-in computer-control skills/tools
├── plugins/                # Optional drop-in plugins
├── core/                   # Core engines (tasks, routines, audio, memory helpers, etc.)
├── providers/              # Optional engine/provider integrations
├── memory/                 # Local memory/config storage
├── dashboard/              # Optional phone/dashboard interface
├── agents/                 # Agent instruction files
├── locales/                # Localization/text resources
├── models/                 # Local model assets used by supported features
├── config/                 # Local config (git-ignored secrets/settings)
├── setup.py                # Setup/install helper
├── requirements.txt        # Python dependencies
└── readme.md               # Project documentation
```

---

## Quick Start

### 1. Clone the repository
```bash
git clone https://github.com/Harsh166550/AI_LEXUES.git
cd AI_LEXUES
```

### 2. Install dependencies
Recommended (installs OS-specific dependencies automatically):
```bash
python setup.py
```

Manual install:
```bash
pip install -r requirements.txt
```

### 3. Run JARVIS
```bash
python main.py
```

### 4. First-time setup
- On first launch, configure your required API key / provider settings.
- Set your preferences (voice, devices, routines, etc.) from the app settings.
- Start using JARVIS for desktop tasks, automation, voice assistance, and more.

## Open Source Notice

This project is **publicly open-source AI** for any kind of work and personal/community use cases (as permitted by the license).

**Future updates will be notified here.** Stay tuned for new features, improvements, and upcoming Mark versions.

---

## Requirements

| Requirement | Details |
|---|---|
| OS | Windows 10/11, macOS, or Linux |
| Python | 3.11, 3.12, or 3.13 recommended |
| Microphone | Required for voice input |
| Speakers | Required for voice output |
| API/Model Setup | Depends on selected engine/provider configuration |
| Optional GPU | Not required for core usage |
| Optional Webcam | Needed only for camera-based plugins/features |

### Platform Notes
- **Windows:** Best overall support for desktop-control features.
- **macOS:** Grant Accessibility / Screen Recording permissions for control features.
- **Linux:** Works best on X11 for full desktop automation support.

---

## Configuration & Data

Local data is stored on your machine.

| Item | Location | Notes |
|---|---|---|
| API keys / settings | `config/api_keys.json` | Local config file (keep private) |
| Memory | `memory/long_term.json` | Stored facts/preferences |
| Tasks | `memory/tasks/` | Background task state/checkpoints |
| Routines | `memory/routines.json` | Routine definitions/settings |
| Reports | `reports/` | Generated task reports |
| Dashboard certs | `config/certs/` | Local cert/key material if used |

> Important: Never share your API keys or private config files publicly.

---

## Security & Privacy

- This project is designed to keep personal data local.
- Sensitive configuration files should remain private.
- Do not commit secrets, API keys, tokens, or private certificates.
- If a key was ever exposed publicly, revoke and replace it immediately.

---

## Customization

You can customize JARVIS by:
- editing configuration in `config/`,
- adding plugins in `plugins/`,
- extending actions in `actions/`,
- adjusting UI behavior in `gui/`,
- tuning routines/tasks for your workflow.

This project is built to grow with your needs.

---

## Roadmap Direction

Planned/ongoing direction for future marks includes:
- better MCP/tool integrations,
- stronger approval/safety policies,
- richer event-driven proactivity,
- knowledge-folder workflows,
- deeper conversation history,
- smoother voice interruption and interaction flow.

---

## License

This project is released under the **Creative Commons Attribution-NonCommercial 4.0 International (CC BY-NC 4.0)** license.

- Personal and non-commercial use only
- Attribution required
- See `LICENSE` for full terms

---

## Author

**Harsh Mevada**  
Developer of Mark JARVIS

Built with passion, persistence, and 2+ years of continuous development.
