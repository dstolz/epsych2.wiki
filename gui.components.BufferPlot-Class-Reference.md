# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.BufferPlot` Class Reference

What is IN a buffer parameter, redrawn once per completed trial: [obj/+gui/+components/@BufferPlot/BufferPlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40BufferPlot/BufferPlot.m).

This page is the class card. It is the per-trial counterpart to [[gui.components.OnlinePlot|gui.components.OnlinePlot-Class-Reference]]'s scrolling scalars — a recorded waveform, a lick trace, a spike-count vector, one trial at a time. For putting one in a GUI, see [[Behavior-GUI-Components]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Where the data comes from](#where-the-data-comes-from)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Pop-out](#pop-out)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class PopOut {
        <<abstract>>
        +popOut()
        +closePopOut()
        +hasPopOut()
        #createPopOut_(container)*
        #popOutHostContainer_()
    }

    class BufferPlot {
        +XAxisUnits
        +SampleRate
        +Layout
        +NumTrialsShown
        +HistoryAlpha
        +MaxPoints
        +LineWidth
        +LineColors
        +Palette
        +YLimMode
        +Paused
        +BoxID
        +AxesH
        +BufferPlot(source, container, options)
        +update()
        +setBuffers(names)
        +bufferNames()
        +availableBuffers()
        +setTraceColor(target, rgb)
        +selectBuffers()
        +exportToWorkspace(varName)
        +hasSavedConfiguration()
        +forgetConfiguration()
        +getComponentSpec()$
    }

    class Runtime {
        +EVENTS
        +TRIALS
        +ReviewMode
        +all_parameters()
    }

    class Parameter {
        +Type
        +Value
        +Access
    }

    PopOut <|-- BufferPlot
    BufferPlot --> Runtime : NewData listener, seeded from the trial record
    BufferPlot ..> Parameter : reads only an INVISIBLE buffer, once per trial

    note for BufferPlot "Handle class. The plotted values come out of the TRIAL RECORD, not off the device — which is why the same class works live, offline over a saved DATA array, and under epsych.ReviewSession with no special case."
