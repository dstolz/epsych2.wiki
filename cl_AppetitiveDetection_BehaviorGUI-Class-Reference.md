# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `cl_AppetitiveDetection_BehaviorGUI` Class Reference

The operator window for the appetitive detection task — triggers, staircase and trial controls, phase selection, a trial-state monitor, the psychometric plot, session performance, response history, a notes pad, and a Regenerate Trial button: [paradigms/BehaviorGUIs/@cl_AppetitiveDetection_BehaviorGUI/cl_AppetitiveDetection_BehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/paradigms/BehaviorGUIs/%40cl_AppetitiveDetection_BehaviorGUI/cl_AppetitiveDetection_BehaviorGUI.m).

> **This is one lab's paradigm code, not framework.** `cl_*` classes live in `paradigms/` as a worked pattern — the fullest example in the repository of what a real behavior GUI does — for someone building their own. Copy it; do not depend on it as API. The contract that *is* stable is [[gui.BehaviorGUI|gui.BehaviorGUI-Class-Reference]].

![cl_AppetitiveDetection_BehaviorGUI running on the RZ6](images/AppetitiveDetectionBehaviorGUI_Rig.png)

*The window 40 trials into a Preview on the lab's RZ6, the circuit driven by a simulated animal: trigger row across the top, the depth staircase in the middle, the staircase, trial and sound controls on the left, and the parameter scatter, Trial State monitor and response history along the bottom.*

