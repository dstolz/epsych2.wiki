# Subjects and Projects

The lab's animals, the studies they belong to, and what each one last ran, kept in one file instead of in the operator's head. This page is for the person at the rig putting animals into today's session; the data model and the API behind it are in [[Subject-Roster-Internals]].

![The Subjects & Projects window: a project selected with its members listed, the stale-protocol banner open above the table, and two subjects checked ready to commit](images/SubjectManager.png)

*The roster file's full path across the top, with **Change...** beside it. A project is selected on the left, with the read-only **info card** beneath it naming everything that project will apply — investigator, IACUC protocol, default protocol, data path, behavior GUI. Three of its four animals are a version behind the protocol on disk (the banner and the orange **Version** cells) and two rows are checked, which enables **Add Checked to Session**. `M004` has never been committed, so it reads `not recorded`; every row's **Settings** reads `template`, meaning none has diverged from the project's session defaults.*

## Table of contents

- [The idea](#the-idea)
- [Opening the window](#opening-the-window)
- [The first time: choosing where the roster lives](#the-first-time-choosing-where-the-roster-lives)
- [Putting animals in a session](#putting-animals-in-a-session)
- [Which protocol an animal gets](#which-protocol-an-animal-gets)
- [Protocol versions](#protocol-versions)
- [What a project carries](#what-a-project-carries)
  - [Why these are on the project and not on the rig](#why-these-are-on-the-project-and-not-on-the-rig)
  - [Nothing on that tab opens blank](#nothing-on-that-tab-opens-blank)
  - [The behavior GUI belongs to the project](#the-behavior-gui-belongs-to-the-project)
  - [What a trial record holds](#what-a-trial-record-holds)
  - [Copying a project](#copying-a-project)
  - [Links](#links)
  - [Archiving a project](#archiving-a-project)
- [Settings for one animal](#settings-for-one-animal)
  - [Parameter defaults for one animal](#parameter-defaults-for-one-animal)
  - [Webcam recording](#webcam-recording)
- [A subject's data files](#a-subjects-data-files)
- [The lab database (optional)](#the-lab-database-optional)
- [Retiring, removing, deleting](#retiring-removing-deleting)
- [Finding an animal](#finding-an-animal)
- [Names cannot be changed once data exists](#names-cannot-be-changed-once-data-exists)
- [One roster, several rigs](#one-roster-several-rigs)
- [Custom add-subject dialogs still work](#custom-add-subject-dialogs-still-work)
- [Scripting it](#scripting-it)
- [See also](#see-also)

## The idea

A session needs three things per animal: a name, a box, and a protocol file. Before the roster, you supplied all three every morning — one modal dialog per animal, then a file browser for its `.eprot`, with nothing remembered in between.

The roster remembers instead. It holds:

- **Subjects** — name, species, sex, weight, notes.
- **Projects** — a study: its default protocol, its data path, its behavior GUI, and its bookkeeping.
- **Memberships** — which subject is in which project, and *what protocol it last ran there, at which version*.

Membership is many-to-many on purpose: one animal can run in two studies at once, be finished in one and active in the other, and use a different protocol in each. That is why the manager shows a project list beside a subject table rather than a tree — a two-project animal would otherwise appear twice, with ambiguous checkbox state.

## Opening the window

```matlab
epsych.RunExpt          % then the Subjects toolbar button, or Ctrl+B
gui.SubjectManager      % standalone, with no session open
```

The window opens in every session state, including during a run — an animal's notes stay readable mid-session. It is the *commit* into the session that refuses while an experiment is running.

Under the toolbar, one line shows the **full path** of the roster file in effect, with a **Change...** button beside it. Two rigs can be pointed at different rosters and everything below acts on this one, so where the records live is a question the window answers before it is asked — worth a glance whenever two rigs disagree about what exists. The button is deliberately redundant with the toolbar tool and **File → Open Roster File...** / **New Roster File...**: those are where the action belongs, this is where you look when the path is not the one you expected.

The line turns amber and appends a reason when something is wrong:

| Marker | Meaning |
|---|---|
| `(read-only)` | The file cannot be written — unparseable, or written by a newer build |
| `(folder not found)` | The path is **stale**: the folder it names is gone. A share that moved, a drive not mounted, a folder deleted |

> ⚠️ **`(folder not found)` is not an empty roster.** A moved share or an unmounted drive shows the same empty table a brand-new roster does. Check the path in the header before concluding the lab's animals are gone — the window refuses to write until it is fixed, precisely so a dead folder is not silently re-created and saved into.

That second one matters more than it looks. A stale path is otherwise indistinguishable from a fresh empty roster — same empty table, same silence — which is how a rig can appear to have lost every animal when nothing has been lost at all. The window refuses to write until the path is fixed, and asks for a new one at the first action that would save something. Naming a file inside a folder that *does* exist stays silent: that is the normal way to start a roster.

The toolbar itself carries sixteen tools in five groups, left to right in the order the work happens:

| Group | Tools |
|---|---|
| Roster | Refresh · Roster File... (asks whether to open an existing file or create a new one) · Export CSV... |
| Project | New · Copy · Edit · Delete |
| Subject | New · Edit · Delete from Roster |
| Membership | Add to Project · Remove from Project · Retire/Restore |
| Session | Set Protocol for Checked... · [Parameter Defaults...](#parameter-defaults-for-one-animal) · **Add Checked to Session** |

Everything is also a menu item, and the common actions are buttons beside the widget they act on. Two icons are worth learning, since a toolbar has no labels: *Remove from Project* is an arrow leaving a folder, *Delete from Roster* a red cross on a subject — the reversible action and the irreversible one deliberately do not look alike. *Retire* shows an arrow going down into a box and swaps to a green arrow coming back out once every checked row is already retired.

## The first time: choosing where the roster lives

**EPsych keeps no default location for the roster, and there is no fallback.** On a rig that has never been pointed at one, the window opens *unbound*: the header reads `Roster: (no file chosen)`, an explanation of the choice sits where the table would be, and every action is switched off **except New Project and New Subject**. Clicking one of those two is how you are asked.

That prompt has exactly two exits — choose a file (**Open Existing...** for a roster that already exists, **Create New...** to start one), or close the window. Opening and creating are separate choices: opening used to go through a Save dialog, so Windows asked "already exists — replace it?" when you only meant to open the lab's roster. **Create New** never replaces an existing file; if the name you pick is taken, it offers to open that file instead or to choose another name. Cancelling the file browser asks again, and nothing offers to carry on without one, because that would mean filling in an animal with nowhere to save it. Browsing is never interrupted: a roster is only demanded by an action that writes. The same prompt fires for a stale path, for the reason above.

You can also name the file ahead of time, from **File → Open Roster File...** / **New Roster File...** (the same pair is on the session window's **Subjects** menu), the **Change...** button in the header, or the Paths tab of **Customize**. The file need not exist yet — naming a new shared roster before there is anything to put in it is the normal way to start one.

> 🔑 **There is no default roster location and no fallback.** Until someone names a file, the rig has no roster: the window opens unbound, and only **New Project** and **New Subject** are live — clicking one is what triggers the prompt. Browsing never prompts, and "carry on without one" is never offered.

Why you are asked rather than given a default: the only copy of a lab's animal records should not sit somewhere nobody chose, cannot find, and would not think to back up. Whether that is one shared file on a network drive or a private file per workstation is a decision only the lab can make, and it is worth making once, deliberately.

The path is checked when you choose it, not at the first save, so an unusable one is reported while the file dialog is still in mind: a relative path is stored absolute, a missing parent folder is created, a path naming a *folder* is refused (a save onto a directory would otherwise succeed by putting the file inside it), and a name with no extension gains `.esub`. Clearing the setting leaves the rig with **no** roster.

## Putting animals in a session

1. Pick a project on the left.
2. Tick the animals running today.
3. Press **Add Checked to Session**.

Each ticked animal gets the lowest free box and the protocol it last ran, and the settings its membership carries — behavior GUI, saving function, data path, recording roots — are applied to the session, so a four-box session is two clicks rather than four dialogs and four file browsers. Type a number in the **Box** column to override an assignment; leave it blank for "the lowest free one".

**What you tick becomes the session's whole subject list.** Anyone already in the session window's table is removed as the batch lands, because ticking here is the answer to "who is running today" and an animal left over from the last commit would sit in a box dispatching trials. Re-ticking an animal that is already in the session is normal rather than a duplicate: it keeps its place, and its box if you left the Box cell alone. The names that were displaced are listed in the commit report.

The batch is validated before the session is touched at all, because a half-populated session is worse than none:

| What happens | When |
|---|---|
| **The whole batch aborts**, nothing is committed | a named protocol is missing or fails to load; more than 16 boxes would be needed; a session is running; no session window is open; the ticked animals' memberships disagree about a session setting |
| **That row is skipped**, the rest go in | its typed box is taken, or no protocol can be resolved for it at all |

The distinction is intent: an animal with *no* protocol simply is not ready, while a protocol that was named and cannot be loaded means your intent cannot be honoured.

That last abort follows from a session having one saving function and one behavior GUI: two animals whose memberships answer either of those differently cannot run together, so the batch is refused with the field named and who carries which value. The **Settings** column shows the divergence before you click — `template` for a row still on its project's defaults, `edited` for one that has diverged — and the two fixes it names are **Subject → Session Settings...** for the one animal and **Project → Re-apply Project Template to Checked** for the rest.

> 🔑 **Committing is all-or-nothing on the failures that matter.** A missing or unloadable protocol, more than 16 boxes, or a running session aborts the whole batch and touches the session not at all — a half-populated session is worse than none. Rows that are merely not ready are skipped individually, and the window stays open so you can read why.

On a clean commit the window closes and the session window comes forward — the next stop is the session, not this table. It stays open whenever there is something to read: a partial commit (so the skipped animals and their reasons are still on screen), or a batch that was refused or aborted, so you can fix the problem without reopening it.

`‹All Projects›` at the top of the project list is not a project — it shows every animal regardless of membership, and it is how you find one whose project you have forgotten.

## Which protocol an animal gets

Most specific wins:

```
what it last ran in this project  →  the project's default protocol  →  nothing (you browse)
```

> 🔑 **What the animal last ran beats the project default.** The remembered protocol is written back after every successful commit, so tomorrow proposes what actually ran, not what was configured once. Change it with **Set Protocol for This Row...** (the exception) or **Set Protocol for Checked Rows...** (the whole project).

The first is written back after every successful commit, so the next session proposes what actually ran rather than what was configured once. To change it, right-click: **Set Protocol for This Row...** for the exception, **Set Protocol for Checked Rows...** for the common case of one protocol across the whole project.

Protocol is read-only in the grid itself, and that is a limitation rather than a choice: a table's column format is per column, not per row, so a dropdown there would offer every row the same list and could not show each animal its own remembered file.

## Protocol versions

A protocol gets edited between sessions and nobody notices. `Save` in the Protocol Designer overwrites the `.eprot` in place, and the animals that were on last week's version go on running with nothing saying so. A *subject* carries no version of its own, so the roster is the only thing in EPsych that can tell — it recorded the version each animal last ran.

The **Version** column shows the version each subject is **on**, not the newest one available, so a row is a statement about that animal rather than about the file:

| Cell | Meaning |
|---|---|
| `v7.260814` | The recorded version, and the file still holds it |
| `v7.260814` in **bold orange** | The file has been saved since — this subject is behind |
| `v4.260801 (held)` | Behind the file **on purpose**: a revert is holding this animal on that version. Not flagged, because there is nothing to put right |
| `not recorded`, greyed | Never committed to a session, so there is nothing to compare |
| `(missing)`, bold orange | The `.eprot` is gone |

A retired member is outside the version workflow entirely: its Version cell is greyed rather than flagged, and it is skipped by every update, the banner, and the tooltip. A finished animal's recorded protocol is the record of what it ran, and no session will follow to make a newer version true.

When anything is behind, a banner opens above the table naming the count, with **Update All to Latest** beside it, and the table's tooltip names the subjects and both versions. It announces itself because a stale protocol is exactly what nobody thinks to go looking for; it collapses to nothing the moment there is nothing to say.

The **Protocol** menu (and the right-click menu, for one row) does the rest: **Check Protocol Versions** for a full report, **Open in Protocol Designer** for the selected row's file, **Update Checked to Latest Version**, **Update All in Project to Latest Version**, **Switch Checked to Project Default Protocol**, and **Revert Protocol Version...**. "All in Project" deliberately covers rows hidden by the filter — an "all" that quietly meant "all visible" would leave stragglers behind exactly when you believed otherwise. It does *not* cover retired members, for the reason above.

Updating changes no protocol *content*, and none is needed: a session loads the `.eprot` when the animal is committed, so the newest saved version runs either way. What it records is the version each animal is now expected to be on, which is what clears the warning and makes the *next* unexpected edit visible.

### Reverting an animal to an earlier protocol

**Protocol → Revert Protocol Version...** lists what the roster recorded for that animal and puts it back. Reverting is itself undoable: the protocol you leave goes onto the history in place of the one restored, so running it twice returns you where you started. **Show Changes...** in the dialog compares what the animal runs now against the entry it would go back to, so the decision is made on what actually differs rather than on two version strings.

Where the old version can still be *found* decides what a revert can give back:

| Situation | What you get |
|---|---|
| The entry names a different `.eprot` that still holds its version | Exact. Re-pointing is enough. |
| The file was saved over, but that version is in the file's [[embedded archive\|Designing-Protocols]] | Exact, two ways — see below. |
| The file predates version archiving, or is gone | Pointer and version only; the dialog says the content is not recoverable. |

For the middle case the dialog asks you to choose, because the two answers affect different people:

- **Hold this animal back** (the default). Nothing on disk changes. This subject alone is *pinned* to the old version, and its sessions load it out of the file's archive; everyone else on the shared file goes on getting what the file holds. The row then reads `vN (held)` and is not flagged as behind.
- **Rewrite the file.** The `.eprot` itself is rewound to that version, so **every** animal on it gets the restored content. The dialog names the other memberships recorded on that file at a different version before you opt in. The replaced content is archived, so this is undoable too.

A hold ends the moment anything else is recorded — updating the protocol, changing the protocol file, or a script pointing the animal elsewhere. And a hold whose version has since gone from the archive **aborts the commit** rather than quietly running the file's current content.

> 🔑 **The roster is the only thing that can notice a protocol edited between sessions.** Because it records the version each animal last ran, the **Version** column, the banner, and **Update All** exist at all. Updating records the version — it changes no protocol content, since a session loads whatever the `.eprot` currently holds, unless a hold says otherwise.

## What a project carries

**Project → Edit Project...** has two tabs: what the study *is*, and what it *does to a session*.

**Project** holds the identity:

| Field | What it does |
|---|---|
| Name, Notes | |
| **Investigator**, **IACUC Protocol** | Recorded, never enforced — the two facts a lab is asked for about a study and has nowhere else to keep beside the animals |
| **Links** | The study's addresses: notebook, sheet, NAS folder |
| **Archived** | Hides the project from the list without touching anything |

**Session Defaults** holds what the study does to a session:

| Field | What it does |
|---|---|
| **Default Protocol** | The fallback for a member with nothing remembered |
| **Data Save Path** | The root this study's data is written under, `<path>\<subject>\` |
| **Saving Function** | Called after Stop or an error, `SavingFcn(RUNTIME)` |
| **Behavior GUI** | The behavior GUI this paradigm runs — see below |
| **Timer Period** | The trial loop's callback period, 0.001–1 s |
| **Video Recording Path** | Root for webcam recordings; falls back to the data path |
| **Intan Recording Path** | Root for Intan RHX recordings; **no spaces**, since RHX commands cannot express them |
| **Intan Settings File** | RHX `.xml` loaded when the Intan interface connects. **No spaces.** A protocol naming its own wins over this |
| **Trial Record** (two checkboxes) | What each trial's saved record holds of buffers and stimuli — see [below](#what-a-trial-record-holds) |

Whatever is set shows in the read-only summary under the project list, so you can see what a commit will apply without opening the dialog.

That tab is a **template** rather than a live setting. Each field is stamped onto a subject's *membership* the moment it joins the project, and it is the membership — not the project — that is read when the animal is committed, which is why picking a subject picks everything needed to run it. Editing the template afterwards therefore reaches nobody on its own: **Project → Re-apply Project Template to Checked** is the deliberate push onto existing members, and **Subject → Session Settings...** is how one animal diverges from it.

The trial loop's four PsychTimer callbacks — `TimerStartFcn`, `TimerRunTimeFcn`, `TimerStopFcn`, `TimerErrorFcn` — ride the membership with everything above and are still applied to the session when a subject is committed, but **neither dialog offers them**. They name the trial loop itself, which is part of a paradigm's code rather than something an operator chooses, so a project or membership written here leaves all four empty and the session runs the built-in `ep_TimerFcn_*` loop. A lab running its own loop sets them on the roster record from a script (see [[Subject-Roster-Internals]]); the summary card then reads `custom timer functions`, which is the only place a hand-set loop shows.

### Why these are on the project and not on the rig

Each of these is a decision a *paradigm* makes, and a paradigm is what a project is. Put them on the rig instead and a workstation alternating between two studies has to be re-pointed by hand between sessions — and when nobody does, it quietly runs the second study with the first one's saving function, timer period, and recording roots. The session follows the animals it is running.

**Customize** keeps what genuinely describes the machine: the error log path and viewer, the roster file, the add-subject dialog, the [subject registry](#the-lab-database-optional) if the lab has one, and the rig's own default data path.

Two rules hold across every field on the tab. **Empty means inherit** — a project that does not name something leaves the session's own value alone. And **nothing is written back to the rig's preferences**: the next session without a project gets the machine's own values back.

> 🔑 **Two rules govern every Session Defaults field: empty means inherit, and nothing is written back to the rig.** The settings ride the committed animals into the session and leave the workstation's own preferences untouched — so the session follows the animals it is running, and the next session without them gets the machine's values back.

### Nothing on that tab opens blank

Every session default arrives already filled in — from the value you last used in this dialog, else from this machine's own preference — so a project created here is never partly empty. Those recents are stored per field on *your* workstation rather than in the roster, so two rigs sharing one file still propose their own drives, and they are recorded only when you accept the dialog: a cancelled or refused one must not seed the next project with a typo.

**OK refuses a blank Data Save Path, Saving Function, Video Recording Path, or Intan Recording Path.** Leaving one empty would silently inherit whatever the previous study left on the rig, which is the exact ambiguity moving these here was meant to remove. Two fields may stay empty on purpose: **Default Protocol**, because a study usually exists before its protocol does, and **Intan Settings File**, because there is no sensible default to propose.

The two **Trial Record** checkboxes are the exception to all of this: they open on the project's stated value or the built-in default, never on your last choice — see [What a trial record holds](#what-a-trial-record-holds).

The Intan paths are refused if they contain spaces, and the saving function is tinted pale red if it does not resolve on the path or does not take `(RUNTIME)` and return nothing.

### The behavior GUI belongs to the project

A behavior GUI is part of a paradigm, for the same reasons as everything else on that tab.

| Choice | What the session gets |
|---|---|
| `(session default)` | Untouched — whatever the session already has. The default for a new project |
| `(none)` | No behavior GUI at all. The session still runs; you just get no live performance window |
| a function or class name | That one, launched at run start |

The dropdown is editable, and its list comes from the behavior GUIs other projects **in this roster** already use, plus `ep_GenericGUI` — not from a per-rig list of recent functions. So a rig that has never run a paradigm still proposes its GUI, and the dialog works with no session open. A name that does not resolve on the path is tinted but still accepted, because a lab may add its GUI to the path later.

Only one behavior GUI runs per session, so committing two projects into one session leaves the last one's GUI in place. See [[Building-a-Behavior-GUI]] for writing one.

### What a trial record holds

Two checkboxes at the foot of the Session Defaults tab decide what each trial's saved record holds of the two kinds of value that are big:

| Checkbox | Default | Ticked | Cleared |
|---|---|---|---|
| **Record buffer parameters in every trial** | ticked | Every visible `Buffer` / `Coefficient Buffer` parameter is read off the device in full at the end of each trial and saved in `Data(k).<Name>`. The next trial waits for that read — about 200 ms and 8 MB per trial for a 1,000,000-sample buffer on an RZ6 | Buffers are not read at trial end and are not in the data. A buffer plot still shows them live, but not when the session is reviewed later |
| **Record a stimulus as its settings, not the stimulus object** | clear | Each trial saves a struct of the stimulus's settings *as they were for that trial* — about 10 KB per trial for a tone. `Data(k).<Name>.Frequency` reads the same either way | The live stimulus object is saved: the **same** object in every trial, so the data shows the stimulus as it was when the session ended, and about 1 MB per trial in the recovery journal for a 1 s stimulus |

The defaults are what every session recorded before the checkboxes existed. Unlike every other field on the tab they are **not** pre-filled from the last project you made, because what a data file contains should not arrive pre-chosen. Things worth knowing:

- To leave **one** buffer out rather than all of them, hide that parameter in the protocol: an invisible parameter is never read into the record.
- Neither checkbox changes what the device plays — only what is read back and saved.
- A stimulus recorded as settings can be rebuilt with `stimgen.StimType.fromStruct(Data(k).<Name>)`, but a stimulus with random content (a noise) comes back as a *new* draw. Neither form keeps each trial's noise samples.
- Which setting a file was saved under is recorded in it (`Info.RecordBuffers`, `Info.RecordStimulusSettings`), and a project that turns either away from the default says so on its info card.

Hover either checkbox for the same account in brief. Why these exist, and what they cost at the trial boundary, is in [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md#what-a-trial-record-holds).

### Copying a project

**Copy...** (beside New and Edit, also **Project → Copy Project...** and the two-folders tool) starts a new project from one that already works — a study's second phase, a replication, a sister experiment. Two questions, in this order:

1. **What about the subjects?** — *Copy with Subjects* or *Settings Only*. Copied subjects **stay in the source too** (membership is many-to-many), each keeps the protocol it is on, and its per-animal [parameter defaults](#parameter-defaults-for-one-animal) and [webcam setting](#webcam-recording) come along. Retired members are left behind. Skipped for a project with no active members.
2. **The copy itself**, in the ordinary project dialog titled **Copy Project**, on a name that does not collide (`Tone Detection (copy)`). Nothing is written until OK, so this is where you rename it and point it at the next phase's protocol.

Copied members are stamped from the **new** project's Session Defaults, never from their source memberships, so the next phase starts on agreed settings. The copy is never archived unless you tick it.

### Links

A project's links render at the foot of the info card as ordinary clickable text — the electronic notebook, the shared sheet, the analysis folder on the NAS — with the full address as each one's tooltip. In the dialog they are an editable two-column table with **Add**, **Remove**, and **Open**, so an address can be checked *before* it is saved.

Only `http`, `https`, `mailto`, and `file` addresses are accepted, and everything else is refused with the reason. That is not fussiness: a roster is a **shared** file, so an address in it is something another person typed, and a `matlab:` address would make an `.esub` executable on every rig that clicks it. Addresses are also tidied on the way in — a bare `docs.google.com/...` gains its `https://`, `C:\lab\My Logs\notes.html` and `\\nas\gap\logs` become proper `file:` URLs, and a blank label is filled in from the host or the file name. A `file:` link naming a folder opens in the file manager rather than a browser.

Checking happens as you type in the dialog, and again at the moment of a click. It deliberately does **not** happen when the roster is read: one operator's typo must never make the shared file unreadable for the whole lab.

### Archiving a project

**Show archived projects**, under the project list, is the project-level counterpart of **Show retired** for subjects. An archived project keeps its subjects, its memberships, and all their protocol memory — only the list hides it, and every script and command still finds it by name or ID. The project you have *selected* is never hidden, even with the toggle off, because archiving from the edit dialog would otherwise make the thing you were just looking at vanish, which reads as having deleted it.

## Settings for one animal

Everything above is decided per *study*. Two things are decided per *animal* instead, and live on that animal's membership: they are not part of the project template, **Re-apply Project Template** never touches them, and two animals that differ in them can still be committed together.

### Parameter defaults for one animal

A subject's own values for parameters of its protocol — a start depth, a reward volume, a narrower delay range — applied **every time Run or Preview is pressed**, so the shared protocol file stays the same for everyone and one animal still starts where it should. Open the editor with right-click → **Parameter Defaults for This Row...**, **Subject → Parameter Defaults...**, or the toolbar tool beside **Set Protocol for Checked...**. A project must be selected, because the defaults belong to the animal *in that project*: the same animal in two studies keeps two sets.

The window (`gui.ParameterDefaultsEditor`) lists every parameter of the subject's protocol that can take a default, beside the protocol's value and range:

- Type into **Default**, **Min**, or **Max**; blank means "the protocol's". Several levels are typed comma-separated (`0, -10, -20`). Each entry is checked as you type it — type, whole numbers for an integer, inside the range — and a refused one is put back with the reason on the status line.
- Nothing is written until **Save** (`Ctrl+S`); closing with unsaved edits asks. A save during a run changes the **next** Run, not the one in progress.
- **Copy from Session** takes the values this subject is running *now* (a staircase-managed parameter gives its current level — "start the next session where this one is"). **Copy from Last Data File...** finds the subject's newest saved session, names it, and copies the last trial's values. Both take only what *differs* from the protocol and never clear a default you set. The file copy is refused while a session runs, since finding the file reads folders on the trial loop's thread.
- A saved default is bold on blue, an unsaved one bold on green. A default whose parameter the protocol no longer has, or that no longer fits it, is listed in **orange** and skipped at Run — never an error, because a protocol revised since must not stop the animal running.

Not every parameter qualifies: a randomized one takes bounds only, and anything recomputed every trial — an `Expression`, a trigger, a buffer, a stimulus — takes none. What a Run applied is written into that subject's session notes, so the data file says the values came from the animal, and **View Trials** previews with them. A phase loaded mid-session overrides them for the rest of that session; the next Run applies them again. A row carrying defaults reads `+ N defaults` in the **Settings** column.

> 🔑 **Defaults are read when you press Run, not when you add the animal.** An edit made after the subject went into the session still counts at the next Run. Removing a default puts the protocol's own value back.

Full reference: [gui_ParameterDefaultsEditor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDefaultsEditor.md) and [epsych_ParameterDefaults.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ParameterDefaults.md).

### Webcam recording

Whether an animal is filmed automatically:

- the **Video** column — *Rig toggle*, *Record*, or *Off*, written to the roster the moment it is chosen (editable in a project view on a writable roster; blank under `‹All Projects›`, where an animal's projects may disagree);
- **Subject → Webcam Recording** — the same three for every **checked** subject;
- **Project → Webcam Recording for All Subjects** — every member of the project, ticked or not, filtered out or not, retired or not. It confirms first, because it reaches animals you cannot see.

*Rig toggle* is what every existing membership shows, and means the session window's **Record video** toggle decides, exactly as before. The setting is applied when animals are **added** to the session: one camera films the whole rig, so any animal set to *Record* turns recording on, then any set to *Off* turns it off, and otherwise the rig's toggle stays as it was. Pressing the toggle afterwards still has the last word for that session. Changing the setting for an animal already in the open session takes effect when it is added again; the status line names those animals. See [[Video-and-Peripherals]] for the recorder itself.

## A subject's data files

Right-click a subject → **View Data Files...** opens a browser over every session that animal has saved: date, start, duration, trials, box, paradigm, whether a video was found, and whether a review will be **Full** (the paradigm's GUI with its controls) or **Data only**. Click a header to sort; the pane below the table shows the full path, the protocol version, and the session's notes. **Review Session** (or Enter, or a double-click) reopens the selected one in its behavior GUI exactly as **Utilities → Review Saved Session...** does — see [[Running-a-Session|Running-a-Session#reviewing-a-finished-session]] — and the browser stays open so several sessions can be compared side by side.

It looks under every data path the animal's projects and memberships name, under its current name and every former one, because nothing in a session records which root it used. The status line names the folders searched and turns amber when one could not be reached — an unmounted share would otherwise look exactly like an animal with no sessions. **Include crash-recovery files** adds the copies every session writes as it runs, which are the only record of a Preview, a crash, or a declined save.

> ⚠️ **Only between sessions.** Listing reads every file on the thread the trial loop runs on, so the item is greyed while a session runs, and an open browser greys its Review and Rescan buttons when a run starts. **Review Saved Session...** in the session window — one file you choose — stays available during a run.

Full reference: [gui_SessionBrowser.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionBrowser.md).

## The lab database (optional)

**EPsych needs no subject registry, and none of this appears without one.** A lab that keeps its animals in a database can set one up per computer in **Customize → Subject Registry** (the Caras lab's CarasLabDB is the one adapter that ships; it needs that checkout on the path). The registry owns *who* an animal is — identity, endpoint, weight history; the roster still owns *how it is run*.

With one set up, this window gains, each named after the registry:

- **a lamp** beside the roster path showing the registry's state and how many records are waiting to be sent — red when something needs a person;
- **a column** with each subject's registry id, an endpoint in red, and the latest weight as a percentage of baseline (orange under 85%), read from what the registry last told this computer so a repaint never waits on the network;
- **a menu** to link a subject or project to its registry record, import registry animals into a project (an animal already here is linked, not duplicated), refresh status, and retire the endpointed animals in a project — always on confirmation, never automatically.

**Add Checked to Session** then asks before committing an animal with a recorded endpoint or a weight under 85% of baseline; going ahead is logged. Sessions you save and weights you enter are recorded on this computer and sent later, **never during a run**, so a database that is down costs records waiting to be sent, never a session. Every session also carries a unique `SessionUID` in its data file, registry or not, which names the same session in every copy of the file.

Full reference: [epsych_SubjectRegistry.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRegistry.md).

## Retiring, removing, deleting

Three different things, and only one of them loses anything:

| Action | Effect | Reversible |
|---|---|---|
| **Retire** | Hidden from this project's picker; keeps its protocol memory. Per project — an animal retired from one study keeps running in another | One click: tick **Show retired**, press **Restore** |
| **Remove from Project** | Drops the membership and that project's protocol memory. The animal and its other projects are untouched | Re-add it, but the memory is gone |
| **Delete from Roster** | Removes the record entirely. **Saved experiment data is not affected** | No |

> ⚠️ **Only Delete from Roster loses anything, and it loses nothing on disk.** Retire is one click to undo; Remove from Project drops that project's protocol memory; Delete removes the record entirely and cannot be undone. **No saved experiment data is affected by any of the three**, and deleting a project never deletes its subjects.

Delete is menu-only, confirmed, lists every project the animal will vanish from, defaults to Cancel, and is refused while that animal is in the live session. The <kbd>Delete</kbd> key is bound to *Remove from Project* — the reversible one. Deleting a **project** never deletes its subjects.

## Finding an animal

The filter is a live search: the list narrows on every keystroke, matching Name, Species, and Notes with a case-insensitive "contains anywhere" — so `123` finds `SUBJ-ID-1231` and `SUBJ-ID-12314b` — and never as a regular expression, so typing `M(1` narrows the list instead of raising an error.

| Key | Action |
|---|---|
| <kbd>Ctrl</kbd>+<kbd>F</kbd> | Focus the filter |
| <kbd>Ctrl</kbd>+<kbd>N</kbd> | New subject |
| <kbd>Ctrl</kbd>+<kbd>Shift</kbd>+<kbd>N</kbd> | New project |
| <kbd>F5</kbd> | Re-read the roster from disk |
| <kbd>Space</kbd> | Toggle the focused row |
| <kbd>Delete</kbd> | Remove from project (confirmed) |
| <kbd>Esc</kbd> | Close |

From the session window's subject list, **Show in Subject Manager** goes the other way — it opens this window with that animal selected, switching project and revealing it even if retired. **Edit Subject Details...** in the same menu edits a session subject in place and mirrors the change back into the roster.

## Names cannot be changed once data exists

A subject's name is a folder name: sessions save into `<DataPath>/<Name>/`, and nothing downstream reads the roster's record of former names. So a rename is refused as soon as that folder exists anywhere the roster can see — under the session data root or any project's default data path — and the error names the folder it found.

Nothing on disk is ever moved. A typo discovered after the first session is therefore not correctable here, which is a deliberate trade against silently orphaning data.

> ⚠️ **Get the subject name right the first time.** The name is a folder name — sessions save into `<DataPath>/<Name>/` — so a rename is refused as soon as that folder exists, and nothing downstream reads the roster's record of former names.

## One roster, several rigs

Point every rig at the same file and the lab shares one roster: **File → Open Roster File...**, or **Subject Roster File** on the Paths tab of **Customize**. Leave it unset and the rig has no roster at all — see [choosing where the roster lives](#the-first-time-choosing-where-the-roster-lives).

The file is a `-mat` `.esub`. Every change re-reads the file if another rig has touched it, applies the change, and writes to a temporary file that is then moved over the target — so a rig writing while another reads never sees a half-written roster, and rig A adding an animal while rig B adds a different one cannot lose either. Two rigs editing *the same record* between reads is the one lossy case: the last writer wins, and the loss is logged.

> 🔑 **One file can serve every rig, because every change re-reads, applies, and writes atomically.** Two rigs adding different animals cannot lose either. The one lossy case is two rigs editing *the same record* between reads — last writer wins, and the loss is logged. There is no file watcher: press <kbd>F5</kbd> when you expect someone else has just changed something.

What the window does when the file is not cooperating:

| Situation | What you see |
|---|---|
| No file chosen | An unbound, empty window that explains the choice and asks at the first action that would save something. Nothing has failed — the question has simply not been answered |
| File named but not created yet | An empty roster, writable. It is written on the first change, so merely opening the window leaves nothing on disk |
| The file's **folder** is gone | The header says `(folder not found)` and the window refuses to save, asking for a new path at the first change. Otherwise a moved share looks exactly like a fresh empty roster, and the next save would re-create the dead folder and write into it |
| File unreadable | An empty roster that **refuses to save**, with the reason. A corrupt file is never overwritten with whatever was salvageable |
| Written by a newer EPsych | Opens read-only, so this build cannot save it back having dropped fields it does not understand |
| The share goes away mid-session | Changes refuse and log; what is already loaded keeps working. A file-server hiccup never stops a running session |

There is no file watcher. The roster is re-read when the window opens, on <kbd>F5</kbd>, and inside every change — and the window shows when it last read, so staleness is visible rather than guessed at.

For a copy you can read outside MATLAB, **File → Export CSV...**. It is a one-way snapshot and is never imported back: a round trip through a spreadsheet mangles both datetimes and the `NaN` that means "weight not measured".

## Custom add-subject dialogs still work

A lab that points **Customize → Add Subject Function** at its own dialog keeps it: **New Subject...** and **Edit Subject Details...** both route through the same dispatch, so there is still exactly one place that knows how to open a subject dialog. `epsych.RunExpt.AddSubject` also remains as the programmatic path.

All sixteen boxes are always offered in that dialog, with the ones the open session already holds labelled `(in use)` rather than hidden — hiding them made box 1 vanish the moment a second animal was added. Picking a taken box is allowed; the row is reported as skipped at commit instead of being silently prevented.

## Scripting it

Everything the window does is a method call, so a lab can automate the morning setup:

```matlab
R = epsych.SubjectRoster;                        % the configured roster
p = R.addProject('Tone Detection', ...
                 DefaultProtocol='D:\protocols\tone.eprot', ...
                 BehaviorGUI='cl_ToneDetect_BehaviorGUI');
s = R.addSubject(struct('Name','M001','Sex','Male','Species','Gerbil'));
R.assign(s, p);

ids = {R.subjectsInProject(p).SubjectID};
R.assignToSession(runExpt, ids, ProjectID=p);    % boxes, protocols, behavior GUI applied

st = R.protocolStatus(ids, p);                   % current / outdated / differs / ...
R.updateProtocol(ids, p);                        % record the version now on disk

d = epsych.ParameterDefaults.blank();            % one animal's own start depth
d.Interface = 'TDT_RPcox'; d.Module = 'Behavior'; d.Name = 'Depth';
d.Value = -12;
R.setParameterDefaults('M001', 'Tone Detection', d);
```

`assignToSession` returns a report — what was added with which box and protocol, what was skipped and why — which is what the window shows you.

> ⚠️ Committing more than one subject is easy now, but `ExptDispatch` still takes hardware interfaces from the first subject's protocol only. Multi-subject sessions on genuinely different protocols are not yet supported; the session logs a note when you commit more than one.

## See also

- [[Running-a-Session]] — the session window these animals land in
- [[Building-a-Behavior-GUI]] — writing the behavior GUI a project names
- [[Designing-Protocols]] — the `.eprot` files whose versions the roster tracks
- [[Data-and-Save-Functions]] — where a session's data ends up, and why the subject name matters
- [[Parameter-Files-and-Phases]] — phase files, the session-wide counterpart of per-animal parameter defaults
- [[Video-and-Peripherals]] — the webcam recorder a membership's Video setting switches on
- [gui_SubjectManager.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SubjectManager.md) — full window reference
- [epsych_SubjectRoster.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRoster.md) — the file format, the concurrency model, and the full API
