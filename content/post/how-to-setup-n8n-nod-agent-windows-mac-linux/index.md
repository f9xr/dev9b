---
title: "n8n Nod Setup on Windows, Mac & Linux (Step by Step)"
description: "Install n8n Nod, the open-source personal AI agent, on Windows 11, macOS or Linux. Requirements, model setup, approvals, safety tips and fixes."
slug: how-to-setup-n8n-nod-agent-windows-mac-linux
date: 2026-12-28
lastmod: 2026-12-28
image: cover.jpg
author: F9XR Team
keywords:
    - how to set up n8n Nod
    - n8n Nod install
    - Nod personal AI agent
    - n8n Labs Nod
    - install Nod on Windows
    - Nod Mac install
    - Nod Linux Flatpak
    - Nod self-host Docker
    - Nod WSL2
    - open source personal agent
    - Nod vs n8n
categories:
    - Tutorials
tags:
    - n8n
    - ai-agents
    - self-hosting
    - open-source
draft: false
math: false
faq:
    - question: "What is n8n Nod?"
      answer: "n8n Nod is an open-source personal AI agent from n8n Labs, released on November 10, 2026 as a research preview. It runs in its own Linux workspace with its own browser, connects to apps like Gmail and Slack, uses the AI model you choose, and asks for approval before actions that change things."
    - question: "Is Nod the same as n8n?"
      answer: "No. Nod is a standalone app made by the team behind n8n, but you do not need n8n to run it. Nod is also not the n8n AI Assistant. The n8n platform is a workflow automation tool, while Nod is a personal agent that works in a browser and your apps."
    - question: "How do I install Nod on Windows?"
      answer: "You need Windows 11 on an Intel or AMD x64 PC with WSL 2 and virtualization enabled. Download nod-Setup-x64.exe from the GitHub releases page, or run the official PowerShell installer. If WSL is missing, the installer offers to set it up and asks for administrator approval."
    - question: "Does Nod work on Mac and Linux?"
      answer: "Yes. On Mac, install the Apple silicon or Intel DMG on macOS 14 or later. On Linux x64, Nod is a Flatpak preview that needs Flatpak, a secret store and KVM for local use. Developers can also run it from source with Node.js 24.21 or later, pnpm and Docker."
    - question: "Is Nod free?"
      answer: "Yes. Nod is free and open source under the Apache 2.0 license. You pay your AI model provider directly, unless you sign in with a ChatGPT Plus or Pro account. With an API model selected, Nod shows what each task cost and stops at the monthly limit you set."
    - question: "Which AI model should I use with Nod?"
      answer: "Use a strong model. In Nod's own test of 240 safety decisions, GPT-6.1 Sol and Claude Opus 5.5 got every one right, while Claude Haiku 5.5 let 8 unsafe actions through. These are the project's test results, not a guarantee, so keep approvals turned on."
    - question: "Can Nod run 24/7?"
      answer: "Not on a laptop that sleeps. Scheduled tasks only run while the computer hosting Nod is on, and a missed task runs once when it comes back. For always-on use, run Nod on a Mac mini or a self-hosted Linux server with Docker Compose."
    - question: "Can Nod send emails without asking me?"
      answer: "By default, Nod reads and drafts without asking. For actions that send, submit, delete or change data, its trust check looks for your instructions or saved rules, and if none apply it pauses for approval. Payments need separate approval. A Gmail connection allows searching, reading, drafting and sending."
---

Most AI assistants live in a browser tab. You type, they answer, and then you go and do the actual work yourself: chase the invoice, fill the form, copy the details from three tabs into one email.

n8n Nod is built to do that part. It is an open-source personal agent from n8n Labs with its own Linux workspace and browser, connects to your apps, and finishes errands on real websites, then stops to ask before it does anything that changes something. n8n released it on November 10, 2026, and it is still labeled a research preview. For the business case, see our guide to [n8n Nod as a personal AI agent for business growth](/articles/2026/11/16/n8n-nod-personal-ai-agent-business-growth.html).

