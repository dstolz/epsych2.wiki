# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Parameter_Control` Class Reference

Binds one `hw.Parameter` to a small labelled UI control: [obj/+gui/+components/Parameter_Control.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/Parameter_Control.m).

This page is the class card. For the operator's view of staged and committed edits, read [[Parameter-Files-and-Phases]]; for it in a GUI, with a screenshot, [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class Parameter_Control {
        +handle
        +parent
        +Parameter
        +type
        +BoundProperty
        +autoCommit
        +Value
        +Values
        +Text
        +ValueUpdated
        +h_label
        +h_uiobj
        +h_uiobj2
        +container
        +Runtime
        +PreUpdateFcn
        +EvaluatorFcn
        +setEnabled(tf)
        +addDependent(ctrl)
    }

    class Parameter {
        +Value
        +Values
        +Min
        +Max
        +isRandom
        +Expression
    }

    class Parameter_Update {
        +commit button
    }

    class SessionNotes {
        +log(RUNTIME, text, varargin)$
    }

    Parameter_Control --> Parameter : binds one property
    Parameter_Update --> Parameter_Control : commits the staged ones
    Parameter_Control ..> SessionNotes : records an autoCommit edit

    note for Parameter_Control "handle & matlab.mixin.SetGet. It SEATS ITS WIDGET ONCE at construction and then waits for a PostSet — so whatever it seats from is what it shows until the parameter is written."
