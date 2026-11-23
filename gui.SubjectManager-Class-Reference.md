# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.SubjectManager` Class Reference

The Subjects & Projects window — the operator's entry point for session subjects: [obj/+gui/@SubjectManager/SubjectManager.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SubjectManager/SubjectManager.m).

This page is the class card. For the operator's workflow, read [[Subjects-and-Projects]]; for the engine, [[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [What it does](#what-it-does)
- [The subject table](#the-subject-table)
- [The Session Defaults tab](#the-session-defaults-tab)
- [The project info card](#the-project-info-card)
- [Windows it opens](#windows-it-opens)
- [The lab database](#the-lab-database)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class SubjectManager {
        +Roster
        +RunExpt
        +H
        +RegistryPickerFcn
        +RegistryConfirmFcn
        +refresh(options)
        +addToSession()
        +revealSubject(name)
        -ensureRoster_(action)
        -chooseRosterFile_(mode)
        -projectDialog_(seed, options)
        -membershipDialog_(seed, options)
        -sessionDefaultsGrid_(parent, seed, tagPrefix, options)
        -onUpdateProtocol_(scope, options)
        -onRevertProtocol_()
        -onSetRecordVideo_(scope, value)
        -onEditParameterDefaults_(fromContextMenu)
        -onViewDataFiles_()
        -registryAction_(action, varargin)
        -updateRegistryView_()
    }

    class SubjectRoster {
        +assignToSession(runExpt, ids, options)
        +setRecordVideo(ids, pid, value, options)
        +importSubjects(records, options)
        +openLink(url)$
    }

    class SubjectRegistry {
        +current()$
        +isEnabled()
        +sessionWarnings(recs)
    }

    class RunExpt {
        +CONFIG
        +STATE
    }

    class ParameterDefaultsEditor {
        +DefaultsSaved
        +open(roster, sid, pid, options)$
    }

    class SessionBrowser {
        +sessionIsRunning(runExpt)$
    }

    SubjectManager --> SubjectRoster : all state lives here
    SubjectManager ..> RunExpt : Add Checked to Session
    SubjectManager ..> SubjectRegistry : lamp, column, menu, guard
    SubjectManager ..> ParameterDefaultsEditor : opens it, listens for DefaultsSaved
    SubjectManager ..> SessionBrowser : View Data Files...

    note for SubjectManager "Handle class that lays out controls and renders what the engine returns — it holds NO state of its own. Every callback ends in refresh. One window at a time, by figure Tag."
```

`SubjectManager`, `ParameterDefaultsEditor` and `SessionBrowser` are in the `gui` package; the others are in `epsych`. The diagram drops the prefixes. `$` marks a static; `DefaultsSaved` is an event. `RegistryPickerFcn` and `RegistryConfirmFcn` are `Hidden`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Roster` | `SetAccess = private` | The `epsych.SubjectRoster` being displayed. **All state lives there**. `[]` when the roster could not even be constructed — the window still opens, so the operator can re-point the file |
| `RunExpt` | `SetAccess = private` | The session subjects are committed into, or `[]` when standalone. Defaults to `epsych.SelfTest.findActiveRunExpt()` |
| `H` | `SetAccess = private` | Struct of graphics handles. `H.projectSummaryText` keeps the info card's plain-text lines, which is the only form a test can read back once the same text is spread over two dozen labels |
| `RegistryPickerFcn` | `Hidden`, default `@gui.selectRegistrySubjects` | The dialog that picks registry animals to link or import |
| `RegistryConfirmFcn` | `Hidden`, default `@uiconfirm` | The question asked before retiring endpointed subjects, and before committing animals the registry has concerns about |

The two `Registry*Fcn` properties are the only places the lab-database integration asks the operator something. They are swappable so a test can answer them without a timer racing a modal window (`tmp/smoke_test_subject_registry_gui.m`).

## Methods

Public:

| Method | Role |
|---|---|
| `refresh(Reload=)` | Re-read the roster and repopulate the window. **Every callback ends here**, so the window never shows a half-updated view and a change another rig made is picked up. `Reload = false` repaints without the disk read; the live filter is its one caller, or a roster on a network drive would be re-read once per keystroke |
| `addToSession()` | Ask the registry guard, then commit the checked rows into `RunExpt.CONFIG` through `SubjectRoster.assignToSession`. On success the window closes and the session window is raised |
| `revealSubject(name)` | Select a subject, switching project and clearing the filter to make it visible. A name not in the roster lands on All Projects with the status line saying so |

Private, listed because the window's behavior cannot be explained without them:

| Method | Role |
|---|---|
| `ensureRoster_(action)` | Called only by the two actions that create something — New Subject and New Project. With no roster file chosen, or one whose folder is gone, it asks **Open Existing...**, **Create New...**, or **Close Manager**, and keeps asking: there is no "carry on without one" |
| `chooseRosterFile_(mode)` | Open or create a roster and show it, through `gui.chooseRosterFile`. `mode` is `"ask"` (the toolbar tool and the **Change...** button), `"open"` or `"create"` (the File menu's two items). Open and Create are separate answers because picking an existing roster in a Save dialog draws the operating system's "replace it?" prompt |
| `projectDialog_(seed, Title=)` | The two-tab project editor: **Project** (identity, links, archived) and **Session Defaults** |
| `membershipDialog_(seed, Title=)` | One subject's own session settings — where a membership diverges from the template |
| `sessionDefaultsGrid_(parent, seed, tagPrefix, IncludeProtocol=)` | **One** field grid shared by both dialogs, so they cannot disagree about what a session setting is. `tagPrefix` (`ProjectDlg_` vs `MembershipDlg_`) is what tells them apart |
| `onUpdateProtocol_(scope, UseProjectDefault=)` / `onRevertProtocol_()` | The Protocol menu's version workflow, over `SubjectRoster.updateProtocol` / `revertProtocol`. `scope` is `'row'`, `'checked'` or `'project'` |
| `onSetRecordVideo_(scope, value)` | Webcam recording for the checked memberships or every member of the project, over `SubjectRoster.setRecordVideo` |
| `onEditParameterDefaults_(fromContextMenu)` | Open [[gui.ParameterDefaultsEditor\|gui.ParameterDefaultsEditor-Class-Reference]] on the right-clicked row (context menu only) or the selected one |
| `onViewDataFiles_()` | Open [[gui.SessionBrowser\|gui.SessionBrowser-Class-Reference]] on the right-clicked row |
| `registryAction_(action, ...)` | Everything done with the lab's subject registry: `settings`, `link`, `linkContext`, `unlink`, `import`, `linkProject`, `refresh`, `retireEndpointed`, and `guard` |
| `updateRegistryView_()` | Show, hide and label everything the registry adds. Called from `refresh`, so a registry switched on or off in RunExpt's Customize dialog appears or disappears at the next refresh |
| `openProjectFolder_(pth)` | Open one of the project's folders in the file manager, offering to create it when it is not there yet |

## What it does

Pick a project, tick the animals running today, and commit them in one action: each gets a free box and the protocol it last ran, so the common case takes two clicks instead of one dialog and one file browser per animal.

It is also where the roster is maintained — creating projects, copying one whose settings already work into the study that follows it, moving subjects between them, editing the session settings and parameter defaults a membership carries, setting which animals are filmed, and retiring finished animals.

## The subject table

| Column | Editable | Holds |
|---|---|---|
| (tick) | yes | Checked for the next action |
| Subject · Box · Protocol · Version | Box only | Box is a proposal for the next commit. Protocol is read-only — see the decisions below. Version is bold orange when the protocol file has been saved since |
| Settings | no | `template` or `edited` — whether the membership still matches the project's session-defaults template — plus `+ N defaults` when it carries parameter defaults. Blank outside a project view |
| Video | project view only | The membership's automatic webcam recording: *Rig toggle*, *Record*, or *Off* |
| Species · Sex · Weight · Last Run · Status | no | |
| *(registry)* | no | Present only with a subject registry set up — see [The lab database](#the-lab-database) |

**Settings** compares the two yes/no Trial Record settings as what they *mean* (`SubjectRoster.sessionFlagValue`), so "not stated" and "stated as the built-in default" agree, exactly as the commit-time mismatch check compares them. Without that, a template that came to state the default would flag every member stamped before it as edited.

**Video** is written straight to the roster the moment it is chosen — unlike Box and Protocol, which are proposals for the next commit — because the setting is the membership's. A dropdown is safe here, unlike for Protocol, because every row offers the same three choices. It is editable only in a project view on a writable roster: in the All Projects view a subject may sit in projects that disagree, and the cell is blank. *Rig toggle* (`NaN`) is first because it is what every existing membership holds. The same setting is on **Subject → Webcam Recording** for every checked row, and on **Project → Webcam Recording for All Subjects** for every member — ticked or not, filtered out or not, retired or not — which confirms first because it reaches subjects the operator cannot see. The setting is read when a subject is *added* to a session, so the status line names any changed subject already in the open session.

## The Session Defaults tab

`sessionDefaultsGrid_` builds one grid for both dialogs. What it holds:

| Field | Notes |
|---|---|
| Default Protocol | Project template only (`IncludeProtocol`); a membership resolves its protocol through the protocol-memory workflow instead |
| Data Save Path | |
| Saving Function | Tinted pale red when it does not resolve or does not carry the `SaveFcn(RUNTIME)` signature |
| Behavior GUI | Fed by the behavior GUIs other projects in the roster use, so it works with no session open |
| Timer Period | `NaN` is the record's "inherit"; the field itself cannot hold it, so it seeds from the MRU |
| Video Recording Path | |
| Intan Recording Path | Refused if it contains spaces, which RHX commands cannot express |
| Intan Settings File | |
| **Trial Record:** Record buffer parameters in every trial | `RecordBuffers`. Ticked by default |
| **Trial Record:** Record a stimulus as its settings, not the stimulus object | `RecordStimulusSettings`. Cleared by default |

The two **Trial Record** checkboxes are the only session defaults that change what a data file *contains*, so their tooltips are the long ones: what the parameters are, what each state costs (measured on an RZ6 — about 200 ms and 8 MB per trial for a 1,000,000-sample buffer; about 1 MB per trial for a 1 s stimulus saved as an object, about 10 KB as settings), and a last line saying whether you are editing the project's template or one subject's own setting. Each session records which was in effect as `Info.RecordBuffers` / `Info.RecordStimulusSettings`.

**The four PsychTimer lifecycle callbacks are not here.** `TimerStartFcn`, `TimerRunTimeFcn`, `TimerStopFcn` and `TimerErrorFcn` are still on the roster record, but neither dialog builds a row for them and neither reads them from its seed: they name the trial loop itself, which belongs to the paradigm's code rather than to an operator. A project or membership written here leaves them empty, and the session runs the `ep_TimerFcn_*` built-ins. A lab with a custom loop sets them from a script — `addProject`, `updateProject` and `updateMembership` all still take them — and the project card then reports `custom timer functions` on its **Template** line.

Every field arrives already filled — from the value most recently used here (a per-field MRU under `ep_RunExpt_Subjects/Recent<Field>`, written only on OK), else the machine preference, else the built-in — and `collect` refuses a blank one. `DefaultProtocol` and `IntanSettingsFile` are the two deliberate exceptions. The **Trial Record** checkboxes are the exception to the MRU: they open on what the record states, else the built-in default, since one study's choice of what a data file holds must not arrive pre-ticked in the next study's dialog.

Both dialogs end every answer by deleting the window and block in `waitfor`, not `uiwait`/`uiresume`. Showing a uifigure yields, so a timer or a fast click can answer the dialog before the wait starts — and then `uiresume` had nothing to resume (the answer was lost) or `uiwait` threw on the window closed under it.

## The project info card

`localProjectFields` renders one label/value row per setting: `Status` (archived only), `Investigator`, `IACUC`, `Protocol`, **`Data path`**, **`Video path`**, **`Intan path`**, `Behavior GUI`, and a `Template` row collecting what is left — saving function, timer period, `custom timer functions`, `Intan settings`, and the Trial Record settings **only where they depart from the default** (`buffers not recorded`, `stimuli recorded as settings`), since the card says what is particular to this study. Below them, the project's links.

The three recording roots are named individually rather than folded into `Template` because a path is the one session default an operator goes looking for. Each is a `uihyperlink` whose `URL` is **left empty**, exactly as the links are: the click routes through `openProjectFolder_`, which offers to create a folder that is not there yet before handing it to `SubjectRoster.openLink`. A missing folder is the ordinary case rather than a fault — nothing writes to a project's roots until its first session runs.

## Windows it opens

| Window | From | Gate |
|---|---|---|
| [[gui.ParameterDefaultsEditor\|gui.ParameterDefaultsEditor-Class-Reference]] | **Subject → Parameter Defaults...**, the row menu's *Parameter Defaults for This Row...*, and a toolbar tool | A project must be selected and the subject must be a member of it: the defaults live on the membership. The toolbar tool is never greyed, so a click with no row selected can say why nothing opened. The manager listens for `DefaultsSaved` — one listener per editor, however often it is raised — and repaints |
| [[gui.SessionBrowser\|gui.SessionBrowser-Class-Reference]] | The row menu's *View Data Files...* | Not while a session runs. The state is read when the context menu **opens** (`gui.SessionBrowser.sessionIsRunning`), not at the last refresh, because nothing tells this window when a session starts or stops; the item then reads "(not while a session runs)" |
| `epsych.ProtocolDesigner` | **Protocol → Open in Protocol Designer**, and the row menu | |

The row menu acts on the row the right-click landed on (`ContextRow_`, noted when the menu opens), falling back on the selected row. The menu bar's items never use it — it is left over from the last right-click, which the menu bar knows nothing of.

## The lab database

None of this is visible unless an `epsych.SubjectRegistry` is set up on this computer (RunExpt → Customize → Subject Registry): with none, every piece stays hidden and takes no space, and the window is the one it was before the registry existed. With one, each piece is named after the registry (`reg.label()`, e.g. "Lab DB"):

- **A lamp** beside the roster path — the registry's state, and how many records wait to be sent or need a person. Red when something needs you, amber offline; a click opens the registry's settings. Its text is `reg.status()`, cheap by contract: no network.
- **A column** at the end of the table — each subject's registry id, or `—` when unlinked, plus an endpoint (red) or the latest weight as a percentage of baseline (orange under `SubjectRegistry.LOW_WEIGHT_PERCENT`). Read from the registry's cache, so a repaint never waits on a network.
- **A menu** — Link Selected Subject..., Unlink Selected Subject, Import Subjects into Project..., Link Project..., Refresh Status, Retire Endpointed Subjects in Project..., Settings....
- **A row-menu item**, *Link to … Subject...*, acting on the right-clicked row.

Every roster change goes through `epsych.SubjectRoster` (`updateSubject`, `updateProject`, `importSubjects`, `setActive`); `registryAction_` holds only the questions and the wiring, and reloads the roster first so a link made from another rig counts.

**Nothing here contacts the registry during a session.** A lookup then passes `CacheOnly`, and Refresh Status refuses, because it reads on the trial loop's thread.

**The guard asks, never enforces.** Before Add Checked to Session commits, `registryAction_('guard', ids)` puts `reg.sessionWarnings` — an endpoint recorded, a weight under baseline — to the operator with *Add Anyway* / *Cancel*. Going ahead is logged, since the session's notes do not exist yet. A registry that throws lets the batch through: a broken registry must not stop a session being assembled.

## Defaults that are decisions

- **"Add Checked to Session" REPLACES the session's subject list**, rather than appending. What is ticked is the operator's answer to "who is running", and a leftover animal would keep dispatching trials in its box. The displaced names go in the commit report, and the button and its tool say so in a tooltip.
- **Projects are a `uilistbox`; subjects a `uitable`**, because each subject row carries its own box before commit. **Protocol is read-only in the grid** because `uitable`'s `ColumnFormat` is per-column, so a dropdown there could not offer per-row protocols.
- **Opening with no session window is supported.** The roster is fully browsable; only *Add Checked to Session* needs a session.
- **Opening before a roster file has been chosen is supported too, and is what a fresh install looks like.** The header reads `Roster: (no file chosen)`, the window explains that EPsych keeps no default location, and everything is off **except** New Project and New Subject — clicking one of those is how `ensureRoster_` asks for the file. **Browsing never prompts.**
- **A configured path whose FOLDER is gone** — share moved, drive unmounted — is treated the same way and marked `(folder not found)`. Otherwise it is indistinguishable from a fresh empty roster, and `saveAtomic_` would re-create that dead folder and save into it.
- **The header shows the FULL path plus a Change... button**, redundantly with the toolbar tool and the File menu's **Open Roster File...** / **New Roster File...**, because an icon-only toolbar is no help to someone whose roster is not where they expected.
- **Copy... asks the subjects question FIRST**, in a `uiconfirm` — with subjects, or settings only — because that is the one thing the edit dialog cannot show. Then the ordinary dialog opens on a non-colliding `(copy)` name, so nothing is written until OK.
- **Retired members are outside the version workflow entirely**: skipped by every update, left out of the banner and the tooltip, and their Version cell greyed rather than flagged. A finished animal's recorded protocol is the record of what it ran.
- **"Update All in Project" deliberately covers filtered-out members** — the filter is a view, not a scope.
- **Project links, and the three folder rows, render as `uihyperlink`s whose `URL` is left EMPTY on purpose.** The click routes through `SubjectRoster.openLink` so a stored address is re-checked before anything navigates, and a `file:` folder goes to the file manager rather than a browser.
- **"New Subject..." routes through `RunExpt.dispatchAddSubjectFcn_`**, so a lab's custom `FUNCS.AddSubjectFcn` still applies; with no session it opens `epsych.DefaultSubject` directly.
- **The filter keeps keystrokes in `LiveFilter_`** rather than writing them back into the edit field: assigning `Value` from inside `ValueChangingFcn` re-renders the field mid-edit and drops characters, so `123` would search only `1`. It is a case-insensitive `contains`, never a regex.
- **One grid for two dialogs.** Two hand-maintained field sets are the pair that drifts, and the membership is precisely the record the project's template stamps.

## Usage

```matlab
gui.SubjectManager                 % browse only
gui.SubjectManager(runExptObj)     % with a session to commit into

m = gui.SubjectManager;
m.revealSubject('M001');
```

From the session window: the **Subjects** menu (`Ctrl+B`) or the add-subject toolbar button.

| Key | Action |
|---|---|
| `Ctrl+F` | Focus the filter |
| `Ctrl+N` · `Ctrl+Shift+N` | New subject · new project |
| `F5` | Refresh |
| `Delete` | Remove the checked subjects from the project — the reversible action; deleting from the roster is menu-only and confirmed |
| `Esc` | Close |

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — the engine behind it
- [[gui.ParameterDefaultsEditor Class Reference|gui.ParameterDefaultsEditor-Class-Reference]] · [[gui.SessionBrowser Class Reference|gui.SessionBrowser-Class-Reference]] — the two windows it opens per subject
- [[epsych.SubjectRegistry Class Reference|epsych.SubjectRegistry-Class-Reference]] — the lab-database seam behind the lamp, column and menu
- [[epsych.DefaultSubject Class Reference|epsych.DefaultSubject-Class-Reference]] · [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]]
- [[Subjects-and-Projects]] · [[Subject-Roster-Internals]]
- Repo docs: [gui_SubjectManager.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SubjectManager.md) · [epsych_SubjectRegistry.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRegistry.md)
