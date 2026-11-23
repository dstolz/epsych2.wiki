# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> Training and Online Analysis

This page tours the tools an experimenter uses to train subjects and watch performance during a session: adaptive (progressive) training, the trial history table, and the live performance and scatter displays. It is user-level; the analysis classes underneath are covered in [[Psychophysics-Framework]].

## Table of contents

- [How these tools stay live](#how-these-tools-stay-live)
- [Adaptive training: gui.AdaptiveTraining](#adaptive-training-guiadaptivetraining)
- [The training-mode toggle](#the-training-mode-toggle)
- [Trial history: gui.components.History](#trial-history-guicomponentshistory)
- [Performance and psychometric displays](#performance-and-psychometric-displays)
- [The psychophysics object behind the displays](#the-psychophysics-object-behind-the-displays)
- [A typical training progression](#a-typical-training-progression)
- [See also](#see-also)

## How these tools stay live

All of these components subscribe to session events rather than polling. When a trial completes, the runtime broadcasts a `NewData` event; analysis objects — `psychophysics.Psych` subclasses such as `psychophysics.Detection`, `psychophysics.Staircase`, and `psychophysics.NAFC` — process the trial and re-broadcast through their own `Events` hub, and the display components listening to that refresh themselves. You wire them up once — usually in a behavior GUI's `build` method — and they update for the rest of the session with no further code. See [[Runtime-and-Events]] for the event system and [[Building-a-Behavior-GUI]] for the wiring.

> 🔑 **Nothing here polls.** Every display is driven by the `NewData` event: the analysis object recomputes, re-broadcasts through its own `Events` hub, and the components listening to it redraw. Wire them once in the behavior GUI's `build` method and they stay live for the rest of the session with no further code.

## Adaptive training: gui.AdaptiveTraining

`gui.AdaptiveTraining` holds the step rule that drives a single `hw.Parameter` during progressive training — if the subject is doing well, make the task harder; if it is struggling, make it easier — and plots where that rule has taken it. (It was called `gui.StaircaseTraining` until the value spaces below were added; a fixed-size step is only one of the rules it can apply now.)

![The adaptive training window](images/AdaptiveTraining.png)

*A tone-level ladder after twenty trials: 2 dB quieter on a hit, 5 dB louder on a miss, bounded to 10–70 dB SPL. The preview line names the two values the next step would land on; the stair trace marks each step up (orange) and down (blue), with the current value circled. Advanced is collapsed, as it opens by default.*

Top to bottom, the window shows the parameter and its current value (with which outcome steps which way), the four step fields — **Step up**, **Step down**, **Minimum**, **Maximum**, each with the parameter's unit — the **Next** preview, and the value history as a stair trace. Edits apply immediately but are validated first: an edit that would violate a constraint (minimum above maximum, a non-positive step, a value outside its edit limits) is rejected, the field reverts, and the status line says why.

Editing a field never changes the parameter itself; the value moves only when a step is applied — which, in a session, happens automatically through the training-mode toggle below. After each step the value is clamped to `[Minimum, Maximum]`.

The preview line is what makes the rule legible before it acts: `Next ▲ 43 dB SPL (+5) ▼ 36 dB SPL (−2)` says exactly what a miss and a hit will do from where the track is now. The plot's y axis is scaled to the trace, not to the bounds, so a ladder working in a narrow range fills the axes; the minimum and maximum appear as dashed lines only when the track gets near them.

### Advanced: value spaces and edit limits

**▸ Advanced** opens a section with two things an operator sets rarely: the **value space** the steps are taken in, and the **≥ / ≤ edit limits** that bound what may be typed into the four fields. The open/closed state is remembered per rig; the rule settings themselves are not remembered between sessions, since a remembered training regime would change how a subject is trained without anyone choosing it that session.

| Value space | A step is | Use it when |
|---|---|---|
| Linear (default) | `v ± Step` | The parameter is already perceptually linear |
| Logarithmic | a fixed *proportion* of the value | Equal ratios matter — a delay, a frequency, an interval |
| Power | a step on a compressive or expansive scale | A Stevens-law perceptual scale |
| Piecewise | linear, with magnitudes from a breakpoint table | Coarse steps far from threshold, fine steps near it |

`Step up` and `Step down` keep one meaning in every space: **this many parameter units at the reference value** (shown and editable in the Advanced row). Each space is calibrated to take a linear step of the same size there, so switching space does not rescale a ladder that already works — it only changes how the ladder spreads out away from the reference. A logarithmic step from a value at or below zero is refused rather than fudged; keep `Minimum` above zero when using it.

References: [AdaptiveTraining.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/AdaptiveTraining.md), and the class card [[gui.AdaptiveTraining|gui.AdaptiveTraining-Class-Reference]].

## The training-mode toggle

Task GUIs expose adaptive training as a toggle per trainable parameter, backed by `gui.eval_adaptive_training_mode`. Prefer a checkbox bound to a Boolean `hw.Parameter` over a bare state button: the checkbox's state is recorded, so a saved phase can switch training on or off (`cl_AppetitiveDetection_BehaviorGUI` does this with `StimDelayTrainingEnabled`). Switching the toggle **on**:

1. Suspends the parameter's randomization (`isRandom` is saved and forced off — the training rule, not the trial schedule, now drives the value).
2. Opens (or focuses) a `gui.AdaptiveTraining` window for that parameter.
3. Registers a `NewData` listener that applies one step after each trial, based on the decoded outcome.

The outcome-to-step mapping is configurable: a `StepUpResponse` and a `StepDownResponse`, each one of `"Hit"`, `"Miss"`, `"CorrectReject"`, `"FalseAlarm"`, or `"Abort"`. For example, step down (harder) on Hit, step up (easier) on Miss. For hardware-backed parameters, each applied step is also written into the pending trial table so the trial record matches what was actually presented; a step the rule declines is not written.

Switching the toggle **off** restores the saved randomization state, closes the training window, and removes the listener.

> ⚠️ **Training mode suspends the parameter's randomization.** While the toggle is on, the training rule drives the value, not the trial schedule — `isRandom` is saved and forced off, and restored when you switch the toggle back off. Editing a step field alone never moves the parameter; only an applied step does.

Phases saved before the rename still work — no phase file needs re-saving. Loading a phase *while training is on* is still worth avoiding, though: a phase load restores `isRandom` itself, so it can un-suspend randomization on its own.

Reference: [eval_adaptive_training_mode.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/eval_adaptive_training_mode.md). Threshold-seeking alternatives to fixed steps (`psychophysics.BestPEST`, `psychophysics.MLP`) are covered in [[Psychophysics-Framework]].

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
- **`gui.components.SessionPerformance`** — the whole session in one panel: hit, false-alarm, abort and correct rates, counts, d′, A′, criterion, over all trials or a window (last N, first N, a range) chosen from its right-click menu. **Every value states the trials it rests on** — `Hit Rate  72.7%  8/11` — so a rate from three trials never reads like one from three hundred. The count is what the metric was actually divided by: a hit rate is over the stimulus trials the subject *answered* (aborts left out), so it is usually fewer than the trials in the window; a sensitivity index shows both of its fractions (`H 8/11  FA 2/8`); and `0/0` is why a value reads `--`. **Show Trial Counts** on the right-click menu hides or shows them.
- **The staircase plot** (`psychophysics.Staircase`'s own plot) — the tracked level trial by trial, with reversals marked and the threshold estimate in the title (latest, and the min/median/mean/max over sliding blocks of reversals). Its right-click menu sets how many reversals the threshold averages, the formula, **Show Sliding Threshold**, and a **reversal** or **sliding-threshold distribution** beside the trace; those choices are remembered across sessions. **Apply Weighted Correction** is for an *asymmetric-step* (weighted, Kaernbach) staircase — different step sizes after a hit and after a miss — whose plain reversal mean is biased toward the tail of the psychometric function: ticked, every threshold the plot shows (title, dashed **Corrected Threshold** line, sliding line, sliding distribution) is the corrected one, and a session too short to correct says why rather than showing an uncorrected number. Off by default, so no existing numbers change. A maximum-likelihood psychometric fit to the same trials (`fitPsychometric`) is available from code; see [psychophysics_StaircaseFit.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_StaircaseFit.md) and [psychophysics_WeightedStaircase.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_WeightedStaircase.md).
- **`gui.components.PsychPlot`** — an online psychometric summary plot; `PlotType` selects `'DPrime'`, `'APrime'`, `'Hit_Rate'`, `'FA_Rate'`, or `'Bias'` against the tracked parameter, with optional log X axis. `'APrime'` is the nonparametric sensitivity index, drawn against a chance line at 0.5 rather than 0.
- **`gui.components.OnlinePlot`** — real-time multi-trace plotting of hardware activity for one box: each watched parameter (or each bit of an RPvds bitmask bank) becomes a scrolling trace, with pause, time-window, and trial-locked plotting controls. This is the "what is the hardware doing right now" view rather than a trial-outcome view. Which traces, in what order, and how they look are settable both from code (`setWatched`, `setTraceOrder`, `setTraceColor`) and from its right-click menu, and the arrangement is remembered per `PreferenceTag`. Add it with `obj.add('gui.components.OnlinePlot', panel, Source={...})`; reads are batched one call per interface per tick, so a dense display costs a fraction of what polling each parameter would.
- **`psychophysics.NAFC`** — not a `gui.` component but a display all the same: an N-alternative forced choice analysis that draws its own plot into an axes you give it, and redraws on every trial. Three pictures from the same trials, switched from the plot's right-click menu — the per-alternative **choice functions** against the tracked parameter, **proportion correct** against a 1/N chance line, or the **confusion matrix**. This is what a discrimination task watches instead of hit and false-alarm rates; the [[Two-AFC Task|Two-AFC-Task]] tutorial shows one live.
- **`gui.components.ParameterScatter`** — a generic scatter plot comparing any two per-trial parameters, with an optional third mapped to marker color. X/Y/color dropdowns can be changed at any time; `Trial Number` (chronological) is always offered; categorical (text) parameters get labeled integer positions and discrete colors. Right-click the axes for marker style, size, opacity, colormap, log axes, and grid — all selections persist across sessions per GUI. **Trend Line** on the same menu overlays a quick fit — linear, quadratic, or cubic; a moving average over the last 5–100 trials; or the mean or median per x value, which is the one to use when x is a stimulus level with several trials at each step — and **Show Trend Statistics** reports it in the axes title (slope, intercept, R² and n for a line). A categorical axis holds codes rather than quantities, so no trend is drawn against a categorical y, and over a categorical x only the per-value mean and median are offered.

```matlab
% In a behavior GUI's build method:
obj.register(gui.components.Performance(obj.Psych, panelPerf));
obj.register(gui.components.PsychPlot(obj.Psych, uiaxes(panelPsych)));
obj.register(gui.components.ParameterScatter(obj.RUNTIME, panelScatter, ...
    XParameter='Trial Number', YParameter='Depth', ColorParameter='RespCode'));
```

![gui.components.ParameterScatter](images/ParameterScatter.png)

*Tone level against trial index for the same session, colored by the synthetic `Response` parameter — the response code decoded to its outcome name, which is usually more readable than the raw `RespCode` — with a 20-trial moving-average trend line, reported in the axes title. The average runs over every trial, catch trials at 0 dB included. The three dropdowns can be changed at any time; the plot is a general "what happened across the session" view, not a fixed chart.*

`gui.components.ParameterScatter` also works offline: pass a saved `DATA` struct array instead of a runtime or psych object to explore a finished session. References: [gui_ParameterScatter.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterScatter.md), and the class files under [obj/+gui/](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui).

## The psychophysics object behind the displays

`gui.components.History`, `gui.components.Performance`, and `gui.components.PsychPlot` all take a **psychophysics object** as their data source — a `psychophysics.Psych` subclass: `psychophysics.Detection` (hit rate per stimulus value against one pooled false-alarm rate, with d′, A′, c and B″), `psychophysics.Staircase` (reversal detection and threshold estimation), or `psychophysics.NAFC` (which alternative was chosen, and whether it was right). In user terms:

- It subscribes to the runtime's `NewData` event and recomputes its results after every trial.
- It re-broadcasts through its own `Events` hub, which is what the display components listen to — so the displays always render *processed* results, never a half-updated state.
- The same classes work offline: construct one from a saved `DATA` array to recompute the session's results after the fact.
- `ExcludedTrials` lets you drop trials (by index or logical mask) from the analysis; changing it refreshes everything downstream. Aborts are left out of hit and false-alarm rates by default (`IncludeAborts` changes that), on every analysis and display alike, so one session gives one d′.

On a multi-box rig a `Detection` can follow one box (`BoxID`), and it seeds itself from the trials already run, so a second analysis or a pop-out opened mid-session is not empty until the next trial.

> 🔑 **The same classes work offline.** Construct a psychophysics object (or `gui.components.ParameterScatter`) from a saved `DATA` array and every display recomputes a finished session after the fact — the live and post-hoc paths are the same code, so a figure made in analysis matches what the operator saw at the rig.

**Analysing many sessions at once** — browsing a data root, comparing thresholds across animals and days, fitting psychometric functions with psignifit, writing a replication script — is the separate add-on [behavior_analysis](https://github.com/dstolz/behavior_analysis) (`behavior.App`), cloned beside EPsych. It is not part of this repository. For one animal's sessions, **View Data Files...** in [[Subjects & Projects|Subjects-and-Projects#a-subjects-data-files]] lists them and reopens any one in its behavior GUI.

In a `gui.BehaviorGUI` subclass you create this object once in the `createPsych` hook and the base class routes events for you (see [[Building-a-Behavior-GUI]]). For choosing and extending analysis classes — Detection vs. Staircase vs. NAFC, BestPEST/MLP adaptive tracks, writing your own subclass — see [[Psychophysics-Framework]] and [psychophysics_Psych.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Psych.md).

## A typical training progression

1. **Shaping**: load the shaping phase (see [[Parameter-Files-and-Phases]]), watch `gui.components.OnlinePlot` and the monitor lamps to confirm the subject is interacting with the hardware.
2. **Progressive training**: enable the training toggle on the difficulty parameter; watch the value-history plot walk toward threshold and the `gui.components.History` table for outcome streaks.
3. **Psychometric testing**: disable training mode (randomization resumes), load the testing phase, and watch `gui.components.Performance` / `gui.components.PsychPlot` build the psychometric picture across levels.

## See also

- [[Running-a-Session]] — session workflow around these tools
- [[Parameter-Files-and-Phases]] — phases and manual parameter adjustment
- [[Building-a-Behavior-GUI]] — embedding these components in your task GUI
- [[Psychophysics-Framework]] — the analysis classes in depth
- [[Metrics Explorer|Metrics-Explorer]] — what d′, criterion and the other reported metrics do across every hit and false-alarm rate
- [[Data-and-Save-Functions]] — what ends up in the saved DATA array
