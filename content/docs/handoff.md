---
title: Handoff
description: "Copy a session mid-conversation, with its files, dirty changes and transcript: from your laptop to a greenhouse, between greenhouses, and back."
weight: 25
section: START
---

The train problem, properly: you're an hour into a local Claude Code
session, it's mid-refactor, and you have to leave. Starting a *fresh*
cluster session loses the conversation. So don't:

```
# stop the local claude first (ctrl+c) — two copies of one transcript
# tell two different stories
tiny handoff
```

Run from the project directory. In the
[desktop app](https://github.com/tiny-systems/tiny-systems), New helper →
**Continue from this Mac** lists your Claude Code and Codex conversations
from the last month, one per folder and assistant, each shown by its last
few lines (your prompts and the assistant's replies, not its tool calls)
with the assistant's mark. Click one to read it in the pane first: the latest part of the
conversation that would be copied, read-only, refreshed every few seconds
while it's still open on the Mac. **Copy to greenhouse** under it opens New helper with the folder chosen, the same
assistant picked and **Continue its conversation** ticked. Nothing on
the Mac changes: it's a copy. A Codex
conversation's recorded folder is rewritten to the helper's, so `codex
resume --last` there finds it. (Or New helper → **Folder on this Mac** and pick
it yourself.) Either way it ships three things into a new session:

1. **The working tree**, exactly as it sits — uncommitted changes and
   `.git` included. No push, no stash, no credentials involved: the tree
   streams over the Kubernetes exec API into `/workspace/repo`.
2. **The transcript** — the local Claude Code session file for this
   directory, placed where the cluster session's `claude --continue` will
   find it.
3. **A nudge.** The session was created waiting; once the files land, its
   agent starts on the resume path, reopens your conversation, and keeps
   working. In our test its first act was `git status && git diff` to
   orient itself, which is exactly what you'd do.

When the files land, a card above the new helper's conversation says
what arrived: how many files and how big, the top of the project, the
branch and uncommitted changes, and whether the conversation came. Each
helper also wears a small mark for its assistant (Claude Code, Codex or
Gemini CLI).

Then close the laptop. `tiny` shows it working; `tiny attach <name>`
drops you back into the same conversation from any machine.

## Honest notes

- Stop the local claude before handing off. The command warns if the
  transcript was written seconds ago, but it can't see your terminal.
- `tiny handoff` moves Claude Code only; the desktop app also moves Codex.
  Gemini conversations can't move yet: the folder goes, the helper
  starts a fresh conversation.
- The tree ships whole, with no `.gitignore` filter and no exclude list.
  A 10GB repo ships 10GB, and `node_modules`, build output and any
  `.env` travel with it — tidy the directory before handing off a
  monorepo with models in it.
- The return leg is [`tiny pull`](/docs/commands/): it brings the
  workspace back to a new local directory, and refuses to write into one
  that already has files in it. The session's `.git` stays behind; the
  history is rebuilt locally from a bundle.
- **Between greenhouses.** In the app, a helper's **…** menu → **Copy to
  another greenhouse** starts a helper there with the same assistant, model
  and size, and streams the whole workspace into it: project with `.git`
  and uncommitted changes, conversation, outbox. It goes helper to helper
  through the app, never onto the Mac's disk, and it continues the
  conversation. The source greenhouse's sign-ins, repo deploy key (`~/.ssh`)
  and any tool logins stay behind, and the receiving side skips them too;
  the new helper uses its own greenhouse's. The card above its conversation
  lists what arrived. The original is paused, not removed: remove it
  once the new one is working.
- **Back to this Mac.** **…** → **Copy to this Mac** pulls the project
  into a new folder (as `tiny pull` does, history rebuilt from a bundle)
  and puts the Claude Code or Codex conversation where this Mac's
  assistant looks for that folder, then pauses the helper. A window
  lists what arrived and offers the command that carries on (`claude --continue` or `codex
  resume --last` in that folder) for pasting into Terminal. The
  permissions the helper had in its sandbox (Claude Code's bypass, Codex's
  never-ask and full access) are recorded in the conversation; they are
  reset to the asking defaults before it lands on the Mac.
- No local conversation to carry? [`tiny new --dir .`](/docs/first-session/)
  ships just the folder — same transfer, no transcript.
