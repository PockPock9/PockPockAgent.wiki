# Using PockPock Agent

Shortcuts use **Ctrl** on Windows and **⌘** on a Mac.

| Shortcut | Action |
|---|---|
| Ctrl/⌘ + K | Find any task, page, setting or theme |
| Ctrl/⌘ + N | New task |
| Ctrl/⌘ + B | Show or hide the task list |
| Ctrl/⌘ + J | Show or hide the terminal |
| Ctrl/⌘ + Shift + E | Show or hide the Inspector |

## The window

![Agent Studio: task list, a task with its run bar, and the Inspector](images/home.png)

- **Rail** (far left): **Tasks**, **Workshop** (skills, MCP servers, connectors, browser recipes, research, models, memory, services, maintenance, activity), **Activity**, **Services** and **Settings**. A dot shows when something needs you.
- **Task list**: **Needs you** (a plan or approval is waiting), **Running**, then today and earlier. Each task says its engine, its state and how long it has run.
- **Run bar** (above the task): the phases **Understand → Plan → Act → Verify**, what is happening now, **Signal** (how long since the agent last sent anything) and the elapsed time.
  - With PockPock Agent it shows **Step 3 of 5** when the agent says which plan step it is on.
  - After 10 seconds with nothing new it says so and offers **Keep waiting**, **Use *a smaller model*** or **Stop**. Nothing ever just looks frozen.
  - Waiting for you: a solid bar and **Review**, which jumps to the card.
  - Failed: what happened, what was kept, and **Retry**, **Open Services** or **Report**.
