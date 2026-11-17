# Using PockPock Agent

Shortcuts use **Ctrl** on Windows and **⌘** on a Mac.

| Shortcut | Action |
|---|---|
| Ctrl/⌘ + N | New chat |
| Ctrl/⌘ + B | Show or hide the chat list |
| Ctrl/⌘ + J | Show or hide the terminal |
| Ctrl/⌘ + Shift + E | Show or hide the Files panel |

## Modes

Pick a mode in the composer's mode picker.

### Chat

A direct answer with no tools. **Smart route** lets the Smart Router choose a model for each message; you can also pick any switched-on model yourself. A model loads into memory only when a message uses it.

### PockPock Agent

1. Describe the task. The planner writes a plan, success checks and the files it will deliver; a reviewer checks the plan.
2. **Approve and run**, **Edit plan**, or **Decline**. Nothing runs before you approve.
3. The agent works in a task folder: the folder you opened, or a new temporary one. You see each step, files it changed, sources it read, and files it produced.

How a task runs:

```mermaid
flowchart TD
  ask["You describe a task"] --> plan["Planner writes a plan, success checks<br/>and the files it will deliver"]
  plan --> review["Reviewer checks the plan"]
  review --> you{"You review the plan"}
  you -- "Decline" --> stop["Nothing runs"]
  you -- "Edit plan" --> edit["You change the plan"] --> you
  you -- "Approve and run" --> work["Agent works in the task folder<br/>with its tools"]
  work --> change{"Does a change need approval?"}
  change -- "No: allowed by the permission mode" --> apply["Change applied"]
  change -- "Yes" --> card{"Allow once or Deny"}
  card -- "Allow once" --> apply
  card -- "Deny" --> skip["Change skipped and reported"] --> work
  apply --> check["Validator checks the workspace<br/>and the success checks"]
  check -- "Issues found" --> work
  check -- "Passes" --> done["Result: changed files, sources<br/>and delivered files"]
```

**1. Review the plan.** The plan card shows the steps, success checks, delivered files, task folder and the reviewer's verdict.

![Plan card with Approve and run, Edit plan and Decline](images/agent-plan.png)

**2. Approve changes.** With **Auto-review**, each file change shows its diff first.

![Approval card showing the diff of a new file](images/agent-approval.png)

**3. Check the result.** The agent validates its work and lists what it changed and delivered.

![Finished task with validation results and the changed file](images/agent-done.png)

Permissions:

| Permission | What the agent may do |
|---|---|
| Default | Read only |
| Auto-review | Asks before each file change |
| Full access | Changes files in the task folder without asking and runs the project's own build and test scripts |

PockPock Agent only works on attached files, public websites named in the task (private and local addresses are blocked), and its task folder. It has no general shell.

Large models are slow when they do not fit in video memory: `qwen3.5:27b` on a 12 GB GPU takes about 3 minutes for a small task. Pick `qwen3.5:9b` for speed.

### OpenClaw

An agent that runs directly on your computer, with no sandbox.

![OpenClaw asking before it runs a command](images/openclaw-approval.png)

Its permission picker sets what it may do without asking:

| Permission | Behaviour |
|---|---|
| Ask first | Every tool call shows an approval card |
| Auto-approve safe | Read-only and low-risk calls run; others ask |
| Full access | Everything runs without asking (shown in amber) |

Unknown tools always ask. The permission is enforced by the PockPock permission plugin inside OpenClaw.

For prompts to try, see [[OpenClaw examples|OpenClaw-Examples]].

### NemoClaw

OpenClaw inside a sandbox (WSL on Windows, Docker on a Mac). It cannot see your files or programs. Skills and MCP servers added through PockPock are not available inside it.

## Timing

Every reply shows where its time went, to a tenth of a second:

![Working: the bolt of the PockPock mark pulses next to "Planning and reviewing the task" with a timer, and a bar sweeps in the composer](images/working.png)

- **While it runs:** a counter next to the model name, in the **Thinking** indicator, and on the current step. The bolt of the PockPock mark pulses next to what the agent is doing, and a thin bar sweeps across the top of the composer, so you can always tell it is working. With **reduce motion** on in your system settings, nothing moves and the text stays.
- **Steps:** each finished step shows how long it took, and the summary shows the total ("Worked through 21 steps in 1 min 18.1 s"). A step that waited for your approval includes that wait.
- **Plan card:** how long planning took ("planned in 10.6 s").
- **Under the reply:** a breakdown, for example *Planning 10.6 s · Waiting for you 27.5 s · Working 40.1 s · Total 1 min 18.1 s*.

| Mode | Breakdown |
|---|---|
| Chat | **Thinking** (until the first word), **Writing**, **Total** |
| PockPock Agent | **Planning** (until the plan card), **Waiting for you**, **Working**, **Total** |
| OpenClaw, NemoClaw | **Thinking** (until the first output), **Waiting for you**, **Working**, **Total** |

**Waiting for you** is the time the plan card and approval cards waited for your click; it is not counted as the model's time. Times are measured in the app, so they include loading the model: the first message after a model was unloaded shows a longer **Thinking** time.

## Themes

Open **Settings → Theme** and pick one. The change applies at once and PockPock opens in it next time.

![Settings → Theme, with a colour preview for each theme](images/settings-theme.png)

| Theme | Look |
|---|---|
| **PockPock Dark** | The default. Dark, with a violet accent. |
| **Volt** | Ink-black surfaces with the brand's volt yellow. Yellow buttons have dark text. |
| **Storm** | The same ink surfaces with the brand's storm violet. |
| **Feather** | Light: warm white with ink text and storm violet. |
| **System** | Feather when your computer is in light mode, PockPock Dark when it is in dark mode. Switches while the app is open. |

Every theme meets WCAG AA contrast for text, buttons, borders, status colours, code, the terminal and the focus ring. Status is never shown by colour alone.

![The same plan review in PockPock Dark, Volt, Storm and Feather](images/themes.png)

## Approvals

Approval cards show the exact command, file path and diff, or web address, with **Allow once** and **Deny**.

## Files and terminal

- **Files** (right) shows the open folder. Attach a file to your next message, open it, or show it in Explorer/Finder. Use the folder button in the title bar to open a folder.
- **Terminal** (bottom) is PowerShell on Windows and your login shell (zsh) on a Mac, in the open folder.
- Attach documents or images with the **+** button or by dragging them onto the chat.

## Skills and MCP servers

Paste a GitHub link to a skill or an MCP server in the composer, or add it on the **Skills** / **MCP servers** page. PockPock shows the source, commit and exact command, and installs only after you approve. Switch any of them off without removing it. Skills and MCP servers are third-party code: PockPock shows what it installs but does not review it.

## Other pages

| Page | Purpose |
|---|---|
| Browser recipes | Saved, versioned web workflows; each step asks for approval when it runs |
| Activity | Which model handled each request and how long it took (no prompt text is stored) |
| Connectors | Connect GitHub, email, Telegram, Slack, Discord and Notion (see [[Connectors]]) |
| Models | Switch local models on or off |
| Cloud models | Connect NVIDIA NIM, OpenRouter or Alibaba Cloud Model Studio (see [[Cloud models|Cloud-Models]]) |
| Maintenance | Reports you saved with the **Report** button, and the Maintenance Manager (see [[Reports and Maintenance|Reports-and-Maintenance]]) |
| Memory | Review and delete learned preferences |
| Research | Allow or block agent access to named public websites |
| Services | Start, stop and inspect every background service (see [[Services]]) |
| Settings | Startup options, Run setup |
