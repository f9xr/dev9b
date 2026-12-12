---
title: "AgentRouter in VS Code: Free AI Credits, Honest Limits"
description: "What AgentRouter is, how to set it up in VS Code with Claude Code or Cline, and what the free credits, daily quotas, and privacy trade-offs really mean."
slug: agentrouter-vscode-setup-free-vibe-coding
date: 2026-12-12
lastmod: 2026-12-12
image: cover.jpg
author: F9XR Team
keywords:
    - AgentRouter
    - AgentRouter VS Code
    - free AI credits
    - Claude Code setup
    - Cline custom base URL
    - free Claude API
    - AI API relay
    - vibe coding free
categories:
    - ai-tools
tags:
    - ai-coding-agent
    - vibe-coding
    - vscode
    - developer-tools
draft: false
math: false
faq:
    - question: "What is AgentRouter?"
      answer: "AgentRouter (agentrouter.org) is a community-run AI API relay that gives developers free starting credits for models such as Claude, GPT, GLM, and DeepSeek. You use it through supported coding agents like Claude Code and Cline, not through generic chat apps."
    - question: "Is AgentRouter really free?"
      answer: "New accounts receive free starting credit with no credit card, but the credit is limited and its value changes by invite link and date. Claude and GPT models also run on daily quota batches. It is free to try, not unlimited."
    - question: "How do I set up AgentRouter in VS Code?"
      answer: "Register, create a token in the console, then either add ANTHROPIC_BASE_URL and ANTHROPIC_AUTH_TOKEN to the Claude Code extension environment variables, or configure the Cline extension with the Anthropic provider and the same base URL without /v1."
    - question: "Which VS Code extensions work with AgentRouter?"
      answer: "Claude Code and Cline both have official setup guides, along with Kilo Code, Roo Code, Cursor, GitHub Copilot, OpenCode, and other coding clients. Generic chat extensions and custom scripts are usually rejected."
    - question: "Why do I get 402 Budget pool quota has been exhausted when I have balance?"
      answer: "Claude and GPT models are released in daily batches at 02:00 and 11:00 UTC. When the current batch is used up, requests fail with a 402 error even if your wallet is positive. Wait for the next batch or switch to a DeepSeek or GLM model."
    - question: "Is it safe to use AgentRouter with private code?"
      answer: "No. Every prompt and file your agent reads passes through a third party service. Use it only for personal, open source, or throwaway projects, never for client work, secrets, or regulated data."
---

Vibe coding gets expensive fast. A few long sessions with a frontier model inside an agentic editor can burn through an API balance before your landing page even renders. That is why a relay handing out free credits for Claude and GPT spread so quickly through GitHub gists, Discord servers, and developer forums.

That relay is AgentRouter. We read its setup docs, its public status feed, its terms, and its GitHub issue tracker, and we tested the moving parts that can be checked without signing up. This guide covers what the service is, how to wire it into VS Code with Claude Code or Cline, and the limits that most "free Claude" posts skip.

> [!NOTE] Disclosure
> This article contains an affiliate link. The link in this guide gives a new account a $50 credit and pays the referrer $0 on this campaign, so we earn nothing from it. We are disclosing it anyway because it is still a referral link, and we will update this note if the terms change. The limits and risk sections are written the way we would want to read them before signing up anywhere.

<!--more-->

## Quick answer

AgentRouter is a community-run API relay that gives developers free starting credit for frontier coding models. You point Claude Code, Cline, or another supported coding client at its endpoint with a token from your account, and it forwards the request to Claude, GPT, GLM, or DeepSeek.

It works for trying vibe coding without a card. It is not a production API. The service only accepts recognized coding clients, Claude and GPT run on daily quota batches, and every prompt passes through a third party that does not name its operator or publish a privacy policy.

## What AgentRouter actually is

AgentRouter is an independent AI gateway at agentrouter.org. It is not made by Anthropic or OpenAI, and it is not an official reseller of either. Its own terms call it a free API service for genuine developers that runs within limited capacity.

The site is built on the open-source New API and One API gateway projects, which its footer credits. Those projects provide the software, not the model capacity. The public pages do not say who operates the service or where the upstream capacity comes from.

| Detail | What to know |
|---|---|
| Website | agentrouter.org |
| Type | Free API relay for coding agents |
| Sign up | GitHub or LinuxDO account |
| Card required | No |
| Anthropic style endpoint | `https://agentrouter.org` (Claude Code and Claude models in Cline) |
| OpenAI style endpoint | `https://agentrouter.org/v1` (Codex, GPT, GLM, and DeepSeek) |
| Models | Claude, GPT, GLM, and DeepSeek families. The list changes with capacity |
| Console and tokens | Tokens are created in the console, which the docs link at ps.air-outer.com |
| Backup domain | `ps.air-outer.com` is documented for users who cannot reach the main domain |

