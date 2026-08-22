# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.OnlinePlot` Class Reference

Real-time multi-trace plotting of hardware activity for one box: [obj/+gui/@OnlinePlot/OnlinePlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40OnlinePlot/OnlinePlot.m).

This page is the class card. It reads the `RUNTIME.HW`/`RUNTIME.TDT` structures, so it is TDT-session-specific rather than a general behavior-GUI component — see [[Behavior-GUI-Components]].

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
        +HW
        +TDT
    }

    OnlinePlot --> Parameter : parameter mode polls each
    OnlinePlot --> Runtime : bitmask-bank mode reads the RPvds banks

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
- **It is TDT-session-specific.** It reads `RUNTIME.HW`/`RUNTIME.TDT` directly, which is why it sits in the "also in the package" list rather than the general components gallery — a paradigm on another backend wants [[gui.ParameterTracker|gui.ParameterTracker-Class-Reference]] or [[gui.Parameter_Monitor|gui.Parameter_Monitor-Class-Reference]] instead.

## Usage

```matlab
obj = gui.OnlinePlot(RUNTIME, source, hax, BoxID);
obj = gui.OnlinePlot(RUNTIME, [], hax, 1);     % pick parameters from a dialog
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.ParameterTracker Class Reference|gui.ParameterTracker-Class-Reference]] · [[gui.Parameter_Monitor Class Reference|gui.Parameter_Monitor-Class-Reference]]
- [[gui.Triggers Class Reference|gui.Triggers-Class-Reference]] — the other TDT-specific component
- [[Behavior-GUI-Components]] · [[Hardware-Abstraction-Layer]]
