# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.RegenerateTrial` Class Reference

A button that re-arms the trial the rig is holding: [obj/+gui/+components/@RegenerateTrial/RegenerateTrial.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40RegenerateTrial/RegenerateTrial.m).

This page is the class card. **The button interrupts the trial in progress and asks nothing first** — read [It interrupts the trial in progress](#it-interrupts-the-trial-in-progress) before putting one in a GUI. For the components around it see [[Behavior-GUI-Components]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Arming: hold Ctrl+Alt+Shift](#arming-hold-ctrlaltshift)
- [It interrupts the trial in progress](#it-interrupts-the-trial-in-progress)
- [Properties](#properties)
- [Methods](#methods)
- [Without the button: `redispatch`](#without-the-button-redispatch)
- [Events](#events)
- [When it will not run](#when-it-will-not-run)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class RegenerateTrial {
        +ButtonH
        +Count
        +Armed
        +SubjectIndex
        +Reselect
        +Note
        +EnableWhenIdle
        +RequireArming
        +ARM_MODIFIERS$
        +DEFAULT_TOOLTIP$
        +RegenerateTrial(RUNTIME, parent, options)
        +attachRuntime(RUNTIME)
        +regenerate()
        +redispatch(RUNTIME, subjectIdx, options)$
        +getComponentSpec()$
        +TrialRegenerated
        +ArmedStateChanged
    }

    class PhaseSelector {
        +RegenerateOnLoad
    }

    class KeyBindings {
        +CurrentModifiers
        +claimFigure()
        +getOrCreate(fig)$
    }

    class Runtime {
        +TRIALS
        +EVENTS
        +NOTES
        +ReviewMode
        +dispatchNextTrial(i)
    }

    class TrialSelector {
        <<abstract>>
        +selectNext(TRIALS)*
    }

    class SessionNotes {
        +add(text, options)
    }

    RegenerateTrial --> KeyBindings : ModifiersChanged supplies the held set
    RegenerateTrial --> Runtime : dispatchNextTrial, and a ModeChange listener
    RegenerateTrial ..> TrialSelector : only when Reselect is true
    RegenerateTrial ..> SessionNotes : one entry per press, tagged with the box
    PhaseSelector ..> RegenerateTrial : redispatch after a phase load

    note for RegenerateTrial "Plain handle class — NOT a gui.PopOut adopter, and deliberately absent from the gui.BehaviorBuilder palette. It installs no figure key callbacks of its own."
```

`RegenerateTrial` and `PhaseSelector` are in `gui.components`, `KeyBindings` in `gui`; `Runtime`, `TrialSelector` and `SessionNotes` are in `epsych`. The diagram drops the prefixes. `$` marks the statics; `TrialRegenerated` and `ArmedStateChanged` are events.

## Arming: hold Ctrl+Alt+Shift

The button is greyed and inert until all three modifiers named by `ARM_MODIFIERS` are held, goes live while they are, and goes dead again the moment any one is released. A regeneration therefore takes a two-handed gesture *and* a click — not something a sleeve, a stray elbow, or a mis-aimed click at the neighbouring trigger button can do. The combination is the one [[gui.components.Parameter_Update|gui.components.Parameter_Update-Class-Reference]] already uses held-while-clicking to mean "commit now, skip the deferral", so an operator on an EPsych rig has met it before.

**The gate is checked twice, and the second is the one that matters.** The button's `Enable` state is convenience and feedback; `regenerate` re-checks `Armed` itself before doing anything, so a script, a keyboard shortcut, or a stale enable state cannot get past it. It fails closed. `RequireArming=false` removes the requirement and leaves an ordinary button.

The modifier state always arrives from a [[gui.KeyBindings|gui.KeyBindings-Class-Reference]] — the one passed as `KeySource` inside a behavior GUI, or the figure's shared instance resolved with `gui.KeyBindings.getOrCreate` when standalone. The component installs **no** figure hooks of its own: two hook-chaining components on one figure could chain each other and recurse to MATLAB's recursion limit on every stray keystroke.

A **self-resolved** `KeySource` is re-claimed (`claimFigure`) on the first `ModeChange`, because `epsych.RunExpt` broadcasts the run mode only once the whole GUI is built — the first moment every component has had its turn at the slot — so a neighbour that assigned the figure callbacks outright afterwards is chained rather than left holding the keys. A `KeySource` handed in is never re-claimed: whoever supplied it owns that policy.

One limitation: arming is tracked from the figure's key events, so if the window loses focus while the keys are held — alt-tab, with alt being one of the three — the release may never arrive and the button can be left armed. It still takes a deliberate click, and the press is still logged and noted.

## It interrupts the trial in progress

Once armed, this component assumes the operator knows what they are doing and asks for no confirmation. No dialog, no "are you sure", no undo.

`regenerate` calls `epsych.Runtime.dispatchNextTrial` for the box — the same call the trial loop makes at every trial boundary: fire `ResetTrig`, write every per-trial parameter in dependency order, fire `NewTrial`, broadcast the `NewTrial` event. Because `hw.Parameter.set.Value` re-randomizes an `isRandom` parameter and re-evaluates an `Expression` on every assignment, that redraws every randomized value and applies every edit the operator has since committed. That is the point of the button.

There is no way for it to tell a rig sitting in an ITI from one with an animal part way through a response. The reset and the new-trial trigger go out either way, so a press mid-trial:

- **restarts the trial under the subject** — the delay period and response window begin again;
- **rewrites the trial's record.** The `DATA` record is assembled from the parameter values when the trial *completes*, so the trial is recorded with the values from the **last** dispatch. If the first presentation differed — and redrawing a randomized parameter is the usual reason to press — the record no longer describes what the subject first heard;
- **leaves no trace in the trial data.** `TrialIndex` deliberately does not move: one trial, one record, so a session never counts trials the subject never saw. Which is exactly why nothing downstream can see it happened.

The session notes are what carry it. Every press is logged at level 1 — an operator intervention that changes what a trial record means — and written into `RUNTIME.NOTES` tagged with the box, so it reaches the data file through the `Info` variable every saving function writes. `Note=false` turns that off; there is then no record anywhere but the log.

## Properties

| Property | Attributes | Default | Role |
|---|---|---|---|
| `ButtonH` | `SetAccess = private` | — | The `uibutton` |
| `Count` | `SetAccess = private` | `0` | How many times the trial has been regenerated this session — worth knowing when the data is read back |
| `Armed` | `SetAccess = private` | `false` | True while Ctrl+Alt+Shift are all held |
| `SubjectIndex` | public | `1` | Which box to regenerate. One button drives one subject; a multi-box rig wants one per box |
| `Reselect` | public | `false` | Re-run the trial selector before dispatching, rather than re-dispatching the row already chosen |
| `Note` | public | `true` | Record each regeneration in the session notes |
| `EnableWhenIdle` | public | `false` | Leave the button live outside a run. Its setter re-applies the enable state immediately |
| `RequireArming` | public | `true` | Require the Ctrl+Alt+Shift hold |

| Constant | Value | Role |
|---|---|---|
| `ARM_MODIFIERS` | `{'control','alt','shift'}` | The modifiers that arm the button |
| `DEFAULT_TOOLTIP` | the warning, in full | Used when `Tooltip` is empty. This is the one component whose whole risk is invisible from its label, so it is said on the button the operator is about to press |

### Constructor options

`Text` (`'Regenerate Trial'`), `Tooltip` (empty keeps `DEFAULT_TOOLTIP`), `SubjectIndex`, `Reselect`, `Note`, `EnableWhenIdle`, `RequireArming`, `ShowIcon` (`true`, drawing `gui.toolbarIcon("refresh")`), `FontSize` (`12`), `FontWeight` (`'normal'`), `BackgroundColor` (amber, `[0.96 0.78 0.36]`), and `KeySource`.

`BackgroundColor` is the **armed** colour; the disarmed one is computed from it as `1 - 0.45*(1 - c)`, washed out toward the window's own grey so an unarmed button reads as "not available yet" rather than as broken. Amber rather than the neutral grey of the buttons it sits beside, because an operator reaching for a trigger should not land on this.

## Methods

| Method | Role |
|---|---|
| `attachRuntime(RUNTIME)` | Bind to a session and follow its run mode, replacing any previously attached listener. A runtime that is not a valid `epsych.Runtime` leaves the button inert and logs at debug level |
| `regenerate()` | Dispatch the pending trial again; returns whether it went out. This is the button's own callback, and calling it by hand is how a script or a shortcut regenerates. It is the arming gate plus `Count` and `TrialRegenerated` around `redispatch` |
| `redispatch(RUNTIME, subjectIdx, Reselect=, Note=, Reason=)` | **Static.** The dispatch itself, with no arming, no mode check and no button — see below |
| `getComponentSpec()` | **Static.** The `gui.ComponentSpec`: `KeySource` injected from the GUI's `Keys`, no key chord, and `placeable = false` so it stays off the builder palette |
| `delete()` | Release the mode listener and the modifier listener |

The dispatch records `NextTrialID` before and after, so the log line and the note read `trial 42 (row 7)` when the row did not change and `trial 42 (row 7 -> 12)` when `Reselect` moved it.

## Without the button: `redispatch`

Everything a press does once it is past the arming gate — the session refusals, `Reselect`, the dispatch, the level-1 log line and the session note — is the public static `redispatch`. It exists for code that has **already decided** a regeneration is wanted, so it has no arming, no mode check, and no button, and sharing it means the dispatch, the log line and the note cannot drift between the button and its other callers:

```matlab
tf = gui.components.RegenerateTrial.redispatch(RUNTIME, 1, ...
    Reason = 'phase "Detection" loaded');   % note: "Regenerated trial 12 (row 3): phase ..."
```

| Option | Default | Meaning |
|---|---|---|
| `Reselect` | `false` | Re-run the trial selector first |
| `Note` | `true` | Write the regeneration into `RUNTIME.NOTES`, tagged with the box |
| `Reason` | `""` | Why, for the log and the note. Empty reads `Operator regenerated ...`, as a button press always has |

Its first caller is [[gui.components.PhaseSelector|gui.components.PhaseSelector-Class-Reference]], which regenerates the held trial after every load that changed something during a run, so a loaded phase reaches the subject at once rather than at the next boundary (`RegenerateOnLoad=false` turns that off). Everything under [It interrupts the trial in progress](#it-interrupts-the-trial-in-progress) applies there too. The refusals under [When it will not run](#when-it-will-not-run) apply to it as well, except arming, which is the button's alone; it checks `RUNTIME.ReviewMode` itself.

## Events

| Event | Fired when |
|---|---|
| `TrialRegenerated` | After a successful regeneration, for a paradigm that has to stamp a plot or mark the trial in a table |
| `ArmedStateChanged` | When the Ctrl+Alt+Shift hold is taken up or let go. Repainting happens only on a change |

## When it will not run

Everything that can stop a press is logged and returns `false` rather than throwing — this runs from a button callback beside a live experiment, where an error dialog over the session window is worse than a log line.

| Condition | Behaviour |
|---|---|
| Ctrl+Alt+Shift not held | Button disabled; `regenerate` refuses and logs |
| Session is in `ReviewMode` | Button permanently disabled; `regenerate` refuses. A review replays a finished session and must not write to hardware |
| No runtime, or a deleted one | Button inert; `regenerate` returns `false` |
| No compiled trials | `false`, logged |
| `SubjectIndex` past the number of boxes | `false`, logged, naming how many are running |
| No trial selected yet | `false`, logged — there is nothing to regenerate before the first selection |
| Re-selection throws (`Reselect=true`) | `false`; the trial is left as it was and nothing is dispatched |
| Dispatch throws part way | `false`, logged as a **partly written trial**: `ResetTrig` has already fired and some parameters are written, so the box is in neither the old trial nor the new one |

## Defaults that are decisions

- **It does not re-run the trial selector.** Selecting is where a paradigm's state moves — a staircase steps, a catch hazard climbs, a queued one-shot request is consumed — so redrawing a delay must not advance the schedule. `Reselect=true` asks for a selector pass as well, and is safe only because every `epsych.TrialSelector` already tolerates being called twice for one trial (any control that sets `FORCE_TRIAL` brings the selection round again).
- **The enable state FOLLOWS `ModeChange` rather than being read at construction.** `gui.BehaviorGUI` is built from the PsychTimer's `StartFcn`, which runs *before* `epsych.RunExpt` broadcasts the run mode, so a button that seated itself at construction would seat itself as `Idle` and stay there. `EnableWhenIdle=true` is for a runtime that never broadcasts one — a script, a headless test, a demo.
- **Preview is enabled alongside Record**, because it is a distinct `hw.DeviceState` and is not `isIdle`: a preview dispatches trials like any other run.
- **`TrialIndex` does not move.** One trial, one record. The consequence — that nothing downstream can see the intervention — is why every press is written into the session notes.
- **It has no default key chord.** Its spec is deliberately the one that declares none: the hold gesture *is* its key handling, and a chord that fired it outright would undo the arming this component exists to impose. Bind one by hand if a rig wants it.
- **It is not on the [[Behavior-GUI-Builder]] palette.** That builder exists for operators assembling a GUI without writing code, which is exactly who should not be given this button by accident.

## Usage

Through `gui.BehaviorGUI`, which registers it for teardown and passes the GUI's `gui.KeyBindings` as `KeySource`:

```matlab
function build(obj, fig)
    g = uigridlayout(fig, [2 1]);
    obj.add('gui.components.RegenerateTrial', g);
end
```

Standalone, in any container — the constructor then joins (or starts) the figure's shared dispatcher:

```matlab
h = gui.components.RegenerateTrial(RUNTIME, panel, SubjectIndex=2);
h.regenerate();     % returns whether it went out; refuses unless armed
```

Used by `cl_AppetitiveDetection_BehaviorGUI`, last in the trigger row and set apart from it. `tmp/smoke_test_phaseselector_regenerate.m` covers `redispatch` through `gui.components.PhaseSelector`. `tmp/smoke_test_regenerate_trial.m` is the standing check — software-only, covering the mode gating, that a regeneration re-dispatches without advancing the trial counter, that randomized parameters actually redraw, the session-note record, `Reselect` on and off, the review refusal, and the arming groups driven through the figure's own installed callbacks so the shared dispatcher and its chain are exercised as built.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.KeyBindings Class Reference|gui.KeyBindings-Class-Reference]] — where the held modifiers come from
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — `dispatchNextTrial`, the call one press makes
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — where the record of each press goes
- [[gui.components.PhaseSelector Class Reference|gui.components.PhaseSelector-Class-Reference]] — calls `redispatch` after a phase load
- [[epsych.TrialSelector Class Reference|epsych.TrialSelector-Class-Reference]] · [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Trial-Lifecycle]]
- [gui_RegenerateTrial.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_RegenerateTrial.md) — the long-form reference
