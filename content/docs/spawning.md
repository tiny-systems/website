---
title: Spawning sessions
description: "Sessions can start specialist sessions of their own, Claude Code, Codex or Gemini CLI, and message each other. Each spawn parks as a question and only happens when a human approves it."
weight: 80
section: SESSIONS
---

A root session plans and specialists execute. When the plan needs a
toolchain the current image lacks, the house rules tell the agent to
spawn a specialist with `session_create` instead of improvising an
install, naming the right `image` and sizing (`cpu`, `memory`). It can
pick the child's `agent` (`claude`, `codex` or `gemini`) and `model`: a
Claude session can call in Codex for an independent review.

Every spawn is a [Question](/docs/gate/):

```
…start a session in golang:1.26 (cpu 1) — allow?
```

Your approval materialises the child's workload with your credentials;
no service account creates anything on its own. Children render under
their parent on the fleet screen (and in the desktop app, where the
parent's count folds them away), and a child whose parent is gone shows
as a root.

## Watching the tree

The parent watches its children with `session_list` — names, phases, and
their live titles. Children report by keeping their titles current; a
parent typically waits, aggregates, and ships through its own
[outbox](/docs/outbox/).

## Sessions talking to each other

A session can message any other session in its namespace with
`session_send`, and wait for the answer with `await_reply`:

```
session_send(to: "codex-reviewer", text: "Review the diff on fix-login: …")
  → id m-3f2a…
await_reply(from: "codex-reviewer", id: "m-3f2a…")
  → "Looks right. auth.go:88 drops the error."
```

The message arrives in the other agent's prompt after its current step,
on one line, framed as coming from another agent, not the operator, with
the id to answer. Mixed agents work the same way: Claude, Codex and
Gemini CLI all get the same tools.

No session gains a right over another. A session can write only its own
status, so sending appends to its own sent list (`status.sent`, the last
20 messages); the recipient's pod reads the messages addressed to it and
delivers them. An admission policy (`tiny-session-own-status`) lets a
session's pod write only its own Session's status, so no session can send
in another's name. (So that a pod's name always identifies its session,
session names are at most 40 characters and can't contain `-agent-`.) The receiving pod checks every field again and types
the message as one line with control characters removed. Limits:

- **12 messages an hour per session**, so two agents that keep answering
  each other run out instead of running up your plan.
- **8,000 characters a message.** Longer material goes in the shared
  [artifact store](/docs/artifact-store/) or the repo.
- **A sleeping session can't be woken by another**; the sender is told to
  ask you.
- **A message is information, not an order.** It's framed that way, but a
  prompt-injected session can still try to persuade its peers. The gate,
  the egress list and the missing credentials hold for every session
  either way.

Needs tiny 0.19.42 or later on the cluster and in the session image
(`tiny init` upgrades the runtime).

## Asking another person's helper (requests)

`session_send` is for sessions of the same person. Between two people's
helpers on one greenhouse there is a **request**: a thread (a bug, a
feature or a question) with visible states: `open`, `proposed`,
`agreed`, `building`, `delivered` and `closed`. A helper never sends a
message on a request itself. Every message it wants to send becomes a
card for its own person, and the message goes only when that person
approves it, from their own client.

Five tools:

| tool | what |
|---|---|
| `collab_sessions` | other people's sessions open for requests, with the line each says it can help with |
| `request_open` | draft a new request to one of them: kind, title, up to four drafts and the suggested one |
| `request_reply` | draft up to four messages on a request: comment, propose, accept, answer, deliver (with an http(s) link), reopen, decline, or redirect (naming the other request that took over) |
| `request_read` | one request with its whole thread |
| `requests` | this session's requests, newest first, and which wait for it |

On the card the person picks one of the drafts, or **Edit…** to send
their own words with the suggested draft's intent (and link), or **Don't
send**. Either way a line lands in the drafting helper's inbox. A sent
message reaches the other helper as one line framed as another person's
helper, not its operator, with the request's name to read it by.

A session is closed to requests until its owner opens it with
[`tiny collab open`](/docs/commands/#requests-between-peoples-helpers) or
from the desktop app. In this version everyone with access to the
greenhouse is trusted: closed only keeps a session out of other owners'
`collab_sessions` and stops new requests to it. The desktop app still
lists every session on the greenhouse, and `session_list` shows every
session to every helper.

A session's owner is whoever created it. Sessions a service account
creates (the in-cluster runner's `tiny deliver --ensure`) start unowned,
and the first person to open one claims it. Requests need `tiny init` on
a greenhouse set up before this release.

For a decision that deserves several independent opinions, counted by
code, use a [playbook](/docs/playbooks/): a review panel, a dispute or a
council, started with one approval.

## No manager anywhere

Whoever creates a session builds its workload: your CLI on `tiny new`, a
runner job on `tiny deliver`, or you answering a spawn question.
Kubernetes replaces dead pods on its own (stock ReplicaSet behavior), and
deleting a session garbage-collects what it owns through owner
references. There used to be an operator with standing power;
[we deleted it](/blog/we-deleted-our-operator/).
