# Subjects and Projects

The lab's animals, the studies they belong to, and what each one last ran, kept in one file instead of in the operator's head. This page is for the person at the rig putting animals into today's session; the file format and the API behind it are linked at the end.

> 🚧 **Under development.** The roster and its window are new and still being validated on rigs. Nothing here touches saved experiment data, and the roster file is written atomically, but treat it as a convenience layer rather than a system of record until it has a few months of use behind it.

## The idea

A session needs three things per animal: a name, a box, and a protocol file. Before the roster, you supplied all three every morning — one modal dialog per animal, then a file browser for its `.eprot`, with nothing remembered in between.

The roster remembers instead. It holds:

- **Subjects** — name, species, sex, weight, notes.
- **Projects** — a study: its default protocol, its data path, its box GUI, and its bookkeeping.
- **Memberships** — which subject is in which project, and *what protocol it last ran there, at which version*.

Membership is many-to-many on purpose: one animal can run in two studies at once, be finished in one and active in the other, and use a different protocol in each. That is why the manager shows a project list beside a subject table rather than a tree — a two-project animal would otherwise appear twice, with ambiguous checkbox state.

## Opening the window

```matlab
epsych.RunExpt          % then the Subjects toolbar button, or Ctrl+B
gui.SubjectManager      % standalone, with no session open
```

The window opens in every session state, including during a run — an animal's notes stay readable mid-session. It is the *commit* into the session that refuses while an experiment is running.

Under the toolbar, one line names the roster file in effect. It turns amber and says `(read-only)` when the file cannot be written, and its tooltip is the full path — worth a glance whenever two rigs disagree about what exists.

The toolbar itself carries fifteen tools in five groups, left to right in the order the work happens:

| Group | Tools |
|---|---|
| Roster | Refresh · Roster File... · Import from Config... · Export CSV... |
| Project | New · Edit · Delete |
| Subject | New · Edit · Delete from Roster |
| Membership | Add to Project · Remove from Project · Retire/Restore |
| Session | Set Protocol for Checked... · **Add Checked to Session** |

Everything is also a menu item, and the common actions are buttons beside the widget they act on. Two icons are worth learning, since a toolbar has no labels: *Remove from Project* is an arrow leaving a folder, *Delete from Roster* a red cross on a subject — the reversible action and the irreversible one deliberately do not look alike. *Retire* shows an arrow going down into a box and swaps to a green arrow coming back out once every checked row is already retired.

## Putting animals in a session

1. Pick a project on the left.
2. Tick the animals running today.
3. Press **Add Checked to Session**.

Each ticked animal gets the lowest free box and the protocol it last ran, and the project's box GUI is applied to the session — so a four-box session is two clicks rather than four dialogs and four file browsers. Type a number in the **Box** column to override an assignment; leave it blank for "the lowest free one".

The batch is validated before the session is touched at all, because a half-populated session is worse than none:

| What happens | When |
|---|---|
| **The whole batch aborts**, nothing is committed | a named protocol is missing or fails to load; more than 16 boxes would be needed; a session is running; no session window is open |
| **That row is skipped**, the rest go in | the animal is already in the session, its typed box is taken, or no protocol can be resolved for it at all |

The distinction is intent: an animal with *no* protocol simply is not ready, while a protocol that was named and cannot be loaded means your intent cannot be honoured. Skips are reported by name and reason; the window stays open with the committed rows unticked, so adding six animals across two projects does not mean reopening it.

`‹All Subjects›` at the top of the project list is not a project — it shows every animal regardless of membership, and it is how you find one whose project you have forgotten.

## Which protocol an animal gets

Most specific wins:

```
what it last ran in this project  →  the project's default protocol  →  nothing (you browse)
```

The first is written back after every successful commit, so the next session proposes what actually ran rather than what was configured once. To change it, right-click: **Set Protocol for This Row...** for the exception, **Set Protocol for Checked Rows...** for the common case of one protocol across the whole project.

Protocol is read-only in the grid itself, and that is a limitation rather than a choice: a table's column format is per column, not per row, so a dropdown there would offer every row the same list and could not show each animal its own remembered file.

## Protocol versions

A protocol gets edited between sessions and nobody notices. `Save` in the Protocol Designer overwrites the `.eprot` in place, and the animals that were on last week's version go on running with nothing saying so — the roster is the only thing in EPsych that can tell, because it recorded the version each animal last ran.

The **Version** column shows the version each subject is **on**, not the newest one available, so a row is a statement about that animal rather than about the file:

| Cell | Meaning |
|---|---|
| `v7.260814` | The recorded version, and the file still holds it |
| `v7.260814` in **bold orange** | The file has been saved since — this subject is behind |
| `not recorded`, greyed | Never committed to a session, so there is nothing to compare |
| `(missing)`, bold orange | The `.eprot` is gone |

