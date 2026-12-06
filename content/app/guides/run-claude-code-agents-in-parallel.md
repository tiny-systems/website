---
title: "How to run several Claude Code agents in parallel"
seotitle: "Run multiple Claude Code sessions in parallel: worktrees, apps and sandboxes"
description: "Three ways to run several Claude Code or Codex agents at once, from git worktrees in a few terminals to sandboxed helpers that keep going overnight, and what each leaves to you."
updated: "2026-12-06"
---

One Claude Code session works on one thing at a time. The obvious next
step is to give it company: one agent fixing a flaky test, another
writing docs, a third trying a refactor you aren't sure about. Three
things get in the way:

- **Agents trip over each other** when they edit the same checkout.
- **Your plan runs out faster**, roughly in step with how many agents you
  run.
- **Watching them gets hard.** Three agents need three windows, and most
  of the time you aren't looking at any of them.

There are three common setups, from least to most moving parts.

## 1. A few terminals and git worktrees

Claude Code can do this by itself. `claude --worktree <name>` starts a
session in its own [git worktree](https://code.claude.com/docs/en/worktrees),
a separate checkout on a new branch, so agents don't overwrite each
other's files. Open a second terminal, give it another name, and you have
two agents in parallel. The Claude Code desktop app has a worktree switch
that does the same.

**Good for:** two or three agents you keep an eye on.

**What's left to you:** every agent runs as you, on your computer, with
your files, your logins and your whole network. That's fine while you
watch. It's less fine when you've told them to stop asking for
permission and gone to lunch. When the laptop sleeps, they stop.

## 2. An app that manages the worktrees

Apps like [Conductor](/compare/conductor/), Claude Squad and
[Vibe Kanban](/compare/vibe-kanban/) handle the worktrees for you and
show every agent in one place, with diffs and a way to turn each branch
into a pull request. Some also offer cloud machines that keep running
when your laptop doesn't.

**Good for:** many agents on one machine, with less bookkeeping.

**What's left to you:** on your own computer, a worktree is a separate
folder, not a sandbox. The agents still run as you. The cloud options put
your code and the agents on the vendor's servers.

## 3. A sandbox for each agent, on computers you own

The third way gives each agent a machine of its own. You can build this
yourself with a container per agent, a firewall and no credentials
inside, or use an app that does it. [Tiny Systems](/) is one: each helper
runs Claude Code, Codex or Gemini CLI in its own container, with its own
kernel, on your Mac or a spare computer.

- **A mess stays in its box.** A bad `rm -rf` or a runaway install
  touches only that helper's workspace.
- **Only the sites you allow.** Anything else is refused and shown to
  you, with one click to allow it.
- **No logins inside.** No GitHub token, SSH key or cloud login. Finished
  work comes back as a branch you push yourself.
- **Keeps going overnight.** Add an always-on Mac mini or Linux box and
  helpers carry on while your laptop sleeps, then stop and ask instead of
  guessing. You can answer from your phone.

**Good for:** agents you want to leave alone for hours.

**What's left to you:** a sandbox can't stop a helper from spending your
plan, or from sending things to a site you allowed. The
[security page](/security/) lists what's closed and what isn't.

## Whichever you pick

- **One task per agent, one branch per task.** Merge them one at a time,
  so conflicts stay small.
- **Watch your plan.** Five agents can use a 5-hour limit in well under
  five hours. Tiny Systems shows how much is left beside each greenhouse,
  and can move to a second Claude account when one runs out.
- **Write the task down.** A sentence an agent can check itself against
  ("the checkout test passes ten runs in a row") beats a vague one.
- **Let them ask.** An agent that stops with a question costs you a
  minute. One that guesses can cost the afternoon.
