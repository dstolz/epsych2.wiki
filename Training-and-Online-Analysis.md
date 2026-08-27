# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> Training and Online Analysis

This page tours the tools an experimenter uses to train subjects and watch performance during a session: staircase (progressive) training, the trial history table, and the live performance and scatter displays. It is user-level; the analysis classes underneath are covered in [[Psychophysics-Framework]].

## Table of contents

- [How these tools stay live](#how-these-tools-stay-live)
- [Staircase training: gui.StaircaseTraining](#staircase-training-guistaircasetraining)
- [The training-mode toggle](#the-training-mode-toggle)
- [Trial history: gui.components.History](#trial-history-guihistory)
- [Performance and psychometric displays](#performance-and-psychometric-displays)
- [The psychophysics object behind the displays](#the-psychophysics-object-behind-the-displays)
- [A typical training progression](#a-typical-training-progression)
- [See also](#see-also)

## How these tools stay live

All of these components subscribe to session events rather than polling. When a trial completes, the runtime broadcasts a `NewData` event; analysis objects — `psychophysics.Psych` subclasses such as `psychophysics.Staircase`, plus `psychophysics.Detection`, which implements the same `Helper` contract without inheriting from `Psych` — process the trial and re-broadcast through their own `Helper`, and the display components listening to that refresh themselves. You wire them up once — usually in a behavior GUI's `build` method — and they update for the rest of the session with no further code. See [[Runtime-and-Events]] for the event system and [[Building-a-Behavior-GUI]] for the wiring.

> 🔑 **Nothing here polls.** Every display is driven by the `NewData` event: the analysis object recomputes, re-broadcasts through its own `Helper`, and the components listening to it redraw. Wire them once in the behavior GUI's `build` method and they stay live for the rest of the session with no further code.

## Staircase training: gui.StaircaseTraining

`gui.StaircaseTraining` configures progressive-training step rules around a single `hw.Parameter`: if the subject is doing well, make the task harder; if it is struggling, make it easier.

![The staircase training window](images/StaircaseTraining.png)

*Step rules for one parameter, with the value history below. The header shows the parameter and its current value; the **≥** and **≤** columns are the editable limits each row's **Value** is validated against.*

The window shows a 4×4 table above a value-history plot. The rows are **Step Up**, **Step Down**, **Minimum**, and **Maximum**; the columns are the parameter label, an editable lower limit (**≥**), an editable upper limit (**≤**), and the current **Value**. Edits apply immediately but are validated first — an edit that would violate the constraints (min > max, non-positive step size, value outside its limits) is rejected, the row reverts, and an error message appears in the status label.

Step semantics:

- `StepUp` and `StepDown` are positive magnitudes.
- An "up" step increases `Parameter.Value` by `StepUp`; a "down" step decreases it by `StepDown`.
- After stepping, the value is clamped to `[MinValue, MaxValue]`.

Editing the table never changes the parameter itself; the value only moves when a step is applied — which, in a session, happens automatically via the training-mode toggle below. Each step is appended to the value-history plot under the table, so you can see the trajectory of the session at a glance.

Reference: [StaircaseTraining.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/StaircaseTraining.md).

## The training-mode toggle

Task GUIs typically expose staircase training as a state (toggle) button per trainable parameter, backed by `gui.eval_staircase_training_mode`. Switching the toggle **on**:

1. Suspends the parameter's randomization (`isRandom` is saved and forced off — the staircase, not the trial schedule, now drives the value).
2. Opens (or focuses) a `gui.StaircaseTraining` window for that parameter.
3. Registers a `NewData` listener that applies one step after each trial, based on the decoded outcome.

The outcome-to-step mapping is configurable: a `StepUpResponse` and a `StepDownResponse`, each one of `"Hit"`, `"Miss"`, `"CorrectReject"`, `"FalseAlarm"`, or `"Abort"`. For example, step down (harder) on Hit, step up (easier) on Miss. For hardware-backed parameters, each applied step is also written into the pending trial table so the trial record matches what was actually presented.

Switching the toggle **off** restores the saved randomization state, closes the training window, and removes the listener.

> ⚠️ **Training mode suspends the parameter's randomization.** While the toggle is on, the staircase drives the value, not the trial schedule — `isRandom` is saved and forced off, and restored when you switch the toggle back off. Editing the step table alone never moves the parameter; only an applied step does.

Reference: [eval_staircase_training_mode.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/eval_staircase_training_mode.md). Threshold-seeking alternatives to fixed steps (`psychophysics.BestPEST`, `psychophysics.MLP`) are covered in [[Psychophysics-Framework]].

## Trial history: gui.components.History

`gui.components.History` renders a trial-by-trial table that refreshes after every completed trial:

- **Columns**: `Time` (relative to the first trial, `mm:ss`), `Response` (decoded outcome text), then any per-trial parameters you select (`ParametersOfInterest`).
- **Rows** are colored by decoded response and shown newest-first. The palette comes from the psychophysics object's `BitColors`: `psychophysics.Psych` subclasses default to saturated colors (green Hit, red Miss, blue CorrectReject, orange FalseAlarm, gray Abort), while `psychophysics.Detection` overrides them with a pastel set — which is what the screenshot below shows. The order is chronological; note that `TrialID` is a schedule/condition identifier, *not* chronological order.
- **Sorting and rearranging**: click a column header to sort (numeric columns sort numerically), drag headers to reorder columns.
- **Right-click menu**: show/hide parameter columns, reset sort, reset column order.
- **Persistence**: column selection, order, and sort survive across MATLAB sessions, keyed to the hosting GUI.

> ⚠️ **`TrialID` is a schedule/condition identifier, not a trial number.** Chronological order is the index into the `DATA` array — the history table's own ordering. Sorting by `TrialID` sorts by condition, which is rarely what you want when reading a session back.

```matlab
H = gui.components.History(pObj, panel);                 % pObj = a psychophysics object
H.ParametersOfInterest = {'SNR','TargetLevel','Block'};
```

Reference: [gui_History.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_History.md).

![History, Performance, and PsychPlot side by side](images/OnlineAnalysis.png)

*The three trial-outcome displays after 150 trials of the [detection example](https://github.com/dstolz/epsych2/tree/master/examples/detection_task) — walked through step by step in [Detection_Task_3_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_3_BehaviorGUI.md) — all fed from the same session. `gui.components.History` is newest-first and colored by decoded response; `gui.components.Performance` tabulates d′ and hit rate per level; `gui.components.PsychPlot` draws the psychometric function those numbers describe.*

## Performance and psychometric displays

These live in `obj/+gui/` and attach to a psychophysics object the same way:

- **`gui.components.Performance`** — a table of performance statistics (d', hit rate, trial counts) per value of your independent variable(s), updating automatically as data arrive.
- **`gui.components.PsychPlot`** — an online psychometric summary plot; `PlotType` selects `'DPrime'`, `'APrime'`, `'Hit_Rate'`, `'FA_Rate'`, or `'Bias'` against the tracked parameter, with optional log X axis. `'APrime'` is the nonparametric sensitivity index, drawn against a chance line at 0.5 rather than 0.
- **`gui.components.OnlinePlot`** — real-time multi-trace plotting of hardware activity for one box: each watched parameter (or each bit of an RPvds bitmask bank) becomes a scrolling trace, with pause, time-window, and trial-locked plotting controls. This is the "what is the hardware doing right now" view rather than a trial-outcome view. Which traces, in what order, and how they look are settable both from code (`setWatched`, `setTraceOrder`, `setTraceColor`) and from its right-click menu, and the arrangement is remembered per `PreferenceTag`. Add it with `obj.add('gui.components.OnlinePlot', panel, Source={...})`; reads are batched one call per interface per tick, so a dense display costs a fraction of what polling each parameter would.
- **`psychophysics.NAFC`** — not a `gui.` component but a display all the same: an N-alternative forced choice analysis that draws its own plot into an axes you give it, and redraws on every trial. Three pictures from the same trials, switched from the plot's right-click menu — the per-alternative **choice functions** against the tracked parameter, **proportion correct** against a 1/N chance line, or the **confusion matrix**. This is what a discrimination task watches instead of hit and false-alarm rates; the [[Two-AFC Task|Two-AFC-Task]] tutorial shows one live.
- **`gui.components.ParameterScatter`** — a generic scatter plot comparing any two per-trial parameters, with an optional third mapped to marker color. X/Y/color dropdowns can be changed at any time; `Trial Number` (chronological) is always offered; categorical (text) parameters get labeled integer positions and discrete colors. Right-click the axes for marker style, size, opacity, colormap, log axes, and grid — all selections persist across sessions per GUI.

```matlab
% In a behavior GUI's build method:
obj.register(gui.components.Performance(obj.Psych, panelPerf));
obj.register(gui.components.PsychPlot(obj.Psych, uiaxes(panelPsych)));
obj.register(gui.components.ParameterScatter(obj.RUNTIME, panelScatter, ...
    XParameter='Trial Number', YParameter='Depth', ColorParameter='RespCode'));
```

![gui.components.ParameterScatter](images/ParameterScatter.png)

*Tone level against trial index for the same session, colored by the synthetic `Response` parameter — the response code decoded to its outcome name, which is usually more readable than the raw `RespCode`. The three dropdowns can be changed at any time; the plot is a general "what happened across the session" view, not a fixed chart.*

`gui.components.ParameterScatter` also works offline: pass a saved `DATA` struct array instead of a runtime or psych object to explore a finished session. References: [gui_ParameterScatter.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterScatter.md), and the class files under [obj/+gui/](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui).

## The psychophysics object behind the displays

`gui.components.History`, `gui.components.Performance`, and `gui.components.PsychPlot` all take a **psychophysics object** as their data source — `psychophysics.Detection` (hit rate, false-alarm rate, d'), or a `psychophysics.Psych` subclass such as `psychophysics.Staircase` (reversal detection and threshold estimation) or `psychophysics.NAFC` (which alternative was chosen, and whether it was right). Detection is deliberately not a `Psych` subclass; it owns its own `Helper` and broadcasts `NewData` itself, which is all the displays actually require. In user terms:

- It subscribes to the runtime's `NewData` event and recomputes its results after every trial.
- It re-broadcasts through its own `Helper`, which is what the display components listen to — so the displays always render *processed* results, never a half-updated state.
- The same classes work offline: construct one from a saved `DATA` array to recompute the session's results after the fact.
- On `psychophysics.Psych` subclasses, `ExcludedTrials` lets you drop trials (by index or logical mask) from the analysis; changing it refreshes everything downstream. `Detection` has no such property.

> 🔑 **The same classes work offline.** Construct a psychophysics object (or `gui.components.ParameterScatter`) from a saved `DATA` array and every display recomputes a finished session after the fact — the live and post-hoc paths are the same code, so a figure made in analysis matches what the operator saw at the rig.

In a `gui.BehaviorGUI` subclass you create this object once in the `createPsych` hook and the base class routes events for you (see [[Building-a-Behavior-GUI]]). For choosing and extending analysis classes — Detection vs. Staircase vs. NAFC, BestPEST/MLP adaptive tracks, writing your own subclass — see [[Psychophysics-Framework]] and [psychophysics_Psych.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Psych.md).

## A typical training progression

1. **Shaping**: load the shaping phase (see [[Parameter-Files-and-Phases]]), watch `gui.components.OnlinePlot` and the monitor lamps to confirm the subject is interacting with the hardware.
2. **Progressive training**: enable the staircase toggle on the difficulty parameter; watch the value-history plot walk toward threshold and the `gui.components.History` table for outcome streaks.
3. **Psychometric testing**: disable training mode (randomization resumes), load the testing phase, and watch `gui.components.Performance` / `gui.components.PsychPlot` build the psychometric picture across levels.

## See also

- [[Running-a-Session]] — session workflow around these tools
- [[Parameter-Files-and-Phases]] — phases and manual parameter adjustment
- [[Building-a-Behavior-GUI]] — embedding these components in your task GUI
- [[Psychophysics-Framework]] — the analysis classes in depth
- [[Data-and-Save-Functions]] — what ends up in the saved DATA array
