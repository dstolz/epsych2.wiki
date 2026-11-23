# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.AdaptiveTraining` Class Reference

The window that holds the step rule driving one `hw.Parameter` during progressive training, and plots where that rule has taken it: [obj/+gui/@AdaptiveTraining/AdaptiveTraining.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40AdaptiveTraining/AdaptiveTraining.m).

This page is the class card. For training workflows, read [[Training-and-Online-Analysis]]; for the long-form rationale, the repo docs linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [The window](#the-window)
- [Properties](#properties)
- [Methods](#methods)
- [Value spaces](#value-spaces)
- [The preview line and the plot](#the-preview-line-and-the-plot)
- [Training mode: `gui.eval_adaptive_training_mode`](#training-mode-guieval_adaptive_training_mode)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class AdaptiveTraining {
        +StepUp
        +StepDown
        +MinValue
        +MaxValue
        +StepUpLimits
        +StepDownLimits
        +MinValueLimits
        +MaxValueLimits
        +ScaleType
        +ScaleExponent
        +ScaleReference
        +Breakpoints
        +StepUpResponse
        +StepDownResponse
        +ShowAdvanced
        +WindowStyle
        +Parameter
        +Parent
        +ValueHistory
        +StepDirections
        +updateParameter(direction)
        +resetHistory()
        +stepValue(value, direction, options)$
        +isSteppable(value)$
        +sortBreakpoints(B)$
        #createUI()
        #refreshUI()
        #refreshPreview()
        #updatePlot()
    }

    class Parameter {
        +Value
        +Values
        +isRandom
        +UserData
        +Unit
        +Format
    }

    class eval_adaptive_training_mode {
        <<function>>
    }

    AdaptiveTraining --> Parameter : updateParameter writes Value
    eval_adaptive_training_mode ..> AdaptiveTraining : opens one per parameter, steps it on NewData
    eval_adaptive_training_mode ..> Parameter : suspends isRandom into UserData.ADAPTIVE

    note for AdaptiveTraining "Handle class. An edit to the rule commits immediately to the property. Only updateParameter writes the parameter."
```

`AdaptiveTraining` and `eval_adaptive_training_mode` are in the `gui` package, `Parameter` is `hw.Parameter`; the diagram drops the prefixes. `$` marks a static method, `#` a protected one.

## The window

![gui.AdaptiveTraining](images/components/AdaptiveTraining.png)

*Advanced collapsed: the parameter and its current value, which outcome steps which way, the four step-rule fields in the parameter's unit, the next-step preview, and the value-history plot.*

| Region | Holds |
|---|---|
| Header | Parameter name, `Current:` value, `▲ on <StepUpResponse>   ▼ on <StepDownResponse>`, and the **Advanced** disclosure button |
| Step fields | **▲ Step up**, **▼ Step down**, **Minimum**, **Maximum**, each followed by `Parameter.Unit`. A field's tooltip states its accepted range |
| **Advanced** | The value-space dropdown (Linear, Proportional (log), Power law, Piecewise) with `p` and `at` (reference) fields, one line saying what the active space does, and two tabs: **Edit limits** (the `≥`/`≤` table) and **Breakpoints**. Collapsed by default |
| Preview | `Next   ▲ 1600 ms (+350)   ▼ 1150 ms (-100)`, plus `[at maximum]`/`[at minimum]`/`[at both bounds]` when a bound absorbs a step |
| Plot | The value history as a stair trace |
| Status | Why an edit or a step was refused |

Right-click the plot or the step fields for **Advanced settings**, **Reset history**, and **Copy history to clipboard**.

With no `Parent`, the object creates and owns a `uifigure` titled *Adaptive Training*, sized `[400 560]` with Advanced collapsed. Opening Advanced grows an owned window **downward** by the section's 232 px rather than taking the space from the plot, and closing it gives the height back. An embedded instance never resizes its host, and deletes itself when its parent is destroyed.

## Properties

All settable properties are `SetObservable`.

**The rule**

| Property | Default | Role |
|---|---|---|
| `StepUp`, `StepDown` | `1` | Step magnitudes, finite and positive, in **parameter units at the reference value**. Always positive; the direction is the argument to `updateParameter` |
| `MinValue`, `MaxValue` | `-Inf`, `Inf` | Clamp bounds applied after every step |
| `StepUpLimits`, `StepDownLimits` | `[0 100]` | What may be typed into the two step fields. Lower bound ≥ 0, upper > 0 |
| `MinValueLimits`, `MaxValueLimits` | `[-Inf Inf]` | What may be typed into the two bound fields |
| `ScaleType` | `"linear"` | The value space: `"linear"`, `"logarithmic"`, `"power"`, or `"piecewise"` — see [Value spaces](#value-spaces) |
| `ScaleExponent` | `0.5` | `p` for `"power"`; finite and positive |
| `ScaleReference` | `NaN` | The value the magnitudes are calibrated at. `NaN` or `0` resolves automatically |
| `Breakpoints` | `zeros(0,3)` | `[FromValue StepUp StepDown]` rows for `"piecewise"`. Sorted by `FromValue` on assignment; a row with a non-finite `FromValue` is dropped |
| `StepUpResponse`, `StepDownResponse` | `"Hit"`, `"Abort"` | One of `Hit`, `Miss`, `CorrectReject`, `FalseAlarm`, `Abort`. **Display only** — shown in the header; the `NewData` listener in `gui.eval_adaptive_training_mode` is what acts on them |

**The window**

| Property | Default | Role |
|---|---|---|
| `ShowAdvanced` | the remembered choice, else `false` | Open the Advanced section. Unstated at construction, the operator's remembered preference decides; stated, it wins |
| `WindowStyle` | `"alwaysontop"` | `"alwaysontop"`, `"modal"`, or `"normal"`; used only for an owned figure |

**Read-only** (`SetAccess = private`)

| Property | Role |
|---|---|
| `Parameter` | The `hw.Parameter` being trained |
| `Parent` | The container — supplied, or the owned figure |
| `ValueHistory` | Every committed value, starting from `Parameter.Value` at construction when that is a numeric scalar; empty otherwise |
| `StepDirections` | One entry per history point: `+1` up, `-1` down, `0` the starting value |

Assigning any rule property from a script — `StepUp`, `StepDown`, `MinValue`, `MaxValue`, the four `*Limits`, `ScaleType`, `ScaleExponent`, `ScaleReference`, `Breakpoints`, or `ShowAdvanced` — refreshes the window through its set method. A scripted assignment is **not** re-validated against the edit limits or `MinValue ≤ MaxValue`: those reject-on-violation rules belong to the operator's edits, and a script is trusted the way the constructor's options are. While a field or limits-table edit is being committed, the per-property redraw stands down (a protected `Committing` flag) and the edit refreshes once at its end, because every refresh reads `Parameter.Value` — a device round trip on a hardware backend.

## Methods

| Method | Role |
|---|---|
| `G = gui.AdaptiveTraining(Parameter, Name=Value, ...)` | Build the window. Every property above except the read-only ones is also a constructor option, plus `Parent`. Limits are validated and the values clamped into them before the UI is built |
| `v = updateParameter(direction)` | Take one step: `"up"` or `"down"`, case-insensitive; anything else is a no-op. The step is taken in the configured value space, clamped to `[MinValue, MaxValue]`, written to `Parameter.Value`, appended to `ValueHistory`/`StepDirections`, and the readout, preview and plot refresh. Returns the new value, or the unchanged one when the step is declined |
| `resetHistory()` | Discard the plotted history and restart it from the current value |
| `delete()` | Remember the disclosure state, and the window position when the figure is owned; delete the UI this object built |

`updateParameter` declines in two cases, and neither throws. A parameter with no numeric scalar `Value` yet — the ordinary state before the first trial dispatch, since `add_parameter` fills `Values` and not `Value` — gets `Waiting for the first value of <name>` in the status line and is left alone. A rule the current value cannot be stepped in (a proportional ladder at or below zero) is refused with the reason in the status line, and **logged once** rather than once per trial; the latch clears on the next successful step.

`updateParameter` refreshes the readout, preview and plot but **does not call `drawnow`**. During a session it runs from a `NewData` listener, inside the trial boundary between one trial ending and the next being dispatched, and a `drawnow` there renders every pending update in every window while the subject waits. MATLAB draws when the callback that got there returns — the timer tick, or the operator's button press — which is soon enough for a plot.

**Static**

| Method | Role |
|---|---|
| `[v, info] = stepValue(currentValue, direction, Name=Value)` | The step rule as a pure function: `StepUp`, `StepDown`, `ScaleType`, `ScaleExponent`, `ScaleReference`, `Breakpoints`, `MinValue`, `MaxValue`. `info` carries `Ok`, `Message`, `Direction`, `Step`, `Unclamped`, `Clamped`, `Delta`. Never throws — a refused step returns `currentValue` with `info.Ok = false` — because its caller is a trial-completion listener. Called directly, a non-finite or zero `ScaleReference` falls back to `currentValue`, a local step; the window always passes a resolved reference |
| `tf = isSteppable(value)` | True for a numeric, scalar, non-NaN value. Static so a caller holding the value can test it without reading `Parameter.Value` again, which on a hardware backend is a device round trip |
| `B = sortBreakpoints(B)` | Put a breakpoint table into ascending `FromValue` order and drop rows whose `FromValue` is non-finite |

**Protected**: `createUI`, `refreshUI` (redraws every widget from the committed rule — the one path every commit ends in), `refreshPreview`, `updatePlot`.

### Constraint policy: reject and revert

- `MinValue` must be `<= MaxValue`.
- Every value must lie within its own limits; step sizes must be finite and `> 0`.
- Step limits must be `>= 0` with an upper limit `> 0`.
- Breakpoint entries must be numeric; a `FromValue` finite; a breakpoint step finite and `> 0`.

An edit that breaks one is **rejected**: the widget reverts to the committed value and the status line says why. The four step-rule fields carry no `Limits` of their own for this reason — a `uieditfield` that clamps on its own reverts silently.

## Value spaces

An adaptive track does not have to walk in equal native-unit steps. `ScaleType` decides how the step changes as the value moves:

| `ScaleType` | Dropdown | Rule | Use it when |
|---|---|---|---|
| `"linear"` | Linear | `v ± Step` | The parameter is already perceptually linear |
| `"logarithmic"` | Proportional (log) | `v · exp(±Step/Ref)` | Equal *ratios* matter — a delay, a frequency, an interval |
| `"power"` | Power law | `(v^p ± Step·p·Ref^(p−1))^(1/p)` | A compressive (`p < 1`) or expansive (`p > 1`) perceptual scale |
| `"piecewise"` | Piecewise | `v ± Step`, with `Step` from the breakpoint table | Coarse steps far from threshold, fine steps near it |

**The magnitudes keep one meaning.** Every space is calibrated so that its slope at the reference equals a linear step of the typed magnitude; away from the reference the spacing warps. Switching space therefore never rescales a ladder that already works — it changes only how that ladder spreads out. A 100 ms step calibrated at 400 ms stays ~100 ms at 400 ms under `"logarithmic"`, and becomes ~200 ms at 800 ms and ~50 ms at 200 ms.

**The reference is a fixed value.** Left unset it resolves to the first usable value among `MinValue`, `MaxValue`, the current value, and `1` — positive values only under `"logarithmic"`, non-zero ones otherwise — and choosing a warped space with `ScaleReference` unset writes the resolved number into the property, so the `at` field always shows it. Calibrating on the current value instead would make every step the same fraction of wherever the track happens to be: a linear step with extra arithmetic.

**`"logarithmic"` needs positive values.** A step from zero or below is refused, and the preview line says so in red. Keep `MinValue` above zero.

**`"power"`** uses sign-preserving powers, so a space holding negative values (an attenuation in dB) stays monotone across zero.

**`"piecewise"`**: the active row is the last one whose `FromValue` is at or below the current value; below the first breakpoint, `StepUp`/`StepDown` apply. Rows can be entered in any order. The **+** button appends a row seeded between the bounds; **−** removes the selected row, or the last one. Selecting Piecewise switches to the Breakpoints tab, and leaving it switches back to Edit limits.

## The preview line and the plot

The **preview line** names the two values the next step would land on, in native units with the change in parentheses. It is what makes a warped space legible: the operator types a magnitude and a curvature and reads back values instead of computing exponentials. It follows the **current** value, so it is refreshed after every step as well as after every edit, and it reads `Parameter.Value` once per refresh — both candidate steps are arithmetic over that one read. Before the parameter has a value it reads `Next   waiting for the first <name> value`.

The **plot**:

- A **stair** trace, because the parameter holds each value until the next outcome moves it; a straight line between steps would draw a ramp the rig never played.
- Markers coloured by direction — up, down, and the starting value — with the newest value circled and labelled.
- The y axis is scaled to the **trace**, not to the clamp range. `MinValue`/`MaxValue` are dashed lines, pulled into view only when the track comes near them: a ladder working between 800 and 1600 inside bounds of 400 and 4000 would otherwise occupy a quarter of the axes, and its fine structure — which reversal the animal is on — is the point of the plot.
- Under `"logarithmic"` the y axis is a log axis with round, evenly spaced ticks, so the spacing configured is the spacing seen.
- Every graphics object is created once and updated in place; one object per step would leave hundreds on the axes by the end of a session, all re-rendered on every `drawnow`.

## Training mode: `gui.eval_adaptive_training_mode`

A paradigm rarely constructs the window directly. [`gui.eval_adaptive_training_mode`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/eval_adaptive_training_mode.m) is the callback that switches training on and off for one parameter — from a state button's `ValueChangedFcn`, or preferably from the `PostUpdateFcn` of a `gui.components.Parameter_Control` checkbox bound to a Boolean `hw.Parameter` marked `PersistWithPhase`, so a saved phase carries the training state.

```matlab
[value, success] = gui.eval_adaptive_training_mode(obj, src, event, Parameter, Name=Value, ...)
```

| Switching on | Switching off |
|---|---|
| Records `Parameter.isRandom` in `Parameter.UserData.ADAPTIVE.isRandom`, and `RepeatDelayOnAbort`'s value the same way — **only** when training was not already on | Returns at once when training was never switched on: there is no snapshot to restore |
| Sets `isRandom = false` and `RepeatDelayOnAbort = false` | Restores both from the snapshot |
| Opens (or raises) a `gui.AdaptiveTraining` window, forwarding every option to the constructor | Deletes the window |
| Adds a `NewData` listener that decodes the last `RespCode` with `epsych.BitMask.decode` and steps `"up"` on `StepUpResponse`, `"down"` on `StepDownResponse` | Deletes the listener and re-enables `src` when one was passed |

Its own defaults differ from the class's: `StepUp = 350`, `StepDown = 100`, both step limits `[0 500]`, and `MinValue`/`MaxValue` and their limits from `Parameter.Min`/`Max`. The host object must expose `RUNTIME`, `AdaptiveTrainingGUIs`, and `AdaptiveTrainingListeners`; the two maps are keyed by `Parameter.Name`, and the map entry is the record of which state is in effect, which is what makes the callback idempotent in both directions. Pass `[]` as `src` when the toggle itself is the control, since a non-empty `src` is disabled while training runs.

For a parameter whose parent is not `hw.Software`, the listener also writes each stepped value into its column of `RUNTIME.TRIALS.trials`, so the trial record matches what was applied. A declined step is **not** written there: dealing a non-numeric value into the column would blank the schedule for the rest of the session.

**The snapshot survives a phase load.** `hw.Parameter.fromStruct` assigns `UserData` wholesale, so loading a phase mid-training replaces the snapshot with whatever the phase file recorded. A phase saved by an earlier release carries the same snapshot under `UserData.STAIRCASE`, the feature's former name, and is read as an equal alternative. A phase carrying no snapshot at all leaves nothing to restore: training still switches off, `isRandom` is left as it stands, and a level-0 message says so — throwing on the way *out* would abort the teardown and strand the parameter with randomization suspended. No phase file needs re-saving. A phase load also restores `isRandom` itself, which can un-suspend randomization mid-training on its own.

> ⚠️ **`updateParameter` writes `Parameter.Value` directly; synchronization is the caller's problem.** Anything *else* driving the same parameter has to stand down for the duration. Suspending `isRandom` does not stop a trial selector: `cl_AppetitiveStimDetect` stands its `epsych.BlockSequence` down while training runs, or the two would overwrite each other.

## Defaults that are decisions

- **Edits commit immediately; stepping is separate.** A field edit writes the property and never touches `Parameter.Value` — that happens only in `updateParameter`. There is no Update button, unlike `gui.components.Parameter_Control`, because a training adjustment is meant to shape the next step.
- **Reject and revert, not clamp.** A clamp would silently accept a number the operator did not mean; reverting makes the refusal visible and keeps the last good value.
- **The edit limits live under Advanced.** They bound what may be typed, are set once per rig if ever, and used to occupy two of the four columns of the settings table, where an operator read past them every time they changed a step size. Each field's range is still one hover away in its tooltip.
- **Only the disclosure state and the window position persist** (preference group `AdaptiveTraining`, keys `ShowAdvanced` and `Position`). The rule settings do not: a remembered training *regime* would change how a subject is trained without anyone choosing it that session. A remembered window size is floored at the default, plus the Advanced height when that opens, so a position saved by an older layout still shows the plot.
- **An empty `Parameter.Value` is a normal state.** Training mode can be switched on from a checkbox or a phase load before the first dispatch; the window opens with an empty history and waits.
- **Only `Name`, `Value`, `ValueStr`, `Unit` and `Format` are read from the parameter.** The unit and format are display only. The class validates its own `MinValue`/`MaxValue` and does not enforce `hw.Parameter.Min`/`Max` — `hw.Parameter` clamps on write itself.

## Usage

Switched from a paradigm's own callback, as `cl_AppetitiveDetection_BehaviorGUI` does for its stimulus delay (`event.Value` is the training checkbox's state):

```matlab
gui.eval_adaptive_training_mode(obj, [], event, pStimDelay, ...
    StepUp   = step_value(pStepUp), ...
    StepDown = step_value(pStepDown));
```

Constructed directly, with a value space chosen from code:

```matlab
G = gui.AdaptiveTraining(p, ...
    MinValue=400, MaxValue=4000, StepUp=100, StepDown=50, ...
    ScaleType="logarithmic", ScaleReference=400);

G.ScaleType   = "piecewise";
G.Breakpoints = [1500 200 100; 2500 500 250];

v = G.updateParameter("up");     % one step, clamped; returns the new value
```

Headless, the rule alone:

```matlab
[v, info] = gui.AdaptiveTraining.stepValue(1000, "up", ...
    StepUp=100, ScaleType="logarithmic", ScaleReference=400, MaxValue=4000);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.BlockSequence Class Reference|epsych.BlockSequence-Class-Reference]] — what must stand down when training drives the same parameter
- [[gui.components.Parameter_Control Class Reference|gui.components.Parameter_Control-Class-Reference]] — the staged counterpart, and the checkbox training mode is usually bound to
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] · [[psychophysics.Staircase Class Reference|psychophysics.Staircase-Class-Reference]] — the analysis of a staircase track, as distinct from this step rule
- [[Training-and-Online-Analysis]] · [[Behavior-GUI-Components]]
- Repo docs: [AdaptiveTraining.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/AdaptiveTraining.md), [eval_adaptive_training_mode.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/eval_adaptive_training_mode.md)
