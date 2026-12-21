---
title: "Hermes Agent Setup: Windows, Mac & Linux Step by Step"
description: "Install Hermes Agent by Nous Research on Windows, macOS and Linux. Copy-paste commands, provider setup, fixes for common errors and safety tips."
slug: how-to-setup-hermes-agent-windows-mac-linux
date: 2026-12-21
lastmod: 2026-12-21
image: cover.jpg
author: F9XR Team
keywords:
    - how to set up Hermes Agent
    - install Hermes Agent on Windows
    - Hermes Agent Mac install
    - Hermes Agent Linux
    - Nous Research Hermes Agent
    - Hermes Agent WSL2
    - hermes setup
    - hermes model
    - Nous Portal
    - self-hosted AI agent
categories:
    - Tutorials
tags:
    - ai-agents
    - self-hosting
    - developer-setup
    - open-source
draft: false
math: false
faq:
    - question: "How do I install Hermes Agent?"
      answer: "Run the official installer for your system. On Linux, macOS and WSL2, use the curl command that ends in install.sh. On native Windows, run the PowerShell line that ends in install.ps1. Then reload your shell, run hermes, and choose a model provider with hermes setup or hermes model."
    - question: "Does Hermes Agent work on Windows?"
      answer: "Yes. Hermes Agent runs natively on Windows 10 and 11 through a PowerShell installer, through WSL2, or through the Hermes Desktop app on Windows 11 22H2 or later. Chat, the messaging gateway, cron and MCP servers run natively. WSL2 is a convenient fallback for POSIX workflows, not a requirement."
    - question: "Does Hermes Agent work on Mac?"
      answer: "Yes. Hermes Desktop supports macOS 13 Ventura or later on Apple Silicon. The command-line installer also works from Terminal. Intel Macs are not supported by the desktop app, and the docs list Apple Silicon as the supported Mac platform, so Intel results are best effort."
    - question: "Is Hermes Agent free?"
      answer: "The software is free and open source under the MIT license. Model usage is separate. Hermes offers a free starter option with no account or API key on first setup, and you can also use a paid provider, a Nous Portal subscription, or a local model you run yourself at no per-token cost."
    - question: "Can Hermes Agent run with a local model?"
      answer: "Yes. Choose a custom endpoint in the hermes model picker and point it at Ollama, LM Studio, vLLM or llama.cpp. The model must have a context window of at least 64K tokens, so raise the local context size before you start, or Hermes will reject the model at startup."
    - question: "How do I fix \"hermes: command not found\"?"
      answer: "Reload your shell with source ~/.bashrc or source ~/.zshrc, or open a new terminal on Windows. If it still fails, add ~/.local/bin to your PATH. Then run hermes doctor, which reports missing components and tells you how to fix them."
---

Most AI agents are easy to install and hard to trust. They run shell commands, touch your files and talk to a model provider, so the setup you choose on day one matters more than the first prompt you type.

Hermes Agent, the open-source agent from Nous Research, makes the install part simple. One command on Linux and Mac, one PowerShell line on Windows, or a desktop app if you would rather click than type. The part people trip over is everything after that: picking a model provider, getting a first chat to work, and keeping the agent from doing something you did not ask for.

This guide walks through all of it on Windows, macOS and Linux, with the exact commands, the settings worth changing early, and a troubleshooting table for the errors you are most likely to meet.

<!--more-->

A note on naming: this guide is about Hermes Agent, the autonomous agent software. It is not the same thing as the Hermes language models that Nous Research also trains, although you can use those models through the agent.

## Quick Answer: How Do You Install Hermes Agent?

Pick the line for your system, run it in a terminal, then run `hermes setup`.

| System | Install command |
|---|---|
| Linux, macOS or WSL2 | `curl -fsSL https://hermesagent.com/install.sh \| bash` |
| Windows (native PowerShell) | `iex (irm https://hermesagent.com/install.ps1)` |
| Windows or Mac (no terminal) | Download Hermes Desktop from the official site and run the installer |

After the installer finishes, reload your shell with `source ~/.bashrc` (or `source ~/.zshrc`), start the agent with `hermes`, and connect a model with `hermes model`. The rest of this article explains each step and what to do when something goes wrong.