When anything is behind, a banner opens above the table naming the count, with **Update All to Latest** beside it, and the table's tooltip names the subjects and both versions. It announces itself because a stale protocol is exactly what nobody thinks to go looking for; it collapses to nothing the moment there is nothing to say.

The **Protocol** menu (and the right-click menu, for one row) does the rest: **Check Protocol Versions** for a full report, **Open in Protocol Designer** for the selected row's file, **Update Checked to Latest Version**, **Update All in Project to Latest Version**, **Switch Checked to Project Default Protocol**, and **Revert Protocol Version...**. "All in Project" deliberately covers retired members and rows hidden by the filter — an "all" that quietly meant "all visible" would leave stragglers behind exactly when you believed otherwise.

Updating changes no protocol *content*, and none is needed: a session loads the `.eprot` when the animal is committed, so the newest saved version runs either way. What it records is the version each animal is now expected to be on, which is what clears the warning and makes the *next* unexpected edit visible.

**Revert restores the pointer, not the bytes.** The dialog lists what the roster recorded and marks each entry with whether going back is exact. It is exact when the entry names a *different* `.eprot` that still holds its recorded version. It is not exact when that file has since been saved over — a v4 that became v5 exists nowhere on disk, since saving keeps no archive — and those entries say so (`[file now holds v5]`). Reverting is itself undoable: the protocol you leave goes onto the history in place of the one restored.

If your lab needs true rollback, revise protocols as **separate files** (`Save As` per revision) rather than saving over one. The roster reverts between separate files exactly.

## What a project carries

**Project → Edit Project...** holds the whole record:

| Field | What it does |
|---|---|
| Name, Notes | |
| **Investigator**, **IACUC Protocol** | Recorded, never enforced — the two facts a lab is asked for about a study and has nowhere else to keep beside the animals |
| **Default Protocol** | The fallback for a member with nothing remembered |
| **Default Data Path** | Where this study's data goes |
| **Box GUI** | The behavior GUI this paradigm runs — see below |
| **Links** | The study's addresses: notebook, sheet, NAS folder |
| **Archived** | Hides the project from the list without touching anything |

Whatever is set shows in the read-only summary under the project list, so you can see what a commit will apply without opening the dialog.

### The box GUI belongs to the project

This moved. It used to be **Customize → Box GUI Function**, a per-rig setting — which meant a rig alternating between two paradigms had to be re-pointed by hand between sessions, and quietly launched the wrong GUI when nobody did. A behavior GUI belongs to a paradigm, and a paradigm is what a project is.

| Choice | What the session gets |
|---|---|
| `(session default)` | Untouched — whatever the session already has. The default for a new project, and what every existing roster means |
| `(none)` | No box GUI at all. The session still runs; you just get no live performance window |
| a function or class name | That one, launched at run start |

The dropdown is editable, and its list comes from the box GUIs other projects **in this roster** already use, plus `ep_GenericGUI` — not from a per-rig list of recent functions. So a rig that has never run a paradigm still proposes its GUI, and the dialog works with no session open. A name that does not resolve on the path is tinted but still accepted, because a lab may add its GUI to the path later.

Only one box GUI runs per session, so committing two projects into one session leaves the last one's GUI in place. See [[Building-a-Box-GUI]] for writing one.

### Links

A project's links render under the summary as ordinary clickable text — the electronic notebook, the shared sheet, the analysis folder on the NAS — with the full address as each one's tooltip. In the dialog they are an editable two-column table with **Add**, **Remove**, and **Open**, so an address can be checked *before* it is saved.

Only `http`, `https`, `mailto`, and `file` addresses are accepted, and everything else is refused with the reason. That is not fussiness: a roster is a **shared** file, so an address in it is something another person typed, and a `matlab:` address would make an `.esub` executable on every rig that clicks it. Addresses are also tidied on the way in — a bare `docs.google.com/...` gains its `https://`, `C:\lab\My Logs\notes.html` and `\\nas\gap\logs` become proper `file:` URLs, and a blank label is filled in from the host or the file name. A `file:` link naming a folder opens in the file manager rather than a browser.

Checking happens as you type in the dialog, and again at the moment of a click. It deliberately does **not** happen when the roster is read: one operator's typo must never make the shared file unreadable for the whole lab.

### Archiving a project

**Show archived projects**, under the project list, is the project-level counterpart of **Show retired** for subjects. An archived project keeps its subjects, its memberships, and all their protocol memory — only the list hides it, and every script and command still finds it by name or ID. The project you have *selected* is never hidden, even with the toggle off, because archiving from the edit dialog would otherwise make the thing you were just looking at vanish, which reads as having deleted it.

## Retiring, removing, deleting

Three different things, and only one of them loses anything:

