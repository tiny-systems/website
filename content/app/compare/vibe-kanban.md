---
title: "Tiny Systems vs Vibe Kanban"
seotitle: "Vibe Kanban alternative: a maintained app for parallel Claude Code and Codex"
description: "Vibe Kanban is sunsetting and community-maintained since bloop shut down. Tiny Systems runs Claude Code, Codex and Gemini CLI side by side, each in its own sandbox."
weight: 30
updated: "2026-12-06"
---

[Vibe Kanban](https://github.com/BloopAI/vibe-kanban) puts coding agents
on a kanban board: each card gets a git worktree with "a branch, a
terminal, and a dev server", and it supports a long list of agents,
including Claude Code, Codex, Gemini CLI, GitHub Copilot, Amp and Cursor.
You start it with `npx vibe-kanban`, and it's Apache-2.0 licensed.

Its README now says "Vibe Kanban is sunsetting." The company behind it,
bloop, [shut down on April 10, 2026](https://www.vibekanban.com/blog/shutdown).
The project lives on as open source maintained by the community, the hosted
services were switched off, and it moved to a fully local setup. Local
workspaces keep working.

If you're looking for something to move to, here is how Tiny Systems
differs.

## Side by side

| | Vibe Kanban | Tiny Systems |
|---|---|---|
| status | sunsetting, community-maintained | actively developed |
| how you see the work | a kanban board of tasks | a list of helpers with their conversations, changes and terminals |
| separation between agents | a git worktree per task, on your computer | its own container per helper, with its own kernel (gVisor) unless you turn that off |
| what an agent can reach | not described | only the sites you allow |
| logins inside | the agents use the logins on your computer | no GitHub token, SSH key or cloud login inside a helper |
| keeps working with the laptop closed | if you self-host it somewhere | on any always-on computer you add |
| agents | about ten, including Claude Code, Codex, Gemini CLI, Copilot and Amp | Claude Code, Codex, Gemini CLI |
| phone | not covered in its README | phone page for answers and approvals, end-to-end encrypted |
| how you run it | `npx vibe-kanban` in a browser | a macOS app |
| licence | Apache-2.0 | MIT |

## Where Vibe Kanban is the better choice

- **You plan on a board.** Cards, columns and a task flow are the centre
  of it.
- **More agents.** Copilot, Amp, Cursor, Qwen Code and others.
- **Not on a Mac.** It runs from `npx` in a browser; the Tiny Systems app
  is macOS only (the engine underneath, `tiny`, runs anywhere).

## Where Tiny Systems fits

- **You want a tool that's still being worked on.** Tiny Systems ships
  updates every week.
- **Agents you can leave alone.** Each helper has its own sandbox and only
  the sites you allow, so it can work through the night without access to
  your files, keys or network. See the [security page](/security/).
- **Answers from your phone.** A helper that needs you can be answered
  from anywhere.
- **Your own plan.** Helpers use your Claude or ChatGPT plan, and the app
  shows how much of it is left.

Sources: Vibe Kanban's
[README](https://github.com/BloopAI/vibe-kanban),
[site](https://www.vibekanban.com) and
[shutdown post](https://www.vibekanban.com/blog/shutdown), checked on the
date above. If a row has gone stale, tell us on
[GitHub](https://github.com/tiny-systems/tiny-systems/issues).
