# NEURAL FOUNDRY — AI Tycoon

**Version 0.8.3 · Russian UI · Windows launcher · Local browser game**

An original isometric AI-company tycoon prototype. Train one persistent in-game neural core, test its skills, publish it, and expand the company.

## Current build

The verified v0.8.3 ZIP is currently distributed separately in the ChatGPT conversation. The repository README documents the project; the source bundle has not been published here because this repository is currently public and the intended visibility has not been confirmed.

## Run on Windows

Extract the ZIP and run `start_game.bat`. The launcher prefers Python 3.8+ and starts the local server; if Python is unavailable, it falls back to opening `index.html` directly.

## NF Core limitations

NF Core is a small trainable multilayer-perceptron intent classifier combined with local task handlers and authored knowledge entries. It is not a general-purpose large language model. Responses are generated locally from recognized intents and the current game state; no cloud API, Ollama service, or external model download is required.

## Version 0.8.3

- In-game diagnostics journal with error IDs and copy-log action.
- Core self-check and ready-made test prompts.
- Four-step office progression and visible navigation shortcuts.
- Fixed matching of Russian terms in the local knowledge base.
- Faster answer typing and a local HTTP server launcher.

The full source bundle contains `index.html`, `world.js`, `server.py`, `start_game.bat`, and documentation. The interface and isometric Canvas scene use original project-authored elements; no Devices Tycoon assets are included.

## Verification

JavaScript syntax checks, Python compilation, a local HTTP response test, archive integrity check, and local NF Core smoke tests passed. A full Chromium UI test could not be completed in the build environment because browser navigation was blocked by its administrator policy.