| Action | Effect | Reversible |
|---|---|---|
| **Retire** | Hidden from this project's picker; keeps its protocol memory. Per project — an animal retired from one study keeps running in another | One click: tick **Show retired**, press **Restore** |
| **Remove from Project** | Drops the membership and that project's protocol memory. The animal and its other projects are untouched | Re-add it, but the memory is gone |
| **Delete from Roster** | Removes the record entirely. **Saved experiment data is not affected** | No |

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

A subject's name is a folder name: sessions save into `<DataPath>/<Name>/`, and nothing downstream knows the animal used to be called something else. So a rename is refused as soon as that folder exists anywhere the roster can see — under the session data root or any project's default data path — and the error names the folder it found.

Nothing on disk is ever moved. A typo discovered after the first session is therefore not correctable here, which is a deliberate trade against silently orphaning data.

## One roster, several rigs

Point every rig at the same file and the lab shares one roster: **File → Roster File...**, or **Subject Roster File** on the Paths tab of **Customize**. Leave it unset and each user gets a private file under `prefdir`.

The file is a `-mat` `.esub`. Every change re-reads the file if another rig has touched it, applies the change, and writes to a temporary file that is then moved over the target — so a rig writing while another reads never sees a half-written roster, and rig A adding an animal while rig B adds a different one cannot lose either. Two rigs editing *the same record* between reads is the one lossy case: the last writer wins, and the loss is logged.

What the window does when the file is not cooperating:

| Situation | What you see |
|---|---|
| No file yet | An empty roster naming where it will be created. It is written on the first change, so merely opening the window leaves nothing on disk |
| File unreadable | An empty roster that **refuses to save**, with the reason. A corrupt file is never overwritten with whatever was salvageable |
| Written by a newer EPsych | Opens read-only, so this build cannot save it back having dropped fields it does not understand |
| The share goes away mid-session | Changes refuse and log; what is already loaded keeps working. A file-server hiccup never stops a running session |

There is no file watcher. The roster is re-read when the window opens, on <kbd>F5</kbd>, and inside every change — and the window shows when it last read, so staleness is visible rather than guessed at.

For a copy you can read outside MATLAB, **File → Export CSV...**. It is a one-way snapshot and is never imported back: a round trip through a spreadsheet mangles both datetimes and the `NaN` that means "weight not measured".

## Bringing in animals you already have

**File → Import from Config...** reads subjects and their protocol paths out of an existing `.ecfg`. It reads only those two things — no protocol is reconstructed — so it opens a colleague's config whose hardware this rig does not have.

Import is offered, never automatic, and never overwrites. An existing name defaults to **Link** (join the two records), with **Import** and **Skip** as the alternatives; where the animal came from is recorded separately from your notes, and the `.ecfg` is never rewritten. Loading a config with unrostered subjects only *mentions* them in the status bar — a modal every morning would be intolerable on a rig that loads the same config daily.

## Custom add-subject dialogs still work

A lab that points **Customize → Add Subject Function** at its own dialog keeps it: **New Subject...** and **Edit Subject Details...** both route through the same dispatch, so there is still exactly one place that knows how to open a subject dialog. `epsych.RunExpt.AddSubject` also remains as the programmatic path.

All sixteen boxes are always offered in that dialog, with the ones the open session already holds labelled `(in use)` rather than hidden — hiding them made box 1 vanish the moment a second animal was added. Picking a taken box is allowed; the row is reported as skipped at commit instead of being silently prevented.

## Scripting it

Everything the window does is a method call, so a lab can automate the morning setup:

```matlab
R = epsych.SubjectRoster;                        % the configured roster
p = R.addProject('Tone Detection', ...
                 DefaultProtocol='D:\protocols\tone.eprot', ...
                 BoxGUI='cl_ToneDetect_BoxGUI');
s = R.addSubject(struct('Name','M001','Sex','Male','Species','Gerbil'));
R.assign(s, p);

ids = {R.subjectsInProject(p).SubjectID};
R.assignToSession(runExpt, ids, ProjectID=p);    % boxes, protocols, box GUI applied

st = R.protocolStatus(ids, p);                   % current / outdated / differs / ...
R.updateProtocol(ids, p);                        % record the version now on disk
```

`assignToSession` returns a report — what was added with which box and protocol, what was skipped and why — which is what the window shows you.

> ⚠️ Committing more than one subject is easy now, but `ExptDispatch` still takes hardware interfaces from the first subject's protocol only. Multi-subject sessions on genuinely different protocols are not yet supported; the session logs a note when you commit more than one.

## See also

- [[Running-a-Session]] — the session window these animals land in
- [[Building-a-Box-GUI]] — writing the box GUI a project names
- [[Designing-Protocols]] — the `.eprot` files whose versions the roster tracks
- [[Data-and-Save-Functions]] — where a session's data ends up, and why the subject name matters
- [gui_SubjectManager.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SubjectManager.md) — full window reference
- [epsych_SubjectRoster.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRoster.md) — the file format, the concurrency model, and the full API
