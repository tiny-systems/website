---
title: "Tiny Systems vs OpenBot"
seotitle: "OpenBot alternative: run Claude Code and Codex in their own sandbox"
description: "OpenBot runs agents on your computer with full access. The Tiny Systems app runs each one in its own container, with a network allow-list and the key kept out."
weight: 40
updated: "2026-11-29"
---

[OpenBot](https://openbot.run/) is a desktop and phone app for running
many coding agents side by side: Claude, Codex, Gemini, Grok and others,
each in a chat. It is the most popular app of its kind (about 12,000
GitHub stars), ships almost daily, and runs on macOS, Windows, Linux,
iPhone and Android.

The [Tiny Systems app](https://tinysystems.io/) does the same job for Claude Code and Codex,
with one difference that shapes everything else: the agent doesn't run on
your computer. Each helper gets its own container, either in a small
virtual machine on your Mac or on any Kubernetes cluster you point it at.

## Side by side

| | OpenBot | Tiny Systems |
|---|---|---|
| where the agent runs | your computer, or a server you run, or their hosted server | its own container, in a VM on your Mac or on your cluster |
| what the agent can touch | its folder, with `danger-full-access` and no approvals | its own workspace; gVisor sandbox optional |
| internet | full access | anywhere, web only, or an allow-list; refused sites listed with Allow |
| model key | each CLI's login on the host | stored in the greenhouse; or a gateway, so the agent never holds it; or Claude Console federation, so there is no key at all |
| approvals | none after first-launch consent | questions and permission cards that say what Allow will do |
| how you see the agent | chat over the SDK and ACP | chat from the agent's own session log, plus its real terminal and a shell |
| reviewing changes | not described | Changes tab with each file's diff; Pull copies the work to your Mac |
| agents | 12, including Claude, Codex, Gemini, Grok, Cursor, Copilot | Claude Code and Codex |
| desktop | macOS, Windows, Linux | macOS; the `tiny` CLI runs anywhere |
| phone | iPhone and Android apps | phone page for questions and approvals, end-to-end encrypted through a relay |
| extras | embedded browser, computer use, message queue | machine monitoring and cleanup for each greenhouse, GitHub issues that start helpers |
| licence | PolyForm Noncommercial | MIT |

## Where OpenBot is the better choice

- **More agents.** If you want Gemini, Grok or Cursor beside Claude, it
  has them today.
- **Every platform.** Windows and Linux desktops and native phone apps.
- **Nothing to set up.** Agents use the logins already on your computer.
  There's no VM or cluster in between.
- **Browser and computer use** inside the app.

## Where Tiny Systems fits

- **You want to leave agents running.** An agent with full access to your
  laptop and the open internet is fine while you watch it. Overnight it
  isn't. In a Tiny Systems greenhouse it can only reach its own workspace and
  the sites you allowed.
- **Keys you'd rather not hand over.** With the gateway or federation the
  agent never holds a long-lived model key. What a prompt injection can
  still do is listed in the [threat model](/docs/threat-model/).
- **The real CLI.** Helpers run Claude Code and Codex unmodified, so the
  terminal tab is the actual tool, and the chat reads the agent's own log.
- **Commercial use.** MIT, with no noncommercial clause.

Sources: OpenBot's [README](https://github.com/nightly-labs/openbot) and
[site](https://openbot.run/), checked on the date above. Where its docs
don't say, the table says "not described" rather than guessing. Tell us
on [GitHub](https://github.com/tiny-systems/tiny-systems/issues) if a row
has gone stale.
