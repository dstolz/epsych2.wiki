# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SlidingWindowPerformancePlot` Class Reference

A live-updating plot of performance metrics against trial number, cumulative or over a sliding window: [obj/+gui/+components/@SlidingWindowPerformancePlot/SlidingWindowPerformancePlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SlidingWindowPerformancePlot/SlidingWindowPerformancePlot.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class SlidingWindowPerformancePlot {
        +psychObj
        +plotType
        +windowSize
        +palettename
        +MarkerSize
        +Marker
        +LineStyle
    }

    class Detection {
        +Events
    }

    SlidingWindowPerformancePlot --> Detection : psychObj, listens to NewData

    note for SlidingWindowPerformancePlot "Handle class. The X axis is TRIAL NUMBER, not stimulus value — this is the plot that answers 'is the animal still working', where gui.components.PsychPlot answers 'what can it hear'."
```

`SlidingWindowPerformancePlot` is in the `gui` package, `Detection` in `psychophysics`.

## Properties

| Property | Default | Role |
|---|---|---|
| `psychObj` | | The psychophysics object. `SetObservable` |
| `plotType` | `"dPrime"` | `dPrime`, `aPrime`, `HitRate`, `FARate`, or `Bias` |
| `windowSize` | | Trials in the sliding window; cumulative when unset |
| `palettename` | `"lines"` | Line colour palette |
| `MarkerSize` / `Marker` / `LineStyle` | `10` / `'.'` / `':'` | Aesthetics |

## Defaults that are decisions

- **The X axis is trial number, not stimulus value.** This is the "is the animal still working" plot; `gui.components.PsychPlot` is the "what can it hear" plot. A session usually wants both.
- **Cumulative is the default and the window is opt-in.** A cumulative curve is stable and easy to read; a sliding window is what you switch to when you suspect performance is drifting within the session.
- **It follows its analysis object on aborts.** Whether aborts count in the rate denominators is `psychophysics.SessionMetrics`' `IncludeAborts` decision, not a second one made here — which is what keeps this plot and the summary panel from disagreeing.
- **`aPrime` is offered but is not the default**, and takes no rate clamp: it is defined at 0 and 1, so clamping would only bias it toward chance.

## Usage

```matlab
swp = gui.components.SlidingWindowPerformancePlot(myPsychObj);
swp.plotType   = "HitRate";
swp.windowSize = 50;          % performance over the last 50 trials
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]] — metrics against stimulus value
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] · [[gui.components.Performance Class Reference|gui.components.Performance-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
