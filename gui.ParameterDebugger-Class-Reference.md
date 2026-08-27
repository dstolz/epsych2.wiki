# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.ParameterDebugger` Class Reference

Read and write every parameter a protocol defines, from one window: [obj/+gui/@ParameterDebugger/ParameterDebugger.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ParameterDebugger/ParameterDebugger.m).

This page is the class card. For using it during a session, read [[Running-a-Session]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class ParameterDebugger {
        +RunExpt
        +Rows
        +H
        +IsBusy
        +refresh()
        +readAll()
        +readSelected()
        +readRows(rows, options)
        +writeRow(row, text)
        +fireTrigger()
        +trackSelected(options)
        +assignToBase()
        +copyToClipboard()
        +delete()
    }

    class Parameter {
        +Value
        +Access
        +Type
    }

    class ParameterTracker {
        +addParameters(P)
    }

    class SessionNotes {
        +log(RUNTIME, fmt, ...)$
    }

    class RunExpt {
        +CONFIG
        +RUNTIME
    }

    ParameterDebugger --> Parameter : reads and writes on demand
    ParameterDebugger ..> ParameterTracker : Track Selected opens one
    ParameterDebugger --> RunExpt : sources from CONFIG(i).PROTOCOL.Interfaces
    ParameterDebugger ..> SessionNotes : every write is recorded

    note for ParameterDebugger "Handle class. It NEVER POLLS — every read happens because the operator asked — which is what makes it safe to leave open beside a running experiment."
```

`ParameterDebugger` and `ParameterTracker` are in the `gui` package, `Parameter` in `hw`, `RunExpt` and `SessionNotes` in `epsych`. `$` marks a static.

`Rows` holds one record per table row in table order, `H` the graphics handles, and `IsBusy` is true while a read sweep or a rebuild owns the row list — public so a test can assert the guard is lowered again afterwards. The six row states are the `STATE_*` constants, exposed so a test can assert on an outcome without matching the colour it is painted.

## Colour is the read report

The Value cell's colour says what happened, and nothing else does:

| Colour | Means |
|---|---|
| pale green | The read came back |
| blue | This window wrote the value and it read back as written |
| amber | Written, but it read back **different** — clamping, an `Expression`, a coarse device. Not an error |
| pale red | The read threw |
| grey | Cannot be read at all — write-only, or a buffer skipped by Read All |
| uncoloured | **Never asked.** So "I have not asked yet" never looks like "it came back empty" |

## Where the parameters come from

Each subject's protocol in `RunExpt.CONFIG`, plus the live session's interfaces when a run is in progress.

Before a run these are the **same objects a run will use** — `ExptDispatch` hands `RUNTIME` subject 1's protocol interfaces — which is why the window is useful while a config is merely loaded. Reads then return the design-time values held in the objects, marked **`(offline)`** because no backend was asked.

## The Find box

It narrows the list **as you type** (`ValueChanging`, not on Enter), matching interface, module, and parameter name together. That is affordable precisely because filtering touches only handles already in memory.

Tick **Regex** to give it a pattern instead of a substring; a half-typed one (`Freq[`) leaves the list alone rather than emptying it, since MATLAB's `regexp` accepts those silently and only `patternIncomplete_` notices. `Esc` clears the box before it closes the window.

**A filter change carries the read report over**, matched on the parameter handle — same object, same evidence — while a rebuild still starts clean.

## Methods

| Method | Role |
|---|---|
| `refresh()` | Rebuild the parameter list from the selected source |
| `readAll()` · `readSelected()` · `readRows(rows, options)` | The three ways a read happens — all operator-initiated |
| `writeRow(row, text)` | Parse, write, record a session note, then read back |
| `fireTrigger()` | Fire the trigger parameters among the selected rows |
| `trackSelected(NewPlot=)` | Plot the selected scalars against time in a [[gui.ParameterTracker\|gui.ParameterTracker-Class-Reference]] (`Ctrl+T`). They join the tracker this window opened last, since comparing two values on one axis is the usual reason to track a second; `NewPlot=true` always opens another. A selection holding a buffer or a string tracks what it can and says what it left out |
| `assignToBase()` | Put the selected `hw.Parameter` in the base workspace as `P`, so the command window can take over where this window stops |
| `copyToClipboard()` | The table as tab-separated text — the selection when there is one, otherwise every row |

## Defaults that are decisions

- **It never polls.** Reads happen on a double-click, Read Selected, or Read All (F5). Opening this window cannot perturb the timing of the session it is being used to debug — and [[gui.ParameterTracker|gui.ParameterTracker-Class-Reference]] is where polling lives when you want it.
- **A window of its own, not part of a behavior GUI.** A behavior GUI shows the handful of controls a paradigm needs and is written per experiment; this shows *everything*, including parameters no GUI exposes, and works the same against any protocol on any backend.
- **Read All skips write-only parameters** (whose `get.Value` logs a critical record and returns NaN) **and `Buffer`/`Coefficient Buffer`** — megabytes off the device. Naming one directly always reads it.
- **Typed values go through `str2num` behind a numeric-literal regexp.** This window points at live hardware, and a cell that could `eval` anything would be a trap.
- **Every write is followed by a read-back**, since on a real backend that is the only proof it landed — and the amber state exists to report the honest case where it did not land exactly.
- **Every write is also recorded as a session note.** `epsych.SessionNotes.log` puts it in the live session's `RUNTIME.NOTES`, so a hand-poke to a running rig reaches the data set's `Info.Notes` — *even for a session running with no behavior GUI at all*, which is exactly the session where this window is the only thing an operator has. The **typed** value is what is recorded; what the device actually holds afterwards is the trial record's job. Writes made before a run starts are not recorded, because `RunExpt` replaces its runtime at run start and only writes into the live session reach its files.
- **Sorting and column rearranging are on**, safe only because every callback uses the **data** index `uitable` reports (`Selection`, `evt.Indices`, `InteractionInformation.Row`) and never the display index a header click reorders.

## Usage

```matlab
gui.ParameterDebugger              % finds the open session
gui.ParameterDebugger(protocol)    % or point it at one
```

From the session window: **Help → Parameter Debugger...** (`Ctrl+E`).

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.ParameterTracker Class Reference|gui.ParameterTracker-Class-Reference]] — the polling companion
- [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]] — the polling display component
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] · [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] · [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]]
- [[Running-a-Session]] · [[Troubleshooting]]
- Repo doc: [gui_ParameterDebugger.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDebugger.md)
