<p align="center"><img src="images/pockpock-icon.png" width="96" height="96" alt=""></p>

# PockPock Agent

PockPock Agent is a local-first AI agent desktop app for **Windows** and **macOS**. Everything runs on your own computer: the models (through [Ollama](https://ollama.com)), the agents, and every service they need. Nothing is sent to a cloud model.

Since 0.2.7 the window is **Agent Studio**: an icon rail and your tasks on the left, the task in the middle with a **run bar** that always says what the agent is doing, and an **Inspector** on the right with the model, the context used and the files the task touched.

![Agent Studio: the task list, a finished research task with its run bar and sources, the Inspector, and a notification that a watched page changed](images/home.png)

## What you can do with it

| Mode | What it does |
|---|---|
| **Chat** | Answers directly. The Smart Router picks the best local model for each message. |
| **PockPock Agent** | Plans a task, lets you approve or edit the plan, then works in a task folder with built-in tools (files, public web research, an isolated browser) and checks its own result. |
| **OpenClaw** | A full agent on your computer: commands, files, the browser, mouse and keyboard, skills and MCP servers. You choose how much it may do without asking. |
| **NemoClaw** | OpenClaw inside a sandbox, so it cannot touch your computer. |

Every action that changes something shows an approval card with **Allow once** or **Deny** first, unless you chose a permission mode that allows it.

## The look

The PockPock mark is a chicken foot whose centre toe is a lightning bolt. It sits in the title bar, and while an agent thinks, plans or runs a tool its bolt pulses next to what the agent is doing, with a running timer.

Pick a theme in **Settings → Theme**: **PockPock Dark** (the default), **Volt** and **Storm** in the brand's colours, **Feather** for light mode, or **System** to follow your computer. Every theme meets WCAG AA contrast. More in [[Using PockPock Agent|Using-PockPock-Agent#themes]].

![The same plan review in PockPock Dark, Volt, Storm and Feather](images/themes.png)

## How it fits together

The app starts and watches every service; the interface talks only to the PockPock gateway, which reaches the models and the agent engines. Everything listens on `127.0.0.1` only.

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

More in [[Architecture]].

## Start here

- [[Installation]]: download, what setup installs, requirements, first launch on a Mac.
- [[Using PockPock Agent|Using-PockPock-Agent]]: the window, engines, plans, approvals, permissions, watching pages, files, terminal, skills and MCP servers.
- [[OpenClaw examples|OpenClaw-Examples]]: prompts to try with the OpenClaw engine.
- [[Connectors]]: connect GitHub, email, Telegram, Slack, Discord and Notion so the agent can use them.
- [[Cloud models|Cloud-Models]]: use models from NVIDIA NIM, OpenAI, Claude (Anthropic) or Alibaba Cloud Model Studio.
- [[Reports and Maintenance|Reports-and-Maintenance]]: report a reply that went wrong and let PockPock fix itself, with your approval.
- [[Services]]: what runs in the background and how to control it.
- [[Troubleshooting]]: common problems and fixes.
- [[Architecture]]: how the pieces fit together.
- [[Development]]: run from source, tests, building the installers.

## Status

- Windows: installer built and tested on Windows 11.
- macOS: supported in code and built by GitHub Actions, but **not yet tested on a real Mac**. Reports are welcome.
- NemoClaw on macOS needs Apple silicon; NVIDIA lists its macOS support as "tested with limitations".
