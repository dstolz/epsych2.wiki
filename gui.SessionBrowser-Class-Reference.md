# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.SessionBrowser` Class Reference

One subject's saved sessions in a sortable table, with a button that reopens the selected one in its behavior GUI: [obj/+gui/@SessionBrowser/SessionBrowser.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SessionBrowser/SessionBrowser.m).

This page is the class card. For the operator's side of reviewing, read [[Running-a-Session]] and [[Subjects-and-Projects]]; for how files are found and described, the `epsych.SessionFiles` repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [Only between sessions](#only-between-sessions)
- [The table](#the-table)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class SessionBrowser {
        +SubjectName
        +Locations
        +Sessions
        +RunExpt
        +H
        +rescan()
        +review(row)
        +sessionIsRunning(runExpt)$
    }

    class SessionFiles {
        +locations(name, options)$
        +scan(names, options)$
    }

    class ReviewSession {
        +ReviewSession(file)
    }

    class RunExpt {
        +STATE
    }

    class SubjectManager
    class SubjectRoster

    SubjectManager ..> SessionBrowser : View Data Files...
    SessionBrowser ..> SessionFiles : finds and describes the files
    SessionFiles --> SubjectRoster : project and membership data paths, former names
    SessionBrowser ..> ReviewSession : Review Session hands it the file
    SessionBrowser --> RunExpt : PostSet listener on STATE

    note for SessionBrowser "Handle class. One window per subject: asking again for the same animal replaces it. Refused while a session is RUNNING or POSTRUN."
