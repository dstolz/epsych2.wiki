# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Parameter_Update` Class Reference

The commit button for staged parameter edits: [obj/+gui/+components/Parameter_Update.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/Parameter_Update.m).

This page is the class card. For the operator's view of the staged/committed workflow, read [[Parameter-Files-and-Phases]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class Parameter_Update {
        +Button
        +Figure
        +watchedHandles
        +color_needToUpdate
        +color_nothingToUpdate
        +color_updateImmediately
        +color_resetChanges
        +commitPending()
        +commit_changes(src, event)
        +reset_changes(src, event)
        +value_changed(src, event)
        +modifiers_changed(mods)
        +key_press(src, event)
        +key_release(src, event)
        +getComponentSpec()$
        -remarkPending_(h, pending)
        -RUNTIME
        -updateImmediately
        -resetPending
        -hl_values
        -hl_modifiers
    }

    class Parameter_Control {
        +ValueUpdated
        +autoCommit
        +reset_label()
        +reset_value()
    }

    class Runtime {
        +TRIALS
        +holdCommittedValues(P)
    }

    class KeyBindings {
        +ModifiersChanged
        +getOrCreate(fig)$
    }

    class SessionNotes {
        +log(RUNTIME, text, varargin)$
    }

    class BehaviorGUI {
        +addUpdateButton(parent, KeyBinding)
    }

    Parameter_Update --> Parameter_Control : watchedHandles, listens to ValueUpdated
    Parameter_Update --> KeyBindings : listens to ModifiersChanged
    Parameter_Update ..> SessionNotes : records each commit
    Parameter_Update --> Runtime : writes TRIALS.trials
    BehaviorGUI ..> Parameter_Update : addUpdateButton

    note for Parameter_Update "Handle class owning one uibutton. Its label, colour and enabled state are all derived from whether any watched control has an uncommitted edit. It installs no figure key callback of its own."
```

`Parameter_Update`, `Parameter_Control`, `KeyBindings` and `BehaviorGUI` are in the `gui` package (the first two in `gui.components`); `SessionNotes` and `Runtime` are `epsych.SessionNotes` and `epsych.Runtime`. The diagram drops the prefixes. `$` marks the static.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Button`, `Figure` | `SetAccess = immutable` | The `uibutton` and the figure it lives on |
| `watchedHandles` | public | The `gui.components.Parameter_Control` handles to watch. **Its setter wires the listeners** |
| `color_needToUpdate` | | Green — edits are pending |
| `color_nothingToUpdate` | | Grey — nothing staged; seeded from the button's own background at construction |
| `color_updateImmediately` | | Orange — the `Ctrl+Shift+Alt` chord is held |
| `color_resetChanges` | | Red — armed to discard |
| `RUNTIME` | private | The session whose `TRIALS` table a commit writes, and whose `NOTES` a commit records into |
| `updateImmediately`, `resetPending` | private | What the next click will do, given the modifiers currently held |
| `hl_values`, `hl_modifiers` | private | The `ValueUpdated` listeners on the watched controls, and the `ModifiersChanged` listener on a `gui.KeyBindings`. Both are deleted in `delete` |

## Construction

```matlab
u = gui.components.Parameter_Update(RUNTIME, parent, KeySource = obj.Keys)
```

`KeySource` is a [[gui.KeyBindings|gui.KeyBindings-Class-Reference]]. The button repaints while modifiers are held, so it has to see them — but a figure has exactly **one** `WindowKeyPressFcn` slot, and this class used to claim it outright. Now it never touches a figure callback: given a `KeySource` it listens to that instance's `ModifiersChanged` event, and given none (a standalone window with no behavior GUI around it) it joins or starts the figure's shared instance through `gui.KeyBindings.getOrCreate`.

## Methods

| Method | Role |
|---|---|
| `commitPending()` | What a **keyboard shortcut** calls. Returns immediately when nothing is pending, matching the button's own disabled state, then defers to `commit_changes` |
| `commit_changes(src, event)` | Push every staged edit to the trial table, and — in immediate mode or for a software parameter — to `hw.Parameter.Value`. Records each change as a session note |
| `reset_changes(src, event)` | **Discard** pending edits — hold `Ctrl` and click. Calls each control's `reset_value`; nothing reaches hardware or the trial table |
| `value_changed(src, event)` | The `ValueUpdated` listener: repaints label, colour and `Enable`. It calls no `drawnow`, because it also runs inside a trial-boundary dispatch when a boundary write satisfies or supersedes a staged edit — a `drawnow` there would render every pending graphics update before the trial could start |
| `modifiers_changed(mods)` | Repaint the button to advertise what a click will do given the modifiers held. Guarded with `isempty(obj.watchedHandles)` because the modifier listener is live from construction, before any handles are watched |
| `key_press` / `key_release` | Legacy adapters onto `modifiers_changed`, kept for a caller wiring key events by hand |
| `button_pushed(src, event)` | Routes the click to `reset_changes` or `commit_changes` |
| `set.watchedHandles(h)` | Registering the controls **is** what wires the `ValueUpdated` listeners |
| `getComponentSpec()` | **Static.** The `gui.ComponentSpec` that puts the button on [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]]'s palette: `KeySource` is injected from the GUI's `Keys`, and `Ctrl+Enter` is bound to `commitPending` |
| `remarkPending_(h, pending)` | **Private.** Puts an edit back to pending after its commit write threw, through the control's `value_changed` — assigning `h.Value` would be skipped, since `Value` is `AbortSet` and the widget already shows the pending value |

