---
title: "Tiny Systems vs OpenBot"
seotitle: "OpenBot alternative: run Claude Code and Codex in their own sandbox"
description: "OpenBot runs agents on your computer with full access. The Tiny Systems app runs each one in its own container, with a network allow-list and the key kept out."
weight: 20
updated: "2026-12-06"
---

[OpenBot](https://openbot.run/) is a desktop and phone app for running
many coding agents side by side: Claude, Codex, Gemini, Grok and others,
each in a chat. It is the most popular app of its kind (about 14,000
GitHub stars), ships almost daily, and runs on macOS, Windows, Linux,
iPhone and Android.

The Tiny Systems app does the same job for Claude Code, Codex and Gemini CLI,
with one difference that shapes everything else: the agent doesn't run on
your computer. Each helper gets its own container, either in a small
virtual machine on your Mac or on any Kubernetes cluster you point it at.

## Side by side

| | OpenBot | Tiny Systems |
|---|---|---|
| where the agent runs | your computer, a Linux server you run, or their hosted server | its own container, in a VM on your Mac or on your cluster |
| what the agent can touch | everything your account can, with `danger-full-access` and `approvalPolicy: never` | its own workspace, in a gVisor sandbox unless you turn it off |
| internet | full access | anywhere, web only, or an allow-list; refused sites listed with Allow |
| model key | each CLI's login on the host | stored in the greenhouse; or a gateway, so the agent never holds it; or Claude Console federation, so there is no key at all |
| approvals | none after first-launch consent | questions and permission cards that say what Allow will do |
| how you see the agent | chat over the SDK and ACP | chat from the agent's own session log, plus its real terminal and a shell |
| reviewing changes | not described | Changes tab with each file's diff, pull requests from a helper's work, Copy to this Mac |
| agents | 12 CLIs, custom ACP agents, local models (Ollama, LM Studio) | Claude Code, Codex and Gemini CLI |
| messages while it works | FIFO queue with pause and cancel | queue that goes in after the current step; each waiting message says why |
| work on a timer | routines | schedules, and GitHub issues that start helpers |
| limits | context monitoring with automatic compaction | context meter, plan-usage rings, several Claude accounts that take over when one hits its limit |
| agents working together | shared channels with delegation | helpers that start helpers, send to another helper, one message to many |
| skills and tools | skills library and marketplace | MCP servers from this Mac passed to the helper |
| desktop | macOS, Windows, Linux | macOS; the `tiny` CLI runs anywhere |
| phone | iPhone, Android and Apple Watch apps | phone page for questions and approvals, end-to-end encrypted through a relay |
| extras | embedded browser, computer use, Slack | voice input, keep going until done, search across every conversation, machine monitoring and cleanup |
| licence | PolyForm Noncommercial | MIT |

## Where OpenBot is the better choice

- **More agents.** Grok, Cursor, Copilot and others, local models through
  Ollama or LM Studio, and any ACP agent you add.
- **Every platform.** Windows and Linux desktops, native phone apps and a
  watch app.
- **Nothing to set up.** Agents use the logins already on your computer.
  There's no VM or cluster in between.
- **Browser, computer use and a skills marketplace** inside the app.

## Where Tiny Systems fits

- **You want to leave agents running.** An agent with full access to your
  laptop and the open internet is fine while you watch it. Overnight it
  isn't. In a Tiny Systems greenhouse it can only reach its own workspace and
  the sites you allowed.
- **Keys you'd rather not hand over.** With the gateway or federation the
  agent never holds a long-lived model key. What a prompt injection can
  still do is listed in the [threat model](https://tinysystems.dev/docs/threat-model/).
- **The real CLI.** Helpers run Claude Code, Codex and Gemini CLI unmodified, so the
  terminal tab is the actual tool, and the chat reads the agent's own log.
- **Commercial use.** MIT, with no noncommercial clause.

Sources: OpenBot's [README](https://github.com/nightly-labs/openbot) and
[site](https://openbot.run/), checked on the date above. Where its docs
don't say, the table says "not described" rather than guessing. Tell us
on [GitHub](https://github.com/tiny-systems/tiny-systems/issues) if a row
has gone stale.
