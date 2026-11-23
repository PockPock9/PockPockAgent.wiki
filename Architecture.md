# Architecture

PockPock is local-first: the desktop app, its services and the models all run on one computer and talk over loopback (`127.0.0.1`). Internal service calls require a per-install token.

```mermaid
flowchart LR
  subgraph app["PockPock Agent desktop app"]
    ui["Interface<br/>(React, sandboxed)"]
    main["Main process<br/>runs Setup; starts, stops<br/>and checks services"]
  end
  ui -- "/api" --> gw["PockPock gateway<br/>:8766"]
  main -. supervises .-> gw
  gw -- "chat + Smart Router" --> ollama[("Ollama :11434<br/>local models")]
  gw -- "PockPock Agent runs" --> planner["Planner :8771"]
  gw --> validator["Validator :8772"]
  gw --> runstore["Run store :8773"]
  gw --> browser["Browser automation :8774<br/>isolated Chromium"]
  gw -- "OpenClaw bridge" --> openclaw["OpenClaw gateway :18810<br/>+ permission plugin"]
  gw -- "NemoClaw bridge" --> nemoclaw["NemoClaw sandbox :18789<br/>WSL / Docker"]
  planner --> ollama
  openclaw --> ollama
  nemoclaw --> ollama
```

## Main modules

| Module | Responsibility |
|---|---|
| `desktop/electron/main.cjs` | Window, IPC surface (every handler checks the caller), quit behaviour, macOS menu |
| `desktop/electron/services.cjs`, `platform.cjs`, `paths.cjs` | Start/stop/health of every service; per-system process control; where tools and data live |
| `desktop/electron/setup.cjs`, `setup-win.cjs`, `setup-mac.cjs` | First-run setup, installers per system, final service check |
| `desktop/src/` | The React interface |
| `desktop/electron/themes.cjs`, `desktop/src/lib/theme.ts`, `desktop/public/theme-boot.js` | Themes: the saved theme colours the window and the page before the first paint; `theme:set` keeps the window chrome in step. Colours are tokens in `desktop/src/styles.css` |
| `backend/scripts/pockpock_server.py` | The gateway: HTTP API, chat, local request policy |
| `backend/scripts/smart_router.py` | Model choice per request |
| `backend/projects/agent_core/` | The PockPock Agent loop |
| `backend/projects/agent_tools/` | Agent tools with schemas, permissions and tests |
| `backend/projects/planner/`, `validator/`, `run_store/`, `browser_automation/` | The separate backend services |
| `backend/projects/openclaw_bridge/`, `nemoclaw_bridge/` | Bridges to the two OpenClaw engines |
| `backend/projects/agent_extensions/` | Skills and MCP servers from a link, with approval |
| `backend/projects/mcp_hub/` | Local MCP (port 8776): runs the MCP servers added in PockPock and serves each to the agents at `/mcp/<name>` |
| `backend/projects/model_router/` | Provider-neutral model calls (Ollama today) |

## Key decisions

- **The app supervises the services.** Each service can be started, stopped and inspected on its own, and they start with the app. `backend/scripts/pockpock.py start` remains for headless and CI use; both use the same ports, token and logs.
- **Setup runs inside the app, not in the installer.** Multi-gigabyte downloads, permission prompts, restarts and progress are easier to show and resume there; the installer stays small and needs no administrator rights.
- **Setup ends with a real check.** An install can succeed while the service still fails; setup starts and checks every service so problems show up during setup, not on the first message.
- **On macOS, PockPock installs its own Python (via uv) and Node.js.** No Homebrew or password needed, and the user's own installs are untouched. An existing Python 3.12 or Node.js 22+ is reused.
- **OpenClaw permissions are enforced by a plugin inside OpenClaw**, because PockPock cannot intercept tool calls from outside the agent loop.

The full architecture document is [`docs/ARCHITECTURE.md`](../blob/main/docs/ARCHITECTURE.md); feature pages are indexed in [`docs/FEATURES.md`](../blob/main/docs/FEATURES.md).
