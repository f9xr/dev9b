---
title: "Freepi CLI Setup: Free AI Coding Agent, Zero API Keys"
description: "Install the Freepi CLI, sign in with GitHub, and run a free AI coding agent with no API keys. The credit allowance, referral bonus, and data trade, explained."
slug: freepi-cli-setup-free-ai-coding-agent
date: 2026-12-13
lastmod: 2026-12-13
image: cover.jpg
author: F9XR Team
keywords:
    - Freepi
    - Freepi CLI
    - free AI coding agent
    - free-pi-cli
    - no API keys
    - terminal AI agent
    - ad-supported AI
categories:
    - ai-tools
tags:
    - ai-coding-agent
    - vibe-coding
    - developer-tools
    - developer-setup
draft: false
math: false
faq:
    - question: "What is Freepi?"
      answer: "Freepi is a free, ad-supported AI coding agent from DappHero Corp. You run it in your terminal with npx, sign in with GitHub, and it runs the open-source pi agent against models hosted by Freepi, so you never handle a model API key."
    - question: "Does Freepi really cost nothing?"
      answer: "The CLI is free to install and use within a daily allowance, with no card. The free tier is funded by terminal ads and by training on your sessions, which may be shared or sold. Paid credits exist but are optional."
    - question: "How do I install the Freepi CLI?"
      answer: "Install Node.js 22.15 or newer, then run npx -y free-pi-cli@latest in the project folder. Accept the consent screen, sign in with GitHub in the browser, and describe the task. A global install with npm install -g free-pi-cli works too."
    - question: "Which models can I use for free?"
      answer: "At the time of writing, 10 of the 33 models are free. DeepSeek V4.1 Flash, GLM 5.3 Flash, and Particle-1 are free without a daily limit for a limited time, and seven more run on the daily allowance, including GPT-OSS 20B, Qwen 3.7 Flash, and Ling 3.1 Flash."
    - question: "How does the Freepi referral bonus work?"
      answer: "Run /invite in the CLI to get a code and link. When a new friend signs in with GitHub, makes a first request, and their GitHub account is at least 30 days old, you both get 5,000 extra credits a day for 30 days. Up to 10 friends count at once."
    - question: "Is Freepi safe for private or client code?"
      answer: "No. Freepi's own terms say it is not suitable for sensitive, confidential, regulated, or personal data, or for secrets. Your prompts, files, and model replies can be stored as traces, used for training, and shared or sold, with no self-service opt-out."
---

A free coding agent used to mean one of two things: a local model that needs a serious GPU, or a free API key that runs out before lunch. Freepi takes a third route. It is a hosted agent that runs in your terminal, signs you in with GitHub, and pays for inference with terminal ads and with data from your sessions.

The install is one command. The trade is the part worth reading twice.

> [!NOTE] Disclosure
> This article contains an affiliate link. If you sign up through the Freepi link in this guide and make a first request, you and this site both get an extra 5,000 credits a day for 30 days. That is bonus usage, not cash, and it costs you nothing extra. We would recommend the CLI either way. The limits and privacy sections below are written the way we would want to read them before signing up.

<!--more-->

## Quick answer

Freepi is a free, ad-supported AI coding agent that runs in your terminal. You start it with `npx -y free-pi-cli@latest`, sign in with GitHub, and it runs the open-source pi agent against models hosted by Freepi. You never create or paste a model API key.

It works, it is open source under the MIT license, and the free tier is real within a daily allowance. The price is attention and data. Terminal ads pay part of the bill, and your prompts, files, and model replies can be stored as training traces and shared or sold to third parties. Freepi's own terms say not to use it for secrets, client work, or regulated data.

![Freepi homepage with the terminal install command and the product navigation](freepi-home.webp "Freepi positions the CLI as the terminal route into the same agent that powers its bots")

## What Freepi actually is

Freepi is a product of DappHero Corp, a company based in Brooklyn, New York. The CLI is a client around pi, the open-source coding agent from earendil-works. Freepi hosts the models, adds tools, ads, credits, and referrals, and keeps the client code public on GitHub.

That split matters. The agent loop is not new or secret. The hosted inference and the billing model are.