- **Inspector** (right): the engine and model, **Context used** (how full the model's memory is), the permission, the task folder and the files the task read, changed or created. Its **Files** tab shows the open folder and **Terminal** opens the terminal.
- **Notifications** (bottom right): an update that is ready, the gateway stopped or Ollama not running, and a watched page that changed.

## Engines

Pick an engine in the composer's engine picker.

### Chat

A direct answer with no tools. **Smart route** lets the Smart Router choose a model for each message; you can also pick any switched-on model yourself. A model loads into memory only when a message uses it.

### PockPock Agent

1. Describe the task. The planner writes a plan, success checks and the files it will deliver; a reviewer checks the plan, and PockPock checks it against the folder and your permission (**Files found**, **Tools allowed**, **Nothing unclear**) before you see it.
2. If the plan has a question, answer it with one click (or type an answer) and the task is planned again with it. **Edit plan** lets you change, reorder, remove or add steps. Then **Approve and run**, or **Decline**. Nothing runs before you approve.
3. The agent works in a task folder: the folder you opened, or a new temporary one. You see each step, files it changed, sources it read, and files it produced.
4. While it works, the composer becomes a **note** box: what you type is given to the agent at its next step.
5. If a step fails, the card says what was kept and offers **Retry from step N**: a new task that skips the steps already done.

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
  change -- "Yes" --> card{"Allow once, Allow for this task, or Deny"}
  card -- "Allow once or for this task" --> apply
  card -- "Deny" --> skip["Change skipped and reported"] --> work
  apply --> check["Validator checks the workspace<br/>and the success checks"]
  check -- "Issues found" --> work
  check -- "Passes" --> done["Result: changed files, sources<br/>and delivered files"]
```

**1. Review the plan.** The plan card shows the checks it passed, the steps, success checks, delivered files, task folder, the reviewer's verdict, and any question with answer buttons.

![Plan card: plan checks, a question with answer buttons, steps and success checks](images/agent-plan.png)

**2. Follow it.** The run bar shows the phase and **Step 2 of 4**, the plan card marks that step **Now**, and the Inspector shows the context used and the files read.

![A running task: Step 2 of 4 in the run bar, the current step marked Now, and the note box under it](images/working.png)

**3. Approve changes.** With **Auto-review**, each file change shows its diff first. **Allow for this task** allows that kind of change for the rest of the task.

![Approval card with the diff of a new file and Allow once, Allow for this task and Deny](images/agent-approval.png)

**4. Check the result.** The agent checks its work against the success checks and lists what it changed and delivered.

![Finished task: the approval allowed for this task, the answer and the timing](images/agent-done.png)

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

The run bar shows the elapsed time and how long since the agent last sent anything. Every reply also shows where its time went, to a tenth of a second:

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

Approval cards show the exact command, file path and diff, or web address, with **Allow once**, **Allow for this task** and **Deny**. **Allow for this task** allows the same kind of action for the rest of the task: any file change, the same browser action, or in OpenClaw the same command or tool.

## Files and terminal

- **Files** (Inspector → **Files**) shows the open folder. Attach a file to your next message, open it, or show it in Explorer/Finder. Use **Open folder** above the composer to open a folder.
- **Terminal** (under the composer, **Ctrl/⌘ + J**) is PowerShell on Windows and your login shell (zsh) on a Mac, in the open folder.
- Attach documents or images with the **+** button or by dragging them onto the chat.

## Watching pages for changes

Sources a PockPock Agent task read are listed under its reply. **Save** keeps a copy with the task; **Check for changes** reads the page again now. Turn on **Watch for changes** and PockPock reads that page again every 6 hours while it runs, and tells you when its text changed.

![Workshop → Research: two watched pages, one marked Changed, with Check now, Mark as seen and Stop watching](images/research-watch.png)

- Watching is off unless you turn it on for a page, and only happens while **Allow reading public websites** is on (**Workshop → Research**).
- **Workshop → Research** lists watched pages with when they were checked and will be checked next, a **Changed** badge, and **Check now**, **Mark as seen** and **Stop watching**.
- Each new version is kept with its task. Up to 50 pages can be watched.

## Skills and MCP servers

Paste a GitHub link to a skill or an MCP server in the composer, or add it on the **Skills** / **MCP servers** page. PockPock shows the source, commit and exact command, and installs only after you approve. Switch any of them off without removing it. Skills and MCP servers are third-party code: PockPock shows what it installs but does not review it.

### Local MCP

MCP servers you add run in **Local MCP**, a PockPock service on the **Services** page (since 0.2.9). Each server starts the first time an agent uses it and is then shared; one that crashes is started again. Their keys are kept by PockPock (encrypted on Windows) instead of in OpenClaw's settings. OpenClaw uses these servers today; PockPock Agent and NemoClaw are planned next.

![The MCP servers page with two servers running in Local MCP](images/mcp-servers.png)

On **Workshop → MCP servers** each server shows its state: **Running · N tools**, **Starts when used**, **Error** (with the reason), or **Local MCP stopped**. **Log** shows what the server printed; **Restart** starts it again now. Servers you added before 0.2.9 move into Local MCP by themselves when PockPock starts. Servers added outside PockPock, and servers using the older SSE connection, stay with OpenClaw.

If adding a server says **Local MCP is not running**, start **Local MCP** on the **Services** page. Developer details: [Local MCP](https://github.com/PockPock9/PockPockAgent/blob/main/docs/features/local-mcp.md).

## Other pages

| Page | Purpose |
|---|---|
| Browser recipes | Saved, versioned web workflows; each step asks for approval when it runs |
| Activity | Which model handled each request and how long it took (no prompt text is stored) |
| Connectors | Connect GitHub, email, Telegram, Slack, Discord and Notion (see [[Connectors]]) |
| Models | Switch local models on or off |
| Cloud models | Connect NVIDIA NIM, OpenAI, Claude (Anthropic) or Alibaba Cloud Model Studio (see [[Cloud models|Cloud-Models]]) |
| Maintenance | Reports you saved with the **Report** button, and the Maintenance Manager (see [[Reports and Maintenance|Reports-and-Maintenance]]) |
| Memory | Review and delete learned preferences |
| Research | Allow or block agent access to named public websites, and the pages you watch for changes |
| Services | Start, stop and inspect every background service (see [[Services]]) |
| Settings | Theme, Smart Router, Ollama and services, OpenClaw, NemoClaw, updates, Run setup |
