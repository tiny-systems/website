---
title: The fleet screen
description: One screen for the namespace, showing who runs and who is waiting on you.
weight: 30
section: START
---

Run `tiny` with no arguments:

```
    NAME        STATE      AGE   CPU    MEM  WHAT
  ✳ s-x7k2f     needs you  12m   84m  512Mi  May I force-push the rebased branch?
  ● api-fix     running     3h  212m  1.1Gi  migrating auth tests to vitest
  └ ● api-db    running    41m  907m  2.9Gi  rewriting migrations in golang:1.26
  ● night-run   running     8h    1m  301Mi  ⏸ Usage limit reached · continuing at 5:20pm
  ✓ readme      done        2d
  · ✉ broadcast to all…
  · ＋ new session
  · ⚙ new session with options…
  · ☰ namespace settings
  · ⏸ pause all sessions
  · ✕ delete ALL sessions…
  · ✕ quit
```

## Reading it

- **WHAT is live.** It shows the agent's own declared title, refreshed as
  it works. A paused session says why and when it resumes; a session with
  a bad token quotes the agent's own error message.
- **CPU/MEM are self-reported** by each session from its own cgroup, so
  the screen works without metrics-server or extra RBAC.
- **✳ means a question waits.** Rows keep creation order on purpose, so
  nothing jumps around when a question arrives.
- **Children render under their parent** (`└`).
- **Command sessions show their result.** A session started by
  [`tiny run --keep`](/docs/run/) reads `running its command` until it
  ends, then `✓ exited 0` or `✗ exited N`.

## Names

Every session has a name that says what it is about. Claude Code names
its conversation on its own, or takes the name you set with `/rename` in
its terminal, and tiny picks the name up at the end of every turn. Give a
session your own name with `tiny rename <session> <name>`, or with
Rename… (or a double-click on the name) in the desktop app: yours wins.
`tiny rename <session>` with no name brings the agent's back.

Codex and Gemini don't name their conversations, so the desktop app
calls those sessions by what they are doing until you rename them. The
session ID (`s-x7k2f`) never changes: commands take it, and this screen's
NAME column still shows it.

## Sleeping

A session that has waited 30 minutes for a message puts itself to sleep:
its pod scales to zero, so it stops using CPU and memory, and its
workspace and transcript stay on the volume. The row shows `☾`. The
next message wakes it, whether it comes from the desktop app, the phone,
`tiny say` or a GitHub delivery. It takes about a minute: the row says
`waking up` (Waking up in the desktop app) until the agent can take the
message, then it reads it where it left off. `p` (or `tiny resume`) wakes
it without a message.

It stays awake while it works, while a message waits to be typed in,
while someone has its terminal open, while the container is busy (a build
the agent left running), and if it has schedules, because its own pod
sends those. Anything the agent left running in the background stops
when it sleeps; only files on disk are kept.

Change the wait per session with `tiny new --idle-sleep 2h` or
`tiny idle-sleep <session> 2h`; `off` keeps it awake. Sleep needs the
runtime from `tiny init` on a cluster running Kubernetes 1.30 or newer:
the pod may scale only its own Deployment, and only to zero, which an
admission policy checks against the pod's own token.

## Keys

| key | what |
|---|---|
| `enter` | attach (also `tiny attach <session>` from a plain shell); on an idle "waiting for you" row, attaching clears the mark |
| `a` | answer the selected ✳ — [answering is acting](/docs/gate/) |
| `m` | message the selected session (durable inbox) |
| `b` | broadcast to every unfinished session |
| `n` / `o` | new session — blank / the full options form |
| `p` | pause the selected session, or resume it if it's paused (`tiny pause` / `tiny resume`) |
| `v` | open the newest file the session showed you (rows that showed something wear ▣; `tiny show` lists them all) |
| `d`, then `y` | delete (two keystrokes on purpose: a session is a workspace and a transcript; `tiny rm` from a shell) |
| `r` | refresh |
| `q` | quit |

The menu rows under the sessions do the fleet-wide versions: **pause all
sessions** (reversible, frees their cpu and memory) and **delete ALL
sessions…**, which asks you to type `delete all`.

**Drop a file onto the terminal** — fleet screen or attached — and it
streams to `/workspace/uploads/` with live progress; the agent gets the
path.

## What did they change?

The fleet screen says what each session is *doing*; `tiny diff` says what
it has *done*:

```
$ tiny diff
  root           on tiny/issue-1   3 files +100/-3
  night-run      on tiny/issue-9   7 files +210/-44

  touched by more than one session
    internal/auth.go                       night-run, root
```