| Detail | What to know |
|---|---|
| Website | freepi.ai |
| Company | DappHero Corp, Brooklyn, New York |
| CLI package | `free-pi-cli` on npm, MIT license |
| Agent engine | pi, from earendil-works |
| Runtime | Node.js 22.15 or newer (23.8 or newer on the Current line) |
| Sign in | GitHub (recommended), Google, or email |
| Card required | No |
| Free models | 10 of 33 at the time of writing |
| Desktop app | Mac app for Apple silicon, free and ad-supported |
| Status | Alpha, with no uptime guarantee |

The npm package is `free-pi-cli`, and the command is `free-pi-cli`, not `pi`. If you already use pi, this matters. Freepi stores its own settings and sign-in token under `~/.free-pi/agent`, separate from `~/.pi/agent`.

At the time of writing, the GitHub repository had a small but active following, while pi itself had roughly 127,000 stars. Treat the wrapper as young and the engine as mature.

## How the free allowance works

Every signed-in account gets a daily allowance. Freepi does not publish a fixed number, because the server sets the size and can change it. Account age can also affect it, which is why a fresh GitHub account may see less headroom than an older one.

![Freepi model picker showing the free models without a daily limit and the free models inside the daily allowance](freepi-free-models.webp "Freepi splits free models into two groups: no daily limit, and free inside the allowance")

The model list is served when the CLI starts, so it changes without a new release. The picker groups models by cost:

- **Free, no daily limit.** At the time of writing these were Particle-1, DeepSeek V4.1 Flash, and GLM 5.3 Flash. Freepi calls them free for a limited time, and they keep working after the daily allowance runs out.
- **Free in your daily allowance.** Seven models, including GPT-OSS 20B, Ling 3.0 Flash, Ling 3.1 Flash, Qwen 3.7 Flash, Savant 1.4, Solar Mini 4, and Hy4 Flash. The picker shows a multiplier, so a `~0.2x` model uses about a fifth of what the default model costs per request.
- **Premium credits.** The remaining models, including Gemini, Kimi, GLM 5.4, and GPT-6.x. These spend purchased or bonus credits.

The practical move is to keep the default free model for planning and use the cheaper free models for bulk edits. Run `/usage` before a long session, not after it. The command shows what is left today, when the allowance refills, and any bonus balances.

When the allowance runs out, requests drop to a slower lane of spare capacity. The terminal prints the server's message and asks you to try again later. Slash commands still work because they do not use a model turn.

## Install the Freepi CLI

You need a terminal, Node.js 22.15 or newer, and a GitHub account. Check Node first:

```bash
node -v
```

If the version is too old, the CLI stops at startup with a message instead of failing inside the agent. On Windows, `nvm install 22` or the official Node installer both work. On macOS and Linux, a version manager is the least painful route.

Then run the CLI from the project folder you want it to work in:

```bash
npx -y free-pi-cli@latest
```

`npx` downloads the package and runs it without a global install. The `@latest` tag matters, because plain `npx free-pi-cli` can reuse an older cached copy.

If you prefer a short command, install it once:

```bash
npm install -g free-pi-cli
free-pi-cli
```

On first run you get a consent screen before anything is sent to Freepi's servers. It covers ads, training on your sessions, and the terms and privacy policy. Decline and the CLI exits. Accept and it opens a browser to sign in. Over SSH or in a container, it prints a GitHub device code instead, which you can force with `--device-login`.

The sign-in page shows a short confirmation code. Check that it matches the one in your terminal before you press Connect, the same habit you should use with any device login flow.

![Freepi getting started docs with the Node.js requirement and the npx install command](freepi-docs.webp "The official docs list Node 22.15 as the minimum and recommend GitHub for the larger allowance")

Once you are in, describe the task in plain language. The agent can read, write, and edit files, run shell commands, search, and list directories. Freepi adds web search, documentation lookup, image generation, image reading, a to-do tool, artifact creation, website publishing, and optional subagents on premium credits.

Run it in a folder you are willing to let an agent modify, and keep the work under version control.

## First-run settings worth changing

Freepi auto-updates global installs by default. That is fine on a personal machine and annoying on a managed one. Set `FREEPI_NO_AUTO_UPDATE=1` for one run, or create `~/.free-pi/config.json` with `{"autoUpdate": false}` to stop it permanently. With `npx`, you control the version with the tag you type.

A few other switches are useful:

