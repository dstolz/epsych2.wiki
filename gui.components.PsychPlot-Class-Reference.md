# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.PsychPlot` Class Reference

The online psychometric summary plot — d′, A′, hit rate, false-alarm rate, bias: [obj/+gui/+components/@PsychPlot/PsychPlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40PsychPlot/PsychPlot.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]]; for the analysis behind it, [[Training-and-Online-Analysis]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class PopOut {
        <<abstract>>
        +popOut()
        #createPopOut_(container)*
    }

    class PsychPlot {
        +ax
        +psychObj
        +PlotType
        +LineColor
        +MarkerColor
        +logx
        +ParameterName
        +LineH
        +ScatterH
        +TextH
        +hl_NewData
        +ValidPlotTypes$
    }

    class Detection {
        +Events
        +DPrime
        +APrime
        +Hit_Rate
        +FA_Rate
    }

    PopOut <|-- PsychPlot
    PsychPlot --> Detection : psychObj, listens to its Events.NewData

    note for PsychPlot "Handle class. It listens to the PSYCH OBJECT's own NewData, not the runtime's — the second event layer, fired after the analysis has recomputed."
```

`PopOut` and `PsychPlot` are in the `gui` package, `Detection` in `psychophysics`.

## Properties

| Property | Default | Role |
|---|---|---|
| `ax` | `gca` | The target axes |
| `psychObj` | | The psychophysics object, e.g. `psychophysics.Detection` |
| `PlotType` | `'DPrime'` | One of `ValidPlotTypes` |
| `LineColor` / `MarkerColor` | two-row defaults | One row per series |
| `logx` | `false` | Log-scale the stimulus axis |
| `ParameterName` | | `Dependent` — the stimulus parameter being plotted against |
| `LineH`, `ScatterH`, `TextH`, `hl_NewData` | | `SetAccess = private`. Graphics and the listener |
| `ValidPlotTypes` | | `Constant`: `DPrime`, `APrime`, `Hit_Rate`, `FA_Rate`, `Bias` |

## Defaults that are decisions

- **It listens to the psych object's `Events.NewData`, not the runtime's.** That is the second event layer, fired *after* the analysis has recomputed — so the plot never draws from a half-updated analysis.
- **`DPrime` is the default plot type.** It is the summary an experimenter watches; the rates are what you switch to when d′ looks wrong and you want to know which half moved.
- **`A′` takes no `infCorrection`.** It is nonparametric, chance 0.5, and defined at rates of 0 and 1 — clamping the rates would only bias it toward chance. The clamp is passed to d′ and bias and withheld from A′ at every call site.
- **A pop-out is a second independent plot** of the same object, with its own plot type and axis scaling — which is how you watch d′ and hit rate at once.

## Usage

```matlab
p = gui.components.PsychPlot(obj.Psych, ax);
p.PlotType = 'Hit_Rate';
p.logx = true;
obj.register(p);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.SlidingWindowPerformancePlot Class Reference|gui.components.SlidingWindowPerformancePlot-Class-Reference]] — the same metrics against trial number
- [[gui.components.Performance Class Reference|gui.components.Performance-Class-Reference]] — the same metrics as a table
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
