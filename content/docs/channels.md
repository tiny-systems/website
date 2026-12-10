---
title: Channels
description: "Group helpers into channels, Slack-style: each channel has a topic every helper in it starts from. A greenhouse is the workspace; channels live in it, so every teammate and client sees the same ones."
weight: 84
section: SESSIONS
---

A greenhouse works like a Slack workspace, and a channel is a group of
helpers around one project. Each channel has a **topic**: what it's for,
the repo, the conventions ("Go generator; never commit
.hugo_build.lock"). A helper started in a channel reads the topic before
its task, so you stop re-explaining the project to every new helper.

Each helper has one home channel. A helper without one is a **direct**
helper, which is how every helper worked before channels.

## In the desktop app

The top of the list picks the greenhouse you're working in (or This
Mac). Under it, **Channels** lists the greenhouse's channels with how
many helpers each has, and **Direct** lists helpers with no channel.
Open a channel to edit its topic, start a helper in it (**New helper
here**), or archive it. A helper's menu has **Move to channel…**; moving
changes only its label, so its pod keeps running. Adding, connecting and
updating greenhouses is under **Settings → Greenhouses**.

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
you run `tiny init` (or **Settings → Greenhouses → Update runtime** in
the app).

## Coming next

Helpers posting to the channel and to their own threads (others get a
one-line headline and read a thread only when they need it), playbook
runs as temporary sub-channels that report back, teammates in channels,
and a Slack bridge.
