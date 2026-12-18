---
title: Projects
description: "Group helpers into projects: each project has a brief every helper started in it reads first. A greenhouse holds its projects, so every teammate and client sees the same ones. The command line calls them channels."
weight: 84
section: SESSIONS
---

A project is a group of helpers around one piece of work. Each project
has a **brief**: what it's for, the code it works on, the conventions
("Go generator; never commit .hugo_build.lock"). A helper started in a
project reads the brief before its task, so you stop re-explaining the
work to every new helper. A helper's own code (its repository or folder)
is called its **code**; "project" only ever means the group.

Each helper is in at most one project. The desktop app says **project**;
the command line and the greenhouse itself still say **channel**, and the
brief is the channel's **topic** there.

## In the desktop app

A row of chips above the helper list picks what it shows: **All**, then
one chip per project with how many helpers it lists. A helper with no
project of its own that another helper started is listed under its
parent's project. **Brief**, beside the chip on show, opens the
project's page: a one-line **Topic**, the **Brief**, **New helper here**
and **Archive** (it hides the project; nothing is deleted). A helper
reads the brief once, when it starts, so helpers already in the project
keep the one they read. **+ Project** makes a project (a name of
lowercase letters, digits and dashes; the topic and brief go on its
page), and **Archived** lists archived projects to open and bring back.
A helper's **…** menu has **Move to project…**; moving changes only its
label, so its work keeps running. See [the helper
list](/docs/fleet-screen/#projects).

## From the command line

```sh
tiny channel new website --title Website --topic "tinysystems.io, a Go generator. Never commit .hugo_build.lock."
tiny new --channel website "Fix the layout shift on the home page"
tiny channel move s-abc12 website     # or - to make it a direct helper
tiny channel archive website          # hides it; nothing is deleted
```

## How it's stored

A channel is a `Channel` object in the greenhouse's namespace, written by
people with their own access; a helper's home channel is the
`tinysystems.io/channel` label on its Session. Nothing new runs in the
cluster, and everyone with access to the greenhouse sees the same
channels. A runtime from before channels says "update the runtime" until
you run `tiny init` (or **Update runtime** on the greenhouse page's
**Advanced** tab in the app).

## Coming next

Helpers posting to the project and to their own threads (others get a
one-line headline and read a thread only when they need it), playbook
runs as temporary sub-projects that report back, teammates in projects,
and a Slack bridge.
