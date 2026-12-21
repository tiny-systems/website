---
title: Playbooks
description: "Several assistants, and teammates if you like, answer one question or review one pull request independently; tiny counts the votes by quorum. Review panels, disputes and councils, run in your own cluster."
weight: 85
section: SESSIONS
---

A playbook is a saved way for several helpers to decide one thing
together. Say "run review-panel on PR #212" and four assistants (Claude
Opus, Codex, Gemini and Claude Sonnet) each review the change on their
own, a teammate can take a fifth seat, and the decision is the option
with enough votes. Code counts the votes, not a model.

Everything runs in your cluster, which is your team's shared
greenhouse. Nothing passes through a server of ours.

```
$ tiny playbook run review-panel tiny-systems/tiny#212
  Run review-panel on PR tiny-systems/tiny#212: 4 agents (Claude Opus, Codex,
  Gemini, Claude Sonnet) and 1 teammate seat, up to 150 minutes, 5 GiB of memory.
  start it? [y/N] y
  ✓ run s-k2x9p started

$ tiny playbook status
  s-k2x9p review-panel
    voted          Claude Opus      approve (confidence 85, 2 findings)
    voted          Codex            approve (confidence 70, 0 findings)
    voted          Gemini           reject (confidence 60, 3 findings)
    voted          Claude Sonnet    approve (confidence 80, 1 findings)
    pending        teammate
  votes map[approve:3 reject:1] · quorum 3 · decided: approve
```

A helper can start one too: its `playbook_run` tool parks a single
approval card with the same summary.

## From the app

