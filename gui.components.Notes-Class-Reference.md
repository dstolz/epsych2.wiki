# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Notes` Class Reference

A line of notes, stamped with the trial it was typed on, saved with the data: [obj/+gui/+components/@Notes/Notes.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40Notes/Notes.m).

This page is the class card. For the component in a GUI, with a screenshot, see [[Behavior-GUI-Components]]; for the store behind it, [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class PopOut {
        <<abstract>>
        +popOut()
        +hasPopOut()
        +PopOutSize
        #createPopOut_(container)*
        #popOutHostContainer_()*
    }

    class Notes {
        +Editable
        +TimeStamp
        +FontSize
        +IsButtonOnly
        +Parent
        +Store
        +GridH
        +LogH
        +EntryH
        +CommitH
        +OpenH
        +ContextMenu
        +hl_Notes
        +commit()
        +addNote(text)
        +clearNotes()
        +setEditable(tf)
        +delete()
        #createPopOut_(container)
        #popOutHostContainer_()
        -resolveStore_(source)
        -buildButton_(parent, text)
        -buildUI_(parent, placeholder)
        -createContextMenu_()
        -refresh_()
        -onLogEdited_()
        -applyReviewMode_()
        -loadPreferences_()
        -savePreferences_()
    }

    class SessionNotes {
        +Records
        +add(text)
        +render(TimeStamp)
    }

    class Runtime {
        +NOTES
        +ReviewMode
    }

    PopOut <|-- Notes
    Notes --> SessionNotes : Store — writes and renders
    SessionNotes --> Notes : NotesChanged
    Runtime "1" o-- "1" SessionNotes : NOTES
    Notes ..> Runtime : reads NOTES and ReviewMode at construction

    note for Notes "Stores nothing. Any number of instances over one store stay in step through NotesChanged, so an embedded panel and its pop-out are one log."
```

`Notes` and `PopOut` are in the `gui` package, `SessionNotes` and `Runtime` in `epsych`; the diagram drops the prefixes.

## Inheritance

| Superclass | Buys |
|---|---|
| [`gui.PopOut`](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md) | The right-click **Open in Separate Window** item and the `popOut` method — a second instance over the same store, with its own graphics, listeners, and preference key. In the `ButtonOnly` form this is not a convenience but the whole mechanism: the button's click *is* `popOut()` |

## Constructor

```matlab
obj = gui.components.Notes(source, container, Name=Value)
```

`source` is polymorphic, and `resolveStore_` decides what the component writes to:

| `source` | Store |
|---|---|
| `epsych.Runtime` | The runtime's own `RUNTIME.NOTES`, created on demand if absent. Also picks up `RUNTIME.ReviewMode` |
| `epsych.SessionNotes` | That store, shared as given |
| `[]` or anything else | A private store owned by this component, with a level-2 log line saying the notes are not attached to a data file — so the component still works in a demo or a test with no session behind it |

| Option | Default | Meaning |
|---|---|---|
| `Subject` | `0` | Tag these notes with one subject index; `0` is the whole session. A tagged note is written only into that subject's data file |
| `TimeStamp` | `"elapsed"` | `"elapsed"` (since session start), `"clock"` (wall clock), or `"none"` (trial number alone) |
| `Editable` | `false` | Start with the log box hand-editable. A setting saved for this `PreferenceTag` takes precedence |
| `FontSize` | `12` | Points, for the log and the entry field |
| `Placeholder` | `'Add a note...'` | Grey prompt in the empty entry field |
| `ButtonOnly` | `false` | Build just a button that opens the notes in a window of their own |
| `Text` | `'Notes'` | Label on that button |
| `PreferenceTag` | host figure's `Tag`/`Name` | Key the *Editable* setting is remembered under |

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Editable` | Dependent | Whether the log box can be typed in. Setting it routes through `setEditable` |
| `TimeStamp` | Dependent | Stamp format; assigning re-renders |
| `FontSize` | Dependent | Points for the log and entry field |
| `IsButtonOnly` | Dependent | True when this instance is just a button |
| `Parent` | `SetAccess = private` | The container supplied at construction |
| `Store` | `SetAccess = private` | The `epsych.SessionNotes` the notes are kept in |
| `GridH`, `LogH`, `EntryH`, `CommitH` | `SetAccess = private` | The layout, the `uitextarea` log, the entry field, the commit button |
| `OpenH` | `SetAccess = private` | The opening button — button form only |
| `ContextMenu` | `SetAccess = private` | The right-click menu; host GUIs may append items |
| `hl_Notes` | `SetAccess = private` | Listener on the store's `NotesChanged` |

`PopOutSize` is set to `[520 420]` rather than the inherited `780×560`, which is a window sized for a plot: a notes window that large just holds whitespace.

## Methods

| Method | Role |
|---|---|
| `commit()` | Commit the entry field's text, as tapping `Enter` does. Returns the record stored |
| `addNote(text)` | Add a note programmatically, with this component's `Subject` tag |
| `clearNotes()` | Discard every note in the store |
| `setEditable(tf)` | Turn hand-editing of the log on or off, and remember it |
| `delete()` | Releases the store listener and the context menu; the graphics go with their parent |

## The right-click menu

**Editable** · **Copy All** (the whole log to the clipboard, for a notebook entry) · **Clear Notes...** (confirmed first) · **Open in Separate Window** · and, in a window the component has to itself, **Keep Window on Top**.

## The two forms

**Panel** — the log, the entry field, and the commit button, in whatever container the GUI hands over. The log box fills the row the layout gives it: a `'1x'` row gets a full-height log, a fixed 90 px row a three-line one. There is no size to set.

**Button** — `ButtonOnly=true` builds a single button and nothing else, and returns early: no log, no preferences, no listener, because the pop-out it opens is the display. That pop-out is the ordinary `gui.PopOut` path over the **same store**, so it opens showing every note the session already has, anything typed into it is a session note saved with the data, it remembers where it was put, pins on top, raises rather than duplicating, and closes with the GUI that owns the button.

Both forms can coexist, and so can any number of panels: they are views over one store, kept in step by `NotesChanged`.

## Defaults that are decisions

- **The log is read-only until *Editable* is ticked.** The log is a record; making it typeable is a deliberate act, remembered per host GUI so a rig that wants a hand-editable log gets one every session. Once edited, that text is what is saved — the store re-parses `Records` from it.
- **`TimeStamp` and `Subject` are programmatic only.** The stamp format and who a note is about are the paradigm's decisions, not something an operator should be able to change mid-session; only *Editable* is on the menu.
- **`Subject = 0`** — session-wide — because there is one behavior GUI per session, not one per subject.
- **A review stands down.** With `RUNTIME.ReviewMode` set, the entry field and commit button are disabled with a tooltip saying why, and *Editable* is refused. A review shows the record the file was saved with, and nothing here can reach that file.
- **No size option for the log.** A component that fought its host layout for height would be wrong in every GUI but the one it was tuned for.
- **`[]` as a source is not an error.** A component with no session behind it logs at level 2 and keeps a private store, so a demo, a smoke test, or a builder preview still runs.

## From gui.BehaviorGUI

```matlab
obj.add('gui.components.Notes', g);                                   % the panel; fills its row
obj.add('gui.components.Notes', g, TimeStamp="clock", Subject=2);     % wall clock, tagged to box 2
obj.add('gui.components.Notes', toolRow, ButtonOnly=true);                       % one button; the window is the notes
```

Both helpers register the component for teardown. `gui.BehaviorBuilder` carries **Session Notes** on its palette under *Add-ons*, where the `ButtonOnly` form is the one case that clears a region's pop-out flag — that button already opens the window a pop-out button would.

## Usage

Standalone, over a store of its own:

```matlab
fig = uifigure('Name','Notes');
g   = uigridlayout(fig, [1 1]);
N   = gui.components.Notes([], g);            % private store; nothing is attached to a file
N.addNote('bench test');
```

Over a live session, with a second view:

```matlab
panel  = gui.components.Notes(RUNTIME, g);    % writes to RUNTIME.NOTES
window = panel.popOut();           % same store, own graphics — both show one log
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — the store behind it
- [[Behavior-GUI-Components]] — the component with a screenshot, among the rest of the parts list
- [[Building-a-Behavior-GUI]] — `add` and the `ButtonOnly` form
- [[Data-and-Save-Functions]] — where the notes land in a saved file
- Repo doc: [gui_Notes.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_Notes.md)
