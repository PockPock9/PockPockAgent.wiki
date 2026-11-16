# Development

Read [`AGENTS.md`](../blob/main/AGENTS.md) before contributing: it holds the rules for documentation, verification and UI work that every change follows.

## Repository layout

```text
PockPockAgent/
├── desktop/            PockPock Agent (Electron + React + Vite) and its installers
│   ├── electron/       main process: services, setup, local server, files, terminal
│   └── src/            the interface
├── backend/
│   ├── scripts/        gateway (pockpock_server.py), Smart Router, telemetry, pockpock.py, run_tests.py
│   └── projects/       planner, validator, run_store, browser_automation, agent_core, agent_tools,
│                       agent_extensions, openclaw_bridge, nemoclaw_bridge, model_router, local_memory, observability
├── docs/               architecture, roadmap, task tracker, feature pages
└── design-system/      desktop design tokens and rules
```

## Run from source

Needs Python 3.12, Node.js 24 and Ollama.

```powershell
# Windows
py -3.12 backend\scripts\pockpock.py setup   # creates .venv, installs packages and Chromium
cd desktop
npm install
npm run build
npm run app                                    # starts the app; it starts the services
```

```bash
# macOS
python3.12 backend/scripts/pockpock.py setup
cd desktop && npm install && npm run build && npm run app
```

`npm run dev` runs the interface with hot reload. `backend/scripts/pockpock.py start` runs the backend without the app.

In a VS Code terminal, `ELECTRON_RUN_AS_NODE` is set and makes Electron behave like Node; `npm run app` and `npm run dev` clear it.

## Checks

```powershell
.venv\Scripts\python.exe backend\scripts\run_tests.py   # every backend test suite
cd desktop
npm run typecheck
npm run build
npm run check:contrast                         # WCAG AA contrast for every theme
```

Colours are theme tokens in `desktop/src/styles.css`; components never use literal colours. The design system (`design-system/pockpock-desktop.md`) has the tokens per theme, the brand mark and app icon rules, the measured contrast and how to add a theme. Brand files (marks, icon, palette) are in `design-system/brand/`; `desktop/scripts/make_icon.py` regenerates the icons.

UI changes are checked by driving the real app with Playwright's Electron driver, using `POCKPOCK_DESKTOP_USER_DATA` pointed at a temporary folder so real chats are untouched (see `AGENTS.md`).

## Build the installers

| Command | Where | Output in `desktop/release/` |
|---|---|---|
| `npm run dist:win` | Windows | `PockPock-Agent-Setup-<version>.exe` |
| `npm run dist:mac` | macOS | `PockPock-Agent-<version>-mac-arm64.dmg`, `-mac-x64.dmg`, and `.zip` copies |

macOS apps can only be built on a Mac. Without one, run the **Desktop installers** workflow from the [Actions](../actions) tab, or push a tag such as `v0.2.0`: it builds both installers on GitHub's runners and attaches them to the run.

Neither installer is code-signed. The Mac app is signed ad hoc (needed for Apple silicon) but not notarized. An Apple Developer ID and a Windows code-signing certificate would remove the first-run warnings.

## Planning work

Planned work is in [`docs/ROADMAP.md`](../blob/main/docs/ROADMAP.md) and the task tracker [`docs/TASKS.md`](../blob/main/docs/TASKS.md). Claim a task there before substantial work, and update docs in the same change as the code.
