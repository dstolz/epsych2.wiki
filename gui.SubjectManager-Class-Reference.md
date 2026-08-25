# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.SubjectManager` Class Reference

The Subjects & Projects window — the operator's entry point for session subjects: [obj/+gui/@SubjectManager/SubjectManager.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SubjectManager/SubjectManager.m).

This page is the class card. For the operator's workflow, read [[Subjects-and-Projects]]; for the engine, [[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class SubjectManager {
        +Roster
        +RunExpt
        +H
        +refresh()
        +addToSession()
        +revealSubject(name)
        -ensureRoster_()
        -projectDialog_(seed, Title)
        -membershipDialog_(seed, Title)
        -sessionDefaultsGrid_(parent, seed, tagPrefix, IncludeProtocol)
        -openProjectFolder_(pth)
        -onUpdateProtocol_()
        -onRevertProtocol_()
    }

    class SubjectRoster {
        +Subjects
        +Projects
        +Memberships
        +assignToSession(runExpt, ids, options)
        +copyProject(...)
        +protocolStatus(...)
        +openLink(url)$
    }

    class RunExpt {
        +CONFIG
        +dispatchAddSubjectFcn_()
    }

    class DefaultSubject {
        +open(...)$
    }

    SubjectManager --> SubjectRoster : all state lives here
    SubjectManager ..> RunExpt : Add Checked to Session
    SubjectManager ..> DefaultSubject : New Subject routes through RunExpt

    note for SubjectManager "Handle class that lays out controls and renders what the engine returns — it holds NO state of its own. Every callback ends in refresh. One window at a time, by figure Tag."
```

`SubjectManager` is in the `gui` package; the others are in `epsych`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Roster` | `SetAccess = private` | The `epsych.SubjectRoster` being displayed. **All state lives there** |
| `RunExpt` | `SetAccess = private` | The session subjects are committed into, or `[]` when standalone. Defaults to `epsych.SelfTest.findActiveRunExpt()` |
| `H` | `SetAccess = private` | Struct of graphics handles. `H.projectSummaryText` keeps the info card's plain-text lines, which is the only form a test can read back once the same text is spread over two dozen labels |

## Methods

| Method | Role |
|---|---|
| `refresh()` | Re-read the roster and repopulate the window. **Every callback ends here** |
| `addToSession()` | Commit the checked rows into `RunExpt.CONFIG` through `SubjectRoster.assignToSession` |
| `revealSubject(name)` | Select a subject, switching project if needed |
| `ensureRoster_()` | Ask for a roster file when there is none, or when the configured one's folder is gone. Loops with two exits: name a file, or close the window |
| `projectDialog_(seed, Title=)` | The two-tab project editor: **Project** (identity, links, archived) and **Session Defaults** |
| `membershipDialog_(seed, Title=)` | One subject's own session settings — where a membership diverges from the template |
| `sessionDefaultsGrid_(parent, seed, tagPrefix, IncludeProtocol=)` | **One** field grid shared by both dialogs, so they cannot disagree about what a session setting is. `tagPrefix` (`ProjectDlg_` vs `MembershipDlg_`) is what tells them apart |
| `openProjectFolder_(pth)` | Open one of the project's folders in the file manager, offering to create it when it is not there yet |
| `onUpdateProtocol_()` / `onRevertProtocol_()` | The Protocol menu's version workflow, over `SubjectRoster.updateProtocol` / `revertProtocol` |

## What it does

Pick a project, tick the animals running today, and commit them in one action: each gets a free box and the protocol it last ran, so the common case takes two clicks instead of one dialog and one file browser per animal.

It is also where the roster is maintained — creating projects, copying one whose settings already work into the study that follows it, moving subjects between them, editing the session settings a membership carries, and retiring finished animals.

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

**The four PsychTimer lifecycle callbacks are not here.** `TimerStartFcn`, `TimerRunTimeFcn`, `TimerStopFcn` and `TimerErrorFcn` are still on the roster record, but neither dialog builds a row for them and neither reads them from its seed: they name the trial loop itself, which belongs to the paradigm's code rather than to an operator. A project or membership written here leaves them empty, and the session runs the `ep_TimerFcn_*` built-ins. A lab with a custom loop sets them from a script — `addProject`, `updateProject` and `updateMembership` all still take them — and the project card then reports `custom timer functions` on its **Template** line, which is the only place a hand-set loop is visible.