The homepage screenshot below shows the pitch and the endpoint you will paste into your editor. It is a standard New API landing page: one base URL, an API key, and a promise that you only need to swap the endpoint.

![AgentRouter homepage showing the agentrouter.org base URL, a Get Key button, and links to the console and docs](agentrouter-home.webp "AgentRouter homepage on December 12, 2026")

## How the free credits work

There is no way to buy credit on AgentRouter. Its FAQ lists four ways to get it: a $25 daily check-in, $50 per invitation, occasional draws for accounts that link an email, and official promotions.

The invite link in this guide follows the same pattern. The public status feed reports a 25,000,000 unit reward for the invitee and 0 for the inviter, which at the platform's 500,000 units per dollar works out to $50 for your friend and nothing for us. That matches the invite page wording.

| Source | What you get |
|---|---|
| Daily check-in | $25 of credit, claimed from the console |
| Invitation | $50 for the new account on this link |
| Email draw | Occasional codes for accounts that link an email |
| Promotions | Unannounced credit drops |
| Top-up | Not supported |

Two practical notes. First, the balance can show $0 after you register even when the credit exists, according to the FAQ. Log out and back in, then refresh before you assume the link failed. Second, treat the credit as a trial budget. There is no published expiry, but the terms say idle accounts can have their resources reduced.

## The limits worth knowing before you sign up

None of these points make AgentRouter unusual for a free relay. They do make it a specific tool with specific rules, and most of them are documented on the service's own pages.

### It is built for coding clients, not general API calls

AgentRouter publishes a supported client list: Claude Code, Codex, OpenClaw, Pi, OpenCode, OhMyOpenCode, Kilo Code, Roo Code, Cline, Crush, Droid, Qwen Code, Hermes, ZCode, Qoder, Kimi Code, Craft Agent, Trae, GitHub Copilot, WorkBuddy, Cursor, DeepSeek Harness, and MiMo Code.

Requests from other clients fail with `401 unauthorized client detected`. The GitHub issue tracker has multiple reports of that error when people point a custom script or an unsupported app at the endpoint.

The current policy is softer than an outright ban. A November 2026 notice says non-coding use or an unsupported client moves the account into a probation group with a doubled rate multiplier. Normal use for a period moves it back out. That is still a reason to use one of the documented clients.

### Claude and GPT run on daily batches

This is the limit that surprises people. Since August 27, 2026, Claude and GPT capacity is released in daily batches at 02:00 and 11:00 UTC, which is 10:00 and 19:00 Beijing time.

When a batch is used up, requests fail with `402 Budget pool quota has been exhausted` even if your wallet is positive. The FAQ suggests switching to DeepSeek or GLM until the next batch. Do not hammer retries; they will not refill the pool.

![AgentRouter system notice showing gpt-6-2-sol and gpt-6-2-astra going offline on December 12, 2026, with DeepSeek V4.1 Flash and Step 5 announced](agentrouter-model-notice.webp "The site's own notice shows how quickly the model list changes")

### Model names change without much warning

The setup docs currently list `claude-opus-5`, `claude-opus-4-8`, `gpt-5.6-sol`, `gpt-6-astra`, `glm-5.3`, and `deepseek-v4-flash`. The console is the only reliable source, because the site adjusts the list with its remaining capacity.

While this article was being written, the homepage notice said `gpt-6-2-sol` and `gpt-6-2-astra` would go offline at 04:00 UTC on December 12, and that DeepSeek V4.1 Flash and Step 5 were planned for later the same day. A wrong or retired model name returns `503 no available channel`.

### Some prompts are filtered

Its FAQ says `400 content blocked` usually means the request is in an unsupported language. The allowed list is Chinese, English, French, German, and Russian. A separate sensitive-word check can stop a session; the documented fix is to start a new one.

### There is no operator, privacy policy, or SLA

The docs and terms describe the service but not the company behind it. The contact routes are a 163.com email address, QQ groups, Discord, and X. We found no privacy policy in the public docs, and the terms say quotas, model availability, and rate limits are adjusted by criteria the platform does not publish.

That is the trade you are making. A free relay is cheap because someone else is paying for capacity and deciding who gets it.

## Set up AgentRouter in VS Code

You have two good routes. Claude Code is the closest to the official Anthropic workflow, and Cline gives you a graphical settings panel. Both use the same token and the same base URL.

### Step 1: Register and claim the credit