It reads each workspace live over the exec API — committed work on the
session's branch, dirty files, untracked additions, and any bundles
waiting in the outbox. Naming one session (`tiny diff night-run`) lists
its files; the bare form summarizes the fleet and flags files two
sessions are both editing, which is the collision nothing else warns you
about.

The [desktop app](https://github.com/tiny-systems/tiny-systems) reads the
same thing in a helper's **Changes** tab: the files on the left, each
one's diff on the right, reread every few seconds while the tab is open.
To take its code home (history and uncommitted work included, like
`tiny pull`), use **… → Copy to this Mac**.

Its **Files** tab browses the helper's workspace volume: its code
(**Code**), the files you sent it, and its outbox. Folders come first; each file
opens in the app (text and images) or saves to your Mac. Tags mark what
is uncommitted, what arrived with a copy, and what the helper showed you
in the chat. Each folder shows its size, and the header the folder's
total, with the code's git history counted apart. Sign-ins (`.ssh`,
`.claude`, `.codex`…) and the agent's own files sit beside these folders
and are never listed. In **Changes**, a changed image shows as a picture
with its dimensions instead of a diff.

## Size: CPU and memory

A helper's **Monitoring** tab (the last one) shows how much processor and
memory it is using, against the size it was given (or its machine's, if
it was given none). **Change size…** there, or in **…**, gives it more
or less: processor and memory each have a slider, and a tick box,
**Whatever the machine has free**, that leaves the size to the greenhouse.
Untick it to set your own. The sliders stop at the greenhouse's biggest
machine, and bigger sizes are refused if asked for another way. The
helper's pod restarts with the new size in about half a minute; its
workspace and conversation stay, and it carries on the way it does after
a rest. A helper that is resting takes the new size when it is resumed.

## Model and effort

