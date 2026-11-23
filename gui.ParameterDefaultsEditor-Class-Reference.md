# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.ParameterDefaultsEditor` Class Reference

The window for one subject's parameter defaults in one project — values that replace the protocol's for that subject every time Run or Preview is pressed: [obj/+gui/@ParameterDefaultsEditor/ParameterDefaultsEditor.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ParameterDefaultsEditor/ParameterDefaultsEditor.m).

This page is the class card. For where the window is opened from, read [[Subjects-and-Projects]] and [[gui.SubjectManager|gui.SubjectManager-Class-Reference]]; for how a default reaches a run, the `epsych.ParameterDefaults` repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [Events](#events)
- [The table](#the-table)
- [Copying values](#copying-values)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class ParameterDefaultsEditor {
        +Roster
        +SubjectID
        +ProjectID
        +Protocol
        +ProtocolFile
        +Rows
        +IsModified
        +DefaultsSaved
        +open(roster, subjectId, projectId, options)$
        +setDefault(param, text)
        +setBound(param, which, text)
        +clearDefaults(params)
        +copyFromSession()
        +copyFromDataFile(file)
        +collect()
        +save()
        +close()
    }

    class ParameterDefaults {
        +parameters(protocol, options)$
        +check(d, P)$
        +parseValue(text, P)$
        +validate(D)$
        +readSession(runExpt, name, T)$
        +latestDataFile(name, options)$
        +readDataFile(file, T)$
    }

    class SubjectRoster {
        +parameterDefaults(sid, pid)
        +setParameterDefaults(sid, pid, D)
        +lastProtocol(sid, pid)
    }

    class Protocol
    class RunExpt
    class SubjectManager

    SubjectManager ..> ParameterDefaultsEditor : opens it, listens for DefaultsSaved
    ParameterDefaultsEditor --> SubjectRoster : reads and writes the membership's defaults
    ParameterDefaultsEditor ..> ParameterDefaults : every check, parse and read
    ParameterDefaultsEditor --> Protocol : the rows come from the membership's protocol
    ParameterDefaultsEditor --> RunExpt : Copy from Session reads it

    note for ParameterDefaultsEditor "Handle class. One window per membership: open() raises the window already open rather than building a second that could overwrite its edits."
```

`ParameterDefaultsEditor` and `SubjectManager` are in the `gui` package; the others are in `epsych`. The diagram drops the prefixes. `$` marks a static; `DefaultsSaved` is an event, not a property.

## Properties

All `SetAccess = private`.

| Property | Role |
|---|---|
| `Roster` | The `epsych.SubjectRoster` holding the membership |
| `SubjectID` · `ProjectID` | The membership, resolved from whatever name or ID was passed |
| `SubjectName` · `ProjectName` | The same, for display |
| `RunExpt` | The session window Copy from Session reads. Defaults to `epsych.SelfTest.findActiveRunExpt()` |
| `Protocol` | The `epsych.Protocol` the rows come from, or `[]` when there is none to load |
| `ProtocolFile` | Its path; `''` when the subject has no remembered protocol and the project no default |
| `ProtocolText` | What the header says about the protocol — its version, that it is **held** on an older one, or why nothing loaded |
| `Rows` | One struct per row: the parameter, its eligibility, the protocol's value and range, and this subject's `Value`/`Min`/`Max`, plus where an unsaved value came from (`Origin`) and what is wrong with it (`Problem`) |
| `IsModified` | Unsaved edits exist. Enables Save and puts `*` in the window title |
| `H` | Graphics handles |

## Methods

| Method | Role |
|---|---|
| `open(roster, subjectId, projectId, RunExpt=, Visible=)` *(static)* | Show the editor for one membership, raising the window already open for it. Prefer this over the constructor |
| `gui.ParameterDefaultsEditor(roster, subjectId, projectId, ...)` | Build one. Throws `gui:ParameterDefaultsEditor:NoSuchSubject`, `:NoSuchProject`, or `:NoMembership` — the defaults live on the membership, so a subject outside the project has nowhere to keep them |
| `setDefault(param, text)` | Exactly what typing into the Default column does; blank text clears. Returns `[ok, message]`, and a refused value changes nothing |
| `setBound(param, 'Min'\|'Max', text)` | The same for one bound; blank clears |
| `clearDefaults(params)` | Blank the named rows — value and bounds — or every row when `params` is empty |
| `copyFromSession()` | Copy from Session; returns a report (`Copied`, `Kept`, `Failed`, `Message`) |
| `copyFromDataFile(file)` | Copy from a saved session; `''` finds the subject's latest. The report also names the `File` |
| `collect()` | The rows that set something, as the records the roster stores |
| `save()` | `epsych.ParameterDefaults.validate`, then `SubjectRoster.setParameterDefaults`, which replaces the membership's whole set. Fires `DefaultsSaved` |
| `close()` | Close, asking Save / Discard / Cancel when there are unsaved edits and the window is on screen |

`param` is a row index, a key (`Interface|Module|Name`), `Module.Name`, or a `Name` that is unique in the list. The editing methods are public so a script — or a test — can do what the table does.

## Events

| Event | Fired when |
|---|---|
| `DefaultsSaved` | `save()` wrote the roster. `gui.SubjectManager` listens, one listener per editor however often it is raised, and repaints — its Settings column appends `+ N defaults` |

## The table

| Column | Holds |
|---|---|
| Parameter | `Module.Name` |
| Unit | |
| Protocol | The protocol's value, its levels for a roved parameter, or `random a – b` for a randomized one |
| Protocol Range | The protocol's `Min – Max` |
| **Default** | This subject's value; blank = the protocol's |
| **Min**, **Max** | This subject's bounds; blank = the protocol's |
| Notes | Why a cell is greyed, `roved ×N`, `paired: X`, `hidden`, where a value came from, or what is wrong with it |

The rows are `epsych.ParameterDefaults.parameters(protocol)` — every parameter a default can mean something on — followed by one row for each stored default the protocol no longer has. A saved default is bold on blue; one typed or copied since the last save is bold on green. A cell that cannot take anything — a randomized parameter's Default, a Boolean's Min and Max — is greyed rather than hidden, so every row reads the same way across. A default whose parameter is gone, or that no longer passes `check`, is listed in orange and skipped at Run; such a row can only be cleared, since there is nothing to check a new value against.

The filter box narrows by name as you type — a plain case-insensitive `contains`, never a regex. **Only parameters with defaults** and **Show hidden parameters** narrow it further. Hidden parameters are offered because they take defaults too: each run starts them at their first value.

**Reset Selected to Protocol** and **Reset All to Protocol** blank rows; neither writes anything until Save.

## Copying values

Both copies take only what **differs from the protocol**, so a copy never turns every parameter into a default, and neither ever clears a default the operator set — one whose parameter matches the protocol in the source is left alone and named on the status line. Roved parameters are never copied: one trial's level is not the list.

- **Copy from Session** — `epsych.ParameterDefaults.readSession`: values **and** bounds from the running or just-stopped session. Refused until the subject has run in it, since before that the session holds nothing but the protocol.
- **Copy from Last Data File...** — `latestDataFile` (through `epsych.SessionFiles`, so every data root the subject could have used, skipping Preview runs and recovery copies), then `readDataFile`: the last filled trial's values only, since bounds are not in the data. The window **names the file** — date and trial count — before copying, with *Choose Another File...* beside it, because the newest session is not always the right one for a subject in two projects.

Numbers read from either source are rounded to 7 significant digits before they are compared or stored: a hardware read comes back through single precision, and `0.1` arriving as `0.100000001490116` would otherwise read as a difference.

## Defaults that are decisions

- **The protocol is the membership's, loaded the way `assignToSession` would load it** — including out of the version archive (`Protocol.loadVersion`) when the membership is held on an older version. A default edited against the file's current content would be checked against parameters the subject does not run.
- **Nothing is written until Save** (`Ctrl+S`). A save while a session runs changes the next Run, not the one in progress, and the status line says so.
- **Every edit is checked on entry** by `epsych.ParameterDefaults.check` — type, whole numbers for an Integer, inside the range after this row's own bounds, a paired parameter's level count. A refused edit is put back by repainting from `Rows`, which the refusal left alone. Typed numbers go through `str2double`, never `eval`.
- **Copy from Last Data File is refused while a session runs.** Finding the latest file reads the subject's folders on the thread the trial loop's timer runs on — the same gate `gui.SessionBrowser` keeps, through `gui.SessionBrowser.sessionIsRunning`.
- **The filter keeps keystrokes in a private field** rather than writing the edit field's `Value` from `ValueChangingFcn`, which re-renders the field mid-edit and drops characters (the trap `gui.SubjectManager` documents).
- **The table is not sortable.** Every callback maps a table row through the display index the repaint wrote, not an order a header click could make.
- **Only the window position is remembered** (`epsych2_gui_ParameterDefaultsEditor`). The defaults themselves are the roster's.

## Usage

```matlab
E = gui.ParameterDefaultsEditor.open(epsych.SubjectRoster, 'M001', 'Tone Detection');

% what the table does, from a script
[ok, msg] = E.setDefault('Behavior.Depth', '-12');
E.setBound('Behavior.Depth', 'Min', '-40');
E.save();
```

From **Subjects & Projects**: right-click a subject, **Parameter Defaults for This Row...**, or select one and use **Subject → Parameter Defaults...** (also a toolbar tool). All need a project selected, because the defaults belong to the membership.

| Key | Action |
|---|---|
| `Ctrl+S` | Save |
| `Ctrl+F` | Focus the filter |
| `Esc` | Close (asking about unsaved edits) |

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.ParameterDefaults Class Reference|epsych.ParameterDefaults-Class-Reference]] — the headless half: every check, parse and read this window makes
- [[gui.SubjectManager Class Reference|gui.SubjectManager-Class-Reference]] — where it is opened from
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — where the defaults are stored, on the membership
- [[gui.SessionBrowser Class Reference|gui.SessionBrowser-Class-Reference]] — the same "only between sessions" gate, for a subject's data files
- [[Subjects-and-Projects]]
- Repo docs: [gui_ParameterDefaultsEditor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDefaultsEditor.md) · [epsych_ParameterDefaults.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ParameterDefaults.md)
