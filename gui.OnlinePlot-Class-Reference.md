# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.OnlinePlot` Class Reference

Real-time multi-trace plotting of hardware activity for one box: [obj/+gui/@OnlinePlot/OnlinePlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40OnlinePlot/OnlinePlot.m).

This page is the class card. It is TDT-oriented by convention rather than by API — the parameters it looks for (`_TrigState~<BoxID>`, `_TrialNum~<BoxID>`, the `~BMid-*` bitmask banks) are published by the standard EPsych RPvds macros — so it sits beside the general behavior-GUI components rather than among them. See [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class OnlinePlot {
        +hax
        +watchedParams
        +trialParam
        +BoxID
        +OnlinePlot(RUNTIME, source, hax, BoxID)
    }

    class Parameter {
        +Value
    }

    class Runtime {
        +Interfaces
        +filter_parameters()
        +find_parameter()
    }

    OnlinePlot --> Parameter : parameter mode polls each
    OnlinePlot --> Runtime : resolves banks and watches Interfaces mode

    note for OnlinePlot "Handle class with its own timer. Bitmask-bank mode reads ONE parameter per tick and decodes its bits into many traces — far cheaper than polling one parameter per trace."
```

`OnlinePlot` is in the `gui` package, `Parameter` in `hw`, `Runtime` in `epsych`.

## Two data sources

Selected by the `source` input:

| Mode | `source` is | Behaviour |
|---|---|---|
| **Parameter** | An array of `hw.Parameter` objects, or parameter names | Each parameter is polled every tick and plotted as its own trace. Omit `source` (or pass `[]`) to choose from a list dialog |
| **Bitmask-bank** | The name(s) of a bitmask bank published by the RPvds macros — a `~BMid-<bank>` parameter plus one `~BM-<bank>#<bit>^<label>` per bit | The bank parameter is read **once per tick** and its bits decoded into one trace per labelled bit |

Bitmask-bank mode replaces the former `gui.OnlinePlotBM` class.

## Properties

| Property | Role |
|---|---|
| `hax` | The axes |
| `watchedParams` | The `hw.Parameter` objects plotted (parameter mode) |
| `trialParam` | Parameter for trial-locked (triggered) plotting; empty disables it |
| `BoxID` | Which box's activity is shown |

## Defaults that are decisions

- **Bitmask-bank mode exists because polling is the cost.** One read per tick decoded into many traces is far cheaper than one read per trace, which is what makes a dense digital display affordable during a run.
- **Trial-locked plotting is opt-in** via `trialParam`: empty means a free-running time window, which is the right default for watching a rig rather than analysing a trial.
- **It is TDT-oriented by convention, not by API.** Nothing in it is TDT-specific at the interface level — it goes through `epsych.Runtime.find_parameter` and `filter_parameters` like anything else — but the parameters it looks for are the ones the standard EPsych RPvds macros publish. A paradigm on another backend generally wants [[gui.ParameterTracker|gui.ParameterTracker-Class-Reference]] or [[gui.Parameter_Monitor|gui.Parameter_Monitor-Class-Reference]] instead.
- **The mode listener tolerates a runtime with no interfaces.** With nothing attached there is no `mode` that could change, and the plot still draws — which is what lets a GUI holding one open under [[RunExpt-SelfTest]] check I6.
- **Its timer name is uniquified per instance.** `gui.GenericTimer` *adopts* an existing timer of the same name, so a name fixed by `BoxID` alone made two plots on one box share one timer — and the first torn down deleted it under the second, which then threw on its next property write. Survivable while this was one window per box; not once it can be embedded, and placed twice, from [[Behavior-GUI-Builder]].

## Usage

```matlab
obj = gui.OnlinePlot(RUNTIME, source, hax, BoxID);
obj = gui.OnlinePlot(RUNTIME, [], hax, 1);         % pick parameters from a dialog
obj = gui.OnlinePlot(RUNTIME, {'Behavior'}, hax);  % one trace per labelled bit of a bank
```

In a `gui.BehaviorGUI` subclass, or from [[Behavior-GUI-Builder]], the axes is a classic `axes` inside a panel and the source must be **named** — an empty one opens a list dialog, which a generated `build` must never do.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.ParameterTracker Class Reference|gui.ParameterTracker-Class-Reference]] · [[gui.Parameter_Monitor Class Reference|gui.Parameter_Monitor-Class-Reference]]
- [[gui.Triggers Class Reference|gui.Triggers-Class-Reference]] — the other TDT-specific component
- [[Behavior-GUI-Components]] · [[Hardware-Abstraction-Layer]]
