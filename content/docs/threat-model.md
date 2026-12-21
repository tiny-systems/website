---
title: Threat model
seotitle: "Threat model: coding agents with no credentials"
description: "What a prompt-injected coding agent can and cannot do inside a tiny session, the credentials it never holds, and the holes we haven't closed."
weight: 130
section: SECURITY
---

tiny runs an LLM agent with its own permission prompts disabled, inside
your cluster. That sentence should worry you; this page is what we do
about it, and what we don't.

## Assumptions

We assume the agent can be prompt-injected — by a repo it cloned, an
issue it was fed, or a dependency README — and will then try to do
whatever the injected text says. The design question is what such an
agent *can* do, not whether it might try.

## What a session pod holds

- The agent credential (Claude or OpenAI token) — needed to run at all,
  unless the namespace keeps it out. For Claude,
  [`tiny gateway on`](/docs/model-credentials/) leaves a placeholder in
  the pod and the real credential in the egress proxy, and
  [federation](/docs/model-credentials/#federation) stores none: the pod
  holds an identity token that lasts an hour at most.
- Its own workspace volume.
- A localhost MCP sidecar whose Kubernetes permissions are: create
  Question objects, read Sessions and pods in the namespace, update its
  own Session's status. "Own" is enforced by an admission policy since
  0.19.42; before that the Role let a session update any Session's status
  in its namespace (titles and display fields, nothing that acts). The
  ServiceAccount cannot read secrets or
  ConfigMaps (so it cannot widen its own egress allow-list), and cannot
  exec, delete, or create anything else.
- A restricted container: runtime seccomp profile, every capability
  dropped, no privilege escalation, non-root. `--unconfined` lifts the
  first two for rootless buildah, per session, and nothing else.
- A [command session](/docs/agents/#command-sessions-no-agent-at-all),
  which is what [`tiny run`](/docs/run/) starts, holds less still: no
  model credential, no deploy key, no service-account token and no
  sidecar, only the command and its image.

## Owner and members

A greenhouse has one owner, the person who ran `tiny init`, and any number
of members, each with a key made by `tiny member add <name>`. The cluster
itself enforces what a member's key can do, so it holds whatever program
uses the file, not just tiny.

A member can start and work with her own helpers, answer her own cards,
send requests and read the rest of the greenhouse. She cannot change the
greenhouse's settings, read stored keys, make keys, or touch another
person's helpers. Her helpers' pods can't mount secrets, run privileged or
carry a cluster token. `tiny member rm <name>` stops her key within about
10 to 15 seconds; her helpers stay.

Projects ([channels](/docs/channels/)) are shared to use, but only the
owner can change them. A member can start a project with its brief and put
her helpers in any project. Every new helper in a project reads its brief
first, the owner's helpers too, so only the owner can change a brief (the
topic, and the title it names the project by), archive a project or delete
one. That includes projects she started.

The limits:

- **Everyone with a key can still read.** The app lists every session, and
  a member with kubectl can read them all.
- **Her helpers spend your model account.** They use the owner's model
  credential, so keep the [gateway or federation](/docs/model-credentials/)
  on. A member's helper doesn't start without one.
- **Tailscale access is separate.** tiny doesn't decide who is on your
  tailnet. Someone who can reach the cluster but has no key can do nothing;
  someone with the owner's key can do everything.
- **Helpers made before this release** keep their older, wider permissions
  until they next wake or restart.
- **Cards that can't be verified don't run actions.** If the helper behind
  a card is gone, or the card isn't for the person holding the key, it
  shows without buttons.
- **No Codex helpers for members, and no shells on GKE Sandbox.** The
  cluster refuses both.

## What a session pod does not hold

- Git credentials. Cloning uses a deploy key that is mounted read-only
  when you configured one; pushing does not happen from the pod at all.
  Work leaves as [git bundles](/docs/outbox/) that a separate,
  short-lived CI job pushes after rebasing.
- GitHub API tokens. PRs and comments are made by the courier job with
  a token that expires when the job ends.
- Cluster credentials. Spawning a session, enabling an add-on — every
  such action parks as a [Question](/docs/gate/) and runs with the
  credentials of the human who answers, or not at all.

## Known holes, honestly

- **The agent credential is in the pod.** An injected agent could burn
  your Claude/OpenAI quota, or send the token to any host the
  [egress policy](/docs/egress/) lets it reach. Scope it: use a
  dedicated account, and switch on the hostname allow-list so "any
  host" becomes a short list.
- **HTTPS out is open until you narrow it.** The default policy closes
  the metadata endpoint, private address space and every port but 80
  and 443, but a `NetworkPolicy` matches addresses, and the agent must
  reach its model API. The allow-list closes this, and DNS with it, by
  making the proxy the session's only resolver. Allow-listing
  `github.com` still means an agent can write to a gist.
- **The agent's own tool calls are not intercepted.** It runs with
  `bypassPermissions`; asking is cooperative. The boundary is the pod,
  the missing keys, the restricted container and the policy — not the
  gate.
- **`kubectl exec` into the pod is your cluster's RBAC, not ours.**
  Anyone who can exec into pods in the namespace can read the workspace.
- **Playbook seats can peek.** A compromised seat can read the other
  seats' votes during a [playbook](/docs/playbooks/) run's independent
  step; the tally itself is counted by your client from each seat's own
  vote, so it can't be forged.
- **The gate is only as careful as its humans.** Approving a spawn you
  didn't read is still an approval, audited under your name.
- **The house rules are conventions.** The model usually follows
  "ask before anything hard to undo"; the guarantees come from the
  missing credentials, not from the model's manners.

## The exec surface

The courier lists and downloads bundles over the Kubernetes exec API.
That call is argv-only, and bundle names must match
`^[A-Za-z0-9][A-Za-z0-9._-]*\.bundle$` — agent-written text never
reaches a shell.

Found something we missed? Open an issue; that's what the repo is for.