This page is the class card. For the base class and its `add` DSL, read [[Behavior-GUI]] and [[Building-a-Behavior-GUI]]; for the task's contingency, which lives in the selector rather than here, [[cl_AppetitiveStimDetect|cl_AppetitiveStimDetect-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [What the window contains](#what-the-window-contains)
- [Properties](#properties)
- [Methods](#methods)
- [The two stimulus-delay schemes](#the-two-stimulus-delay-schemes)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`BehaviorGUI` and `AdaptiveTraining` are in the `gui` package, `Staircase` is `psychophysics.Staircase`, and the other components are in `gui.components`; the diagram drops the prefixes. `#` marks a protected member, `$` a static one.

```mermaid
classDiagram
    direction TB

    class BehaviorGUI {
        <<abstract>>
        +RUNTIME
        +P
        +Psych
        +hButtons
        +add(cls, parent, options)
        +addButton(parent, param, options)
        +addControl(parent, param, options)
        +addUpdateButton(parent)
        +controlColumn(parent)
        +register(comp, name)
        #build(fig)*
        #createPsych(RUNTIME)
        #deferDisplayWork() bool
    }

    class cl_AppetitiveDetection_BehaviorGUI {
        +PhaseSelector
        +h_PhaseSelector
        +ParameterMonitor
        +SessionClock
        +ResponseHistory
        +h_ScatterPanel
        +FilenameField
        +hReminder
        +UpdateButton
        +Performance
        +NextTrialPanel
        +NotesButton
        +RegenerateButton
        +AdaptiveTrainingGUIs
        +AdaptiveTrainingListeners
        #build(fig)
        #createPsych(RUNTIME)
        #onNewData()
        #onModeChange()
        #deferDisplayWork() bool
        +trigger_ReminderTrial(src, value, RUNTIME)$
        +trigger_FreeReward(src, value, RUNTIME)$
        +trigger_Shape(src, value, RUNTIME)$
    }

    class Staircase
    class Notes
    class RegenerateTrial
    class PhaseSelector
    class Parameter_Monitor
    class SessionPerformance
    class ParameterScatter
    class History
    class NextTrial
    class SessionClock
    class FilenameValidator
    class AdaptiveTraining

    BehaviorGUI <|-- cl_AppetitiveDetection_BehaviorGUI
    cl_AppetitiveDetection_BehaviorGUI ..> Staircase : createPsych returns
    cl_AppetitiveDetection_BehaviorGUI o-- Notes : NotesButton
    cl_AppetitiveDetection_BehaviorGUI o-- RegenerateTrial : RegenerateButton
    cl_AppetitiveDetection_BehaviorGUI o-- PhaseSelector
    cl_AppetitiveDetection_BehaviorGUI o-- Parameter_Monitor
    cl_AppetitiveDetection_BehaviorGUI o-- SessionPerformance
    cl_AppetitiveDetection_BehaviorGUI o-- ParameterScatter
    cl_AppetitiveDetection_BehaviorGUI o-- History
    cl_AppetitiveDetection_BehaviorGUI o-- NextTrial
    cl_AppetitiveDetection_BehaviorGUI o-- SessionClock
    cl_AppetitiveDetection_BehaviorGUI o-- FilenameValidator
    cl_AppetitiveDetection_BehaviorGUI ..> AdaptiveTraining : created on demand

    note for cl_AppetitiveDetection_BehaviorGUI "Only build() and the event hooks live in this class. Single-instance enforcement, figure creation, position persistence, listeners, Parameter_Update wiring, and component teardown are all inherited."
```

## Inheritance

```matlab
classdef cl_AppetitiveDetection_BehaviorGUI < gui.BehaviorGUI
```

The constructor is two lines — the forward to the base, and `if nargout == 0, clear obj; end` — because the base class owns everything except layout:

```matlab
obj@gui.BehaviorGUI(RUNTIME, ...
    Name='Caras Lab Appetitive Detection GUI', ...
    DefaultPosition=[1940 20 1400 1000]);
```

No `PreferenceTag` is passed, so the base derives one from the class name; the default position is off to the right of a primary display, which is where this rig's second monitor sits.

This is the `gui.BehaviorGUI`-based version of the older `cl_AppetitiveDetection_GUI_B`. The layout is unchanged; what moved to the base class is the lifecycle.

## What the window contains

`build.m` is an 11×7 `uigridlayout`. Every control resolves its parameter **by name through `obj.P`**, and a name absent from the loaded protocol is skipped — which is what lets one layout serve every variant of the paradigm, and lets the window open against the hardware-free self-test run (`epsych.SelfTest` check I6).

| Region | Component | Notes |
|---|---|---|
| Control buttons | `addButton` ×6 + `add('gui.components.Notes', …, ButtonOnly=true)` + `add('gui.components.RegenerateTrial', …)` | Pellet, Shape, Reminder, Observe, Deliver Trials, Trough — then **Notes**, then **Regenerate Trial** last, in a `1.3x` column that both fits its two-line label and puts a gap between the triggers an operator reaches for constantly and the one that interrupts the trial in progress |
| Session clock | [[gui.components.SessionClock|gui.components.SessionClock-Class-Reference]] | Column 5, spanning rows 1–2 — the cells between the buttons and the Next Trial / Performance panels |
| Trial State | [[gui.components.Parameter_Monitor|gui.components.Parameter_Monitor-Class-Reference]] | Polls at **0.1 s**; five flags render as lamps, the rest as value labels that flash on change |
| Phase selection | [[gui.components.PhaseSelector|gui.components.PhaseSelector-Class-Reference]] | Built unconditionally — an empty phase folder must still offer **Save**, or there is no way to create the first phase |
| Staircase + Trial parameters | `controlColumn`, 22 rows | Depth bounds, step on hit/miss, p(Catch); then `# Pellets` (first under Trial Parameters), ITI, response window, repeat-delay-on-abort, stimulus delay, timeout. Scrollable |
| Sound controls | `controlColumn`, 9 rows | Level, tone/noise level, duration, modulation rate |
| Update Parameters | `addUpdateButton` | Watched handles are wired from the component registry after `build` returns |
| Filename | [[gui.components.FilenameValidator|gui.components.FilenameValidator-Class-Reference]] | Skipped, with a debug-level line, on a runtime with no compiled trials |
| Next Trial | `add('gui.components.NextTrial', …)` | `Depth` and `TrialTypeNames` — the protocol's own label for `TrialType`, so no decoding is needed here |
| Psychometric plot | `obj.Psych.Plot(axPsych)` | The staircase's own plot, when `createPsych` produced one |
| Session Performance | `add('gui.components.SessionPerformance', …)` | Hit rate, FA rate, abort rate, d′, through a `psychophysics.SessionMetrics`. Each value shows the trial counts it rests on (the component's `ShowDetail` default); right-click **Show Trial Counts** hides them |
| Parameter Scatter | [[gui.components.ParameterScatter|gui.components.ParameterScatter-Class-Reference]] | Depth × response latency, coloured by response code |
| Response History | [[gui.components.History|gui.components.History-Class-Reference]] | Colour-coded rows: green hit, red miss, blue correct reject, orange false alarm, yellow abort |

Grid column 5 (Trial State) is a **fixed** width: it holds label/value text that gains nothing from extra width, so pinning it and giving column 4 the heavier weight sends surplus width to the Parameter Scatter instead.

## Properties

All `SetAccess = protected` except the two maps, which are `Hidden`.

| Property | Holds |
|---|---|
| `PhaseSelector`, `h_PhaseSelector` | The `gui.components.PhaseSelector` and the container its `createGUI` returned |
| `ParameterMonitor` | The Trial State monitor |
| `SessionClock` | The top-row clock widget |
| `ResponseHistory` | The `gui.components.History` table |
| `h_ScatterPanel` | The `gui.components.ParameterScatter` |
| `FilenameField` | The `gui.components.FilenameValidator`, or empty when the runtime had no filename yet |
| `hReminder` | The Reminder toggle control — also present in the inherited `hButtons` |
| `UpdateButton` | The `gui.components.Parameter_Update` commit button |
| `Performance` | The `gui.components.SessionPerformance` panel |
| `NextTrialPanel` | The `gui.components.NextTrial` display |
| `NotesButton` | The [[gui.components.Notes|gui.components.Notes-Class-Reference]] instance, in its button form |
| `RegenerateButton` | The [[gui.components.RegenerateTrial|gui.components.RegenerateTrial-Class-Reference]] button re-arming the pending trial |
| `AdaptiveTrainingGUIs` | `containers.Map` of [[gui.AdaptiveTraining|gui.AdaptiveTraining-Class-Reference]] instances, keyed by parameter name |
| `AdaptiveTrainingListeners` | `containers.Map` of their `NewData` listeners |

## Methods

| Method | Kind | Role |
|---|---|---|
| `cl_AppetitiveDetection_BehaviorGUI(RUNTIME)` | constructor | Opens the window; an existing instance is replaced |
| `delete` | destructor | Deletes the adaptive-training windows and their listeners, then forwards to the base |
| `build(fig)` | protected | The layout above. In its own file, `build.m` |
| `createPsych(RUNTIME)` | protected | Returns a `psychophysics.Staircase` over `P.Depth`, or `[]` when the protocol has no `Depth` |
| `onNewData` | protected | **Deliberately empty** — see below |
| `onModeChange` | protected | Restarts the Trial State monitor on `Preview` and `Record` only |
| `deferDisplayWork` | protected | Returns **true**: this GUI's displays draw after the next trial's `NewTrial` pulse rather than inside the trial boundary (see below) |
| `trigger_ReminderTrial(src, value, RUNTIME)` | static | `PostUpdateFcn` that logs the operator's request at level 1 |
| `trigger_FreeReward(src, value, RUNTIME)` | static | `PostUpdateFcn` that delivers a free reward |
| `trigger_Shape(src, value, RUNTIME)` | static | `PostUpdateFcn` that presents one 100 % depth trial and restores the working depth |

`build`'s local `attach_trigger` installs `trigger_Shape` and `trigger_ReminderTrial` on the `hw.Parameter` itself rather than on the control, so they also fire when the value is written from elsewhere — a phase load, a remote set.

The other local functions in `build.m` carry the rest: `getp` (name resolution tolerating a `~`/`!` prefix), `ensure_session_setting` (resolve-or-create a Boolean operator setting on the software interface), `step_value` (a training step's current magnitude, falling back to `Values{1}` — `add_parameter` seeds `Values`, not `Value`, and `gui.eval_adaptive_training_mode` requires a scalar), `collect_params`, `simple_layout`, `set_catch_trials_state`, `set_stimdelay_randomization_state`, and `set_stimdelay_training_state`.

## The two stimulus-delay schemes

Which controls `build` puts up depends on whether the protocol declares `StimDelayList`, because the two ways of varying the delay cannot both be live — `StimDelay.isRandom` redraws inside `set.Value` on dispatch and would overwrite a block sequence's value.

| Protocol | **Randomize Stimulus Delay** binds to | Extra controls |
|---|---|---|
| No `StimDelayList` | `StimDelay.isRandom` | `StimDelay` Min / Max |
| With `StimDelayList` | `StimDelayBlockEnabled` | Delay List Min / Max, Delay List Step, Delay Jitter |

In the second case [[cl_AppetitiveStimDetect|cl_AppetitiveStimDetect-Class-Reference]] holds `isRandom` false for the session. Both schemes share one handler, `set_stimdelay_randomization_state` — the controls describing *how* the delay varies differ, so they arrive as a variable-length list rather than as one named argument.

**Stimulus Delay Training Mode** is a third driver of the same parameter, and it wins: [[gui.AdaptiveTraining|gui.AdaptiveTraining-Class-Reference]] steps `StimDelay` itself from its own window and its own `NewData` listener, so while training runs the delay controls are **greyed rather than hidden** — the operator can still see the configuration that resumes when training is switched off. Turning training off re-runs the randomization checkbox's `PostUpdateFcn` rather than re-enabling everything, because which delay controls are usable depends on that checkbox, not on training.

## Defaults that are decisions

- **`onNewData` is empty on purpose, and the comment there is the reason.** Clearing the Reminder toggle here withdrew the operator's request in the same pass that was about to honor it: `NewData` is broadcast for the completed trial *before* the runtime calls `selectNext` for the next one, so the Reminder button did nothing but force the trial in progress to end. The one-shot is consumed by the selector instead, in the selection pass that grants it. The performance summary is not updated here either — `gui.components.SessionPerformance` owns its own `psychophysics.SessionMetrics` and follows `NewData` itself.
- **`deferDisplayWork` opts this GUI into deferred display work.** The staircase plot, history table, scatter and performance panel hand their drawing to `epsych.EventHub`, which runs it right after the next trial's `NewTrial` pulse instead of while the subject waits through the boundary (see [[epsych.EventHub|epsych.EventHub-Class-Reference]] and [[Runtime-Performance]]). That is safe here for one reason: nothing in this class reads a *display* from `onNewData` — the trial selector and `gui.AdaptiveTraining` read the analysis objects and the trial data, and analysis is never deferred.
- **`trigger_ReminderTrial` only logs.** It deliberately does **not** set `TRIALS.FORCE_TRIAL`, which ended the trial in progress early and wrote a `DATA` record from a response the subject had not finished making. The request is queued; the button staying lit is the operator's feedback that the press registered.
- **`onModeChange` restarts the monitor only on `Preview` and `Record`.** The base class already stopped registered monitors on Stop, and polling is left stopped so the final trial state stays legible on screen after a session ends.
- **Notes are a button, not a panel.** This layout has no spare rows, and the `ButtonOnly` form of [[gui.components.Notes|gui.components.Notes-Class-Reference]] opens the log in a window of its own that remembers its position and pins on top. This is the one shipped paradigm GUI that carries a notes pad; what is typed is stamped with the completed-trial count, journaled as it is typed, and saved with the data as `Info.Notes`.
- **The same log fills itself in even when nothing is typed.** An Update Parameters commit, an `autoCommit` edit of a staircase, catch-rate or stimulus-delay setting, and every phase load or save each add a trial-stamped entry through `epsych.SessionNotes.log`. They ride along in `Info.Notes` and the trial journal, so the record of what the operator changed is part of the data set for every session.
- **Regenerate Trial is last in the row, and set apart from it.** One press is `epsych.Runtime.dispatchNextTrial` — the same call the trial loop makes at a boundary — so `isRandom` parameters redraw and a committed edit reaches the hardware without waiting for the next trial. It is **dead until Ctrl+Alt+Shift are all held**, the gesture the Update Parameters button already uses, which keeps it out of reach of a mis-click in a row of buttons pressed constantly. Both components read those modifiers from this GUI's `gui.KeyBindings`, so the order they are built in no longer decides which of them sees the key.
- **Once armed it interrupts the trial in progress and asks nothing further.** Pressed while the animal is on the platform it restarts the delay and response window under the subject, and that trial's `DATA` record carries the values from the *last* dispatch. `TrialIndex` does not move — one trial, one record — which is exactly why nothing downstream can see it happened, and why every press is written into the session notes. `Reselect` stays **false**: the selection pass is where the staircase steps, the catch hazard climbs, and a queued reminder is consumed, none of which should move because a delay was redrawn.
- **The adaptive-training windows are deleted by hand.** `gui.eval_adaptive_training_mode` creates them on demand, so they are outside the base class's component registry and the `delete` override is what stops them outliving the GUI.
- **The Present Catch Trials checkbox greys the p(Catch) fields it controls**, and asserts `PersistWithPhase` on the parameter itself. The selector marks it too, but only once at run start — asserting it here as well means the flag is right whenever the checkbox exists, including for a protocol that declares the parameter and for a session whose selector predates the flag.
- **`ensure_session_setting` exists because a Boolean the dispatcher never refreshes reads as a momentary button.** `hw.Parameter.isTransientControl` would classify these stage settings as transient controls, and a phase would neither save nor restore them; the helper sets `UpdateEveryTrial = false` and `PersistWithPhase = true` on every one.
- **Training mode is a checkbox over a real parameter, not a bare state button.** The button's state lived only in the widget, so nothing recorded whether a subject trains on a variable delay and a phase could not restore it. Its handler is a `PostUpdateFcn` rather than the widget's own `ValueChangedFcn` precisely so an *external* write — a phase load — opens or closes the training window too.
- **The training handler passes `src = []` deliberately.** Passing the checkbox would disable it and leave the operator no way to switch training back off.
- **Controls seat themselves from their parameter, and are not re-assigned after construction.** Re-assigning pushed an unseeded (empty) value back through the `autoCommit` write-back, discarding a value carried over from a previous session or a phase load.
- **`# Pellets` is a numeric field, not a dropdown.** The dropdown's item list ran off the bottom of the panel with no way to scroll past `1`. The field's `RoundFractionalValues` is forced on at the widget, because the parameter's `Type` (`Float` by default from the Protocol Designer) is immutable, and `NumPellets.Min` is ratcheted up to 1 — never lowered, since a protocol may already set a stricter floor.
- **The Phase Selector is built even with no phases.** `gui.components.PhaseSelector` tolerates a missing or empty phase folder, and hiding the control because none exist yet would leave no way to create the first one.

## Usage

`epsych.RunExpt` launches it, per the behavior-GUI contract:

```matlab
feval(FUNCS.BehaviorGUI, RUNTIME)
```

Choosing it for a project: **Subjects & Projects → Edit Project → Session Defaults → Behavior GUI**. The membership carries the choice, so selecting the subject selects the GUI.

Opening one by hand against a runtime:

```matlab
g = cl_AppetitiveDetection_BehaviorGUI(RUNTIME);
g.Performance.popOut();          % any registered display can open in its own window
delete(g)
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the base class and its `add` DSL
- [[cl_AppetitiveStimDetect Class Reference|cl_AppetitiveStimDetect-Class-Reference]] — the task's contingency, and the parameters this window exposes
- [[gui.components.Notes Class Reference|gui.components.Notes-Class-Reference]] · [[gui.components.PhaseSelector Class Reference|gui.components.PhaseSelector-Class-Reference]] · [[gui.AdaptiveTraining Class Reference|gui.AdaptiveTraining-Class-Reference]]
- [[gui.components.RegenerateTrial Class Reference|gui.components.RegenerateTrial-Class-Reference]] · [[gui.KeyBindings Class Reference|gui.KeyBindings-Class-Reference]] · [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]]
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] · [[gui.components.History Class Reference|gui.components.History-Class-Reference]] · [[gui.components.ParameterScatter Class Reference|gui.components.ParameterScatter-Class-Reference]] · [[gui.components.NextTrial Class Reference|gui.components.NextTrial-Class-Reference]]
- [[psychophysics.Staircase Class Reference|psychophysics.Staircase-Class-Reference]] — what `createPsych` returns
- [[ep_GenericGUI Class Reference|ep_GenericGUI-Class-Reference]] — the stock GUI, for contrast
- [[Behavior-GUI]] · [[Building-a-Behavior-GUI]] · [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]] · [[Parameter-Files-and-Phases]]
- Repo docs: [gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md), [cl_AppetitiveStimDetect.md](https://github.com/dstolz/epsych2/blob/master/documentation/paradigms/cl_AppetitiveStimDetect.md), [cl_SaveDataFcn.md](https://github.com/dstolz/epsych2/blob/master/documentation/paradigms/cl_SaveDataFcn.md)
