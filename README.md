# JARVIS-PRO

A real-time voice AI assistant that can hear you, see your screen, speak back and
control your computer — on Windows, macOS and Linux. The goal of this project is
to build the best JARVIS-style assistant we can.

> **Status: early.** This repository is the starting point we are building on.
> See [Current state of the repo](#current-state-of-the-repo) before you try to run it.

## Credit and license

JARVIS-PRO starts from **MARK LVII** by [FatihMakes](https://www.youtube.com/@FatihMakes).
That code is released under **[CC BY-NC 4.0](LICENSE)**: attribution is required and
**commercial use is not permitted**. Anything built on it, including our changes,
has to respect that. If we ever want to sell or monetise JARVIS-PRO, we need to
replace the upstream code or get permission from its author first.

## Features

What the code base is designed to do (inherited from Mark LVII):

- **Real-time voice** conversation through the Gemini Live API, with a push-to-talk key
  and an optional local "Hey Jarvis" wake word.
- **Computer control** by voice: launch apps, volume, brightness, WiFi, windows, shortcuts, browser.
- **Vision**: screen capture and webcam fed into the live session.
- **Background tasks and deep research** that run beside the conversation and produce cited reports.
- **Routines**: briefings, check-ins, reminders and quiet hours, changeable by voice.
- **Memory** that persists across sessions, with a panel to inspect and delete it, plus **undo** for file and setting changes.
- **Pluggable engine**: Gemini Live, or your own STT + LLM + TTS (Whisper, Piper, Ollama, LM Studio, OpenAI-compatible APIs).
- **Plugins**: drop one `.py` file into `plugins/` and the assistant learns a new skill.
- **HUD**: a themeable desktop UI with an animated holographic avatar and lip-sync.
- **Phone dashboard** paired by QR code.

The full upstream feature write-up is in this repository's git history (`readme.md`
before the cleanup commit) and at the upstream project.

## Architecture

```
 microphone ──► main.py (asyncio voice session, background thread)
                  │   Gemini Live / pluggable engine (providers/)
                  │   tool dispatch ──► actions/*.py   (drive the computer)
                  │                 └─► plugins/*.py   (everything else)
                  ▼
 speakers ◄── audio out + viseme stream
                  │
 ui.py (JarvisUI) ──► gui/  (PyQt6 HUD, Qt main thread)
```

Key rules (details in [AGENTS.md](AGENTS.md)):

- The voice session runs on an asyncio loop in a background thread; the UI lives on the **Qt main thread**.
- Tools in `actions/` and `plugins/` run on **worker threads** and must never create Qt widgets. They talk to the UI through the thread-safe methods on `player`.
- Model calls go through `core.gemini`, which handles timeouts and fallbacks.
- API keys and settings live in `config/api_keys.json` (git-ignored) via `memory/config_manager.py`.

## Current state of the repo

The repository currently contains only part of the app:

| Present | Missing (imported by `main.py` / `ui.py`) |
|---|---|
| `main.py`, `ui.py`, `setup.py`, `requirements.txt`, `AGENTS.md` | `core/`, `actions/`, `gui/`, `memory/`, `plugins/`, `providers/`, `agents/`, `dashboard/`, `config/` |

`python main.py` will fail with import errors until those folders are added. They
need to come from our local JARVIS app (or from upstream). Adding them is the first
roadmap item.

## Setup

Requirements: Python 3.11 to 3.13, a microphone and speakers, and a free
[Gemini API key](https://aistudio.google.com/apikey) (not needed for a fully local setup).

```bash
git clone https://github.com/AJpro-merc/JARVIS-PRO.git
cd JARVIS-PRO
python setup.py     # installs dependencies for your OS and the Playwright browsers
python main.py      # paste your Gemini key on the first-run screen
```

Linux: everything works on X11; Wayland blocks synthetic input and screen capture.
macOS: grant Accessibility and Screen Recording permissions.

Never commit `config/api_keys.json`; it holds your keys in plaintext.

## Working together

Two contributors, one branch each:

| Branch | Owner |
|---|---|
| `AJ` | Atharva |
| `SG` | SG |
| `main` | Stable, reviewed code only |

Day to day: work and push on your own branch, open a pull request into `main` when a
piece is ready, and have the other person review it. Pull `main` into your branch
often so the two sides do not drift apart. See [CONTRIBUTING.md](CONTRIBUTING.md).

## Roadmap

Proposed, to be edited as we decide:

1. **Bring the app together**: add the missing folders so the repo runs from a clean clone, and compare it against our local JARVIS app.
2. **Make it ours**: rename away from "MARK", decide what stays from upstream.
3. **Licensing**: settle the CC BY-NC question above before any commercial plans.
4. **Upstream's own next steps**: MCP tools, an approval policy for actions, event-driven proactivity, a knowledge folder, conversation history, interrupt-by-voice.
5. **Tests and CI**: a smoke test that imports every module, run on each pull request.