Create an account with GitHub or LinuxDO through the [AgentRouter sign-up link](https://agentrouter.org/register?aff=aBce). GitHub is the method most community reports use successfully.

After signing in, open the console and check the balance. If it shows $0, log out, log back in, and refresh. The FAQ says the zero balance is often a display glitch.

### Step 2: Create a token and copy the model list

Open the token page linked from the docs at `ps.air-outer.com/console/token`, create a token, and copy the `sk-...` value when it appears. Treat it as disposable. It is a key to a shared relay, not a long-lived production secret.

Next, open the personal or model page in the console and note the exact model strings your account can use. Model names are case-sensitive and hyphen-sensitive. A typo produces a 503, not a helpful error.

![AgentRouter docs page for the Claude Code VS Code extension, showing the Disable Login Prompt setting and the environment variable table](agentrouter-vscode-docs.webp "The official Claude Code extension guide lists the three environment variables")

### Step 3: Connect the Claude Code extension

1. Install the Claude Code extension from the VS Code Marketplace.
2. Open the extension details, click the gear, and enable **Disable Login Prompt**. This stops the extension from pushing you toward an Anthropic account login.
3. Open the Command Palette with `Ctrl+Shift+P` and run **Preferences: Open User Settings (JSON)**.
4. Add this block, using your own token and an exact model name from the console:

```json
"claudeCode.environmentVariables": [
  { "name": "ANTHROPIC_AUTH_TOKEN", "value": "sk-YOUR-TOKEN-HERE" },
  { "name": "ANTHROPIC_BASE_URL", "value": "https://agentrouter.org" },
  { "name": "ANTHROPIC_MODEL", "value": "claude-opus-5" }
]
```

5. Save the file and run **Developer: Reload Window** from the Command Palette.
6. Open the Claude Code panel and send a one-line test such as `Reply with OK`.

The docs use `ANTHROPIC_AUTH_TOKEN`, not `ANTHROPIC_API_KEY`, and the base URL has no `/v1` for Claude models. If the panel still talks to Anthropic, check that the login prompt is disabled and reload the window again.

### Step 4: Connect Cline

Cline uses the same token but splits the endpoint by model family. The docs are explicit that you should not mix the two modes.

1. Install Cline from the VS Code Marketplace.
2. Open Cline settings and choose **Anthropic** as the API provider for Claude models.
3. Enable **Use custom base URL** and enter `https://agentrouter.org` without `/v1`.
4. Paste the `sk-...` token as the API key.
5. Select the exact model string from the console.
6. Reload the window and send a test prompt.

For GPT, GLM, or DeepSeek models, choose **OpenAI Compatible**, set the base URL to `https://agentrouter.org/v1`, and keep the same token. Some older community posts claim OpenAI Compatible mode fails in Cline. The official guide documents it as the correct mode for non-Claude models, so follow the docs and match the mode to the model.

### Step 5: Claude Code CLI and Codex CLI

If you prefer the terminal inside VS Code, the Claude Code CLI uses the same values in `~/.claude/settings.json`:

```json
{
  "env": {
    "ANTHROPIC_BASE_URL": "https://agentrouter.org",
    "ANTHROPIC_AUTH_TOKEN": "sk-YOUR-TOKEN-HERE",
    "ANTHROPIC_MODEL": "claude-opus-5"
  },
  "model": "claude-opus-5"
}
```

On Windows the file lives at `C:\Users\YOUR-USERNAME\.claude\settings.json`. After saving it, run `claude` and use `/status` to confirm the endpoint. If it shows `api.anthropic.com`, run `/logout`, close the terminal, and start again.

Codex CLI uses the OpenAI style endpoint. The docs put the configuration in `~/.codex/config.toml` with `base_url = "https://agentrouter.org/v1"` and `wire_api = "responses"`. The [AgentRouter Codex guide](https://agentrouter.org/docs/codex.html) is the safest reference because the Codex config format changes between releases.

### Step 6: Run a smoke test

Open an empty folder and ask the agent to build something small that touches a file and the network:

```text
Create a Python script called check.py that fetches the current Bitcoin
price from the CoinGecko public API, prints it, and appends a timestamped
line to prices.log. Run it and fix any errors.
```

If the agent writes the file, runs it, and fixes a typo without asking you to reconnect, the setup works. Then open the console's usage log. That log, not the estimate in your editor, is your real spend.

![Diagram of a VS Code agent sending requests through the AgentRouter relay to upstream Claude, GPT, and GLM models](agentrouter-request-flow.webp "Your code passes through the relay on every turn")

## Why bypass proxies are a bad trade

When people hit `401 unauthorized client detected`, search results quickly point to local proxies that copy a supported client's headers. Skip them.

A bypass proxy adds another program between your editor and the relay, and it depends on tricks that break when the service changes. Impersonating a client you are not is also a policy question that can cost you the account. If your tool is not on the list, ask the project to support it or switch to a supported agent.

## Stretch the credit on a real project

Frontier models are expensive per token. Small habits matter more than clever prompts when the balance is $50.

### Plan before you prompt

Spend the first prompt on a short spec, not on code. A clear brief saves more credit than any jailbreak. Our [technical spec prompt](/yoprompts/prompts/technical-spec/) is a good starting template, and the [writing plans skill](/yoprompts/ai-agent-skills/writing-plans/) helps an agent break work into small tasks.

### Give the agent project memory

A short `CLAUDE.md` or `AGENTS.md` in the repo stops the agent from relearning your stack every session. See our guides to [CLAUDE.md](/yoprompts/agent-files/claude-md/) and [AGENTS.md](/yoprompts/agent-files/agents-md/). A minimal version:

```markdown
# Project rules
- Stack: Next.js (App Router), TypeScript, Supabase (auth + Postgres), Stripe
- Never commit secrets. Read keys from .env.local only.
- Make small changes. Run tests after every change.
- Ask before adding a new dependency.
```

### Habits that keep the bill small

- Start a fresh session for each task. Agent loops resend the conversation on every turn, so long threads get expensive quickly.
- Keep the task small. "Add Stripe checkout for the Pro plan" beats "build my SaaS".
- Switch to DeepSeek or GLM for boilerplate when the Claude batch runs dry. They are fine for refactors and simple edits.
- Commit after every working step. Git is the undo button when an agent makes a mess.
- Let the agent run the tests. The [test driven development skill](/yoprompts/ai-agent-skills/test-driven-development/) and [systematic debugging skill](/yoprompts/ai-agent-skills/systematic-debugging/) cut down retry loops.
- Plan token spend on purpose. The [LLM cost budget skill](/yoprompts/ai-agent-skills/llm-cost-budget/) shows a simple way to do it.

### A sensible build order

| Order | Task | Why this order |
|---|---|---|
| 1 | Spec and data model | Cheap to change on paper, expensive in code |
| 2 | Auth and database | Everything depends on it. See the [Supabase MCP page](/yoprompts/mcp-server-index/supabase/) |
| 3 | Core feature, one screen at a time | Keeps each prompt small |
| 4 | Payments | Test with Stripe test keys only. See the [Stripe MCP page](/yoprompts/mcp-server-index/stripe/) |
| 5 | Deploy | Compare options in our guide to [GitHub Pages alternatives](/p/github-pages-alternatives-2026/) |
| 6 | Review and security pass | Use a [code review prompt](/yoprompts/prompts/code-review-audit/) before real users arrive |

If you want a head start on the product shell, our [Supastarter SaaS starter kit guide](/p/supastarter-nextjs-saas-starter-kit-guide/) covers a ready-made foundation. Our piece on [vibe coder vs vibe engineer](/p/vibe-coder-vs-vibe-engineer/) explains why reviewing the output still matters.

### Do not run your live app on it

This is the important boundary. AgentRouter is meant for coding agents on your machine. It rejects unrecognized clients, it has daily quotas, and it has no uptime promise. Your deployed SaaS cannot reliably call it as an AI backend, and a free relay is the wrong foundation for paying customers anyway.

Use it to build the product. Use a direct provider API or a production router for the features your customers touch.

## Troubleshooting

| Symptom | Likely cause | What to do |
|---|---|---|
| `401 unauthorized client detected` | The request came from an unsupported client or a custom script | Use Claude Code, Cline, or another documented client |
| `402 Budget pool quota has been exhausted` with money left | The daily batch for that model is used up | Wait for the next batch or switch to DeepSeek or GLM |
| `503 no available channel` | Wrong or offline model name | Copy the exact string from the console |
| `400 content blocked` | Unsupported prompt language | Write the prompt in English or another supported language |
| Session stops after a sensitive-word warning | The platform's abuse filter | Start a new session |
| Task stops partway | A token-level quota cap, per community reports | Check the token settings or create a new token |
| `/status` shows api.anthropic.com | Environment variables not applied, or an old login is overriding them | Run `/logout`, restart the terminal, reload VS Code |
| `Cannot read properties of null (reading 'choices')` | OpenAI formatted request sent to an Anthropic style setup | Use the Anthropic provider and the root URL without `/v1` |
| "GitHub account does not meet requirement" | The account is too new, per community reports | Use an established GitHub account |

The [AgentRouter docs and issue tracker on GitHub](https://github.com/agentrouter-org/docs) is the best place to check whether an error is new or already reported.

## Privacy and security checklist

- Treat the token as disposable and never reuse it on another service.
- Keep `.env` files in `.gitignore`, and never paste secrets into a prompt.
- Work on personal, open source, or throwaway projects only.
- Rotate the token from the console if it appears in a log or a commit.
- Assume every file the agent reads leaves your machine, because it does.
- Read our analysis of the [AI token black market](/p/ai-token-black-market-how-it-works/) if you want to understand how shared keys get resold.

## Free alternatives if AgentRouter dries up

Free relays disappear. Keep a backup plan before you depend on one.

Our guide to [using Cline with free OpenRouter models](/p/use-cline-free-openrouter-models/) covers a route that does not need a relay account. The [best coding models on OpenRouter](/p/best-coding-models-openrouter/) comparison tracks prices and context windows, and [OmniRoute](/p/omniroute-setup-free-vibecoding/) stitches several free providers behind one local endpoint.

If you want the agent itself to stay open source, our guide to the [best open source coding agents and free models](/p/best-open-source-coding-agent-free-models/) covers OpenCode, Kilo Code, and local models, and [OpenCode in VS Code](/p/opencode-vscode-setup/) shows the editor setup. For a first read on how these tools work, start with [AI coding agents explained](/p/ai-coding-agents-explained/).

## Frequently asked questions

### What is AgentRouter?

AgentRouter (agentrouter.org) is a community-run AI API relay that gives developers free starting credits for models such as Claude, GPT, GLM, and DeepSeek. You use it through supported coding agents like Claude Code and Cline, not through generic chat apps.

### Is AgentRouter really free?

New accounts receive free starting credit with no credit card, but the credit is limited and its value changes by invite link and date. Claude and GPT models also run on daily quota batches. It is free to try, not unlimited.

### How do I set up AgentRouter in VS Code?

Register, create a token in the console, then either add ANTHROPIC_BASE_URL and ANTHROPIC_AUTH_TOKEN to the Claude Code extension environment variables, or configure the Cline extension with the Anthropic provider and the same base URL without /v1.

### Which VS Code extensions work with AgentRouter?

Claude Code and Cline both have official setup guides, along with Kilo Code, Roo Code, Cursor, GitHub Copilot, OpenCode, and other coding clients. Generic chat extensions and custom scripts are usually rejected.

### Why do I get 402 Budget pool quota has been exhausted when I have balance?

Claude and GPT models are released in daily batches at 02:00 and 11:00 UTC. When the current batch is used up, requests fail with a 402 error even if your wallet is positive. Wait for the next batch or switch to a DeepSeek or GLM model.

### Is it safe to use AgentRouter with private code?

No. Every prompt and file your agent reads passes through a third party service. Use it only for personal, open source, or throwaway projects, never for client work, secrets, or regulated data.

## Key Takeaways

- AgentRouter is a community-run relay that gives new accounts free credit for Claude, GPT, GLM, and DeepSeek. It is not an official Anthropic or OpenAI product.
- The money comes from daily check-ins, invitations, email draws, and promotions. Our link gives the new account $50 and pays the referrer $0 on this campaign.
- Supported clients include Claude Code, Cline, Codex, Kilo Code, Cursor, and OpenCode. Custom scripts and unsupported apps get a 401.
- Claude and GPT capacity is released in daily batches at 02:00 and 11:00 UTC. A 402 with money left means wait or switch models.
- Use the Anthropic endpoint without `/v1` for Claude models and the OpenAI endpoint with `/v1` for GPT, GLM, and DeepSeek. Do not mix the modes.
- Every prompt passes through a third party that does not name its operator. Keep client work, secrets, and regulated data out.
- Use it to learn and build, not to power a live SaaS product.

## Conclusion

AgentRouter is a useful way to try frontier coding models without a card, as long as you treat the credit as a trial and the relay as a temporary tool. The setup is a base URL and a token, and the limits are documented if you know where to look.

The service changes fast. Model names move, batches run out, and the client list grows. Check the console before you plan a project around a specific model, and keep a paid or local fallback ready for the day the free route stops.

Every article on Dev9b follows the standards in our [Editorial Policy](/editorial-policy/). If you have a free coding-agent workflow worth sharing, the [Contributor Guide](/contribute/) explains how to pitch it. This article was drafted and edited with AI assistance, then reviewed by the F9XR Team. Service details, quotas, and client lists were checked against AgentRouter's docs, public status feed, and GitHub issue tracker on December 12, 2026. Screenshots were captured from the public site on the same day. The cover image is the author's editorial illustration.
