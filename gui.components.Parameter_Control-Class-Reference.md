# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Parameter_Control` Class Reference

Binds one `hw.Parameter` to a small labelled UI control: [obj/+gui/+components/Parameter_Control.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/Parameter_Control.m).

This page is the class card. For the operator's view of staged and committed edits, read [[Parameter-Files-and-Phases]]; for it in a GUI, with a screenshot, [[Behavior-GUI-Components]].

## Table of contents

- [Class diagram](#class-diagram)
- [The control types](#the-control-types)
- [Properties](#properties)
- [Methods](#methods)
- [Staged edits and outside writes](#staged-edits-and-outside-writes)
- [Enabling and greying](#enabling-and-greying)
- [Modifier actions](#modifier-actions)
- [Session notes](#session-notes)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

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
        +KeySource
        +Runtime
        +PreUpdateFcn
        +EvaluatorFcn
        +PostUpdateFcn
        +getBoundValue()
        +setBoundValue(value)
        +value_changed(src, event)
        +reset_label()
        +reset_value()
        +widgets()
        +runPostUpdateFcn(event, knownValue)
        +setEnabled(tf)
        +addDependent(ctrl, mode)
        +addModifierAction(chord, fcn, options)
        +getComponentSpec()$
        #create()
        #value_change_external(src, event)
        #mode_change(src, event)
    }

    class Parameter {
        +Value
        +Values
        +Min
        +Max
        +hostValue()
    }

    class Parameter_Update
    class KeyBindings {
        +ModifiersChanged
        +getOrCreate(fig)$
    }
    class Runtime {
        +updateTrialsFromParameters(P)
        +holdCommittedValues(P)
    }
    class SessionNotes {
        +log(RUNTIME, text, varargin)$
    }

    Parameter_Control --> Parameter : binds one property, PostSet listener
    Parameter_Update --> Parameter_Control : commits the staged ones
    Parameter_Control --> KeyBindings : ModifiersChanged, only with a ModifierAction
    Parameter_Control ..> Runtime : autoCommit Value edit
    Parameter_Control ..> SessionNotes : records an autoCommit edit or alternate press

    note for Parameter_Control "handle & matlab.mixin.SetGet. It SEATS ITS WIDGET ONCE at construction and then waits for a PostSet, so whatever it seats from is what it shows until the parameter is written. One control can govern another's enable (EnabledBy, DisabledBy, addDependent)."
```

`Parameter_Control` and `Parameter_Update` are in `gui.components`, `KeyBindings` in `gui`; `Parameter` is `hw.Parameter`, `Runtime` and `SessionNotes` are `epsych.Runtime` and `epsych.SessionNotes`. The diagram drops the prefixes. `$` marks the statics, `#` the protected methods.

## The control types

| `Type` | Widget |
|---|---|
| `auto` (constructor default) | Chosen from the parameter by `defaultTypeFromParameter` |
| `editfield` | Numeric edit field with a label |
| `range` | A label plus **two** numeric fields on **one row**, editing `Min` and `Max` together |
| `dropdown` | Dropdown with a label |
| `checkbox` | Checkbox |
| `toggle` | State button |
| `readonly` | Label showing `Parameter.ValueStr` |
| `momentary` | Push button; a click calls `Parameter.Trigger` |
| `stimtype` | Stimulus-type picker |

A `range` control binds the **virtual** property `MinMax`, so its `Value` is the `[Min Max]` pair and one row replaces the two separate `BoundProperty='Min'` / `='Max'` controls. `setBoundValue` widens before narrowing, so no other listener ever sees a momentarily inverted pair.

## Properties

### Immutable

| Property | Role |
|---|---|
| `handle`, `parent`, `Parameter` | The graphics object, its container, and the bound parameter |
| `type` | One of the eight concrete types above |
| `BoundProperty` | Which `hw.Parameter` field is bound: `Value`, `Values`, `Min`, `Max`, `MinMax`, `isRandom`, `Expression`, `Description`, `Unit`, `Format`. Empty at the constructor defers to the type — `range` binds `MinMax`, everything else `Value` |
| `autoCommit` | Whether edits are written to the parameter immediately |

### Observable

`Value`, `Values`, `Text`, and the five colours: `colorNormal`, `colorOnUpdate` (green), `colorOnUpdateAuto` (blue), `colorOnUpdateExternal` (amber), `colorOnError` (red). `ValueUpdated` is `SetAccess = protected` and flags a staged edit. `Values` reads the parameter's `Values`.

### Wiring

| Property | Role |
|---|---|
| `Runtime` | Optional `epsych.Runtime`. **See the warning under [Defaults](#defaults-that-are-decisions)** |
| `KeySource` | `SetAccess = private`. The `gui.KeyBindings` supplying the held modifier set for [modifier actions](#modifier-actions); resolved from the figure only once an action is declared |
| `PreUpdateFcn` / `PreUpdateFcnArgs` | Called before a value update |
| `EvaluatorFcn` / `EvaluatorArgs` | Custom validation, called as `[VALUE, SUCCESS] = EvaluatorFcn(OBJ, EVENT, PARAMETER, EXTRAARGS...)`. `VALUE` is written back to the UI, `SUCCESS` controls the error colouring |
| `PostUpdateFcn` / `PostUpdateFcnArgs` | Called after a value update. A single slot a paradigm may already own, which is why dependency gating does **not** build on it |
| `h_label`, `h_uiobj`, `h_uiobj2`, `container` | The label, the entry widget (the low field of a `range`), the high field of a `range` (else empty), and the grid built inside `parent` |
| `Name` | Dependent: `Parameter.Name` |

### Constructor options

`Type` (`'auto'`), `BoundProperty` (`''`), `autoCommit` (`false`), `Text` (the parameter's name), `Runtime`, `EnabledBy`, `DisabledBy`, `ModifierActions`, `KeySource`, and `Host` — the `gui.BehaviorGUI` whose `RUNTIME` a modifier action's note goes to when the control has no `Runtime`.

## Methods

| Method | Role |
|---|---|
| `getBoundValue()` / `setBoundValue(v)` | Read or write the bound property (`MinMax` as a pair). On a live backend a `Value` read is a device round trip |
| `boundValueText()` | The bound value as display text: `ValueStr` for a `Value` binding, plain otherwise |
| `value_changed(src, event)` | The widget callback: modifier action, range folding, `PreUpdateFcn`, `EvaluatorFcn`, staging or committing, `PostUpdateFcn`. Assigning `Value` from code goes through it too |
| `reset_label()` | Clear the staged-edit colour and `ValueUpdated` |
| `reset_value()` | Discard a staged edit: restore the widget from the parameter, clear the flag, and run `PostUpdateFcn` again against the restored value so dependents resync. Never writes to the parameter |
| `update_color()` | The colour-property listener; repaints `colorNormal` |
| `widgets()` | Every widget the control owns. A `range` owns two, so code that styles or enables a control as a whole goes through this rather than `h_uiobj` |
| `runPostUpdateFcn(event, knownValue)` | Refresh dependents, then call `PostUpdateFcn`. Shared by the operator-edit and outside-write paths; `knownValue` spares the dependents a second device read |
| `setEnabled(tf)` | The dependency gate, by hand |
| `addDependent(ctrl, mode)` | Make `ctrl`'s enable follow this control (`'enable'` or `'disable'`), applied at once. `[]` is ignored, so a list built from a protocol that lacks some parameters can be passed straight in |
| `addModifierAction(chord, fcn, Text=, Tooltip=, Color=, Note=)` | Give the control an alternate action armed by a held chord. Errors on a duplicate chord |

### Static

| Method | Role |
|---|---|
| `getComponentSpec()` | **Two** `gui.ComponentSpec` variants over one class. `Control` (`addControl`) injects `Runtime`, so an `autoCommit` `Value` edit also lands in the trial table. `Button` (`addButton`) fixes `autoCommit = true` and deliberately does **not** inject `Runtime` — its toggles are momentary and self-clearing — but injects `Host` for a modifier action's note. Both inject `KeySource` and refuse to build when the parameter does not resolve |
| `applyControlDefaults`, `applyButtonType`, `applyButtonStyle` | The spec's pre/post steps: unit suffix on a control's label; a `~`-prefixed trigger becomes a `toggle`, anything else `momentary`; a button's label stripped of its trigger prefix and given the next accent colour |
| `buttonsIn(guiObj)` | The registered accent buttons, in registration order — what `gui.BehaviorGUI.hButtons` is derived from |

### Protected

`create` builds the widgets; `value_change_external` is the bound property's `PostSet` listener; `mode_change` follows the interface's `mode`; `applyEnable_` and `refreshDependents_` apply the two gates; `indicate_change` flashes a change; `createRangeField_`, `open_stimtype_gui` and `create_stimtype_from_dropdown` serve the `range` and `stimtype` types.

## Staged edits and outside writes

`value_change_external` runs on **every** write to the bound property, and `epsych.Runtime.dispatchNextTrial` re-writes every per-trial parameter at every trial boundary — nearly always with the value it already had. Three rules make that cheap and keep an operator's edit alive:

- **A write that did not change what the host holds costs nothing.** The control remembers `hw.Parameter.hostValue` from its last sync (`SyncHost_`); when the new host value is the same, the widget already shows the device's answer to it and nothing is read. `PostUpdateFcn` still runs, with the value last read, since a paradigm may use it as a per-trial hook. The host value only answers *whether anything changed*; what the widget shows still comes from a device read-back, so a clamp, a float32 tag or a pump's four digits show as the device holds them.
- **A staged edit outranks a write that merely re-asserts the value it was made against.** `value_changed` records that value as `PendingBase_`; an outside write of the same value leaves the widget and `ValueUpdated` alone and skips `PostUpdateFcn`. Before this rule the first boundary replaced the staged value with the old one under a still-green Update button, and the click committed the **old** value.
- **A write that changes the parameter supersedes the edit** — a phase load, a linked parameter. The widget follows, the flag clears, and the discarded edit is logged at level 1. Kept, the stale edit would hide the new value and a later Update would write it back over the phase just chosen. A write that lands exactly on the staged value simply satisfies it.

An `autoCommit` control is exempt: it never holds a staged edit. A randomized parameter, one with an `Expression`, or one a trial selector manages changes at every dispatch, so it cannot hold a staged edit across a boundary.

[[gui.components.Parameter_Update|gui.components.Parameter_Update-Class-Reference]] clears the flag *before* it writes, so its own write refreshes the widget with the value the parameter actually took, and that value goes into the trial table. Both commit paths — the Update button and an `autoCommit` `Value` control with a `Runtime` — then call `epsych.Runtime.holdCommittedValues`, which, only while a phase load's recompile is pending, brings the committed parameter's design `Values` up to the value. Without it, the recompile rebuilt the column from the phase's `Values` and the commit lasted one trial.

## Enabling and greying

One control can grey another out, for a setting that only means something while a governing switch is on:

```matlab
hCatch = gui.components.Parameter_Control(layout, pCatchEnabled, Type='checkbox');
gui.components.Parameter_Control(layout, pCatchRate, EnabledBy=hCatch);
```

`EnabledBy` greys the new control while the governor reads false, `DisabledBy` while it reads true. Either is re-applied on **every** change to the governor — from the operator *or* from the parameter, so a phase load moves the greying with it. `setEnabled` does the same by hand, and `addDependent` wires a governor after the fact. Registration happens last in the constructor and applies the governor's current value, so a control that starts out gated is greyed at once.

The dependent is **greyed rather than hidden**, so the configuration that resumes when the governor flips back stays readable. Greying covers every widget the control owns **and its label** — a `range` control owns two entry fields, and a greyed field beside a black label reads as an oversight.

Enable is the **AND of two independent gates**, held in separate fields:

| Gate | Set by | Closes when |
|---|---|---|
| Interface mode (`ModeEnabled_`) | a `mode` `PostSet` listener on the parameter's interface | the hardware is `Idle`/`Standby` (`mode <= 1`) |
| Dependency (`Gate_`) | `EnabledBy` / `DisabledBy` / `setEnabled` | the governor says so |

They must stay apart: were they one flag, ungating a control would light it up over an idle rig, and starting the rig would light up a control the operator had gated off.

## Modifier actions

One button can carry a second job, armed while a modifier chord is held — a normal reward and a large one, a trigger and a line purge — so a cramped layout needs one slot rather than two:

```matlab
obj.addButton(row, '!Reward', ModifierActions = { ...
    'ctrl',       @(c,~,~) obj.P.BigReward.Trigger(), 'Large Reward'; ...
    'ctrl+shift', @(c,~,~) obj.purgeLine(),           'Purge Line'});

h.addModifierAction('ctrl+alt', @(c,e,p) p.Parent.trigger(p), ...
    Text = 'Prime', Tooltip = 'Fill the line', Color = [0.9 0.7 0.4], Note = true);
```

`ModifierActions` is an Nx2 `{chord, fcn}` or Nx3 `{chord, fcn, text}` cell, expanded into `addModifierAction` calls. The callback shape is `fcn(control, event, parameter)`, matching `PreUpdateFcn`.

- **The armed button repaints itself** — the action's `Text` (default: the chord over the normal label), `Tooltip`, and `Color` (default `colorOnUpdateExternal`). The whole risk is a button doing what its label does not say.
- **A chord matches by exact set equality**, not a subset test: with `ctrl` and `ctrl+shift` both declared, a subset test makes the longer one match both and the winner falls out of declaration order. Both sides go through `gui.KeyBindings.normalizeModifiers`, so a mac's `command` matches a paradigm's `ctrl`.
- **The armed action replaces the normal trigger or commit**, and a toggle's widget is put back first, since a `uistatebutton` has already flipped its `Value` by the time the callback runs.
- **The arm is re-checked at the click** from the live modifier set, so a stale state or a script fails closed. **A greyed control never arms** — the same AND of the two gates, which also covers a review.
- **Arming reads no hardware.** The pre-arm appearance is cached and restored verbatim, because the obvious repaint goes through `getBoundValue`, a device round trip per keystroke.
- **Every alternate press is recorded** in the session notes (`Note=false` opts out), unlike an ordinary `addButton` press: the action is invisible in the trial record. The note goes to `Runtime`, else to the injected `Host`'s `RUNTIME` — never by injecting a `Runtime`, which would put the button's self-clearing toggles into the trial table.
- A throwing action is logged, not propagated.
- **Code only.** It carries function handles, so it is not a `gui.ComponentSpecOption` and stays off the [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]] palette. A control with no action creates no `KeyBindings` listener at all.

## Session notes

An `autoCommit` edit is recorded into the session's note store through `epsych.SessionNotes.log`, so what the operator changed is in every subject's data file whether or not the GUI shows a `gui.components.Notes` component:

| Edit | Entry |
|---|---|
| A `Value` binding | `Updated Depth: 10 dB -> 15 dB` — formatted through the parameter's own `Format` and `Unit`, so both ends read like the control does |
| Any other `BoundProperty` | `Updated Depth.Min: 5 -> 10` — plain, matching `boundValueText` |
| A modifier action | `Ctrl: Large Reward on "!Reward"` — the chord and the label the operator saw |

Four gates decide whether an `autoCommit` entry is written at all, and each is a decision:

- **No `Runtime`, no note.** `addButton`'s self-clearing session toggles deliberately carry no `Runtime`; they are momentary, not a setting worth a record.
- **A trigger records nothing.** `Parameter.isTrigger` has no lasting value to report.
- **An edit that changed nothing records nothing**, gated on `isequal` — *not* `isequaln`, because it must match the gate the commit itself ran on (`ValueUpdated` is set with `isequal`), or a committed `NaN` — the write most worth a record — would be the one that goes unrecorded.
- **The parameter is never read back to build the note.** `value_changed` keeps the previous value from the read it was already making; a second read is a device round trip that rethrows what the backend throws, and would let the record of a successful write fail the write that had already landed. What is recorded is the value **requested**.

`logCommit_` itself is wrapped in a `try` that logs at verbosity 3 — the note must never be the thing that breaks the commit.

## Defaults that are decisions

- **The widget seats once, at construction, and then waits for a `PostSet`.** Whatever it seats from is what it shows until the parameter is written — which is why `epsych.ReviewSession` must seat its controls from the trial the session *ended* on rather than from the protocol's design-time value.
- **`initialWidgetValue_` clamps the seed into the field's own `Limits`, but never the parameter.** A stored value outside its bounds is routine, not corruption: `hw.Parameter` clamps on write and not on read, so a backend read-back, a protocol saved while a device reported 0, or a `Min`/`Max` edited after the value was set all produce one (`cl_AppetitiveDetection`'s `StimDelay` ships `Value = 0` with `Min = 400`). `uieditfield` rejects such a value outright, and one such parameter used to abort the whole `build`, taking every control after it down with it. An empty value (no trial dispatched yet) seats the nearest in-range value to 0, and a checkbox or toggle takes a numeric read-back as logical.
- **A `Min`/`Max` control is not limited by the bound it edits.** Its field is limited only by the opposite bound, or the bound could never be widened from the GUI. An edit field's `Limits` follow the parameter's bounds as they change.
- **Edits are staged by default** (`autoCommit = false`) and applied together at a `gui.components.Parameter_Update` button, so a half-typed number never reaches an animal mid-trial.
- **Colour encodes provenance**: green for a staged operator edit, blue for an auto-committed one, amber for a change that came from elsewhere, red for a rejected one. A re-asserted value that did not change the display does not flash, or a control re-applied every trial would flash constantly.
- **The control greys itself at `Idle`/`Standby`** via a `mode` `PostSet` listener on the parameter's interface. That listener is why a review moves its backends `Standby → Idle` only *after* the window is built — `mode` is `AbortSet`, so a control built at `Idle` would never see the transition.
- **Dependency gating re-applies from `runPostUpdateFcn`, not from `PostUpdateFcn`.** `PostUpdateFcn` is a single slot a paradigm may already be using for something else; `runPostUpdateFcn` is the shared seam both the operator-edit and outside-write paths run through, which is what makes a phase load move the greying with it.
- **A dependent deleted before its governor is dropped from the list**, not skipped. A governing control outlives the panel a dependent was torn down with, and the list would otherwise accumulate stale entries for the whole session.

> ⚠️ **Set `Runtime` on an `autoCommit` **Value** control, or the edit silently reverts.** Without it the edit lives only on the `hw.Parameter`: the dispatcher re-applies the stale trial-table value at the next trial boundary, and a phase save records the table value — reverting the edit both ways. With it, the commit calls `Runtime.updateTrialsFromParameters` and `Runtime.holdCommittedValues`. Leave it **empty** for session-control toggles (Reminder, Deliver Trials, …), which rely on that same table re-assert to self-clear. `addControl` injects it and `addButton` does not, which is the distinction made for you.

## Usage

```matlab
gui.components.Parameter_Control(layout, p);                              % numeric edit field
gui.components.Parameter_Control(layout, p, Type='dropdown');
gui.components.Parameter_Control(layout, p, Type='range', autoCommit=true, ...
    Text='Stimulus Delay (ms):');                              % Min and Max on one row
```

From a behavior GUI, `obj.addControl(parent, 'ParamName', Text='...')` builds and registers one, choosing the type automatically; `obj.addButton(parent, '!Trigger')` builds an auto-committing trigger or toggle.

```matlab
hCatch = obj.addControl(col, 'CatchTrialsEnabled', Type='checkbox', autoCommit=true);
obj.addControl(col, 'CatchRate',  EnabledBy=hCatch);   % greyed while catch trials are off
obj.addControl(col, 'BlockSize', DisabledBy=hCatch);   % greyed while they are on
```

`tmp/smoke_test_pending_edit_survives_dispatch.m` and `tmp/smoke_test_modifier_buttons.m` are the standing checks for the staged-edit rule and the modifier actions.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — what it binds
- [[gui.components.Parameter_Update Class Reference|gui.components.Parameter_Update-Class-Reference]] — the commit button
- [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]] — the read-only polled counterpart
- [[gui.KeyBindings Class Reference|gui.KeyBindings-Class-Reference]] — where a modifier action's held chord comes from
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — where an `autoCommit` edit is recorded
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]] · [[GUI-Framework-Internals]]
- Repo doc: [Parameter_Control.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Control.md)