Every field arrives already filled — from the value most recently used here (a per-field MRU under `ep_RunExpt_Subjects/Recent<Field>`, written only on OK), else the machine preference, else the built-in — and `collect` refuses a blank one. `DefaultProtocol` and `IntanSettingsFile` are the two deliberate exceptions.

## The project info card

`localProjectFields` renders one label/value row per setting: `Status` (archived only), `Investigator`, `IACUC`, `Protocol`, **`Data path`**, **`Video path`**, **`Intan path`**, `Behavior GUI`, and a `Template` row collecting what is left. Below them, the project's links.

The three recording roots are named individually rather than folded into `Template` because a path is the one session default an operator goes looking for — to check where last night's data landed, or to put a settings file beside it. Each is a `uihyperlink` whose `URL` is **left empty**, exactly as the links are: the click routes through `openProjectFolder_`, which offers to create a folder that is not there yet before handing it to `SubjectRoster.openLink`. A missing folder is the ordinary case rather than a fault — a project's roots are configured when the study is set up, and nothing writes to them until the first session runs — so a dead link until an experiment has already been run is the outcome that had to be avoided.

## Defaults that are decisions

- **"Add Checked to Session" REPLACES the session's subject list**, rather than appending. What is ticked is the operator's answer to "who is running", and a leftover animal would keep dispatching trials in its box. The displaced names go in the commit report, and the button and its tool say so in a tooltip.
- **Projects are a `uilistbox`; subjects a `uitable`**, because each subject row carries its own box before commit. **Protocol is read-only in the grid** because `uitable`'s `ColumnFormat` is per-column, so a dropdown there could not offer per-row protocols.
- **Opening with no session window is supported.** The roster is fully browsable; only *Add Checked to Session* needs a session.
- **Opening before a roster file has been chosen is supported too, and is what a fresh install looks like.** The window explains that EPsych keeps no default location and leaves everything off **except** New Project, New Subject, and Import — clicking one of those three is how `ensureRoster_` asks for the file. The prompt loops with two exits (name a file, or close the window): "carry on without one" is never offered, since it would mean filling in a record with nowhere to save it. **Browsing never prompts.**
- **A configured path whose FOLDER is gone** — share moved, drive unmounted — is treated the same way and marked `(folder not found)`. Otherwise it is indistinguishable from a fresh empty roster, and `saveAtomic_` would re-create that dead folder and save into it.
- **The header shows the FULL path plus a Change... button**, redundantly with the toolbar tool and the File menu, because an icon-only toolbar is no help to someone whose roster is not where they expected.
- **Copy... asks the subjects question FIRST**, in a `uiconfirm` — with subjects, or settings only — because that is the one thing the edit dialog cannot show. Then the ordinary dialog opens on a non-colliding `(copy)` name, so nothing is written until OK.
- **Retired members are outside the version workflow entirely**: skipped by every update, left out of the banner and the tooltip, and their Version cell greyed rather than flagged. A finished animal's recorded protocol is the record of what it ran.
- **"Update All in Project" deliberately covers filtered-out members** — the filter is a view, not a scope.
- **Project links, and the three folder rows, render as `uihyperlink`s whose `URL` is left EMPTY on purpose.** The click routes through `SubjectRoster.openLink` so a stored address is re-checked before anything navigates, and a `file:` folder goes to the file manager rather than a browser.
- **"New Subject..." routes through `RunExpt.dispatchAddSubjectFcn_`**, so a lab's custom `FUNCS.AddSubjectFcn` still applies.
- **One grid for two dialogs.** Two hand-maintained field sets are the pair that drifts, and the membership is precisely the record the project's template stamps.

## Usage

```matlab
gui.SubjectManager                 % browse only
gui.SubjectManager(runExptObj)     % with a session to commit into

m = gui.SubjectManager;
m.revealSubject('M001');
```

From the session window: the **Subjects** menu (`Ctrl+B`) or the add-subject toolbar button.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — the engine behind it
- [[epsych.DefaultSubject Class Reference|epsych.DefaultSubject-Class-Reference]] · [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]]
- [[Subjects-and-Projects]] · [[Subject-Roster-Internals]]
- Repo doc: [gui_SubjectManager.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SubjectManager.md)
