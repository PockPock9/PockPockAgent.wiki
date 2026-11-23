# Installation

## Requirements

| | Minimum | Recommended |
|---|---|---|
| System | Windows 10/11 64-bit, or macOS 12+ (Apple silicon or Intel) | Windows 11 with an NVIDIA GPU, or an Apple silicon Mac |
| Memory | 16 GB RAM | 32 GB RAM |
| Graphics | none (models run on the CPU, slowly) | NVIDIA GPU with 8 GB+ video memory, or Apple silicon |
| Disk | 20 GB free | 30 GB free with NemoClaw |
| Internet | during setup only | |

## 1. Download and install the app

| Your computer | Download |
|---|---|
| Windows 10 or 11 (64-bit) | [PockPock-Agent-Setup.exe](https://github.com/PockPock9/PockPockAgent/releases/latest/download/PockPock-Agent-Setup.exe) |
| Mac with Apple silicon (M1 or newer) | [PockPock-Agent-mac-arm64.dmg](https://github.com/PockPock9/PockPockAgent/releases/latest/download/PockPock-Agent-mac-arm64.dmg) |
| Mac with an Intel processor | [PockPock-Agent-mac-x64.dmg](https://github.com/PockPock9/PockPockAgent/releases/latest/download/PockPock-Agent-mac-x64.dmg) |

These links always download the newest version. Older versions are on the [Releases](https://github.com/PockPock9/PockPockAgent/releases) page.

**Windows:** open `PockPock-Agent-Setup.exe`. PockPock installs for your user only (no administrator rights), adds Desktop and Start-menu shortcuts, and opens by itself.

PockPock is not code-signed yet, so Windows may show a blue **"Windows protected your PC"** window. This is Windows being careful with a new program it does not know yet:

1. Press **More info**.
2. Press **Run anyway**.

**Mac:** open the downloaded file and drag **PockPock Agent** to **Applications**. The app is not notarized by Apple yet, so the first time:

1. Open PockPock Agent. macOS says it cannot verify the developer; press **Done**.
2. Open **System Settings → Privacy & Security**, scroll down, and press **Open Anyway** next to PockPock Agent.
3. Confirm. Later launches open normally.

## 2. Press "Set up PockPock"

On first launch PockPock shows what it will install and one button: **Set up PockPock**. Press it. Setup installs every prerequisite itself; you do not need to install Python, Node.js or anything else first.

![The welcome screen: what setup will do, this computer, the AI model, the download and the free space](images/setup-welcome.png)

*This example is from a PC that already had the model, so it shows a small download. On a new computer the download is about 7 to 10 GB.*

Setup:

- **Checks your computer** and picks an AI model that runs well on it: `qwen3.5:9b` with an NVIDIA graphics card of 8 GB or more or an Apple silicon Mac with 16 GB or more, otherwise the smaller `qwen3.5:4b`. A model you already have is kept.
- **Checks the free disk space** before downloading anything, and tells you how much to free up if there is not enough.
- **Installs** PockPock's services and a private browser for agent tasks, Ollama with the AI model, and the OpenClaw agent.
- **Keeps your computer awake** while it runs, so a long download is not cut off. You can keep using the computer.
- **Checks that everything works** at the end (see below).

It usually takes 10 to 60 minutes, depending on your internet connection.

### Customize

**Customize** shows every component and lets you choose the AI model yourself:

| Component | What it installs | Download |
|---|---|---|
| PockPock backend (always) | Python 3.12, the PockPock services, an isolated Chromium for agent web tasks | about 600–700 MB |
| Ollama and models | Ollama, the AI model (`qwen3.5:4b` about 3.4 GB, `qwen3.5:9b` about 6.6 GB, or `qwen3.5:27b` about 17 GB) and `qwen2.5:1.5b` (the Smart Router's classifier, about 1 GB) | about 5 to 19 GB |
| OpenClaw engine | Node.js if needed, OpenClaw, the PockPock permission plugin, and the OpenClaw skills you keep ticked | about 400 MB |
| NemoClaw engine (not installed unless you tick it) | Windows: WSL with Ubuntu, Docker Desktop and a NemoClaw sandbox. Mac (Apple silicon): Apple's Command Line Tools, Docker Desktop and a NemoClaw sandbox | about 8 GB |

![Customize: components and the AI model choice](images/setup-customize.png)

NemoClaw is the only component that asks you for anything:

- **Windows:** administrator approval, possibly a Windows restart, and an Ubuntu username you create once.
- **Mac:** your password once (to install Docker Desktop), and possibly Apple's Command Line Tools.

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

## Updates

**Windows:** PockPock updates itself. It checks for a new version shortly after it opens and every few hours, downloads it in the background, and shows **Restart to update** in the status bar when it is ready. Press it, or just quit PockPock: the update installs then. Your chats, settings and models are kept. To choose when updates download, switch off **Settings → Updates → Download updates automatically**; PockPock then asks first.

**Mac:** PockPock tells you when a new version is available (**Settings → Updates**). Press **Open download page**, download the new file and install it like the first time; your chats and settings are kept. Automatic installs on a Mac need an Apple-signed app, which PockPock is not yet.

The first start after an update may take a little longer while PockPock updates its services.

Version 0.1.0 cannot update itself: download the newest version once from the link above, and later versions update automatically.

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
| OpenClaw config and skills | `%USERPROFILE%\.openclaw` | `~/.openclaw` |
| MCP servers you added, with their keys (Local MCP) | `%LOCALAPPDATA%\PockPock\mcp-hub` | `~/Library/Application Support/PockPock/mcp-hub` |

Uninstalling the app keeps this data; delete the folders to remove it.