```

`Parameter_Control` and `Parameter_Update` are in the `gui` package, `Parameter` is `hw.Parameter` and `SessionNotes` is `epsych.SessionNotes`.

## The control types

| `Type` | Widget |
|---|---|
| `editfield` (default) | Numeric edit field with a label |
| `range` | A label plus **two** numeric fields on **one row**, editing `Min` and `Max` together |
| `dropdown` | Dropdown with a label |
| `checkbox` | Checkbox |
| `toggle` | State button |
| `readonly` | Label showing `Parameter.ValueStr` |
| `momentary` | Push button |
| `stimtype` | Stimulus-type picker |

A `range` control binds the **virtual** property `MinMax`, so its `Value` is the `[Min Max]` pair and one row replaces the two separate `BoundProperty='Min'` / `='Max'` controls.

## Properties

### Immutable

| Property | Role |
|---|---|
| `handle`, `parent`, `Parameter` | The graphics object, its container, and the bound parameter |
| `type` | One of the eight above |
| `BoundProperty` | Which `hw.Parameter` field is bound: `Value`, `Values`, `Min`, `Max`, `MinMax`, `isRandom`, `Expression`, `Description`, `Unit`, `Format` |
| `autoCommit` | Whether edits are written to the parameter immediately |

### Observable

`Value`, `Values`, `Text`, and the five colours: `colorNormal`, `colorOnUpdate` (green), `colorOnUpdateAuto` (blue), `colorOnUpdateExternal` (amber), `colorOnError` (red). `ValueUpdated` is `SetAccess = protected` and flags a staged edit.

### Wiring

| Property | Role |
|---|---|
| `Runtime` | Optional `epsych.Runtime`. **See the warning below** |
| `PreUpdateFcn` / `PreUpdateFcnArgs` | Called before a value update |
| `EvaluatorFcn` / `EvaluatorArgs` | Custom validation, called as `[VALUE, SUCCESS] = EvaluatorFcn(OBJ, EVENT, PARAMETER, EXTRAARGS...)`. `VALUE` is written back to the UI, `SUCCESS` controls the error colouring |
| `PostUpdateFcn` / `PostUpdateFcnArgs` | Called after a value update. A single slot a paradigm may already own, which is why dependency gating does **not** build on it |

## Enabling and greying

One control can grey another out, for a setting that only means something while a governing switch is on:

```matlab
hCatch = gui.components.Parameter_Control(layout, pCatchEnabled, Type='checkbox');
gui.components.Parameter_Control(layout, pCatchRate, EnabledBy=hCatch);
```

`EnabledBy` greys the new control while the governor reads false, `DisabledBy` while it reads true. Either is re-applied on **every** change to the governor — from the operator *or* from the parameter, so a phase load moves the greying with it. `setEnabled` does the same by hand, and `addDependent` wires a governor after the fact.

The dependent is **greyed rather than hidden**, so the configuration that resumes when the governor flips back stays readable. Greying covers every widget the control owns **and its label** — a `range` control owns two entry fields, and a greyed field beside a black label reads as an oversight.

Enable is the **AND of two independent gates**, held in separate fields:

| Gate | Set by | Closes when |
|---|---|---|
| Interface mode | a `mode` `PostSet` listener on the parameter's interface | the hardware is `Idle`/`Standby` |
| Dependency | `EnabledBy` / `DisabledBy` / `setEnabled` | the governor says so |

They must stay apart: were they one flag, ungating a control would light it up over an idle rig, and starting the rig would light up a control the operator had gated off.

## Session notes

An `autoCommit` edit is recorded into the session's note store through `epsych.SessionNotes.log`, so what the operator changed is in every subject's data file whether or not the GUI shows a `gui.components.Notes` component:

| Edit | Entry |
|---|---|
| A `Value` binding | `Updated Depth: 10 dB -> 15 dB` — formatted through the parameter's own `Format` and `Unit`, so both ends read like the control does |
| Any other `BoundProperty` | `Updated Depth.Min: 5 -> 10` — plain, matching `boundValueText` |
| A `stimtype` pick | `Updated Stim: stimgen.Tone` |

Four gates decide whether an entry is written at all, and each is a decision:

- **No `Runtime`, no note.** `addButton`'s self-clearing session toggles deliberately carry no `Runtime`; they are momentary, not a setting worth a record.
- **A trigger records nothing.** `Parameter.isTrigger` has no lasting value to report.
- **An edit that changed nothing records nothing**, gated on `isequal` — *not* `isequaln`, because it must match the gate the commit itself ran on (`ValueUpdated` is set with `isequal`), or a committed `NaN` — the write most worth a record — would be the one that goes unrecorded.
- **The parameter is never read back to build the note.** `value_changed` keeps `prevValue` from the read it was already making; a second read is a device round trip that rethrows what the backend throws, and would let the record of a successful write fail the write that had already landed. What is recorded is the value **requested**; what the device holds after clamping or an `Expression` is the trial record's job.

`logCommit_` itself is wrapped in a `try` that logs at verbosity 3 — the note must never be the thing that breaks the commit.

## Defaults that are decisions

- **The widget seats once, at construction, and then waits for a `PostSet`.** Whatever it seats from is what it shows until the parameter is written — which is why `epsych.ReviewSession` must seat its controls from the trial the session *ended* on rather than from the protocol's design-time value.
- **`initialWidgetValue_` clamps the seed into the field's own `Limits`, but never the parameter.** A stored value outside its bounds is routine, not corruption: `hw.Parameter` clamps on write and not on read, so a backend read-back, a protocol saved while a device reported 0, or a `Min`/`Max` edited after the value was set all produce one (`cl_AppetitiveDetection`'s `StimDelay` ships `Value = 0` with `Min = 400`). `uieditfield` rejects such a value outright, and one such parameter used to abort the whole `build`, taking every control after it down with it.
- **Edits are staged by default** (`autoCommit = false`) and applied together at a `gui.components.Parameter_Update` button, so a half-typed number never reaches an animal mid-trial.
- **Colour encodes provenance**: green for a staged operator edit, blue for an auto-committed one, amber for a change that came from elsewhere, red for a rejected one.
- **The control greys itself at `Idle`/`Standby`** via a `mode` `PostSet` listener on the parameter's interface. That listener is why a review moves its backends `Standby → Idle` only *after* the window is built — `mode` is `AbortSet`, so a control built at `Idle` would never see the transition.
- **Dependency gating re-applies from `runPostUpdateFcn`, not from `PostUpdateFcn`.** `PostUpdateFcn` is a single slot a paradigm may already be using for something else, so gating must not be built on top of it; `runPostUpdateFcn` is the shared seam both the operator-edit and external-write paths already run through, which is what makes a phase load move the greying with it.
- **A dependent deleted before its governor is dropped from the list**, not skipped. A governing control outlives the panel a dependent was torn down with, and the list would otherwise accumulate stale entries for the whole session.

> ⚠️ **Set `Runtime` on an `autoCommit` **Value** control, or the edit silently reverts.** Without it the edit lives only on the `hw.Parameter`: the dispatcher re-applies the stale trial-table value at the next trial boundary, and a phase save records the table value — reverting the edit both ways. Leave it **empty** for session-control toggles (Reminder, Deliver Trials, …), which rely on that same table re-assert to self-clear.

## Usage

```matlab
gui.components.Parameter_Control(layout, p);                              % numeric edit field
gui.components.Parameter_Control(layout, p, Type='dropdown');
gui.components.Parameter_Control(layout, p, Type='range', autoCommit=true, ...
    Text='Stimulus Delay (ms):');                              % Min and Max on one row
```

From a behavior GUI, `obj.addControl(parent, 'ParamName', Text='...')` builds and registers one, choosing the type automatically.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — what it binds
- [[gui.components.Parameter_Update Class Reference|gui.components.Parameter_Update-Class-Reference]] — the commit button
- [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]] — the read-only polled counterpart
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — where an `autoCommit` edit is recorded
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]] · [[GUI-Framework-Internals]]
- Repo doc: [Parameter_Control.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Control.md)
