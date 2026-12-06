---
title: "Tiny Systems vs Crystal"
seotitle: "Crystal alternative: run Claude Code and Codex in parallel, each sandboxed"
description: "Crystal was deprecated in February 2026. Tiny Systems runs Claude Code, Codex and Gemini CLI side by side, each in its own sandbox, free and open source."
weight: 40
updated: "2026-12-06"
---

[Crystal](https://github.com/stravu/crystal) was a desktop app for running
Claude Code and Codex sessions in parallel, each in its own git worktree,
"for safer parallel AI coding sessions". It was MIT licensed.

Its README now says Crystal "has been deprecated and replaced by
Nimbalyst", as of February 2026. You can keep using it, but its makers
recommend moving to [Nimbalyst](https://nimbalyst.com/).

If you're choosing what to move to, here is how Tiny Systems differs.

## Side by side

| | Crystal | Tiny Systems |
|---|---|---|
| status | deprecated since February 2026 | actively developed |
| separation between sessions | a git worktree per session, on your computer | its own container per helper, with its own kernel (gVisor) unless you turn that off |
| what an agent can reach | not described | only the sites you allow |
| logins inside | the agents use the logins on your computer | no GitHub token, SSH key or cloud login inside a helper |
| keeps working with the laptop closed | not described | on any always-on computer you add |
| agents | Claude Code, Codex | Claude Code, Codex, Gemini CLI |
| phone | not described | phone page for answers and approvals, end-to-end encrypted |
| licence | MIT | MIT |

## Where Tiny Systems fits

- **Same idea, with a sandbox.** A worktree keeps branches apart, but the
  agent still runs as you on your computer. A Tiny Systems helper runs in
  its own box, so a bad command stays in that box. See the
  [security page](/security/).
- **Helpers that keep going.** Add a spare Mac mini or Linux box and
  helpers carry on while your laptop sleeps.
- **Still open source.** Free and MIT licensed, like Crystal was.

If you want Crystal's makers' own successor, Nimbalyst is the one they
point to; we haven't compared it here.

Sources: Crystal's [README](https://github.com/stravu/crystal), checked
on the date above. If something has changed, tell us on
[GitHub](https://github.com/tiny-systems/tiny-systems/issues).
