# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.SubjectManager` Class Reference

The Subjects & Projects window — the operator's entry point for session subjects: [obj/+gui/@SubjectManager/SubjectManager.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SubjectManager/SubjectManager.m).

This page is the class card. For the operator's workflow, read [[Subjects-and-Projects]]; for the engine, [[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class SubjectManager {
        +Roster
        +refresh()
        -ensureRoster_()
        -sessionDefaultsGrid_()
    }

    class SubjectRoster {
        +Subjects
        +Projects
        +Memberships
        +assignToSession(runExpt, ids, options)
        +copyProject(...)
        +protocolStatus(...)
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

    note for SubjectManager "Handle class that lays out controls and renders what the engine returns — it holds NO state of its own. Every callback ends in refresh."
```

`SubjectManager` is in the `gui` package; the others are in `epsych`.

## Properties

| Property | Role |
|---|---|
| `Roster` | The `epsych.SubjectRoster` being displayed. **All state lives there** |

## What it does

Pick a project, tick the animals running today, and commit them in one action: each gets a free box and the protocol it last ran, so the common case takes two clicks instead of one dialog and one file browser per animal.

It is also where the roster is maintained — creating projects, copying one whose settings already work into the study that follows it, moving subjects between them, editing the session settings a membership carries, and retiring finished animals.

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
- **Project links render as `uihyperlink`s whose `URL` is left EMPTY on purpose.** The click routes through `SubjectRoster.openLink` so a stored address is re-checked before anything navigates, and a `file:` folder goes to the file manager rather than a browser.
- **"New Subject..." routes through `RunExpt.dispatchAddSubjectFcn_`**, so a lab's custom `FUNCS.AddSubjectFcn` still applies.

## Usage

```matlab
gui.SubjectManager                 % browse only
gui.SubjectManager(runExptObj)     % with a session to commit into
```

From the session window: the **Subjects** menu (`Ctrl+B`) or the add-subject toolbar button.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — the engine behind it
- [[epsych.DefaultSubject Class Reference|epsych.DefaultSubject-Class-Reference]] · [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]]
- [[Subjects-and-Projects]] · [[Subject-Roster-Internals]]
- Repo doc: [gui_SubjectManager.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SubjectManager.md)