## What a commit writes

`commit_changes` walks the watched controls with a pending edit. For each it takes the edit and **clears the control's pending mark before writing** (`reset_label`): a control ignores outside writes while it holds a pending edit — that is what keeps a trial boundary from replacing it — so clearing first is what lets this commit's own write show the value the parameter actually took, clamped or rewritten by an `Expression`. That shown value is what the trial table gets. If the write throws, `remarkPending_` puts the edit back, so a failed commit keeps the operator's value and its green highlight.

The write itself splits three ways:

| Case | What happens |
|---|---|
| Control bound to a property other than `Value` (`Min`, `Max`, `isRandom`, …) | `setBoundValue` writes that property immediately — host-side state with no trials-table column — and the loop moves on |
| Immediate mode (`Ctrl+Shift+Alt`), or an `hw.Software` parent | `P.Value = control.Value` right now, **and** the trials-table column if there is one |
| Otherwise (deferred, the default) | Only the trials-table column, so the value reaches the animal at the next trial boundary |

A deferred edit to a parameter with **no** trials-table column reaches nothing: that is reported to the operator at level 0 rather than silently staged.

After the table is written, the parameters whose column was written go to `epsych.Runtime.holdCommittedValues`. A phase load schedules a recompile that rebuilds every column from the parameters' design `Values` at the next boundary, so a commit made between the load and that boundary would otherwise last one trial; while the recompile is pending, `holdCommittedValues` brings each committed single-level parameter's `Values` up to the committed value. With nothing pending it does nothing, which keeps one session's edits out of the next Run's compile.

`RUNTIME.TRIALS.writeParamIdx` maps `P.validName` to the column, and is built at start-up by [`ep_TimerFcn_Start`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Start.m). The implementation still notes *CURRENTLY ONLY WORKS FOR SINGLE SUBJECT* — a multi-box rig needs one updater per subject.

## Session notes

Every commit is recorded into `RUNTIME.NOTES` through `epsych.SessionNotes.log`, so the change is in every subject's data file whether or not the GUI shows a `gui.components.Notes` component:

| Path | Entry |
|---|---|
| Immediate write | `Updated StimDelay: 1000 -> 1500` |
| Bound property other than `Value` | `Updated Depth.Min: 5 -> 10` |
| Deferred commit | `Staged StimDelay = 1500 for the next trial` |

Three rules, and each is a decision:

- **Nothing is read back from the device to build a note.** `hw.Parameter.get.Value` is a round trip that rethrows whatever the backend throws, so a read this method was not already making could fail the write that had already landed. The immediate path reuses the `P.ValueStr` reads it was making either side of the write; the deferred path names the value **requested**, formatted from the control.
- **A staged note is held back until the trial table is written.** The notes are collected in a local cell and committed only after `R.TRIALS.trials = T` lands, because a throw part way through the loop abandons the write-back and a note already committed would assert a staging that never happened. A parameter with no column gets no staged note at all.
- **A commit that changed nothing records nothing.** The immediate and bound-property paths both gate on `~isequal` of the before and after strings.

## Defaults that are decisions

- **The button is the only thing that commits.** Controls stage by default, so an operator typing a number is not writing it to hardware keystroke by keystroke — the edit reaches the animal when they say so.
- **Discard is `Ctrl`-click, not a second button.** Discarding is rare and destructive, so it shares the button that is already under the cursor and announces itself by turning red before the click lands. The `Ctrl+Shift+Alt` chord wins, so a partially released chord that leaves only `Ctrl` held falls through to reset.
- **The colour is the state.** Green means there is something to commit; grey means there is not. An operator can tell from across the room whether an edit is still pending.
- **`watchedHandles` is populated automatically after `build`** by `gui.BehaviorGUI` — every registered non-trigger, non-`autoCommit` control. A GUI does not list them by hand, so a control added later cannot be forgotten.
- **The shortcut is inert when the button is.** `commitPending` exists precisely so a stray `Ctrl+Enter` cannot rewrite the trial table and log a commit that changed nothing.
- **No figure callback is claimed.** Two components each claiming and chaining the one key slot could chain each other and recurse per keystroke; the shared `gui.KeyBindings` is the fix.

## Usage

```matlab
u = gui.components.Parameter_Update(RUNTIME, parent);   % standalone: joins the figure's KeyBindings
u.watchedHandles = [c1 c2 c3];
```

From a behavior GUI, one line — and the watched list fills itself in, with `Ctrl+Enter` bound to `commitPending`:

```matlab
obj.addUpdateButton(col);                    % KeyBinding='none' drops the chord
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.Parameter_Control Class Reference|gui.components.Parameter_Control-Class-Reference]] — what it commits
- [[gui.KeyBindings Class Reference|gui.KeyBindings-Class-Reference]] — where the modifiers come from
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — fills `watchedHandles`, binds `Ctrl+Enter`
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — where each commit is recorded
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]]
- Repo doc: [Parameter_Update.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Update.md)