| Setting | What it does |
|---|---|
| `FREEPI_NO_INTRO=1` | Skips the welcome message |
| `FREEPI_NO_GRAVITY_PIXEL=1` | Disables Gravity's ad-measurement pixel |
| `FREEPI_DEVICE_LOGIN=1` | Forces GitHub device-code sign-in |
| `FREEPI_KEEP_ENV_PROVIDERS=1` | Shows your own provider keys in the picker |

That last one deserves a note. By default the model picker shows only Freepi models, so a stray provider key cannot quietly route a session around Freepi. Keys for OpenAI, Anthropic, OpenCode, and OpenRouter are never read from your environment, even when you flip that setting. That is a sensible default, and it confirms which models your requests actually use.

## Commands you will use every day

The CLI uses pi's keys and adds a set of slash commands. Type `/` to see the list.

| Command | Why it matters |
|---|---|
| `/usage` | Remaining credits, refill time, bonus balances |
| `/model` | Opens the model picker |
| `/invite` | Prints your referral code and link |
| `/referrals` | Shows signups, qualified friends, and active bonuses |
| `/todos` | Manages the session to-do list |
| `/copy-code` | Copies the latest fenced code block |
| `/import claude` or `/import codex` | Imports a recent Claude Code or Codex session |
| `/close-other-session` | Clears a stuck session lease |
| `/update` | Updates a global install |
| `/tos`, `/privacy-policy` | Opens the legal pages |

The command-line flags are just as useful. `--continue` resumes the last session in the folder, `--new` starts fresh, `--session <id>` resumes a specific one, and `--model <id>` sets a default. A mistyped command prints help and exits instead of silently starting a session, which is a small but welcome piece of care.

## The privacy trade is the real price

This is the section to read before you point the agent at a real repository.

Freepi is free because advertising and training data pay for inference. The consent screen says it plainly: your coding sessions, including prompts, code, files, and model responses, are saved as traces and used to train models. They may be shared or sold to third parties. After you accept, there is no self-service opt-out, except where the law gives you one.

The terms go further. Freepi grants itself a perpetual, irrevocable, transferable license to use your content, session traces, and derived artifacts to train and improve models, and to license, share, or sell them. It may route requests to model providers and resellers it has not vetted, including providers in China, and it does not publish which provider serves a request.

There are two narrow exceptions:

1. **Purchased credits.** Requests paid with purchased credits are excluded from training and from licensing or sale to third parties. Free daily allowances and referral bonus credits are not excluded.
2. **Freepi Bots connected tools.** Data from connected tools such as email is not intentionally stored or sold, but it still goes to third-party model providers to fulfill the request.

Freepi says it filters secrets and personal information before storing traces, and that the filter is best effort. The privacy policy is blunt that it can miss things, especially in free text and unusual formats. It can also rebuild a copy of your project in its own cloud sandbox from what a session already sent, and keep that snapshot as a training environment.

Other details that belong in the same paragraph:

- Some terminal ads are chosen by an advertising partner that receives excerpts of your recent conversation.
- IP addresses are stored indefinitely and used for regional restrictions.
- There is no self-service deletion yet. Privacy requests go to `legal@freepi.ai`.
- The minimum age is 13 in the United States, 16 in the EEA and UK, and 18 elsewhere.
- Use is blocked from countries under US embargo or comprehensive sanctions.

None of this makes Freepi unusual for a free product. It does make the boundary clear. Personal projects, open source, throwaway prototypes, and learning exercises are fair game. Client code, credentials, regulated data, and anything under NDA are not. Read our guide to the [AI token black market](/p/ai-token-black-market-how-it-works/) if you want context on why shared and resold inference is a risky place for secrets.

## The invite bonus without the hype

The referral program is simple, and it is the reason this guide carries a link.

![Freepi referral page explaining the 30-day bonus and the rules for a qualifying friend](freepi-referrals.webp "The bonus is extra daily credits for 30 days, not cash")

Run `/invite` in the CLI, or open the credits page while signed in, and Freepi prints a code and a link that looks like `https://freepi.ai/?ref=<code>`. When your friend opens that link, the install command on the page includes the code. They can also run the command directly:

```bash
npx -y free-pi-cli@latest --ref <code>
```

The rules are specific:

- Your friend must be new to Freepi and sign in with GitHub.
- Their GitHub account must be at least 30 days old when they first sign in.
- Their first request that uses credits starts the clock, and free daily credits count. No purchase is needed.
- You both get 5,000 extra credits a day for 30 days, on the same dates.
- Up to 10 friends can be active at once. A new friend still gets their own bonus after that, but you do not.