Setup is not hard, but the three operating systems behave differently, and a few decisions you make in the first ten minutes (which model, which permissions, whether to run it on a server) matter more than the install itself. This guide covers Windows, Mac and Linux, plus the developer and server routes, with the safety settings to change first. Every version detail here comes from the official [Nod documentation](https://nod.n8n.io/docs/) and the [Nod GitHub repository](https://github.com/n8n-io/nod).

<!--more-->

## Quick Answer: How Do You Install n8n Nod?

| System | Fastest route | What you need |
|---|---|---|
| Windows 11 (x64) | Download `nod-Setup-x64.exe` from the GitHub releases page, or run the PowerShell installer | WSL 2 and virtualization turned on |
| macOS | Download the DMG (Apple silicon or Intel) and drag Nod into Applications | macOS 14 or later |
| Linux x64 | Install the Flatpak preview bundle | Flatpak, a secret store and KVM |
| Developers (macOS, Linux or Windows) | Clone the repo and run `pnpm start` | Node.js 24.21 or later, pnpm and Docker |
| Always-on server | Docker Compose with the self-host setup script | A Linux AMD64 or ARM64 server with Docker Engine 25+ |

After installing, connect an AI model, connect your apps, and give Nod a small read-only task first. The project's README says setup takes about ten minutes.

![Nod homepage showing the research preview label, Meet Nod headline and download buttons](nod-homepage-research-preview.webp "The public Nod homepage labels the project a research preview and links Windows, Mac and Linux install options. Captured December 28, 2026.")

## What Is n8n Nod, and What Is It Not?

Nod is a standalone application. It runs a Node process plus a few Docker containers on the machine that hosts it: a Linux workspace, a Chromium browser, PostgreSQL, and the agent runtime. You pick the AI model. Nod handles the browser, the workspace, the connected apps and the permission checks.

A few names get mixed up, so here is the short version.

| Name | What it is | Do you need it for Nod? |
|---|---|---|
| Nod | A personal AI agent app from n8n Labs, Apache 2.0, research preview | This is the thing you are installing |
| n8n | The workflow automation platform | No. Nod's README says you do not need n8n |
| n8n AI Assistant | A helper inside the n8n editor | No. The README states Nod is not this |

If you are trying to install the workflow platform instead, see our guide to [installing n8n locally on a PC](/p/how-to-install-n8n-locally-on-pc/). For a server-based Nod setup, see our [n8n Nod on a Hostinger VPS guide](/p/how-to-set-n8n-nod-agent-on-hostinger-vps/).

### What Nod Can Do

- **Work in its own browser** to download invoices, fill forms and gather information across pages.
- **Connect to apps** such as Gmail, Google Calendar, Slack, Notion and Linear.
- **Run schedules**, for example a price check that only reports when something changes.
- **Remember things** you tell it, with each note visible and editable.
- **Talk to you** in the app, on Telegram, or on WhatsApp.

## Before You Start: Choose Your Setup

Nod runs in three ways, and the right one depends on whether you want convenience, control, or an always-on agent.

| Setup | Best for | Runs on | Updates |
|---|---|---|---|
| Desktop app (local) | Trying Nod on your own computer | Mac, Windows 11 x64, Linux x64 preview | Automatic on Mac and Windows, manual bundle on Linux |
| Install from source | Developers who want to read or change the code | macOS, Linux or Windows with Docker | `git pull` and restart |
| Self-hosted server | One assistant reachable from several devices | Linux AMD64 or ARM64, or a Mac with Docker Desktop | You update the server |

One catch applies to all three. Schedules only run while the computer hosting Nod is on. If you close your laptop, scheduled tasks wait. Nod runs a missed task once when it is available again and skips extra missed runs of a recurring schedule. For true always-on behavior, use a Mac mini or a server. Nod's keep-awake setting helps while a laptop is plugged in, but closing the lid still puts it to sleep.

## System Requirements by Operating System

| | Windows | macOS | Linux |
|---|---|---|---|
| Version | Windows 11, build 22000 or later | macOS 14 or later | Linux x64 (preview) |
| CPU | Intel or AMD x64 (Windows on Arm is not supported) | Apple silicon or Intel | x64 |
| Needs | WSL 2 and virtualization, at least 20 GB free disk space | Enough free disk space | Flatpak, a secret store, and KVM for local use |
| Package | `nod-Setup-x64.exe` | `nod-arm64.dmg` or `nod-x64.dmg` | `nod-linux-x64.flatpak` |
| Status | Windows 11 preview | Release build (the app itself is a research preview) | Linux x64 Flatpak preview |

You do not need Node.js, Docker Desktop or PostgreSQL for the desktop app. Docker runs only inside Nod's own private virtual machine, and Nod never uses a Docker install on your computer. That VM and its files live in `~/.nod-desktop` on Mac and Linux. On Windows, Nod uses a private WSL 2 distribution named `nod-<profile>`. On Mac and Linux, Nod checks that you have enough free space for the files it still needs plus a 512 MiB buffer. On Windows, the runtime needs room for two copies of the expanded private computer, its images, the rest of the download and 2 GiB extra.

## How to Install n8n Nod on Windows 11

### Step 1: Check That Your PC Qualifies

Nod's Windows installer refuses to run unless you have Windows 11 on an Intel or AMD x64 processor. Its PowerShell installer checks for Windows 11 build 22000 or later. Windows 10 and Windows on Arm are out. Press Win + R, run `winver`, and confirm Windows 11.

Then confirm virtualization is on. Open Task Manager, go to Performance, select CPU, and look for Virtualization: Enabled. If it says disabled, turn on virtualization (Intel VT-x or AMD-V) in your BIOS or UEFI settings.

Leave at least 20 GB of free disk space for a local assistant, since the workspace and browser runtime need it.

### Step 2: Run the Installer

You have two choices.

**Option A: the download.** Get `nod-Setup-x64.exe` from the [latest release on GitHub](https://github.com/n8n-io/nod/releases/latest) and run it. Windows shows n8n GmbH as the publisher, though SmartScreen can still warn about a new release.

**Option B: PowerShell.** Open a normal PowerShell window, not one run as administrator, and run the script from the official docs:

```powershell
irm https://raw.githubusercontent.com/n8n-io/nod/main/deployment/n8n/install.ps1 | iex
```

Piping a script into `iex` runs whatever it downloads, so open the URL in a browser and read the script first. If you read it, you will see that it checks your Windows build and processor, downloads the installer and runtime pack, and verifies each file's size and SHA-256 hash before running it.

If WSL is missing, the installer offers to set it up, and Windows asks for administrator approval, because Nod's browser and workspace run inside it. Approve it, then restart if Windows asks you to. Chat works before the restart; the browser and workspace start after it.

### Step 3: Launch and Choose Local

Open Nod from the Start menu. Choose **Get started** to run a local assistant, or **Connect to a server** if you already host one. The first local run downloads a runtime pack, so give it a few minutes on a slow connection.

## How to Install n8n Nod on macOS

1. Check that you are on macOS 14 or later (Apple menu, then About This Mac).
2. Download the right file from the [latest release](https://github.com/n8n-io/nod/releases/latest): `nod-arm64.dmg` for Apple silicon, or `nod-x64.dmg` for Intel.
3. Open the DMG and drag Nod into Applications.
4. Launch Nod and choose **Get started** for a local assistant.

The [desktop install instructions](https://nod.n8n.io/docs/get-started/install-desktop/) cover both Mac packages and the Windows and Linux steps. For a local assistant, the app and its runtime are about 1.8 GB to download.

Picking the wrong DMG is the most common mistake. If you are unsure which chip you have, Apple menu, then About This Mac, tells you.

On a Mac, the local runtime pack lands in `~/Library/Application Support/nod/runtime/`, and the private computer lives in `~/.nod-desktop`. Nod also checks every extracted file before using it.

![Nod desktop install documentation showing macOS and Windows install tabs and first-run flow](nod-desktop-install-docs.webp "The official desktop install page puts Mac and Windows in tabs and covers Linux Flatpak further down. Captured December 28, 2026.")

The docs also describe a Mac mini deployment for an always-on setup. If your Mac is your daily laptop, remember that schedules pause when it sleeps.

## How to Install n8n Nod on Linux

The Linux x64 app is a Flatpak preview, so expect rougher edges than on Mac.

### Step 1: Prepare the System

Install Flatpak and add Flathub for the desktop runtime. On Debian or Ubuntu:

```bash
sudo apt install flatpak
flatpak remote-add --user --if-not-exists flathub https://dl.flathub.org/repo/flathub.flatpakrepo
```

For other distributions, follow Flatpak's setup page for your system. Nod also needs a secret store (your desktop's keyring service) and KVM, which the docs say local use requires. GNOME Keyring and KWallet are supported. Outside a KDE session the Flatpak starts Nod with `--password-store=gnome-libsecret`, so Nod needs a Secret Service provider. Check that one is running:

```bash
busctl --user list | grep org.freedesktop.secrets
```

Then check that KVM is available:

```bash
ls -l /dev/kvm
```

If the file does not exist, your CPU virtualization may be off in firmware, or you may be inside a virtual machine without nested virtualization. Nod refuses to start its private computer without `/dev/kvm`.

### Step 2: Download and Verify

From the [latest release](https://github.com/n8n-io/nod/releases/latest), download `nod-linux-x64.flatpak` and `SHA256SUMS-linux-x64` into one empty folder. Then verify and install:

```bash
sha256sum --check SHA256SUMS-linux-x64 && \
  flatpak install --user ./nod-linux-x64.flatpak
```

### Step 3: Launch Nod

Open Nod from your application menu, or run:

```bash
flatpak run io.n8n.Nod
```

Choose **Get started** for a local assistant, or **Connect to a server** for an existing one. App data and settings live in `~/.var/app/io.n8n.Nod/config/nod/profiles/local`, and the runtime pack downloads to `~/.var/app/io.n8n.Nod/data/nod/runtime`. The private computer still lives in `~/.nod-desktop`.

A Flatpak installed from a bundle file does not update itself, so turn off Nod and install the next bundle manually.

## Developer Route: Run n8n Nod From Source

If you want to read the code, contribute, or change behavior, run it from source. The docs cover macOS, Linux and Windows. You need Node.js 24.21 or later, pnpm enabled through Corepack (the docs pin pnpm 10.34.5), Docker with Compose v2 and the Buildx plugin, and Git.

```bash
git clone https://github.com/n8n-io/nod.git
cd nod
corepack enable
pnpm start
```

On Windows, create `NOD_VAULT_KEY` and add it to `.env` in the `nod` folder before starting; the docs show the Node command to generate one. On Linux and macOS a fresh install creates the key for you. When the server is ready, it prints a link such as `http://localhost:4310/#access=...`. Open it once, and your browser keeps the access cookie. The install-from-source page covers the Vault key and access link for each platform.

The stack is TypeScript on Node.js 24 with Fastify, React, PostgreSQL, the Pi agent runtime and Electron, which is worth knowing if you plan to write custom connectors. Nod supports MCP, HTTP APIs and CLIs for building your own app connections. See our [MCP server index](/yoprompts/mcp-server-index/) and our [OpenCode MCP servers guide](/p/opencode-mcp-servers/) for ideas.

## Always-On Route: Self-Host n8n Nod on a Server

A personal agent is more useful when it never sleeps. The self-host route uses Docker Compose on a Linux AMD64 or ARM64 server, or a Mac with Docker Desktop. Start with two CPU cores, 8 GB of memory and 50 GB of disk, Docker Engine 25 or newer with Compose v2, OpenSSL, and `sha256sum` or `shasum`. You reach it over SSH.

The official [self-hosting guide](https://nod.n8n.io/docs/deploy/self-host/) covers two install paths. You can download a prebuilt server bundle from a successful Self-host bundle workflow run (those artifacts expire after 14 days), or build from source:

```bash
cd /opt
git clone https://github.com/n8n-io/nod.git
cd nod/deployment/self-host
sh setup.sh
docker compose up -d --build --wait
```

The setup script creates `.env` with an access token, a Vault encryption key and a database password. It never prints the secrets. When the stack is up, open `http://localhost:4310` on the server, or open an SSH tunnel from your computer:

```bash
ssh -L 4310:127.0.0.1:4310 <user>@<server-address>
```

Copy `NOD_AUTH_TOKEN` from `.env` into the access form on that page.

![Nod self-hosting documentation listing Linux and Mac requirements, Docker tools and SSH or HTTPS access](nod-self-host-docs.webp "The self-hosting page lists the minimum server size, Docker version and access options. Captured December 28, 2026.")

Read these cautions from the hosting guides before you go further:

- **The token gives full access** to the agent and every account you connect. Never share it or paste it into screenshots.
- **A Nod server is for one person.** It has no user management or registration.
- **Do not open port 4310 to the internet.** Keep the backend port private. Nod's HTTPS profile uses ports 80 and 443 for Caddy.
- **Use HTTPS for network access.** The desktop app only accepts unencrypted HTTP for localhost or another loopback address. For a domain, Nod includes an optional Caddy HTTPS profile, or you can use your own reverse proxy.
- **Remote access options exist.** The docs describe an SSH tunnel for private access and HTTPS with Caddy (or an existing proxy) for a public address. Keep the workspace firewall enabled and configure your cloud provider's metadata access controls.

To connect the desktop app to your server, choose **Connect to a server** on the setup screen and enter the address and token. For a walkthrough on provisioning a VPS, see our [n8n Nod on Hostinger VPS guide](/p/how-to-set-n8n-nod-agent-on-hostinger-vps/).

## First-Run Setup: Model, Apps and Channels

### Connect an AI Model

Nod does the work, but your model does the thinking. You can sign in with a ChatGPT Plus or Pro account, or add an API key for OpenAI, Anthropic, Gemini, OpenRouter, Amazon Bedrock, Google Vertex AI, Azure and 20 or more other providers, or point it at your own server.

**Pick a strong model.** This is the setting worth not compromising on. Nod's own README reports that in 240 test decisions on its safety check, GPT-6.1 Sol and Claude Opus 5.5 got every one right, while Claude Haiku 5.5 let 8 unsafe actions through. Those are the project's test results, not a guarantee, but they point the same direction as common sense: a model that approves its own actions needs to be good at judging them.

**Set a spending limit.** With an API model, Nod shows what each task cost and stops at your monthly limit. Set a small limit while you learn what typical tasks cost.

### Connect Your Apps

Connect one app at a time, starting with the ones you only want it to read. Common connections include Gmail, Google Calendar, Slack, Notion and Linear. Be aware of what each connection allows. A Gmail connection lets Nod read and draft by default, and send mail only when your instructions or a saved rule allow it. Decide up front which of those you are comfortable with.

App connections go through a connection service that n8n hosts by default, so read [Nod's data and privacy page](https://nod.n8n.io/docs/trust/privacy/) before you connect anything sensitive.

### Add Telegram or WhatsApp (Optional)

You can chat with the same Nod from your phone on Telegram or WhatsApp. On a server install, Telegram polling and the WhatsApp QR connection work without opening an inbound port, because Nod connects out to them. Telegram webhooks and Meta's WhatsApp Cloud API need a public HTTPS address.

## Your First Three Tasks (Safe Ones)

Start with errands where a mistake is harmless.

1. **A read-only brief.** "Read my calendar for tomorrow and write a one-page prep note for each meeting." Nod reads and drafts without asking by default.
2. **A web lookup.** "Check this pricing page and tell me the current plans." This tests the browser without changing anything.
3. **A tiny schedule.** "Every morning, check this page and tell me only if the price changes." This tests schedules and notifications.

Only after those work should you try something that sends, submits or changes data.

## Understanding Approvals, Trust and Vault

Nod's safety design is the main reason to take it seriously, so it is worth understanding.

![Nod approvals documentation showing which requested actions run without asking and which wait](nod-approvals-trust-check-docs.webp "The approvals page gives examples of steps that run on your request and steps that wait for you. Captured December 28, 2026.")

- **Approvals.** For actions that send, submit, delete or change data, Nod checks whether your instructions or saved rules already cover them. If not, it pauses and asks you.
- **Payments need separate approval.** A saved card never approves a payment on its own, and the model never sees the card number or security code.
- **Vault.** Passwords, codes and cards are entered privately on websites, which keeps secrets out of the model.
- **Policy lives in the server, not the prompt.** The trust check, Vault, payments and spending limits run in the server.
- **Untrusted by default.** App, web and browser results reach the model marked as data, not instructions.
- **Everything is logged.** Every action and sign-in shows up in Usage, with the words that allowed it while the source message exists.

The README is candid about one limit: the safety check is a model's judgment, so it can make mistakes. Treat approvals as a real control and keep them on. Our [agent permissions audit skill](/yoprompts/ai-agent-skills/agent-permissions-audit/) gives you a checklist for reviewing what an agent can reach.

## Privacy: What to Change on Day One

- **Usage data.** Nod shares basic usage data with n8n, and the README says this is on by default for new users. To stop new sends, turn off **Share usage data** in Settings, then Privacy & data.
- **Conversation traces.** Traces stay off for new owners unless you turn on **Share conversation traces** in Settings, then Privacy & data.
- **What stays local.** Your files, memory and saved logins stay on the machine running Nod. Your model provider receives what each task needs.
- **Read the data page.** The official [privacy page](https://nod.n8n.io/docs/trust/privacy/) lists exactly what is sent. Read it before connecting work accounts.

## Troubleshooting Common n8n Nod Problems

| Symptom | Likely cause | Fix |
|---|---|---|
| Windows installer says Nod requires Windows 11 | Windows 10, or an Arm processor | Use Windows 11 on an Intel or AMD x64 PC, or run Nod on a Mac or server |
| Workspace or browser will not start on Windows | WSL 2 missing, or virtualization off | Accept the WSL install, restart, and enable virtualization in BIOS |
| Mac app will not open or crashes | Wrong DMG for your chip, or macOS older than 14 | Re-download the right DMG, update macOS |
| Linux local setup fails | No KVM, no secret store, or Flatpak not set up | Check `/dev/kvm`, install a keyring service, add Flathub |
| Flatpak checksum check fails | Incomplete or mismatched download | Download both files again into an empty folder |
| Setup stalls on first run | Runtime pack still downloading, or low disk space | Wait, then free up disk space |
| Desktop app will not connect to server | HTTP used for a non-localhost address | Use HTTPS or a tunnel |
| Scheduled tasks did not run | The computer was asleep or off | Keep the host awake, or move Nod to a server |
| Model keeps asking for approval | No saved rules cover the action | Approve the first time, then add a rule only if you trust it |

## Tips From the Setup Side

- **Start on a throwaway account.** Use a test Gmail or Slack workspace before connecting your real accounts.
- **Give the narrowest permission that works.** Read-only first, then drafts, then sending.
- **Keep an eye on Usage.** Review the action log for the first week.
- **Update on purpose.** Nod is in preview, so releases move fast. The latest release on December 28, 2026 was v0.11.4. Mac and Windows update automatically, but Linux bundle installs do not.
- **Download only from official sources.** The n8n-io/nod repository on GitHub and nod.n8n.io. Be wary of mirrors and lookalike sites.
- **Pair it with a coding agent if you build.** If you work in the terminal, see our guides on [AI coding agents explained](/p/ai-coding-agents-explained/) and [setting up Hermes Agent on Windows, Mac and Linux](/p/how-to-setup-hermes-agent-windows-mac-linux/) to compare approaches.

## Frequently Asked Questions

### What is n8n Nod?

n8n Nod is an open-source personal AI agent from n8n Labs, released on November 10, 2026 as a research preview. It runs in its own Linux workspace with its own browser, connects to apps like Gmail and Slack, uses the AI model you choose, and asks for approval before actions that change things.

### Is Nod the same as n8n?

No. Nod is a standalone app made by the team behind n8n, but you do not need n8n to run it. Nod is also not the n8n AI Assistant. The n8n platform is a workflow automation tool, while Nod is a personal agent that works in a browser and your apps.

### How do I install Nod on Windows?

You need Windows 11 on an Intel or AMD x64 PC with WSL 2 and virtualization enabled. Download nod-Setup-x64.exe from the GitHub releases page, or run the official PowerShell installer. If WSL is missing, the installer offers to set it up and asks for administrator approval.

### Does Nod work on Mac and Linux?

Yes. On Mac, install the Apple silicon or Intel DMG on macOS 14 or later. On Linux x64, Nod is a Flatpak preview that needs Flatpak, a secret store and KVM for local use. Developers can also run it from source with Node.js 24.21 or later, pnpm and Docker.

### Is Nod free?

Yes. Nod is free and open source under the Apache 2.0 license. You pay your AI model provider directly, unless you sign in with a ChatGPT Plus or Pro account. With an API model selected, Nod shows what each task cost and stops at the monthly limit you set.

### Which AI model should I use with Nod?

Use a strong model. In Nod's own test of 240 safety decisions, GPT-6.1 Sol and Claude Opus 5.5 got every one right, while Claude Haiku 5.5 let 8 unsafe actions through. These are the project's test results, not a guarantee, so keep approvals turned on.

### Can Nod run 24/7?

Not on a laptop that sleeps. Scheduled tasks only run while the computer hosting Nod is on, and a missed task runs once when it comes back. For always-on use, run Nod on a Mac mini or a self-hosted Linux server with Docker Compose.

### Can Nod send emails without asking me?

By default, Nod reads and drafts without asking. For actions that send, submit, delete or change data, its trust check looks for your instructions or saved rules, and if none apply it pauses for approval. Payments need separate approval. A Gmail connection allows searching, reading, drafting and sending.

## Key Takeaways

- **Nod is a standalone personal agent from n8n Labs.** It is open source under Apache 2.0, released November 10, 2026, and still a research preview.
- **You do not need n8n** to run it, and it is not the n8n AI Assistant.
- **Windows needs Windows 11 x64 with WSL 2 and virtualization.** Windows 10 and Arm are not supported.
- **Mac needs macOS 14 or later.** Pick the Apple silicon or Intel DMG to match your chip.
- **Linux is a Flatpak preview** that needs a secret store and KVM.
- **Developers can run from source** with Node.js 24.21 or later, pnpm and Docker, or self-host with Docker Compose.
- **Schedules only run while the host is on.** Use a Mac mini or server for always-on use.
- **Model choice affects safety.** Use a strong model and set a spending limit.
- **Start read-only.** Connect one app at a time, keep approvals on, and turn off usage sharing if you prefer.

## Conclusion

Nod is early, and that is the main thing to plan around. The install is short on all three operating systems. The choices that decide whether it is useful and safe are the model you connect, the permissions you grant, and where the assistant runs.

Start with the desktop app on a test account, keep approvals on, and move to a Mac mini or a self-hosted server once a schedule matters. Then read the Usage log before you hand over anything that sends, pays or deletes.

We checked the release date, licence, install commands, requirements, trust model and privacy settings in this guide against the official [Nod documentation](https://nod.n8n.io/docs/), the [desktop install page](https://nod.n8n.io/docs/get-started/install-desktop/), the [self-hosting guide](https://nod.n8n.io/docs/deploy/self-host/), the [n8n Labs launch post](https://blog.n8n.io/meet-nod/) and the [n8n-io/nod repository](https://github.com/n8n-io/nod) on December 28, 2026. The latest release at that time was Nod v0.11.4. We did not run these installers hands-on on every operating system for this article, so the per-OS notes describe documented behavior. Nod is a research preview, so check the docs again before you install.

Screenshots were captured from the public Nod homepage and documentation on December 28, 2026. The cover image is editorial artwork built from the public Nod homepage.

Every article on Dev9b follows the standards in our [Editorial Policy](/editorial-policy/). If you have a Nod setup or agent workflow worth sharing, the [Contributor Guide](/contribute/) explains how to pitch it. This article was drafted and edited with AI assistance, then reviewed by the F9XR Team.