```

`PopOut` and `BufferPlot` are in the `gui` package, `Runtime` in `epsych`, `Parameter` in `hw`.

## Where the data comes from

`ep_TimerFcn_RunTime` already reads every readable parameter at trial completion — buffers included, since `all_parameters(Access='Read')` excludes only write-only ones — and stores the result in that trial's `DATA` record. `gui.components.BufferPlot` therefore takes each buffer **out of the trial record** rather than reading the device a second time: a 131072-sample buffer is another multi-megabyte transfer (a COM one, on `hw.TDT_RPcox`) for numbers the runtime is already holding.

Only a buffer the record cannot carry — an invisible parameter, which `all_parameters` filters out of that read — falls back to `hw.Parameter.Value`, once per trial, and is kept in a small ring since `DATA` will never hold it. `readParameter_` returns nothing in `ReviewMode`: [[hw.Replay|hw.Replay-Class-Reference]] would answer from a snapshot whose buffer **contents** were deliberately blanked by `epsych.SessionSnapshot.capture`.

That one decision is what makes the same class work in three places:

| Source passed to the constructor | Behaviour |
|---|---|
| `epsych.Runtime` (or anything with an `EVENTS` property) | Listens for `NewData`, seeds `DATA` from `TRIALS(1).DATA` |
| A `psychophysics.Psych` object | Listens to its `Events`, seeds from its `DATA` |
| A `DATA` struct array | Offline: no listener, the array is the whole session |
| `[]` | An empty plot |

Under [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] the runtime notifies with `DATA(1:k)`, so the last record *is* the trial being reviewed and seeking backward is a redraw, not a rewind.

## Properties

Every one is `SetObservable`; a `PostSet` listener over the display set redraws immediately, so setting a property from a script and picking the same thing off the right-click menu land in the same place.

| Property | Default | Role |
|---|---|---|
| `XAxisUnits` | `'samples'` | `'samples'`, `'seconds'`, `'milliseconds'`. Asking for time with no sample rate anywhere falls back to samples rather than inventing a rate |
| `SampleRate` | `0` | Hz; `0` means unknown. The constructor also accepts `"auto"`/`"module"`, which reads it off the owning `hw.Module` |
| `Layout` | `'overlay'` | `'overlay'` (one pair of axes plus a legend) or `'stacked'` (a vertical band each, labelled on the y axis) |
| `NumTrialsShown` | `1` | The newest trial plus this many behind it |
| `HistoryAlpha` | `0.3` | How faint the oldest history trace is; the ramp runs from here up to just under the newest, which stays opaque |
| `MaxPoints` | `10000` | Envelope target. `Inf` draws every sample |
| `LineWidth`, `LineColors`, `Palette` | `1`, palette-derived, `'Okabe-Ito'` | Trace appearance. `LineColors` rows short of the trace count fill from the palette |
| `ShowGrid`, `ShowLegend` | `true`, `true` | Axes decoration. The legend exists only in `overlay` |
| `YLimMode`, `YLim` | `'auto'`, `[0 1]` | Freeze the y axis so one large trial cannot rescale the rest |
| `Paused` | `false` | Stop capturing and redrawing. The trial record is unaffected |
| `BoxID` | `[]` | Restrict `NewData` updates to these boxes; empty accepts all |
| `AxesH`, `ContainerH`, `LegendH` | — | `SetAccess = private`: the `uiaxes`, the container supplied at construction, the legend |

The axes is a `uiaxes`, not a classic `axes`: every behavior GUI figure is a `uifigure` and this component draws nothing a `uiaxes` cannot — unlike `gui.components.OnlinePlot`, which needs a `duration` ruler.

## Methods

| Method | Role |
|---|---|
| `update()` | Capture the newest trial and redraw, both at once. Safe to call by hand at any time; the `NewData` listener does the same two steps but defers the drawing (below) |
| `getComponentSpec()` | **Static.** The `gui.ComponentSpec` behind the [[Behavior-GUI-Builder]] palette entry |
| `setBuffers(names)` | Choose the buffers and their order — parameter names, `hw.Parameter` handles, or `DATA` field names. A name that resolves to nothing is skipped with a debug-level message, the same tolerance every `add*` helper has, so an edited protocol degrades instead of throwing |
| `bufferNames()` | What is plotted, in plot order |
| `availableBuffers()` | What could be: the runtime's `Buffer` parameters (invisible ones included — a paradigm may well want one) or, offline, the `DATA` fields holding a numeric vector. A field the runtime branch already offered is skipped, since a box-scoped `Waveform~1` is recorded as `Waveform_1` and both spellings put one buffer in the picker twice |
| `setTraceColor(target, rgb)` | Colour one trace, by plot index or by buffer name. Remembered against the **name**, so it survives a reselection |
| `selectBuffers()` | The operator's `listdlg` picker (also on the right-click menu). Choosing here marks the selection as the operator's; cancelling changes nothing |
| `exportToWorkspace(varName)` | The newest trial's buffers into a base-workspace struct at **full resolution** — what is on the axes is an envelope, and nobody wants to measure one of those. Default variable `epsych_buffers` |
| `hasSavedConfiguration()` / `forgetConfiguration()` | Query or discard the saved arrangement under this plot's preference key |
| `createPopOut_(container)` / `popOutHostContainer_()` | `protected`; the `gui.PopOut` contract |

### Right-click menu

Select Buffers…, X Axis (units and Sample Rate…), Layout, Trials Shown, Line Width, Palette, Trace Colour (one entry per buffer), Resolution, Y Limits (Auto / Freeze at current / Set…), Grid, Legend, Pause, Copy Data to Workspace, Reset Appearance, and the `gui.PopOut` items. Every item calls the same public setter a script would.

## Defaults that are decisions

- **`Coefficient Buffer` parameters are not plottable here.** `BUFFER_TYPES` is `{'Buffer'}` alone. A coefficient buffer holds session-static calibration data, so there is nothing per-trial about one and every redraw would show the same numbers: it is absent from auto-selection, from **Select Buffers…**, and from the `gui.BehaviorBuilder` dialog. Naming one explicitly still resolves, and says so at debug level.
- **The x axis is buffer samples until someone says otherwise.** How many samples it holds is the only thing a buffer is guaranteed to know about itself. Stating a `SampleRate` in the constructor also switches the default units to seconds — naming a rate is what asking for a time axis looks like.
- **On `NewData` the capture happens at once and only the drawing is deferred.** A buffer the record does not carry is read off the device, and after the next trial's dispatch that tag holds the *next* trial's stimulus — so the read cannot wait. The redraw goes to `epsych.EventHub.deferFor`, which runs it right after the next trial's `NewTrial` pulse when the session has deferral on, or at once otherwise; `Paused` is asked again when it runs, since the operator may have paused in between. See [[Runtime-Performance]].
- **Decimation is a min/max ENVELOPE, not a stride.** Dropping nine samples in ten hides exactly the brief transient a buffer is usually being watched for. Each bin contributes its minimum and its maximum in the order they occur, so the line never runs backwards in x. Envelopes are cached by trial index (and invalidated when `MaxPoints` changes), so a `NumTrialsShown` history costs one pass per trial rather than one per redraw.
- **History is rebuilt from `DATA`, not accumulated.** Nothing goes stale when `MaxPoints` changes, and seeking backward in a review shows the trials *before* the one being scrubbed to rather than the ones that happened to be captured last.
- **Faded history traces are blended toward the axes background**, not given an RGBA `Color`. Alpha on a `Line` is not rendered the same way by every supported release; a blend reads identically on all of them.
- **A `SampleRate` the caller stated always outranks a saved one.** It is a fact about the device, not a taste. The **units** are the operator's, and they are restored.
- **A remembered SELECTION is restored only when the operator made it by hand** — the rule `gui.components.OnlinePlot` settled on. A `Buffers` list passed to the constructor is what the paradigm's `build()` asked for, and a saved list from another protocol must not silently replace it. Aesthetics are always restored.
- **The aesthetic constructor options carry no `arguments` defaults**, so "not stated" stays distinguishable from "stated as the default" and a saved setting can fill in for the former.
- **Auto-selection stops at four buffers** (`MAX_AUTO`). A region nobody configured still plots something without filling the axes — which is why, unlike Online Plot, this component has nothing to refuse: an empty buffer list is a real answer and there is no dialog it could put in front of an operator mid-session.
- **Fallback trial keys are negative.** `TrialIndex` counts up from 1, so a pre-session device read cached under a positive counter key collided with the first real trials' indices and trial 1 drew the stale construction-time read instead of its recorded buffer.

## Pop-out

`gui.components.BufferPlot` adopts [[gui.PopOut|gui.PopOut-Class-Reference]], so it appears on a [[gui.components.ComponentToolbar|gui.components.ComponentToolbar-Class-Reference]] and takes part in `gui.BehaviorGUI`'s `RestorePopOuts`. The pop-out is a second plot over the same source with its own selection, aesthetics, and preference key. `createPopOut_` deliberately passes **no** `Buffers`: a stated list reads as the paradigm's choice and would stop the constructor restoring the pop-out's own remembered selection. The host's selection is mirrored only where the pop-out has none of its own, and the host's aesthetics only the first time the window is opened — otherwise reopening it would undo what was arranged in it.

## Usage

```matlab
% In a gui.BehaviorGUI subclass's build() — registered for teardown:
obj.add('gui.components.BufferPlot', g, Buffers="Waveform~1", SampleRate="auto");
obj.add('gui.components.BufferPlot', g, Buffers=["Lick~1" "Spout~1"], Layout='stacked', ...
    NumTrialsShown=5);

% Standalone, over a runtime:
bp = gui.components.BufferPlot(RUNTIME, panel, Buffers="Waveform~1", SampleRate=24414);
bp.XAxisUnits = 'milliseconds';
bp.setTraceColor('Waveform~1', [0.8 0.2 0.2]);

% Offline, over a saved session:
S = load('SUBJ01_2026-08-25.mat');
gui.components.BufferPlot([S.data_0001 S.data_0002 S.data_0003], uifigure);
```

On the [[Behavior-GUI-Builder]] palette under **Displays** as *Buffer Plot*, poppable, with an options dialog offering the protocol's buffer parameters, the sample rate, the layout, and the trial depth. Leaving the buffer list empty generates a `build()` with no `Buffers`, and the plot takes the session's own.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.OnlinePlot Class Reference|gui.components.OnlinePlot-Class-Reference]] — live scalar traces against a clock
- [[gui.components.ParameterScatter Class Reference|gui.components.ParameterScatter-Class-Reference]] — one point per trial
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] · [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Building-a-Behavior-GUI]]
- [gui_BufferPlot.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BufferPlot.md) — the long-form reference