The project has published its installer on more than one domain. The [official installation docs](https://hermesagent.com/docs/getting-started/installation) currently show `hermesagent.com`, so this guide uses those command URLs. The older `hermes-agent.nousresearch.com` address still resolves to the same documentation, but check the installation page before you copy a command from an old tutorial.

![Hermes Agent installation docs showing the Quick Install section and desktop packages](hermes-installation.webp "The official Installation page lists the desktop packages first, then the command-line scripts. Captured December 21, 2026.")

## What Is Hermes Agent?

Hermes Agent is an open-source, MIT-licensed autonomous agent built by Nous Research, the lab behind the Hermes, Nomos and Psyche models. The repository's first tagged release landed in March 2026, and the project has shipped regular updates since, including an active canary channel. It runs from your terminal, from a desktop app, or from a messaging platform such as Telegram, Discord or Slack.

A few things set it apart from a plain chat window:

- **Tools.** It can run terminal commands, read and edit files, search the web and drive a browser.
- **Memory and skills.** It keeps context across sessions and creates reusable skills from experience, which the project describes as a built-in learning loop.
- **Any model.** It works with Nous Portal, OpenRouter, OpenAI, Anthropic, local servers and any OpenAI-compatible endpoint.
- **Scheduled work.** A built-in cron scheduler can deliver results to any connected platform.
- **A gateway.** One process connects the agent to several messaging apps at once.

If you want a wider view of how this fits next to coding agents like OpenCode, see our guide on [AI coding agents explained](/p/ai-coding-agents-explained/).

![Hermes Agent homepage with the headline The Agent That Grows With You](hermes-home.webp "The Hermes Agent landing page links to the desktop download, the hosted app and the docs. Captured December 21, 2026.")

## Before You Start: Requirements

Check these first and most install problems never happen.

| Requirement | Windows | macOS | Linux |
|---|---|---|---|
| Supported systems | Windows 10 or 11 (x64 or ARM64) for the CLI; Windows 11 22H2 or later for the desktop app | macOS 13 Ventura or later on Apple Silicon for the desktop app | Recent Ubuntu or Debian is the tested path; other distros work through `install.sh` |
| Git | Installer can fetch its own pinned Git for Windows | Required (`git --version` to check) | Required |
| Other tools | PowerShell or Windows Terminal | Terminal | `curl`, `tar` and `xz-utils` |
| Python and Node.js | Installed and managed for you | Installed and managed for you | Installed and managed for you |
| Model access | Provider account, API key, or the free starter option | Same | Same |

Three details save a lot of confusion:

1. **You do not install Python or Node yourself.** The installer downloads pinned versions through its own package manager. Current installs run on Python 3.14, and the tool does not adopt whatever Node version you already have.
2. **The model needs at least 64,000 tokens of context.** Models with smaller windows are rejected at startup. Hosted models from Anthropic, OpenAI, Google, Qwen and DeepSeek meet this easily. If you run a local model, raise its context size to 64K or more.
3. **Intel Macs are the weak spot.** The desktop installer is Apple Silicon only. The docs point Intel Mac users to the command-line installer (`install.sh`), but the platform-support page lists Apple Silicon as the supported Mac target, so expect best-effort behavior.

## Pick Your Install Path

You have two real choices on Windows and Mac, and one on Linux.

| Path | Best for | Platforms |
|---|---|---|
| Hermes Desktop app | People who want a normal app with the CLI included | Windows, macOS (Linux AppImage builds exist but are not yet on a download page) |
| Command-line installer | Developers, servers, scripting, SSH sessions | Windows, macOS, Linux, WSL2 |
| Docker | Isolated or repeatable setups | Any system with Docker (no `hermes update`; you pull a new image) |

Not supported: `pip install hermes-agent`, `uv tool install hermes-agent` and `brew install hermes-agent`. If an older tutorial tells you to use one of those, ignore it and use the official installer. The [Platform Support page](https://hermesagent.com/docs/getting-started/platform-support) puts macOS on Apple Silicon, Windows 10 and 11, Linux and WSL2, and Docker in Tier 1, which is the tier the project says it will not break on purpose.

![Hermes Agent platform support page listing Tier 1 systems: macOS, Windows 10 and 11, Linux and Docker](hermes-platform-support.webp "Tier 1 covers Apple Silicon macOS, Windows 10 and 11, Linux and WSL2, and Docker. Tier 2 holds Nix and Android/Termux. Captured December 21, 2026.")

If you want the agent to stay online around the clock instead of running on your laptop, our walkthrough on [setting up Hermes Agent on a Hostinger VPS](/p/how-to-set-hermes-agent-on-hostinger-vps/) covers the always-on route.

## How to Install Hermes Agent on Windows

Windows has three routes. Native PowerShell is the quickest. WSL2 is the closest to Linux. The desktop app is the friendliest.

### Option A: Hermes Desktop (Easiest)

1. Download Hermes Desktop from the official site, or find it in the Microsoft Store.
2. If you downloaded the `.appinstaller` file instead, open it with Windows App Installer. It installs the signed package and registers the update source.
3. Launch the app and follow the first-run prompts.

The desktop package needs **Windows 11 22H2 or later**. On Windows 10, use Option B or C. The bundle ships with the agent, Python and its dependencies, so first launch does not build anything.

### Option B: Native PowerShell Install

Open PowerShell or Windows Terminal and run:

```powershell
iex (irm https://hermesagent.com/install.ps1)
```

The script clones the source, bootstraps `uv`, installs pinned Python, Node.js, ripgrep and FFmpeg, and adds a pinned Chromium for local browsing. It places everything under `%LOCALAPPDATA%\hermes`, with the launcher in `%LOCALAPPDATA%\hermes\bin`. Open a fresh terminal window afterwards so the new command is on your path, then type `hermes`.

If you want the desktop app on top of a CLI install, run:

```powershell
hermes desktop
```

**About the "early beta" label:** Older guides and some package pages call native Windows support early beta. The current platform-support docs list Windows 10 and 11 as a fully supported Tier 1 platform. The [Windows native guide](https://hermesagent.com/docs/user-guide/windows-native) has a feature matrix that shows chat, the messaging gateway, cron, browser tools, MCP servers and the dashboard's embedded terminal pane all running natively on Windows. For most people, native PowerShell is all they need.

### Option C: Windows With WSL2

Choose WSL2 if you already live in a Linux shell, want POSIX-style tooling, or prefer to keep the agent inside a Linux filesystem. The [WSL2 quickstart](https://hermesagent.com/docs/user-guide/windows-wsl-quickstart) covers the platform-specific details.

1. Open PowerShell as administrator and run:

```powershell
wsl --install
```

2. Restart when asked. Ubuntu opens and asks you to create a Linux username and password. That account is separate from your Windows login.
3. Confirm you are on WSL2 and not WSL1:

```powershell
wsl --list --verbose
```

The VERSION column should read 2.

4. Open the Ubuntu terminal and install the prerequisites, then Hermes:

```bash
sudo apt update && sudo apt install -y git curl xz-utils
curl -fsSL https://hermesagent.com/install.sh | bash
source ~/.bashrc
hermes
```

The installer treats WSL2 as ordinary Linux, and your data lives in `~/.hermes` inside the Linux side. One practical warning: WSL2 has its own network stack, so an Ollama or LM Studio server running on Windows is not automatically reachable at `localhost` from inside Linux. You will need to point Hermes at the Windows host address and allow connections from WSL2. The official WSL2 guide covers this.

## How to Install Hermes Agent on macOS

### Option A: Hermes Desktop

1. Download the DMG from the official site.
2. Open it and drag `Hermes Agent.app` into Applications.
3. Launch it from Applications.

This needs **macOS 13 Ventura or later on Apple Silicon**. Intel Macs and macOS 12 or earlier are not supported by the desktop bundle.

### Option B: Terminal Install

1. Open Terminal (Command + Space, type Terminal).
2. Make sure Git exists:

```bash
git --version
```

If it is missing, install the Apple Command Line Tools, or use Homebrew:

```bash
xcode-select --install
# or
brew install git
```

3. Run the installer:

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

4. Reload your shell and start the agent:

```bash
source ~/.zshrc
hermes
```

macOS ships with zsh by default, which is why the reload line uses `.zshrc` instead of `.bashrc`. Intel Mac users should stay on this terminal path.

## How to Install Hermes Agent on Linux

Linux is the best-tested environment, and the install takes about two minutes.

1. Install the prerequisites. On Debian or Ubuntu:

```bash
sudo apt update && sudo apt install -y git curl xz-utils
```

The `xz-utils` package is a safe addition on minimal images. If the installer needs any other system package, it tells you exactly what to run.

2. Run the installer:

```bash
curl -fsSL https://hermesagent.com/install.sh | bash
```

3. Reload your shell and launch:

```bash
source ~/.bashrc
hermes
```

The code lands in `~/.hermes/hermes-agent/`, the launcher at `~/.local/bin/hermes`, and your data in `~/.hermes/`. If `hermes` is not found, add the launcher folder to your path:

```bash
export PATH="$HOME/.local/bin:$PATH"
```

**Two Linux details worth knowing.** The managed Node.js needs `libatomic.so.1`, which minimal Debian, Ubuntu and RHEL-family images do not include. The installer installs the right package for you (`libatomic1` on apt, `libatomic` on dnf, `gcc-libs` on pacman), and asks for your sudo password once if it needs to. And if you want local browsing on a headless server, an administrator has to install the Chromium system libraries first, because the installer does not run Playwright's dependency step.

**AppImage:** Linux AppImage builds exist for x86_64 (Ubuntu 22.04 or Debian 12 and later) and arm64 (Ubuntu 24.04 or Debian 13 and later), but no download page lists them yet. For now, install with `install.sh`, then run `hermes desktop` if you want the app.

## Where Hermes Stores Everything

Knowing the file layout makes backups and debugging much easier.

| Method | Code | Launcher | User data |
|---|---|---|---|
| Linux, macOS, WSL2 script | `~/.hermes/hermes-agent/` | `~/.local/bin/hermes` | `~/.hermes/` |
| Windows script | `%LOCALAPPDATA%\hermes\hermes-agent\` | `%LOCALAPPDATA%\hermes\bin\` | `%LOCALAPPDATA%\hermes\` |
| Desktop bundle | Inside the app package | Packaged launchers | Platform default data directory |
| Docker | `/opt/hermes/` | Image entrypoint | Mounted `/opt/data/` |

Secrets and tokens go in `~/.hermes/.env`. Normal settings go in `~/.hermes/config.yaml`. The `hermes config set` command writes each value to the correct file for you, so avoid hand-editing unless you know why.

## Choose a Model Provider (The Step That Matters Most)

Installing the agent is half the job. Without a working model, it will open and then give you empty or broken replies. Run:

```bash
hermes setup
```

On a fresh install, the wizard asks one question: how do you want to power Hermes?

| Choice | What it means | Good for |
|---|---|---|
| Free, start now | No account or API key, uses a free starter model, available once per OS user and only when you answer in a terminal | Trying it in five minutes |
| Sign in to Nous Portal | One OAuth login covers 300+ models plus tools like web search, image generation, speech and a cloud browser | Least setup |
| Use my own API key or subscription | Opens the `hermes model` picker for Claude, OpenAI, OpenRouter, local models and more | Developers who already pay for a provider |
| Full Setup | Walks through every provider, tool and option | People who want control |
| Blank Slate | Starts with only the model, file operations and terminal toolsets, everything else off | Cautious, minimal setups |

The shortcut for the Nous route is a single command:

```bash
hermes setup --portal
```

It logs you in, sets Nous as the provider and enables the tool gateway together.

### Using Your Own API Key

Run `hermes model` and follow the picker, or set values directly:

```bash
hermes config set model anthropic/claude-opus-4.6
hermes config set OPENROUTER_API_KEY sk-or-your-key-here
```

Use whatever model and key you actually have. You can switch providers any time with `hermes model`, so there is no lock-in.

### Using a Local Model

Choose a custom endpoint in `hermes model`, then give it the base URL and model name for Ollama, LM Studio, vLLM or llama.cpp. Remember the 64K minimum context rule. For llama.cpp the docs show `--ctx-size 65536`, and for Ollama you raise the context size to the same value with `-c 65536`. If a custom endpoint "works" but returns garbage, test it in a separate client first. The base URL, model name or OpenAI compatibility is usually the culprit.

If you are weighing hosted against local models, our guide to [best coding models on OpenRouter](/p/best-coding-models-openrouter/) is a useful comparison.

![Hermes Agent quickstart provider table with the 64K token minimum context warning](hermes-provider-setup.webp "The provider picker in the quickstart docs supports dozens of services. Models with fewer than 64,000 tokens of context are rejected at startup. Captured December 21, 2026.")

## Run Your First Chat and Verify It Works

Start the agent in your project folder:

```bash
hermes          # classic CLI
hermes --tui    # newer terminal interface, recommended by the docs
```

You should see a banner showing your model, tools and skills. Try a prompt that is easy to check:

```text
Summarize this repo in 5 bullets and tell me what the main entrypoint is.
```

Success looks like this: the banner shows the right provider, the reply comes back without errors, the agent uses a tool when it needs one, and the conversation continues for more than one turn. Then confirm that sessions persist:

```bash
hermes --continue
# or the short form
hermes -c
```

That should bring back the session you just had. If it does not, run `hermes sessions list` and check that you are in the same agent profile.

**A rule worth following:** if Hermes cannot finish a plain chat, do not add features yet. Get one clean conversation working, then layer on the gateway, cron, skills and voice.

## Add the Next Layer (After the Base Chat Works)

| Goal | Command or setting |
|---|---|
| Connect Telegram, Discord, Slack, WhatsApp, Signal, Email or Teams | `hermes gateway setup` |
| Pick which tools are on | `hermes tools` |
| Browse or install reusable skills | `hermes skills browse`, `hermes skills search <keyword>` |
| Use inside a code editor | `hermes acp` |
| Run commands in Docker instead of your host | `hermes config set terminal.backend docker` |
| Run commands on a remote machine | `hermes config set terminal.backend ssh` |

To add an MCP server, edit `~/.hermes/config.yaml`:

```yaml
mcp_servers:
  github:
    command: npx
    args: ["-y", "@modelcontextprotocol/server-github"]
    env:
      GITHUB_PERSONAL_ACCESS_TOKEN: "your-token-here"
```

Add MCP servers one at a time, because each one adds tools, and more tools mean more context for the model to carry. Our [MCP server index](/yoprompts/mcp-server-index/) lists popular options, and the [OpenCode MCP servers guide](/p/opencode-mcp-servers/) explains the same idea in another agent.

## Security Tips Before You Give an Agent Your Machine

An agent that can run terminal commands deserves a few precautions. These take minutes and prevent most regrets.

- **Read the install script before piping it to bash.** Open the URL in a browser first. It is good practice for any `curl | bash` line, from any project.
- **Use the Docker terminal backend for risky work.** Running with `terminal.backend docker` keeps commands away from your real filesystem. The docs also describe an [egress proxy](https://hermesagent.com/docs/user-guide/egress/iron-proxy) that keeps real API keys out of the sandbox.
- **Start with Blank Slate if you are unsure.** You can enable tools later with `hermes tools`.
- **Keep secrets in `.env`, never in prompts.** Let `hermes config set` put keys in the right file.
- **Review skills before installing them.** The skill installer runs a security scan first, but you should still read what a skill does.
- **Audit permissions.** Our [agent permissions audit skill](/yoprompts/ai-agent-skills/agent-permissions-audit/) is a useful checklist for what an agent can reach.
- **Do not skip the project rules file.** A short [AGENTS.md](/yoprompts/agent-files/agents-md/) tells the agent your stack, commands and boundaries.

## Troubleshooting Common Hermes Agent Problems

When anything feels off, run these in order: `hermes doctor`, `hermes model`, `hermes setup`, `hermes sessions list`, `hermes --continue`, `hermes gateway status`.

| Symptom | Likely cause | Fix |
|---|---|---|
| `hermes: command not found` | Shell not reloaded or path missing | Run `source ~/.bashrc` (or `.zshrc`), or add `~/.local/bin` to your PATH. On Windows, open a new terminal |
| `API key not set` | No provider configured | Run `hermes model`, or `hermes config set OPENROUTER_API_KEY your_key` |
| Empty or broken replies | Wrong provider, model or auth | Run `hermes model` again and confirm all three |
| Model rejected at startup | Context window under 64K tokens | Pick a larger model or raise local context size |
| Custom endpoint returns garbage | Wrong base URL, model name or not OpenAI-compatible | Test it in another client first |
| Gateway starts but nobody can message it | Bot token or allowlist incomplete | Re-run `hermes gateway setup`, then `hermes gateway status` |
| `--continue` finds no session | Different agent profile or session never saved | `hermes sessions list` |
| Missing config after an update | Config schema changed | `hermes config check`, then `hermes config migrate` |
| Node or Chromium errors on minimal Linux | Missing `libatomic` or browser libraries | Install the package the installer names, or install Chromium libraries as admin |
| Storage error mentioning a symlink | Linked data folder is missing or unmounted | Fix the mount, then retry. Do not rerun `hermes setup` as a repair |

`hermes doctor` is the first tool to reach for. It reports what is missing and how to fix it, including install provenance and storage problems.

## Updating, Backing Up and Moving to a New Machine

- **Update:** run `hermes update`. New installs follow the latest stable release. To track the tip of the main branch instead, install with `--channel main` on Linux and Mac, or `-Channel main` on Windows.
- **Back up everything:** `hermes backup` saves your full setup.
- **Restore on another machine:** `hermes import` restores a backup.
- **Move a single agent:** use `hermes profile import`. Note that an agent export leaves out credentials by design, so it is not a full backup.
- **Docker installs:** pull a new image instead of running `hermes update`.

If you already use OpenClaw, Claude Code, Codex CLI or Cursor, a fresh `hermes setup` can detect them and offer to import your setup.

## Frequently Asked Questions

### How do I install Hermes Agent?

Run the official installer for your system. On Linux, macOS and WSL2, use the curl command that ends in install.sh. On native Windows, run the PowerShell line that ends in install.ps1. Then reload your shell, run hermes, and choose a model provider with hermes setup or hermes model.

### Does Hermes Agent work on Windows?

Yes. Hermes Agent runs natively on Windows 10 and 11 through a PowerShell installer, through WSL2, or through the Hermes Desktop app on Windows 11 22H2 or later. Chat, the messaging gateway, cron and MCP servers run natively. WSL2 is a convenient fallback for POSIX workflows, not a requirement.

### Does Hermes Agent work on Mac?

Yes. Hermes Desktop supports macOS 13 Ventura or later on Apple Silicon. The command-line installer also works from Terminal. Intel Macs are not supported by the desktop app, and the docs list Apple Silicon as the supported Mac platform, so Intel results are best effort.

### Is Hermes Agent free?

The software is free and open source under the MIT license. Model usage is separate. Hermes offers a free starter option with no account or API key on first setup, and you can also use a paid provider, a Nous Portal subscription, or a local model you run yourself at no per-token cost.

### Can Hermes Agent run with a local model?

Yes. Choose a custom endpoint in the hermes model picker and point it at Ollama, LM Studio, vLLM or llama.cpp. The model must have a context window of at least 64K tokens, so raise the local context size before you start, or Hermes will reject the model at startup.

### How do I fix "hermes: command not found"?

Reload your shell with source ~/.bashrc or source ~/.zshrc, or open a new terminal on Windows. If it still fails, add ~/.local/bin to your PATH. Then run hermes doctor, which reports missing components and tells you how to fix them.

## Key Takeaways

- **Install is one line.** Use `curl -fsSL https://hermesagent.com/install.sh | bash` on Linux, Mac and WSL2, or the PowerShell `iex (irm https://hermesagent.com/install.ps1)` line on native Windows.
- **Desktop apps exist for Windows and Mac.** They need Windows 11 22H2 or later, or macOS 13 or later on Apple Silicon.
- **Windows has three working paths:** native PowerShell, WSL2 and the desktop app. Pick WSL2 if you want a Linux filesystem or rely on POSIX tooling.
- **Never rely on pip or brew.** Those install methods are not supported.
- **The provider step is where setups fail.** Run `hermes setup` or `hermes model`, and make sure your model has at least 64K tokens of context.
- **Verify before you expand.** Get one clean chat and a working `hermes --continue` before adding the gateway, cron, skills or MCP servers.
- **Treat the agent like a user with shell access.** Use the Docker backend, keep keys in `.env`, and review skills before installing.
- **`hermes doctor` is your friend.** Run it first whenever something breaks.

## Conclusion

Hermes Agent gives you more install paths than most open-source agents: a command line on every desktop OS, a desktop bundle for people who want an app, WSL2 for Linux habits on Windows, and Docker for throwaway sandboxes. The install itself is the easy part. The choices that decide whether the agent is useful, and safe, are the provider you connect and the tools you allow.

Start small. Run one clean conversation, confirm `hermes --continue` works, and only then turn on the gateway, cron jobs, skills and MCP servers. When something breaks, `hermes doctor` usually names the fix before you have to search for it.

We checked every command in this guide against the [official installation docs](https://hermesagent.com/docs/getting-started/installation), the [quickstart](https://hermesagent.com/docs/getting-started/quickstart), the [platform-support page](https://hermesagent.com/docs/getting-started/platform-support) and the [Hermes Agent repository on GitHub](https://github.com/NousResearch/hermes-agent) on December 21, 2026. We did not run the installer on all three systems for this article, so per-OS notes describe documented behavior. Package layout, provider lists and desktop packaging change often, so check the docs again before you install.

Every article on Dev9b follows the standards in our [Editorial Policy](/editorial-policy/). If you have a Hermes setup or agent workflow worth sharing, the [Contributor Guide](/contribute/) explains how to pitch it. This article was drafted and edited with AI assistance, then reviewed by the F9XR Team. Screenshots were captured from the public documentation on December 21, 2026, and the cover image is editorial artwork supplied for this guide.