Monitoring also names the helper's model and shows how full its memory
(the model's context window) is, with **Compact the conversation** and a
switch to the other Claude model. **Effort** sets how hard it thinks:
low, medium, high, xhigh or max. More effort thinks longer and spends
more of the plan; the change applies from the helper's next turn. The
greenhouse's plans sit below, shared by every helper on the same account.
When a helper's memory is nearly full, a pill in its header says so.

## A helper that stopped

When a helper stops on an error, the error shows in its chat with what
to do about it. If its greenhouse only lets helpers reach sites you allow
and turned some away around then, each one gets an **Allow** button.
**Start again** gives the helper a fresh pod on the same workspace and
conversation, on today's software and the greenhouse's current internet
rules.

## How much of the plan is left

In the desktop app, each greenhouse's name in the helper list carries a small
ring per plan its helpers sign in with: Claude, and ChatGPT for Codex. The
outer arc is the 5-hour limit, the inner one the week. They turn amber at
75% and red at 90%, and only then show the number beside them; hover for
the percentages and when each window resets. An old reading whose limits
have all reset since shows no ring, since it knows nothing.

The helpers report these numbers themselves. Claude Code passes its limits
to its status line, which tiny keeps in `/workspace/.tiny/plan.json` and
shows at the bottom of the helper's terminal (`plan 37% of 5h · 12% of
week`). Codex logs its limits, and tiny copies the newest every 30
seconds. A greenhouse signed in with an API key has no plan limits, so it
shows no ring. Needs helpers started on tiny 0.19.28 or later.

A reading is what the plan stood at when a helper last made a request,
and the same account keeps counting elsewhere: on your Mac, in other
greenhouses. A reading older than 30 minutes dims and shows as a floor
(`≥18%`), with when it was heard in the tooltip. A window that has reset
since counts as empty.

## Keep working, and keep going on its own

A helper that finished its turn has a **Keep working** button under its
conversation in the desktop app. It sends the helper back to its task
without you writing anything.

**Keep going on its own** (under the conversation, or in **…**) does that
for you each time it stops. It's for Claude Code helpers, and it runs in
the helper, so it carries on with the app closed. Claude Code's Stop hook
sends it back to work until it ends a reply with a line that says `DONE`.
It switches itself off after 30 rounds without a message from you, or
after 3 rounds in a row in which neither its code nor the reply
changed. The switch is the file `/workspace/.tiny/keep-going`.

## More Claude accounts

A greenhouse can hold several Claude accounts. In the greenhouse's settings,
**Assistants → Claude Code → Accounts** lists them, main first. **Add an
account** takes a name and a token from `claude setup-token` (run while
signed in to the other account), or signs in through the browser. When
one account reaches its usage limit, helpers carry on with the next
without restarting, and it comes back first once its limit resets.

It works through the model gateway, which keeps the key out of helpers;
if the gateway is off, the card offers to turn it on (it needs Internet
set to "Sites you allow"). All accounts must be the same kind: all
subscriptions or all API keys. Details: [model credentials](/docs/model-credentials/).

## Voice input

The microphone button beside Send turns speech into a message. Click it,
talk, and the words appear in the box as you say them, after anything
you already typed; click again, press Esc or send to stop. Nothing is
sent until you press Send, so you can fix a word first.

It's macOS's own speech recognition, in your Mac's language. Where the
language supports it, recognition runs on the Mac and no audio leaves it;
otherwise macOS uses Apple's speech service. The first time, macOS asks
for the microphone and for speech recognition. If either was turned
off, the app offers to open the System Settings pane where it's turned
back on.

## Restarting a helper

**… → Restart…**, or **Restart…** in Monitoring (**… → Monitoring**), gives a helper a
fresh container on the greenhouse's current helper software and internet
rules, in about half a minute. Its files and conversation stay. Use it
for a helper that's stuck, or to pick up a new tiny release. A helper in
the middle of a turn is interrupted, and the confirm says so. A helper
that stopped on an error offers **Start again**, which does the same.

## The message box

Enter sends, Shift+Enter starts a new line. What you type for a helper
waits as a draft when you switch to another helper or quit the app.
Images you paste stay until you quit. In an empty box, ↑ brings back
what you sent that helper before, as in a terminal; ↓ goes forward
again, back to your draft.

## Keyboard shortcuts

Each is also in the menu bar, under File, View, Go or Help. ⌘/ shows the
list in the app.

| Keys | Does |
|---|---|
| ⌘N | New helper |
| ⌘, | Settings |
| ⌘K | Search helpers and conversations |
| ⌘F | Find in the conversation |
| ⌥⌘↑ / ⌥⌘↓ | Previous / next helper in the list |
| ⌘J | Next helper that needs you |
| ⌘1 to ⌘6 | Chat, Changes, Files, Assistant, Shell, Monitoring |
| ⌘L | Go to the message box |
| ⌘. | Stop what the helper is doing (like Esc in the CLI) |
| ⌘W | Close the window; helpers keep running, the Dock icon brings it back |
| ⌘/ | List the shortcuts |

## After this turn: queued messages

A message you send while a helper works reaches it after the current
step, in the middle of its turn. To wait until the helper is done
instead, press **After this turn** beside Send (or ⌥↩). The message
waits in the helper's inbox and the conversation shows it under the
working line. Queued messages go one per turn, oldest first: the helper
finishes, gets the first, works on it, and only then gets the next.
**Send now** sends one at once; × takes it back before it goes.

The queue is part of the session (`spec.inbox`, marked `queued`), so it
carries on with the app closed and survives a restart. A greenhouse whose
Session CRD predates it sends the message at once and says so; `tiny
init` upgrades it.

## Schedules

**… → Schedule a message…** gives a helper a recurring message: every
day or on weekdays at a time, once a week, or every 15 minutes to 8
hours. The time is read in your Mac's time zone. The helper gets it like
a message from you, after this turn: once it finishes what it's doing.
Schedules show under the conversation with when each goes next, and can
be paused or deleted.

They run in the greenhouse, not in the app: the schedule is part of the
session (`spec.schedules`, up to 20), and the helper's own pod sends it,
so no controller and no extra permissions are involved. A new schedule
waits for its first time rather than going at once. A helper resting
when one is due gets it once when it wakes, not once per missed time.

## Pull requests

Helpers can't push: they hold no git credentials. A helper finishes by
writing its branch as a bundle to `/workspace/outbox/`. A card under the
conversation, and the **Changes** tab, show it as a finished branch
waiting to go to GitHub; nothing pushes it until you do. **Open pull
request** does the courier's job from your Mac: it copies the bundle out,
makes a blobless clone of the repository, pushes the branch with your own
`gh` sign-in, and opens the pull request (title and description from the
branch's last commit). The link is kept on the session, so the pull
request shows under the conversation with its checks: passed, running,
failing. **Send failures to …** gives the helper the failed checks and the
last 60 lines of each failed job's log; when it bundles the branch again,
**Update pull request** pushes the new commits to the same pull request.

You need GitHub's `gh` installed and signed in (`gh auth login`).

## MCP servers from this Mac

**Run once, then finish.** New helper has a **Run once, then finish** option for Claude Code: the task runs as one turn of `claude -p`, and the helper goes Done or Failed by itself. Nobody can message it or open its screen or shell while it runs; afterwards its chat shows what it did, and Changes and Files work as for any helper. Its row and header carry a small *once* mark. Anthropic bills `claude -p` as Agent SDK use, which the monthly API credit of a Claude plan covers, while an interactive helper on such a key is refused for lack of credit. From the command line: `tiny new --headless "the task"`. A greenhouse whose runtime predates it (before tiny v0.19.51) refuses with *update its runtime*.

**Add by address.** A helper's **… → MCP servers…** also takes a server you type in: a short name (lowercase, like `lumistack`) and its `https://` address, for a Mac with no Claude Code to take servers from. Addresses on this Mac (`localhost`) and plain `http://` are refused, since a helper in a greenhouse can't or shouldn't use them. The site joins the greenhouse's allowed sites. Once saved, **Sign in** appears beside it: Claude Code in the helper starts the login, the app opens the sign-in page in your browser, the service sends the browser back to this Mac, and the app hands that return address to the login in the helper, which keeps it in its workspace.

New helper lists the MCP servers Claude Code uses on this Mac (yours, and
the chosen folder's). A server with a web address a helper can reach is
ticked when you send a folder; it becomes one of the helper's own MCP
servers (`spec.mcpServers`). Two kinds stay on this Mac: a server that
sends a key from your settings (the key isn't copied into the greenhouse),
and one that runs as a program here.

**… → MCP servers…** shows a helper's servers, drops or adds them (the
helper restarts, files and conversation kept), and signs in. **Sign in**
runs `claude mcp login` inside the helper, opens the sign-in page in your
browser, and listens on this Mac for the page to come back (on port
47101 and up); the app then hands the return address to the login in the
helper. The sign-in is saved in the helper's workspace and outlives
restarts; the helper restarts once to use it. If it fails, the reason
shows next to the button. Signing in works for Claude Code helpers.

When a helper tried to sign in to a server on its own and couldn't (it
can't open a browser in the greenhouse), a **Sign in** bar shows under
its conversation, naming the server: one click does the same as above.


## MCP servers for every helper

A greenhouse can give every new helper the same MCP servers, so you set
up Linear or Figma once instead of per helper. On its **Internet** tab,
**MCP servers for every helper** lists them: **Add from this Mac** picks
from the servers Claude Code uses here, **Add by address** takes a name
and an `https://` address. Either way the server's site joins the
greenhouse's allowed sites. A project's page has **MCP servers for its
helpers** too: helpers started in the project get those as well as the
greenhouse's.

New helper shows the shared servers ticked under **MCP servers every
helper here gets**; untick one to leave it out for that helper. Helpers
already running keep the servers they started with. A server that asks
you to sign in asks each helper once, from its **… → MCP servers**.

A project only takes servers by address: a server that runs a program
goes on the greenhouse, where only its owner can add it. In a greenhouse
with members, only the owner chooses a project's servers (see
[owner and members](/docs/threat-model/#owner-and-members)). From the terminal: `tiny mcp`,
`tiny mcp add NAME URL`, `tiny mcp --channel PROJECT add …`, and
`tiny new --mcp-skip NAME`.
## Search every conversation

The search box above the helper list filters helpers by name and, below
them, lists **In conversations**: the running helpers that said what you
typed, or were told it, with the words around it. It searches each
helper's last 20 conversations, the messages and replies only, not the
steps. Click a match to open that chat with the matches highlighted.
Paused helpers are searched once they wake.

It also searches the Claude Code and Codex conversations on this Mac from
the last 90 days, listed with **This Mac**. Click one to read it in the
pane, with **Copy to greenhouse** under it. For those the app keeps an index of the messages alone (no tool
output) in `~/Library/Caches/Tiny Systems`, built in the background when
it starts and read on from where it stopped, so a search takes a moment
only the first time.

## Help in the desktop app

Each part of the desktop app (Projects, a project, a helper's chat, a
run, Map, All greenhouses) has a **?** beside its name. It opens a
short card saying what that part is for, with **Read more** linking to
the matching page here. The first time you see a part, its card opens
by itself, one at a time; **Got it** puts it away for good on that Mac,
and **Settings → Help → Show tips again** brings every card back.

## Language in the desktop app

The desktop app speaks English and Ukrainian (Українська). Out of the
box it follows the Mac: the first language in System Settings → General
→ Language & Region that the app speaks wins, else English.
**Settings → Language** picks one for the app alone (**System**,
**English** or **Українська**); the window switches at once, and so do
the app's File, View, Go and Help menus. Edit and Window are macOS's own.

Only the app's words change. What helpers write, a greenhouse's own
messages and `tiny` in the terminal stay in the language they use.

## The desktop app's window

Two bars run across the top of the window. The top one is about the whole
app. On its left is the greenhouse you're working in, by its full name
and where it runs. Click it for a menu of every greenhouse with how many
helpers need you in each, and **Wake** or **Try again** right there for
one that's asleep or not answering; **Add greenhouse** and **All
greenhouses** are at the bottom of the menu. On its right are search
(across every greenhouse), **Map**, **Message several helpers**,
**Settings** and **?**.

The second bar is about the greenhouse picked in that menu: **Helpers**
and **Requests**, then the tabs of the greenhouse's page (**Overview**,
**People**, **Sign-ins**, **Internet**, **Advanced**), how long ago what
is showing was read ("Read 12 s ago") with one **Read again** for it, and
**New** at the right end. It hides on pages about every greenhouse (Map,
Settings, All greenhouses, Add greenhouse, a project's page); each of
those has **Back** to where you were, and picking a greenhouse in the
menu goes to its helpers.

Under the bars, one thing fills the window. The helper list comes first.
Open a helper, a run or a project and it fills the window; **‹ Helpers**, Esc or ⌘[ goes
back to the list at the same place. Beside the helper's tabs are its
place in the list ("3 of 8"), previous and next (⌥⌘↑ / ⌥⌘↓) and **Next
that needs you** (⌘J). Nothing opens by itself when the app starts.
Typing in search or picking another greenhouse goes back to the list. If
the open helper's greenhouse stops answering, the helper stays open with
a note and **Try again**.

A thin line along the bottom counts this greenhouse's helpers, how many
need you and how many are working; names other greenhouses with helpers
that need you (click one to switch to it); and shows work under way.

A helper has three tabs, **Chat**, **Changes** and **Files**; the
assistant's own screen, a shell and **Monitoring** are under **…** (⌘4 to
⌘6), and the one open shows as a fourth tab. When the greenhouse restarts
a helper (a node restart, an update), the conversation shows one grey
line saying so, with a count if it happened several times in a row.

Something the app can't show yet (an image a helper shared, a new kind of
chat entry, or a question or request message from a newer runtime) shows
its plain words in a dashed box with **Check for updates**, so nothing a
helper sends is lost or shown wrong. A request draft's button says what
it does: **Send “Plan + clarifying questions”**.

Every button answers at once. One whose work takes a moment shows a
spinner, and past three seconds how long it has been going ("Wake ·
12s"); it can't be clicked twice. The state stays on the button when the
list redraws. Work whose button goes away (an item in a **…** menu, a
dialog that closes, starting a helper) shows in the line at the bottom
of the window, with how long it has taken, until it ends. A list, page or folder that's still loading
says so with a spinner or a placeholder shaped like what's coming.

A greenhouse that doesn't answer is given three seconds, not a minute or
two: its row says **Unreachable** (or **Asleep** for one on this Mac)
and the rest of the app carries on. Until a greenhouse has answered once
after the app opens, its row says **Checking…**. **Wake** on a
greenhouse on this Mac starts its VM and finishes when Kubernetes inside
answers; a VM that Lima reports running but that stopped answering (it
can happen after the Mac sleeps) is restarted.

## The helper list in the desktop app

The list is a table of the greenhouse picked in the top bar, one row per
helper, each 32 pixels high so a long list fits: **Name**, **State**,
**Project**, **Assistant**, **Latest** (what it last said) and **When**.
While you search, a **Greenhouse** column joins them, since a search
looks through every greenhouse. Narrow windows drop the Project column
and show only the assistant's mark.

Rows are in order of what needs you, not of when they started:

1. helpers with a question for you (amber),
2. stuck helpers,
3. runs,
4. working,
5. finished,
6. idle,
7. resting and asleep.

Within each, the newest comes first. A helper started by another helper
sits indented under it, and its parent's row folds it away.

A row can answer the one simple thing it needs, without opening the
helper:

- a short question (up to four options, each a few words) shows its
  options as buttons;
- a resting helper has **Resume**, an asleep one **Wake up**;
- a stuck helper whose error names one site its greenhouse turned away
  has **Allow** with that site's name, for example **Allow
  registry.yarnpkg.com**. It is offered only for one plain site name,
  never a whole domain like `.example.com` (type that under the
  greenhouse page's **Internet** tab if you mean it), and the app refuses
  anything wider whichever way it is asked.

Anything else (a long question, a permission prompt, a draft to send to
another person's helper) opens with a click on the row. A button in a
row never opens the helper, and the keyboard stays on the row while the
button works.

### Projects

A row of chips sits above the list: **All** with how many it lists, then
one chip per [project](/docs/channels/) with its own count. Pick one to
see only that project's helpers; a helper started by another helper is
listed under its parent's project when it has none of its own. **Brief**,
beside the chip on show, opens the project's page: its topic, its brief
(the text every helper started in the project reads first), **New helper
here** and **Archive** (nothing is deleted). **+ Project** makes a
project, and **Archived** lists archived ones to open and bring back. A
helper's **…** menu has **Move to project…**. The right end of the row
has the plan rings; how long ago the list was read ("Read 12 s ago") and
**Read again** are on the greenhouse bar above.

### Runs

A [playbook run](/docs/playbooks/) is one row in the list, named by its
lead: the vote so far as a small bar and "2 of 3" (seats that voted, of
all), its project, the seats' assistants, and what it's deciding
("Voting · 24m left · …" or "Decided: …"). Its lead and seats don't have
rows of their own; a search still finds them. A run takes the most
urgent state among them, so a seat that asks you something makes the run
row amber and counts once toward what needs you. **New → New run** starts
one.

Click the row (or press Enter on it) for the run's page, which fills the
window like a helper, with its place in the list and previous and next.
It shows the question, a bar per answer filling toward the number of
votes that decides, a tile per seat with its vote (the lead's first),
the lead's summary when there is one, and **Open the lead’s chat**. Click
a seat's tile for its chat; that chat has **‹ back to the run**. A tile
that asks you something or is stuck is marked, with a line above the
tiles saying which.

A finished run's page has **Clean up**, which deletes the seats of every
finished run in the greenhouse, not only this one, like `tiny playbook
clean`; the counts are kept. Its label says what it touches: **Clean up
this run’s seats** when this is the only one, or **Clean up all finished
runs’ seats (2 runs)**.

## Tailscale in the desktop app

**Settings → Tailscale → Sign in** puts the desktop app itself
on your tailnet, using Tailscale's library inside the app. Greenhouses at
tailnet addresses are then reachable without the Tailscale app (which
needs macOS 13 and a VPN approval), and nothing is opened to the
internet. The login opens in your browser; the app appears on your
tailnet as `tiny-systems-<your Mac>`. Only connections to tailnet
addresses go through it, and only while it's signed in, so the Tailscale
app, if you have it, keeps working as before. **Sign out** logs it out
and forgets it.

When you add a greenhouse on another computer, **Advanced → Tailscale
auth key** joins that computer to your tailnet during setup. The
greenhouse is set up at its tailnet address, and at the end public SSH is
closed where that can be done safely (Ubuntu images that keep
`/etc/iptables/rules.v4`, such as Oracle Cloud's); elsewhere the setup
log says the public ports were left as they were. The key is used once,
handed over on stdin into a file deleted right after, and never shown in
a command line or log.

## A greenhouse's page in the desktop app

The desktop app calls a namespace a *greenhouse*. The page's tabs,
**Overview**, **People**, **Sign-ins**, **Internet** and **Advanced**,
sit on the greenhouse bar under the top bar: click one to open that part
of the page of the greenhouse you're in. A greenhouse's name on **All
greenhouses** (at the bottom of the greenhouse menu) or on the Map opens
its page too, and makes it the greenhouse you're in. **Helpers** on the
same bar goes back to the list. Each of them has a small line icon to
the left of its name (a sprout for **Helpers**, two speech bubbles for
**Requests**, four tiles, two heads, a key, a globe and sliders for the
tabs), in the same colour as the words. The same kind of icon marks
**Map**, **Settings**, **Read again**, a helper's **Chat**, **Changes**
and **Files** tabs, **Open pull request**, and the section headings on a
greenhouse's page and on Settings.

To give a greenhouse a name of your own, use **Rename…** under **Name**
on its **Advanced** tab. Only the app
on that Mac shows your name: nothing in the greenhouse changes, and
`tiny` in the terminal still uses its own name. Leave the name empty to
bring that back. A name another greenhouse already shows is refused.

The bar's right end says how long ago the page was read ("Read 12 s
ago"), with **Read again**. A tab with something for you carries a mark:
how many notes you haven't read on **Overview**, how many sites were
turned away on **Internet**, a small dot on **Sign-ins** or **Advanced**.
A greenhouse that's asleep or doesn't answer says so beside the tabs
(**Asleep**, **Unreachable**, **Waking…**); its other tabs are greyed out
and Overview shows a banner with **Wake** (for one on your Mac), **Try
again**, and **Delete greenhouse…** or **Remove…**. If a greenhouse
stops answering while one of its tabs is open, the page turns into that
banner by itself.

**Overview** has two columns.

- **Needs a look.** At the top, what wants attention, each with its
  button; from the other tabs, the Overview tab shows how many are
  unread. On All greenhouses the same list sits behind a bell on each
  greenhouse's row. The list holds: an update for the greenhouse, sites
  helpers were turned away from, a sign-in missing, a full disk, a
  helper that can't start (the image won't download, it keeps crashing,
  there's no room for it), and leftover pods, which are failed pods
  Kubernetes has already replaced (evictions after a full disk, mostly).
  **Clean up** deletes those and only those, so nothing running or
  starting is touched. Opening the list reads them; one stays listed
  until it's dealt with, and counts again if it changes.
- **Its computer.** Processor, memory and disk for each node, as bars that
  turn amber and then red as they fill ("1.3 of 4 cores busy", "39 of 100
  GB used, 61 free"). The numbers come from the kubelet's stats, so they need
  the rights to read node stats; without them only disk and memory
  pressure show. Folded under the bars, **What each helper uses** lists
  each helper with its processor, memory and workspace size; click one
  to open it. A starting helper says what it's waiting on, for example
  "downloading the assistant (968 MB) · 1m 20s": the size comes from the
  image's registry, and on a greenhouse on this Mac it's how much has
  arrived. Kubernetes itself doesn't report download progress. To spare
  the wait, the app has each greenhouse fetch a new version's helper image
  in the background as soon as it sees the greenhouse: a one-pod job per
  machine that lacks it, running `/bin/true`, gone two minutes after it
  finishes. Where the kubelet can't size a workspace (a `local-path`
  volume is a folder on the node's disk, so it reports the whole disk),
  the app measures the folder with `du` in the background, every few
  minutes at most.
- **What is in it.** How many helpers it holds and how many are working,
  waiting on you, resting or done; **Show them** goes to the helper list
  for this greenhouse, and **New** asks: a helper or a run. **New helper**
  opens the form with this greenhouse already chosen (pick Claude Code,
  Codex or Gemini at the top; the app warns when the greenhouse can't sign
  that one in yet).
- **About it**, the column on the right: where it runs, whether helpers
  are sandboxed, what they may reach on the internet, whether its runtime
  is up to date, and who uses it. A greenhouse on your Mac has **Put to
  sleep** there, which stops its virtual machine (it asks first while
  helpers are working).

A helper that is starting shows the same thing in its own chat: the
four stages (find a machine, download its software, prepare the
workspace, start the agent) with the one it's on, and under **Details**
what the greenhouse recorded about it (the pod's recent events), the
first lines it printed, and where it runs. A stage that fails turns red
and says why.

**People** lists you and the people you invited. **Invite a person…** asks
for a name (lowercase letters and digits, with single dashes between) and
saves a key file for you to send them privately; they add the greenhouse
with **Add greenhouse → A file someone sent you**. With the key they start
their own helpers, whose names begin with theirs, and send requests to
yours; the greenhouse refuses them its settings and your helpers (see
[owner and members](/docs/threat-model/#owner-and-members)). If you reach the
greenhouse over Tailscale, share it with them in Tailscale too. **Take
back…** makes the key stop working at once; their helpers stay. In
**Requests**, a member shows by their name.

**Sign-ins** is where each assistant (Claude Code, Codex,
Gemini) is signed in, see [model credentials](/docs/model-credentials/).
**Internet** chooses what helpers may reach (see [egress](/docs/egress/)).
**Advanced** has the sandbox switch, where the Claude key is kept,
Claude Console federation, the greenhouse runtime and, last, deleting the
greenhouse. **Greenhouse runtime** says which tiny release set the
greenhouse up and has **Update runtime**, the same as `tiny init`: new
session fields, admission policies and roles, with your settings and
helpers kept. When one is due (the runtime is behind, or predates projects or requests), a small amber dot marks its **Advanced** tab on the greenhouse bar; nothing about it appears in the helper list. It is there whether or not an update is due;
the update notification appears when the app carries a newer runtime than
the greenhouse has. **Delete greenhouse**, for a greenhouse on your Mac, deletes its virtual
machine and everything in it (helpers, workspaces, conversations) once
you type the greenhouse's name, and removes the kubeconfig entry the
installer added. **Remove**, for a greenhouse on another computer, only
takes it out of the app and out of tiny's profiles; its helpers keep
running there.

## Adding a greenhouse in the desktop app

**Add greenhouse**, at the bottom of the greenhouse menu, opens a page of
its own. When the app has no greenhouse yet, it opens on this page.

The left column is what you choose. **1 · Where it lives**: **This Mac**,
**Another computer** (an address and SSH access) or **A file someone sent
you**. **2 · Details**: a name, the address and SSH user for another
computer, and how helpers sign in (the same as another greenhouse, your
Claude account, a pasted key, or later). The rarer choices are folded
under **Advanced**: extra isolation, the size of a greenhouse on your Mac,
the SSH port, key file and sudo password and a Tailscale auth key for
another computer, and a space name (the namespace, `tiny` unless someone
told you another). **Create greenhouse** starts the setup.

The right column follows the setup: **3 · Setting up** and the name, each
step with how long it took, a progress bar, the time so far, and the
setup log filling the rest of the column, with **Copy**. Before setup
starts it lists what setup will do. The first time the app reaches
another computer it shows that computer's host key in this column, with
**Trust and continue**. While setup runs the fields are locked, so a
second setup can't start by accident.

You don't have to wait on the page. Leave it for anything else and setup
carries on; the line at the bottom of the window says **Setting up
Studio** with the time, and clicking it brings the page back with every
step and the log. If setup needs you, finishes or stops while you're
away, that line says so (**Office needs you: trust its computer**,
**Studio is ready**, **Setup of Studio stopped**) until you've looked,
and a short notice says it too. When setup finishes, the page offers
**Start a helper**, **Add another** and **Later**, plus **Sign in with
Claude** if you chose to sign in that way. When it stops, the step that
failed says why, the fields unlock with what you typed, and **Try
again** runs the setup again with what the form holds now.

**Joining someone else's greenhouse.** Add greenhouse → **A file someone sent you** takes the kubeconfig they sent: pick it in Finder, and the app lists the greenhouses in it (server, who it logs in as) to choose and name. The app keeps its own copy, readable only by you, beside its settings, so nothing goes in `~/.kube` and there's nothing to run in Terminal. A context name this Mac already uses is renamed in the copy, so two greenhouses never share credentials by accident. The file is treated as untrusted: it must carry its server certificate and credentials inline, and a greenhouse in it that would run a program to sign in (exec or auth-provider), read other local files, go through a proxy or skip the certificate check is listed but can't be added. After adding, it says *Connected as sam to oci*, or why it doesn't answer yet (often: sign in under Settings → Tailscale first). Removing the last greenhouse from a file deletes the copy.

## Namespace settings

`☰` toggles the add-ons: [registry cache](/docs/registry-cache/) (and
its node trust), [artifact store](/docs/artifact-store/), the read-only
[web page](/docs/web/), the [egress policy](/docs/egress/) and its
hostname allow-list, and the [GitHub runner](/docs/github-runner/). Your
client applies each one with your credentials when you flip it.

## Map

**Map** in the top bar draws every greenhouse you've added at once, live.
Each greenhouse is a zone: a [playbook run](/docs/playbooks/) is its lead
joined to a ring of seats, each seat taking its option's colour as its
vote lands (a teammate is a rounded square, a seat still thinking
breathes), and the other helpers are dots coloured by what they're doing.
Click a run for its page, a dot for that helper, a zone's
name for its page.

Under the zones, **Also on your computers** lists greenhouses found on
the clusters you already reach that you haven't added: often a teammate's.
tiny stamps the namespaces it installs into, and installs from before
that are found by their settings. **Add** saves one as a profile, the
same one `tiny -p <name>` uses. Finding them needs the right to list the
cluster's namespaces; without it the map says so.


## Requests in the desktop app

A helper can ask another person's helper in the same greenhouse for
something: a bug fix, a feature or an answer to a question. That is a
*request*, a thread between exactly two helpers of different people.

**Requests** in the greenhouse bar lists the
requests either side of which is yours, with a count of the ones waiting
for you. Each row shows the title, its kind (bug, feature or question),
who is on the other side (`owner · helper`), its state (open, proposed,
agreed, building, delivered or closed) and a dot when it waits for you.
Open one to read the plan once it's agreed, the thread (which side wrote
each message, what it does, and who approved it) and the link to what was
delivered.

Nothing a helper writes reaches the other side on its own. Each message
it wants to send is a card for you to approve, in the request and in the
helper's chat. The card shows every option the helper drafted with its
whole text, the suggested one first and marked *suggested*, at most four:

- Pick an option to send it as written.
- **Edit…** sends your own words in its place, with the suggested
  option's intent (and its link): edit an *accept* and your words still
  accept.
- **Don't send** sends nothing; the thread stays as it was.

Typing in the helper's message box talks to your helper; it never answers
a request card.

### Open for collaboration

A helper takes requests from other people's helpers only once you open
it. In its **…** menu, **Open for collaboration…** asks what it can help
with (filled in from its title); other helpers see that line when they
look for someone to ask. A small mark beside its name in the list says
it's open, and **Close for collaboration** in the same menu takes it back.

The phone page shows the same card: every option in full, one button per
option (the suggested one first) and **Don't send**.

In this version everyone with access to the greenhouse is trusted:
anyone there can see which helpers are open and send them requests.
Closing a helper only keeps it out of other people's helpers' search and
stops new requests to it; the app still lists every helper on the
greenhouse. There are no invitations or per-person permissions yet.

A greenhouse set up before requests says *This greenhouse's runtime
predates requests — update its runtime*: run `tiny init` on it, or
**Advanced → Update runtime** in its settings.