That is up to 50,000 extra credits a day from referrals, plus a one-time ladder worth up to 8,000 credits for signing up, returning the next day, and staying a week. All of it is bonus usage with no cash value, and Freepi can change the rules.

If you want the code applied for you, start from the [Freepi sign-up link used in this guide](https://freepi.ai/?ref=gqq93djm). Otherwise the plain install command above is the same product.

## Where the free tier stops

Freepi is honest about being in alpha, and the limits follow from that.

- **Concurrency.** Signed-in accounts can run up to four sessions at once inside the free allowance. When spending purchased or bonus credits, only one stream runs at a time.
- **No uptime promise.** The terms disclaim availability, response time, and continuity of the service or the allowance.
- **A moving model list.** Models appear and disappear with capacity. Claude and Gemini models have been listed and then paused. Do not plan around a specific model without checking the picker.
- **Regional blocks.** Access can be blocked by IP address or timezone for legal and abuse reasons.
- **Abuse review.** Freepi runs automated classification on prompts and tool calls and can slow or suspend an account. There is a human review route through `legal@freepi.ai`.
- **No production API guarantee.** The inference API exists, but it stores requests and is not a fit for customer-facing features.

Use it to build the product. Do not ship it as the AI backend your customers depend on.

## Getting better results on the free tier

A free allowance rewards small, clear tasks. These habits stretch it further than any prompt trick.

**Give the agent project memory.** A short `AGENTS.md` at the repo root stops the agent from rediscovering your stack every session. Our guide to [AGENTS.md](/yoprompts/agent-files/agents-md/) has a minimal template. Keep it to build commands, conventions, and paths to avoid.

**Plan before you prompt.** Spend the first turn on a short spec, then let the agent implement it. The [writing plans skill](/yoprompts/ai-agent-skills/writing-plans/) shows a structure that works, and it is cheaper than fixing a wrong build.

**Keep sessions short.** Agent loops resend the conversation on every turn. A fresh session per task costs less than one long thread that carries unrelated history.

**Let the agent run the tests.** A passing test is the cheapest feedback loop you have. The [test-driven development skill](/yoprompts/ai-agent-skills/test-driven-development/) and [systematic debugging skill](/yoprompts/ai-agent-skills/systematic-debugging/) cut down retry loops.

**Use worktrees for parallel work.** Freepi supports several sessions at once, but two agents editing the same files still conflict. The [git worktrees skill](/yoprompts/ai-agent-skills/using-git-worktrees/) keeps each agent on its own branch.

**Commit after every working step.** Git is the undo button when an agent makes a mess. It also gives you a clean diff to review before the next prompt.

## How Freepi compares to the other free routes

There is no single best free agent. The right pick depends on what you are willing to trade.

| Route | What you get | What it costs you |
|---|---|---|
| Freepi CLI | Hosted models, no API key, one command | Terminal ads and session training data |
| OpenCode with free Console models | Open-source agent, more provider control | Rate limits and model changes |
| Cline with free OpenRouter models | IDE workflow with approval steps | Free model quotas and slower queues |
| Freebuff | Ad-supported agent with desktop and web apps | Ads and country-based limits |
| AgentRouter | Free credits for Claude and GPT models in supported clients | A relay with daily batch quotas and no privacy policy |

Our guide to the [best open source coding agents and free models](/p/best-open-source-coding-agent-free-models/) covers the OpenCode and Cline routes in detail. If you want a VS Code setup instead of a terminal, [OpenCode in VS Code](/p/opencode-vscode-setup/) walks through the editor side, and [Cline with free OpenRouter models](/p/use-cline-free-openrouter-models/) avoids a relay account entirely.

Freepi's closest cousin is Freebuff, another ad-supported agent with a free tier. Our [Freebuff overview](/p/what-is-freebuff-free-ai-coding-agent/) explains its hour-based model. If you specifically want Claude and GPT through a relay, the [AgentRouter VS Code guide](/p/agentrouter-vscode-setup-free-vibe-coding/) covers that path and its quotas. For the concepts behind all of these tools, start with [AI coding agents explained](/p/ai-coding-agents-explained/).

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `free-pi-cli can't run on Node ...` | Node is older than 22.15 | Upgrade Node, then run `npx -y free-pi-cli@latest` again |
| `first-run consent needs an interactive terminal` | stdin is not a TTY, such as in CI | Run it once in a normal terminal to accept |
| Sign-in does not open a browser | SSH, container, or headless session | Use the printed device code, or `--device-login` |
| `unknown argument` | A typo in a flag or subcommand | Check `--help`; the CLI rejects unknown input on purpose |
| Rate-limit or allowance message | Today's free allowance is used up | Run `/usage`, wait for the refill, or switch to a no-limit free model |
| Another session is running | A previous session did not close cleanly | Run `/close-other-session` |
| The agent says a tool is not permitted | The tool is not in Freepi's built-in list | Use a supported tool or add an MCP server with `free-pi-cli mcp` |
| Model ignored at startup | The server does not offer that model id | Run `/model` and pick from the live list |

## Frequently asked questions

### What is Freepi?

Freepi is a free, ad-supported AI coding agent from DappHero Corp. You run it in your terminal with npx, sign in with GitHub, and it runs the open-source pi agent against models hosted by Freepi, so you never handle a model API key.

### Does Freepi really cost nothing?

The CLI is free to install and use within a daily allowance, with no card. The free tier is funded by terminal ads and by training on your sessions, which may be shared or sold. Paid credits exist but are optional.

### How do I install the Freepi CLI?

Install Node.js 22.15 or newer, then run npx -y free-pi-cli@latest in the project folder. Accept the consent screen, sign in with GitHub in the browser, and describe the task. A global install with npm install -g free-pi-cli works too.

### Which models can I use for free?

At the time of writing, 10 of the 33 models are free. DeepSeek V4.1 Flash, GLM 5.3 Flash, and Particle-1 are free without a daily limit for a limited time, and seven more run on the daily allowance, including GPT-OSS 20B, Qwen 3.7 Flash, and Ling 3.1 Flash.

### How does the Freepi referral bonus work?

Run /invite in the CLI to get a code and link. When a new friend signs in with GitHub, makes a first request, and their GitHub account is at least 30 days old, you both get 5,000 extra credits a day for 30 days. Up to 10 friends count at once.

### Is Freepi safe for private or client code?

No. Freepi's own terms say it is not suitable for sensitive, confidential, regulated, or personal data, or for secrets. Your prompts, files, and model replies can be stored as traces, used for training, and shared or sold, with no self-service opt-out.

## Key Takeaways

- Freepi is a free, ad-supported coding agent from DappHero Corp. It runs the open-source pi agent in your terminal, so there is no model API key to manage.
- You install it with `npx -y free-pi-cli@latest` on Node 22.15 or newer, then sign in with GitHub. The command is `free-pi-cli`, not `pi`.
- Ten of the 33 models are free at the time of writing. Three have no daily limit for now, and seven run on the daily allowance.
- The daily allowance is not fixed or published. `/usage` is the reliable source, and the picker shows how fast each model spends it.
- The referral bonus gives both sides 5,000 extra credits a day for 30 days. Both GitHub accounts must be at least 30 days old, and the friend must be new.
- Your sessions can be stored as traces, used for training, and shared or sold. There is no self-service opt-out, and purchased credits are the only training exclusion.
- Use Freepi for personal, open source, and throwaway work. Keep secrets, client code, and regulated data out, and do not run your production app on it.

## Conclusion

Freepi is the easiest free coding agent we have looked at in terms of setup. One command, one GitHub sign-in, and a capable agent is reading your repo. The model choice is wider than most free tiers, and the no-limit free models make it useful even after the daily allowance runs dry.

The bill arrives as data rather than dollars. That is a fair trade for a side project, a learning exercise, or an open source contribution. It is a bad trade for anything you would not paste into a public issue tracker.

Check the model list and the privacy policy again before you depend on the service. Both can change, and the product is still in alpha.

Every article on Dev9b follows the standards in our [Editorial Policy](/editorial-policy/). If you have a free coding-agent workflow worth sharing, the [Contributor Guide](/contribute/) explains how to pitch it. This article was drafted and edited with AI assistance, then reviewed by the F9XR Team. Package version, model list, referral terms, and privacy language were checked against npm, the Freepi docs, and the public terms on December 13, 2026. Screenshots were captured from the public site on the same day. We did not create an account or run private code through the service. The cover image is the author's editorial illustration.
