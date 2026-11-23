# Services

PockPock Agent starts and supervises everything it needs. All services listen only on `127.0.0.1`.

| Service | Port | Role |
|---|---|---|
| Ollama | 11434 | Runs the models |
| Planner | 8771 | Plans agent tasks, reviews plans, picks a model |
| Validator | 8772 | Checks an agent's workspace before a task is reported done |
| Run store | 8773 | Saves agent runs and their events |
| Browser automation | 8774 | Isolated Chromium for agent web tasks and browser recipes |
| Local MCP | 8776 | Runs the MCP servers you added, once, for the agents; stopping it stops those servers (since 0.2.9) |
| PockPock gateway | 8766 | The API the app talks to: chat, Smart Router, agents, approvals |
| OpenClaw gateway | 18810 | The OpenClaw engine (optional) |
| NemoClaw sandbox | 18789 | The NemoClaw engine (optional) |

![The Services page](images/services.png)

## Startup

When the app opens it checks every service and starts the missing ones in order: Ollama; then the planner, validator, run store, browser automation and Local MCP together; then the gateway, OpenClaw and NemoClaw. Services that are already running are adopted, not restarted. No model is loaded until a message needs one.

Settings (on the **Services** page):

- **Start services when the app opens** (on by default)
- **Include NemoClaw** (it uses about 2 GB of memory; turn it off on low-memory computers)
- **Stop services when the app closes**: only the services the app started are stopped
- **Open PockPock Agent when I sign in**

## The Services page

- **Start all** / **Stop all**
- Start, stop or restart each service
- The last 200 lines of each service's log, and a button to open the log folder

The status bar at the bottom shows the backend, Ollama, the Smart Router, OpenClaw and NemoClaw, and which models are loaded. Click it to open Services.

## Logs

| Log | Windows | Mac |
|---|---|---|
| Backend services, Ollama (when started by the app) | `%LOCALAPPDATA%\PockPock\logs` | `~/Library/Application Support/PockPock/logs` |
| Ollama started elsewhere | `%LOCALAPPDATA%\Ollama\server.log` | `~/.ollama/logs/server.log` |
| OpenClaw | `%TEMP%\openclaw\openclaw-<date>.log` | `/tmp/openclaw/openclaw-<date>.log` |

## NemoClaw after a restart

After a computer restart the NemoClaw sandbox usually needs to be recovered before it works. The app does this when it starts NemoClaw: it starts Docker and Ollama, runs `nemoclaw pockpock start`, falls back to `recover`, then re-checks inference with `connect --probe-only`. Each step is written to the NemoClaw log.