Every **New** button in the desktop app (in the top bar, on a
greenhouse's page) offers **New helper** or **New run**. New run opens a
window that lists the playbooks the greenhouse can run (the built-ins and
its own), with how many assistants and teammates each seats, its quorum
and its time limit. A playbook the greenhouse can't run yet is greyed out
and says in a few words what it needs ("Needs Codex sign-in"). Above the
list, each missing step is said once ("Sign in to Codex", "Let Gemini
reach the sites it needs"), with a button to the tab of the greenhouse's
page that takes it, so you see it before you pick. Type the question or
the pull request, optionally change the seats, the quorum and who the
teammate seats are for, and press **Check**: that is the same check
`tiny playbook run` makes, plus, for a pull request, a lookup with this
Mac's git access, so a private repo you can't reach or a wrong number is
refused here rather than after Start. Nothing starts until you press
**Start run**. The window then closes, and the run is a row in the
helper list.

A run is one row, not one per assistant: the run's title, its vote so
far ("2 of 3") with a bar per option, its status (voting and the time
left, decided, or no decision), what it is deciding and its project. Its
lead and seats have no rows of their own; the run takes the most urgent
state among them, so a seat that asks you something makes the row amber
and a stuck seat makes it say so. A run waiting only on a teammate's seat
says "waiting on a teammate", in grey: that seat is theirs to answer, so
the run doesn't count as needing you.

Click the row and the run's page fills the window: the question or pull
request, a bar per option filling toward the quorum line, how many seats
have voted, and a line saying what needs a look (a seat that asks you, a
stuck one, or a teammate's seat still to answer). Below that is a tile
per seat, the lead's first: coloured by its vote (or pending, abstained,
not reached), marked when it asks you or is stuck. Click a tile for that
seat's chat, which has **‹ back to the run**; a teammate's tile isn't a
chat. Then the lead's summary once there is one, and **Open the lead’s
chat**. When a run decides, the app notifies you.

A finished run's page has **Clean up**, like `tiny playbook clean`: it
deletes the seats of every finished run in the greenhouse, not only this
one, and keeps the counts. Its label says which: "Clean up this run’s
seats" when it is the only one, otherwise "Clean up all finished runs’
seats" with how many runs. There is no button to stop a run that is
still voting.

A teammate seat shows up as a question, but only for the people it names:
the app hides a question addressed to someone else (the greenhouse would
refuse their answer anyway), and records once that you were shown it, so
the run can tell "not reached" from "left unanswered".

## The library

| Playbook | What it does |
|---|---|
| `review-panel` | Four assistants and one teammate seat review a pull request; 3 votes decide. One rebuttal round when the votes split. |
| `dispute` | One assistant argues for, one against, a third judges; the judge's vote decides. |
| `council` | Three members on different assistants answer a question; the majority decides. |

`tiny playbook list` shows them, plus your team's own.

## Your team's playbooks

Keep them in a ConfigMap named `tiny-playbooks` in the namespace, one key
per playbook. Everyone with access to the namespace sees the same set,
and a team playbook with a built-in name replaces it there. Helpers
can't read ConfigMaps, so only your clients ever read playbooks.

```yaml
name: review-panel
title: Review panel
description: Independent reviews of a pull request, decided by quorum.
input: pr                      # pr | text | repo
lead:
  agent: claude
seats:
  - role: reviewer
    count: 4
    pick: [claude:opus, codex, gemini, claude:sonnet]   # one per seat, cycling
  - role: reviewer
    human: true                # a teammate's seat
    count: 1
    deadline: 2h               # unanswered by then: abstains
    for: [group:reviewers]     # who may take it (optional)
steps:
  - independent                # every seat answers without seeing the others
  - rebuttal: if-split         # one round of objections when votes split
verdict:
  options: [approve, reject]
  findings: true               # file, line, problem
decide:
  quorum: 3
ending: advice                 # advice | comment | act
budget:
  max_minutes: 150
  seat_memory: 1Gi
---
Instructions for reviewers and the lead, in plain words.
```

A teammate's `deadline` can't be longer than `max_minutes`. A run has
at most 12 seats.

## Starting a run

`tiny playbook run <playbook> <input>` takes `--seats`, `--quorum` and
`--for` to change the playbook's numbers for one run. Before anything
starts, tiny checks:

- the greenhouse has the memory: the lead and every agent seat take
  `seat_memory` (a teammate who can't see the cluster's nodes gets
  "memory not checked" on the summary instead);
- every assistant's hosts are on the [allow-list](/docs/egress/) (a run
  never widens it);
- a Codex seat has a sign-in or an OpenAI key, and a Gemini seat has a
  key (in the greenhouse or its gateway). Claude isn't checked, since it
  may sign in through the gateway or federation instead of a stored
  token; the lead is Claude, so a missing Claude login shows at once.

For a pull request, your client fetches it with your own git access and
ships the code into each seat, so private repositories work and no
helper holds a GitHub token. Seats review `git diff origin/<base>...HEAD`
on a `tiny-pr-<number>` branch.

## How a decision is made

- The decision is the option with the most votes, if it has at least
  `quorum` votes. A seat's `weight` counts as that many votes.
- Anything else, including a tie, is **no decision**: you see the tally
  and every seat's findings, and the lead summarises without picking a
  side.
- A seat votes once per round: it can revise only after the lead sent it
  the other side's points (at most three rounds).
- A vote outside the options, or cast after the run's time is up, counts
  for nothing. One person votes once per run, however many teammate
  seats there are.
- The lead can't add seats. If it wants more opinions it asks with
  `playbook_add_seats`, which is a new approval card.

## Teammate seats

A teammate seat is a [question](/docs/gate/) addressed to the people in
its `for` list (usernames or `group:<name>`), or to anyone with access
when the list is empty. Your client shows and notifies only the
questions meant for you, and the cluster refuses an answer from anyone
not listed. Every answer is signed with the answering user's own name.

At the deadline an unanswered seat counts as an abstention. The run
shows **not reached** when no listed person's client ever showed the
question, and **abstained** when someone saw it and left it.

## What seats may do

Seats read and report. Nothing a seat changes leaves its workspace:
`tiny pull` and the outbox refuse a seat. Seats can't start sessions or
runs, and they can message only their run's lead. Inside a run, the
lead may send each agent seat one message per round plus one, and each
seat may write to its lead three times; those messages don't count
against the hourly limit.

## Endings and cleanup

- `advice`: the outcome appears in the lead's conversation and in
  `tiny playbook status`.
- `comment`: the lead proposes a PR comment; posting it is an approval
  card, carried out with your GitHub CLI. The comment you approve is
  the one the lead recorded when it finished; it can't change it after,
  and it's posted only if the lead's decision matches the votes, with
  the tally appended.
- `act`: the lead makes the fixes in its own workspace, and you send the
  branch the usual way.

When the run ends, or its time is up, each seat stops itself, even if
the lead is asleep or deleted. `tiny playbook clean` deletes finished
runs' seats and teammate questions; the lead stays, and keeps the final
count, so `tiny playbook status` still shows it.

## What you can rely on, and what you can't

- **The numbers you see are counted by your client** from each seat's
  own vote. The lead's summary is its words; a lead that misreports
  can't change the tally.
- **A seat can write only its own vote**, enforced by the cluster.
- **What an approval card will do is computed by your client** from the
  action, shown as "allowing it will" by `tiny questions`, because the
  card's text is written by an agent.
- **Known limit:** a compromised seat can read other seats' votes during
  the independent step, because sessions can read each other's status.
- **Known limit:** an answer's time is written by the answering client,
  so a listed teammate could backdate a late vote.
- **Known limit:** a seat names the round of its own verdict, so a
  compromised seat can revise its vote up to three times without the
  lead opening a rebuttal. Seats stop when the run ends, and a cleaned
  run's kept result never changes.

Needs tiny 0.19.44 or later on the cluster and in the session image
(`tiny init` upgrades the runtime). Upgrade everyone's app and CLI with
the cluster: from 0.19.44 every answer must be signed with the
answerer's own name, and older clients' answers are refused.
