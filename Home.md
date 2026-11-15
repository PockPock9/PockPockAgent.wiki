# PockPock Agent

PockPock Agent is a local-first AI agent desktop app for **Windows** and **macOS**. Everything runs on your own computer: the models (through [Ollama](https://ollama.com)), the agents, and every service they need. Nothing is sent to a cloud model.

It is laid out like a code-editor agent: chats on the left, the conversation in the middle, the open folder's files on the right, and a terminal at the bottom.

## What you can do with it

| Mode | What it does |
|---|---|
| **Chat** | Answers directly. The Smart Router picks the best local model for each message. |
| **PockPock Agent** | Plans a task, lets you approve or edit the plan, then works in a task folder with built-in tools (files, public web research, an isolated browser) and checks its own result. |
| **OpenClaw** | A full agent on your computer: commands, files, the browser, mouse and keyboard, skills and MCP servers. You choose how much it may do without asking. |
| **NemoClaw** | OpenClaw inside a sandbox, so it cannot touch your computer. |

Every action that changes something shows an approval card with **Allow once** or **Deny** first, unless you chose a permission mode that allows it.

## Start here

- [[Installation]]: download, what setup installs, requirements, first launch on a Mac.
- [[Using PockPock Agent|Using-PockPock-Agent]]: modes, approvals, permissions, files, terminal, skills and MCP servers.
- [[Services]]: what runs in the background and how to control it.
- [[Troubleshooting]]: common problems and fixes.
- [[Architecture]]: how the pieces fit together.
- [[Development]]: run from source, tests, building the installers.

## Status

- Windows: installer built and tested on Windows 11.
- macOS: supported in code and built by GitHub Actions, but **not yet tested on a real Mac**. Reports are welcome.
- NemoClaw on macOS needs Apple silicon; NVIDIA lists its macOS support as "tested with limitations".