```

`SessionBrowser` and `SubjectManager` are in the `gui` package; the others are in `epsych`. The diagram drops the prefixes. `$` marks a static.

## Properties

All `SetAccess = private`.

| Property | Role |
|---|---|
| `SubjectName` | Whose sessions these are — the roster's `Name` |
| `Locations` | Where they were looked for: `epsych.SessionFiles.locations`' struct of `Names` (current and former), `Roots`, `VideoRoots`, and `RecoveryDir` |
| `Sessions` | The table `epsych.SessionFiles.scan` returned, newest first, in **data** order. Every row index this class takes or reports is into this table, never into the sorted view the operator sees |
| `RunExpt` | The session window being followed, or `[]` |
| `H` | Graphics handles |

## Methods

| Method | Role |
|---|---|
| `gui.SessionBrowser(subjectName, Roster=, RunExpt=, Visible=)` | Open the browser for one subject, replacing a window already open for it. `Roster = []` looks only in the rig's own data path; `RunExpt` defaults to the session window that is open. Throws `gui:SessionBrowser:SessionRunning` during a run |
| `rescan()` | Look again and redraw, keeping the selected file selected when it is still there. Cheap after the first time: `epsych.SessionFiles` re-reads only files whose size or modification time changed. Cancellable from its progress dialog |
| `review(row)` | Open `Sessions(row,:)` with `epsych.ReviewSession` — default the selected row. A row with no trials or an unreadable file, or a file moved since the scan, is refused with the reason |
| `sessionIsRunning(runExpt)` *(static)* | True while a session is `RUNNING` or `POSTRUN` — the states in which `RunExpt` itself refuses configuration changes. Passed `[]` or a deleted object it asks whichever session window is open, so a caller bound to no session cannot mistake "not told" for "stopped". Also used by `gui.ParameterDefaultsEditor` and `gui.SubjectManager` |

## Only between sessions

Describing a subject's files loads each one on the MATLAB thread, and the trial loop is a timer on that same thread — a scan during a session holds up trial dispatch for as long as it takes. So the gate is enforced in three places, each for a reason:

| Where | Why |
|---|---|
| `gui.SubjectManager`'s **View Data Files...** item | Greyed, with "(not while a session runs)", when the context menu **opens** — the manager is never told when a session starts, so a state read at its last refresh could be minutes stale |
| The constructor | Throws `gui:SessionBrowser:SessionRunning`, so a script cannot open one mid-run either |
| `review` and `rescan` | A stale button or a script fails closed rather than trusting `Enable` |

An open window follows the session through a `PostSet` listener on `epsych.RunExpt.STATE`, which is `SetObservable` for it: when a run starts, Review, Rescan and the recovery checkbox grey out and a banner says why; when it stops, they come back. The listener runs inside RunExpt's own state change, so it stays cheap and never lets an error escape into the session.

`RunExpt`'s own **Review Saved Session...** (`Ctrl+K`) stays available during a run on purpose: that is one file, chosen deliberately, not a folder read end to end.

## The table

| Column | Shows |
|---|---|
| Date | Session start, with the weekday |
| Start | Time of day it started |
| Duration | Start to the last completed trial |
| Trials | Completed trials recorded |
| Box | The box it ran in; blank for files that do not say |
| Paradigm | The protocol's trial function |
| Video | A recording made alongside it was found |
| Source | `Saved` or `Recovery`, with `(preview)` for a Preview run |
| Review | What opening it gives: **Full** (the file carries its protocol, so the paradigm's controls come back), **Data only**, **No trials**, or **Unreadable** |
| File | File name |

The pane under the table holds what the table has no room for: the full path, start and end, box, paradigm, protocol and EPsych versions, the video's path, what a review will show, and the operator's session notes. Right-click selects the row under the pointer, then offers **Review Session**, **Copy File Path**, and **Show in Folder** (through `epsych.SubjectRoster.openLink`).

The status line names the folders searched; its tooltip lists them all, plus any root that **could not be reached**, which turns the line amber. Otherwise an unmounted share would look exactly like a subject with no sessions. An empty list says where it looked instead of being blank, and points at Review Saved Session... for a file saved somewhere none of these roots point.

## Defaults that are decisions

- **Date and Trials are typed columns; Start, Duration and Box are fixed-width text.** A typed column shows an unknown as `NaN`, which every legacy file would put in its Box cell, and fixed width keeps a text sort the numeric one (`" 2"` before `"10"`, `"09:05"` before `"10:22"`).
- **Every action uses the data row** `uitable` reports (`Selection`, `InteractionInformation.Row`), never the display row a header click reorders — so sorting can never make an action land on the wrong file. Row styles follow their data row through a sort for the same reason.
- **Unreviewable rows are greyed, not hidden.** A session that recorded nothing, or a damaged file, is still part of the animal's history. Recovery rows are italic.
- **Crash-recovery files are off by default** (*Include crash-recovery files*, remembered as `ep_RunExpt_Subjects/SessionBrowserRecovery`). A session that saved normally has a recovery copy too, so they would double the list — but they are the only record of a Preview run, a crash, or a declined save, which is when someone comes looking.
- **One window per subject.** A second request means "show me again", and the fresh window also picks up a roster edited since the first.
- **The browser stays open after a review**, so several sessions can be compared side by side. Before opening one it turns off the session window's Always On Top, which would otherwise sit over the review's windows.
- **Alerts fall back to the log on a hidden figure.** `uialert` refuses one, and `review` is public — a script driving a window it never showed gets the reason, not a second error.

## Usage

```matlab
gui.SessionBrowser("M001")                                   % the rig's data path only
gui.SessionBrowser("M001", Roster = epsych.SubjectRoster)    % plus every project's
```

From **Subjects & Projects**: right-click a subject, **View Data Files...**.

| Key | Action |
|---|---|
| `Enter` (or double-click) | Review the selected session |
| `F5` | Rescan |
| `Esc` | Close |

The window position is remembered under `epsych2_gui_SessionBrowser`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SessionFiles Class Reference|epsych.SessionFiles-Class-Reference]] — the headless scan behind this window
- [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]] — what Review opens
- [[gui.SubjectManager Class Reference|gui.SubjectManager-Class-Reference]] — where the window is opened from
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] · [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] · [[epsych.SessionSnapshot Class Reference|epsych.SessionSnapshot-Class-Reference]]
- [[Running-a-Session]] · [[Subjects-and-Projects]]
- Repo docs: [gui_SessionBrowser.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionBrowser.md) · [epsych_SessionFiles.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SessionFiles.md)
