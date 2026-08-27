# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.OnlinePlot` Class Reference

Real-time multi-trace plotting of hardware activity for one box: [obj/+gui/+components/@OnlinePlot/OnlinePlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40OnlinePlot/OnlinePlot.m).

This page is the class card. It is TDT-oriented by convention rather than by API — the parameters it looks for (`_TrigState~<BoxID>`, `_TrialNum~<BoxID>`, the `~BMid-*` bitmask banks) are published by the standard EPsych RPvds macros — so it sits beside the general behavior-GUI components rather than among them. See [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class PopOut {
        <<abstract>>
        +popOut()
        #createPopOut_(container)*
    }

    class OnlinePlot {
        +hax
        +watchedParams
        +trialParam
        +timeWindow
        +palette
        +redrawPeriod
        +maxTrialMarkers
        +showGrid
        +trialLocked
        +OnlinePlot(RUNTIME, source, hax, BoxID, PreferenceTag)
        +setWatched(source)
        +setTraceOrder(order)
        +traceNames()
        +setTraceColor(trace, rgb)
        +setTraceWidth(trace, w)
        +saveConfiguration()
        +forgetConfiguration()
        +hasSavedConfiguration()
    }

    class Interface {
        <<abstract>>
        +get_parameter(params)
    }

    class Parameter {
        +Value
    }

    class Runtime {
        +Interfaces
        +filter_parameters()
        +find_parameter()
    }

    PopOut <|-- OnlinePlot
    OnlinePlot --> Interface : ONE batched get_parameter per interface per tick
    OnlinePlot --> Parameter : write-only, StimType and Software ones read singly
    OnlinePlot --> Runtime : resolves banks and watches Interfaces mode

    note for OnlinePlot "Handle class with its own timer. Reads are batched PER INTERFACE, not per trace. Bitmask-bank mode reads ONE parameter per bank and decodes its bits into many traces."
```

`OnlinePlot`, `PopOut` are in the `gui` package, `Interface` and `Parameter` in `hw`, `Runtime` in `epsych`.

## Two data sources

Selected by the `source` input:

| Mode | `source` is | Behaviour |
|---|---|---|
| **Parameter** | An array of `hw.Parameter` objects, or parameter names | Each parameter is sampled every tick and plotted as its own trace. Omit `source` (or pass `[]`) to choose from a list dialog |
| **Bitmask-bank** | The name(s) of a bitmask bank published by the RPvds macros — a `~BMid-<bank>` parameter plus one `~BM-<bank>#<bit>^<label>` per bit | The bank parameter is read **once per tick** and its bits decoded into one trace per labelled bit |

Bitmask-bank mode replaces the former `gui.OnlinePlotBM` class. In bitmask mode `setWatched` also accepts **bit labels**, which narrows the bank to those bits.

## Reads are batched per interface

`hw.Parameter.get.Value` costs an `isprop` probe plus an `IsConnected` probe before the value read, and on `hw.TDT_RPcox` that connection probe is itself a `GetStatus` COM call per module — so an N-trace plot paid **2N** round trips a tick where N+1 would do. Every backend except `hw.Software` and `hw.VlcRecorder` accepts a whole `hw.Parameter` array in one `get_parameter` call (`hw.Teensy` and `hw.Bpod` serve the batch from a single device snapshot), so `build_read_plan_` groups the traces by owning interface and issues **one call per interface per tick**.

Four kinds of parameter stay on the per-parameter `.Value` path, because that is where they are correctly served: write-only ones (which read `NaN`), `StimType` ones (host-side objects rather than device state), any owned by `hw.Software` (whose `get_parameter` would recurse), and any whose parent handle has been deleted. A backend that *rejects* an array read is **demoted once**, for the rest of the session, rather than throwing or retrying a failing call every tick.

A read that throws leaves `NaN` and is logged **once per parameter and message**, so a rig unplugged mid-session cannot flood the log at the tick rate.

## Properties

| Property | Role |
|---|---|
| `hax` | The axes |
| `watchedParams` | The `hw.Parameter` objects plotted (parameter mode) |
| `trialParam` | Parameter for trial-locked (triggered) plotting; empty disables it |
| `BoxID` | Which box's activity is shown |
| `timeWindow` | The visible span, a 2-element `duration`; default `seconds([-10 3])` |
| `trialLocked`, `trialMarker`, `maxTrialMarkers` | Trial-locked mode and its onset markers |
| `palette`, `lineColors`, `lineWidth`, `yPositions` | Appearance; `palette` is one of `Okabe-Ito`, `Lines`, `Parula`, `Turbo`, `Grayscale` |
| `redrawPeriod` | Minimum seconds between redraws; `0` draws on every tick |
| `showGrid`, `setZeroToNan`, `paused`, `stayOnTop` | The remaining display switches |

## Methods

| Method | Role |
|---|---|
| `setWatched(source)` | Replace the traces — parameter handles, names, bank names, or bit labels |
| `setTraceOrder(order)` | Reorder up the y axis: a permutation of `1:N`, or the trace names in the order wanted |
| `traceNames()` | Current labels, bottom of the axes first |
| `setTraceColor(trace, rgb)` / `setTraceWidth(trace, w)` | Per-trace styling, by trace index or name |
| `selectTraces()` / `reorderTraces()` | The operator's modal dialogs; the menu items call these |
| `saveConfiguration()` / `forgetConfiguration()` / `hasSavedConfiguration()` | The saved arrangement |
| `pause()`, `update()`, `last_trial_onset()` | Timer control and the current trial anchor |

Every menu item calls the same public setter a script would, so nothing the operator can do is out of a script's reach.

## Defaults that are decisions

- **The ring buffer is sized from the time window and the timer period**, not fixed. A fixed 1000 samples is 50 s at the 0.05 s bitmask period, so widening the window past that used to draw a plot that simply stopped part way back.
- **Trial markers are recycled from a bounded pool** (`maxTrialMarkers`, default 32). One line and one text per onset was an unbounded leak: an hour at 4 s a trial left ~900 of each on the axes, every one re-rendered by every `drawnow` for the rest of the session.
- **Okabe-Ito is the default palette, not `lines`.** `lines` puts blue beside cyan and red beside orange, which on 10 px state traces is the one distinction an operator has to make at a glance. Past eight traces the palette repeats at stepped lightness, so trace 9 is a visibly paler trace 1 rather than an exact duplicate.
- **The saved ORDER and per-trace style are always re-applied; the saved SELECTION is not.** Order and colour are matched by trace **name**, so a colour follows its signal through a reorder or a protocol edit. The trace selection is restored only when the operator chose it by hand — a `source` passed to the constructor is what a paradigm's `build()` asked for, and a stale saved list from a different protocol must not silently replace it.
- **Bitmask-bank mode exists because polling is the cost.** One read per tick decoded into many traces is far cheaper than one read per trace, which is what makes a dense digital display affordable during a run.
- **Trial-locked plotting is opt-in** via `trialParam`: empty means a free-running time window, which is the right default for watching a rig rather than analysing a trial.
- **It is TDT-oriented by convention, not by API.** Nothing in it is TDT-specific at the interface level — it goes through `epsych.Runtime.find_parameter` and `filter_parameters` like anything else — but the parameters it looks for are the ones the standard EPsych RPvds macros publish. A paradigm on another backend generally wants [[gui.ParameterTracker|gui.ParameterTracker-Class-Reference]] or [[gui.components.Parameter_Monitor|gui.components.Parameter_Monitor-Class-Reference]] instead.
- **The mode listener is one per interface, not one over the array.** `hw.Interface` is `matlab.mixin.Heterogeneous` and `listener` is not sealed, so a rig running two different backends — the ordinary case once a pump or a recorder joins the TDT device — threw on construction. It also tolerates a runtime with **no** interfaces, which is what lets a GUI holding one open under [[RunExpt-SelfTest]] check I6.
- **Its timer name is uniquified per instance.** `gui.GenericTimer` *adopts* an existing timer of the same name, so a name fixed by `BoxID` alone made two plots on one box share one timer — and the first torn down deleted it under the second, which then threw on its next property write. Survivable while this was one window per box; not once it can be embedded, and placed twice, from [[Behavior-GUI-Builder]].
- **`reorderTraces` uses no nested functions.** A nested callback handle keeps its parent workspace alive for as long as the figure holds it, and that workspace held the `onCleanup` meant to delete the dialog: cancelling leaked an invisible modal window, and the *next* **Reorder Traces...** blocked in `uiwait` forever.

## Pop-out

`gui.components.OnlinePlot` adopts [[gui.PopOut|gui.PopOut-Class-Reference]], so it appears on a [[gui.components.ComponentToolbar|gui.components.ComponentToolbar-Class-Reference]] and takes part in `gui.BehaviorGUI`'s `RestorePopOuts`. The pop-out is a **fully independent instance** — its own timer, read plan, buffers and preference key, and therefore its own trace selection, order and styling. That is the point: the usual reason to pop one out is to watch a *different* set of traces large.

## Usage

```matlab
% From a behavior GUI's build()
obj.Plot = obj.add('gui.components.OnlinePlot', panel, Source={'Lick','StimOn','Reward'});

% Directly
op = gui.components.OnlinePlot(RUNTIME, source, hax, BoxID);
op = gui.components.OnlinePlot(RUNTIME, [], hax, 1);          % pick parameters from a dialog
op = gui.components.OnlinePlot(RUNTIME, {'Behavior'}, hax);   % one trace per labelled bit of a bank

op.setTraceOrder({'Reward','StimOn','Lick'});      % top of the axes last
op.setTraceColor('Reward', [0 0.6 0.45]);
```

In a `gui.BehaviorGUI` subclass, or from [[Behavior-GUI-Builder]], the axes is a classic `axes` inside a panel and the source must be **named** — an empty one opens a list dialog, which a generated `build` must never do.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.ParameterTracker Class Reference|gui.ParameterTracker-Class-Reference]] · [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]]
- [[gui.components.Triggers Class Reference|gui.components.Triggers-Class-Reference]] — the other TDT-specific component
- [[Behavior-GUI-Components]] · [[Hardware-Abstraction-Layer]]
- [gui_OnlinePlot.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_OnlinePlot.md) — the long-form reference
