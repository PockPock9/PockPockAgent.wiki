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

Permissions:

| Permission | What the agent may do |
|---|---|
| Default | Read only |
| Auto-review | Asks before each file change |
| Full access | Changes files in the task folder without asking and runs the project's own build and test scripts |

PockPock Agent only works on attached files, public websites named in the task (private and local addresses are blocked), and its task folder. It has no general shell.

Large models are slow when they do not fit in video memory: `qwen3.5:27b` on a 12 GB GPU takes about 3 minutes for a small task. Pick `qwen3.5:9b` for speed.

### OpenClaw

An agent that runs directly on your computer, with no sandbox. Its permission picker sets what it may do without asking:

| Permission | Behaviour |
|---|---|
| Ask first | Every tool call shows an approval card |
| Auto-approve safe | Read-only and low-risk calls run; others ask |
| Full access | Everything runs without asking (shown in amber) |

Unknown tools always ask. The permission is enforced by the PockPock permission plugin inside OpenClaw.

### NemoClaw

OpenClaw inside a sandbox (WSL on Windows, Docker on a Mac). It cannot see your files or programs. Skills and MCP servers added through PockPock are not available inside it.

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
| Models | Switch local models on or off |
| Memory | Review and delete learned preferences |
| Research | Allow or block agent access to named public websites |
| Services | Start, stop and inspect every background service (see [[Services]]) |
| Settings | Startup options, Run setup |
