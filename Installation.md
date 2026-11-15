# Installation

## Requirements

| | Minimum | Recommended |
|---|---|---|
| System | Windows 10/11 64-bit, or macOS 12+ (Apple silicon or Intel) | Windows 11 with an NVIDIA GPU, or an Apple silicon Mac |
| Memory | 16 GB RAM | 32 GB RAM |
| Graphics | none (models run on the CPU, slowly) | NVIDIA GPU with 8 GB+ video memory, or Apple silicon |
| Disk | 20 GB free | 30 GB free with NemoClaw |
| Internet | during setup only | |

## 1. Install the app

Download the installer from the [Releases](../releases) page or from the latest **Desktop installers** run on the [Actions](../actions) tab.

**Windows:** run `PockPock-Agent-Setup-<version>.exe`. It installs for your user only (no administrator rights), adds Desktop and Start-menu shortcuts, and opens the app. The installer is not code-signed yet, so SmartScreen may warn: choose **More info → Run anyway**.

**Mac:** download `PockPock-Agent-<version>-mac-arm64.dmg` (Apple silicon: M1 or newer) or `-mac-x64.dmg` (Intel). Open it and drag **PockPock Agent** to **Applications**. The app is not notarized by Apple yet, so the first time:

1. Open PockPock Agent. macOS says it cannot verify the developer; press **Done**.
2. Open **System Settings → Privacy & Security**, scroll down, and press **Open Anyway** next to PockPock Agent.
3. Confirm. Later launches open normally.

## 2. Run Setup

On first launch the app opens **Setup**. Tick what you want and press **Install**. Setup installs every prerequisite itself; you do not need to install Python, Node.js or anything else first.

| Component | What it installs | Download |
|---|---|---|
| PockPock backend (always) | Python 3.12, the PockPock services, an isolated Chromium for agent web tasks | about 600–700 MB |
| Ollama and models | Ollama, `qwen3.5:9b` (default model) and `qwen2.5:1.5b` (the Smart Router's classifier) | about 8 GB |
| OpenClaw engine | Node.js if needed, OpenClaw, the PockPock permission plugin, and the OpenClaw skills you keep ticked | about 400 MB |
| NemoClaw engine | Windows: WSL with Ubuntu, Docker Desktop and a NemoClaw sandbox. Mac (Apple silicon): Apple's Command Line Tools, Docker Desktop and a NemoClaw sandbox | about 8 GB |

What setup may ask you for:

- **Windows:** NemoClaw needs administrator approval, may need a Windows restart, and asks you to create an Ubuntu username once.
- **Mac:** nothing for the backend, Ollama or OpenClaw: they install into your user folders, without a password and without Homebrew. NemoClaw asks for your password once (to install Docker Desktop) and may ask you to install the Command Line Tools.

![Setup: choose what to install](images/setup-choose.png)

If setup stops for a restart or a step you must finish, it remembers where it was: reopen the app or press **Continue setup**.

## 3. The final check

When the installs finish, setup starts every service and checks it:

- each backend service answers its health check;
- Ollama answers and `qwen2.5:1.5b` produces a short test reply;
- the PockPock API responds;
- OpenClaw and NemoClaw (if installed) are listening.

Only when every check passes does setup say **PockPock is ready**.

![Setup finished: every service running and checked](images/setup-done.png)

 If something fails, it names the service; open **Services** to read its log, then press **Try again**.

## Repair or add components later

**Settings → Run setup** opens Setup again. Anything already installed is checked and skipped, so running it again repairs a broken install.

## Where things are stored

| What | Windows | Mac |
|---|---|---|
| Chats and settings | `%APPDATA%\PockPock Agent` | `~/Library/Application Support/PockPock Agent` |
| Backend data and logs | `%LOCALAPPDATA%\PockPock` | `~/Library/Application Support/PockPock` |
| PockPock's own Python and Node.js | `%LOCALAPPDATA%\PockPock\runtime` | `~/Library/Application Support/PockPock/runtime` |
| Agent task folders | `%USERPROFILE%\PockPock AI Tasks` | `~/PockPock AI Tasks` |
| Models | `%USERPROFILE%\.ollama` | `~/.ollama` |
| OpenClaw config, skills, MCP servers | `%USERPROFILE%\.openclaw` | `~/.openclaw` |

Uninstalling the app keeps this data; delete the folders to remove it.
