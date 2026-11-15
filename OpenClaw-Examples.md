# OpenClaw examples

OpenClaw is the PockPock engine that works directly on your computer: it runs commands, reads and changes files, drives a browser, and uses skills and MCP servers. This page lists prompts to try, grouped by what they show.

![OpenClaw asking before it runs a command](images/openclaw-approval.png)

## Before you start

1. In the composer, pick **OpenClaw** in the engine picker.
2. Pick a permission mode:

   | Mode | Use it when |
   |---|---|
   | **Ask first** | You are trying OpenClaw out, or the task deletes or changes things. Every command and file change shows an approval card. |
   | **Auto-approve safe** | You trust the task. Read-only and low-risk calls run; anything else still asks. |
   | **Full access** | You trust the task completely. Nothing asks. |

3. For a task about a project, open its folder first (the folder button at the top). OpenClaw starts there.
4. Pick a model in the composer. A small model (such as `qwen3.5:9b`) answers quickly; a large one handles harder, multi-step tasks but is much slower when it does not fit in your graphics card's memory.

Read each approval card before pressing **Allow once**: it shows the exact command or file change.

## Files and folders

- *"List the 10 largest files in my Downloads folder and how much space they use."*
- *"Find every PDF on my Desktop from this year and move them into a folder called PDFs 2026."*
- *"Rename the photos in this folder to YYYY-MM-DD_###.jpg using the date each was taken. Show me the plan before you rename anything."*
- *"Find duplicate files in this folder and list them. Don't delete anything."*

## Your computer

- *"How much free disk space and memory do I have, and which 5 programs use the most memory?"*
- *"Check whether Node.js, Python and Git are installed and print their versions."*
- *"Which program is listening on port 8766?"*

## Code (open the project folder first)

- *"Explain what this project does and how its folders are laid out."*
- *"Run the tests and summarize what fails and why."*
- *"This Python script crashes with a KeyError. Find out why."* (uses the **python-debugpy** skill)
- *"Profile why this Node.js script is slow."* (uses **node-inspect-debugger**)
- *"Build a throwaway prototype to check whether SQLite can handle a million rows here, then report."* (uses **spike**)

## GitHub (needs the GitHub CLI, `gh`, signed in)

- *"Show the open issues and pull requests on owner/repo."*
- *"Did the last CI run on main pass? If not, show me the failing step."* (uses **github**)

## Web and browser

- *"Open the Ollama website and tell me the newest version."* (uses **browser-automation**)
- *"What's the weather in Tokyo this week?"* (uses **weather**)

## Diagrams and images

- *"Draw a diagram of how the folders in this project depend on each other, as an SVG."* (uses **diagram-maker**)
- *"Make a meme about waiting for a large model to load."* (uses **meme-maker**)

## Extending OpenClaw

- *"Search ClawHub for a skill that works with Excel files."* (uses **clawhub**)
- *"Create a skill that turns my meeting notes into a to-do list."* (uses **skill-creator**)
- Paste a GitHub link to a skill, or an MCP server address, into the composer. PockPock shows what it would install, and adds it only after you approve. You can also do this on the **Skills** and **MCP servers** pages.

![The Skills page: add a skill from a link, or switch built-in skills on and off](images/skills.png)

The skills named above are built into OpenClaw. Which ones you have depends on what you kept ticked during [[Setup|Installation]]; the **Skills** page lists yours, and the switch next to each one turns it off without removing it. Some skills need an account or key before they work (for example **notion**), and some only work on a Mac (for example **canvas**).

## Good habits

- OpenClaw runs **without a sandbox**. Keep **Ask first** on for anything that deletes, moves or overwrites files, and for commands you don't recognise.
- For experiments you don't fully trust, use **NemoClaw** instead: the same agent inside a sandbox that cannot see your files or programs.
- Ask for a plan first ("show me what you will do before doing it") on tasks that touch many files.
- If a reply is slow, switch to a smaller model in the composer.

See also: [[Using PockPock Agent|Using-PockPock-Agent]] for permissions and approval cards.
