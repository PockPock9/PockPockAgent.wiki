# Troubleshooting

| Problem | Fix |
|---|---|
| Setup opens on every start | The backend is missing or the last setup did not finish. Press **Install** or **Continue setup**; read **Show details** if a step fails. |
| Setup: "Installed, but … did not start" | The final check found a service that does not run. Open **Services**, read its log, fix the cause, then **Try again**. |
| Setup stops with "Restart Windows" | WSL was just installed. Restart; setup continues on the next launch. |
| Setup: "A terminal opened to finish setting up Ubuntu" | Create the Ubuntu user in that window, close it, press **Continue setup**. |
| Status bar says a service is stopped | **Services** → **Start**, or **Start all**. Its log is one click away. |
| Chat or PockPock Agent does not answer | Ollama and the gateway must run (**Services**) and the Smart Router must be on (**Settings**). |
| PockPock Agent: "The planner model failed" | The planning model did not answer in time or Ollama returned an error. Pick a smaller model, or wait for a large one to load. Check Ollama's log. |
| An agent looks stuck | The run bar's **Signal** says how long since it last sent anything. After 10 s it explains why (often a model loading, or a large model working slowly: each step can take 10–50 s on a model bigger than your video memory) and offers **Keep waiting**, **Use *a smaller model*** or **Stop**. Use `qwen3.5:9b` for speed. |
| "The PockPock gateway is stopped" or "Ollama is not running" in the corner | Press **Open Services** on the notification and start it. |
| A watched page is never checked | Watching only works while **Workshop → Research → Allow reading public websites** is on. The Research page says when checks are paused. |
| "OpenClaw is not ready" | **Services** → OpenClaw gateway → **Start**. On Windows, start it from the app or PowerShell, never from Git Bash. |
| NemoClaw does not start | Docker Desktop must run. Start it, then **Services** → NemoClaw → **Start**; check its log. |
| "Another chat is still working" | One turn runs at a time. Wait, or press Stop in that chat. |
| Terminal: "The terminal component could not be loaded" | Reinstall the app (or `npm install` in `desktop/` when running from source). |
| Windows: the window does not open when started from a VS Code terminal | VS Code sets `ELECTRON_RUN_AS_NODE`. Use `npm run app` or the shortcut. |
| Mac: "cannot verify the developer" | The app is not notarized yet. **System Settings → Privacy & Security → Open Anyway**, once. |
| Mac: "is damaged and can't be opened" | The download was altered or only partly copied. Download the `.dmg` again and drag the app to Applications. |
| Mac: NemoClaw is not offered | It needs Apple silicon. Intel Macs can use Chat, PockPock Agent and OpenClaw. |

## Reporting a problem

Open an [issue](../issues) with:

- your system (Windows/macOS version, Apple silicon or Intel, RAM, GPU);
- what you did and what you saw;
- the relevant log from **Services** (remove anything private first);
- for setup problems, the text from **Show details** on the Setup page.
