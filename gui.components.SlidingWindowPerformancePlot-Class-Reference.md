# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SlidingWindowPerformancePlot` Class Reference

One detection metric against trial number, one line per stimulus value, cumulative or over a sliding window: [obj/+gui/+components/@SlidingWindowPerformancePlot/SlidingWindowPerformancePlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SlidingWindowPerformancePlot/SlidingWindowPerformancePlot.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]]; for the analysis that computes the curve, [[psychophysics.Detection|psychophysics.Detection-Class-Reference]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class SlidingWindowPerformancePlot {
        +psychObj
        +plotType
        +windowSize
        +palettename
        +Marker
        +MarkerSize
        +LineStyle
        +LineWidth
        +hAxes
        +hLines
        +Curves
        +hl_NewData
        +cm
        +WINDOW_CHOICES
        +SlidingWindowPerformancePlot(pObj, ax)
        +update()
        +plot()
        +getComponentSpec()$
    }

    class Detection {
        +Events
        +IncludeAborts
        +CorrectionMode
        +windowed(windowSize)
    }

    class EventHub {
        +deferFor(source, owner, tag, fcn)$
    }

    SlidingWindowPerformancePlot --> Detection : psychObj, listens to Events.NewData
    SlidingWindowPerformancePlot ..> Detection : Curves = windowed(windowSize)
    SlidingWindowPerformancePlot ..> EventHub : redraw deferred past the boundary

    note for SlidingWindowPerformancePlot "Handle class, not a gui.PopOut. It computes NOTHING: the curve is Detection.windowed, redrawn whole on every update."
```

`SlidingWindowPerformancePlot` is in the `gui.components` package, `Detection` in `psychophysics`, `EventHub` in `epsych`; the diagram drops the prefixes.

## What it draws

The point at trial *t* is computed from every trial so far (`windowSize = 0`, cumulative) or from the last `windowSize` trials. The whole curve is `psychObj.windowed(windowSize)` — running sums over the session, one pass whatever its length — and this class only draws it.

| `plotType` | Lines | Reference line |
|---|---|---|
| `"DPrime"` (default) | one per stimulus value | d′ = 1 |
| `"APrime"` | one per stimulus value | chance, 0.5 |
| `"HitRate"` | one per stimulus value | none |
| `"Criterion"` | one per stimulus value | no bias, 0 |
| `"FARate"` | **one**, the pooled catch trials | none |

The legend is titled with the analysis's `ParameterName` (or *False alarms*), and the axes title says *Cumulative* or *Last N trials*. Right-click the axes for **Metric** and **Window** (`WINDOW_CHOICES`: cumulative, 10, 20, 50, 100).

## Properties

All public properties are `SetObservable`.

| Property | Default | Role |
|---|---|---|
| `psychObj` | | The [[psychophysics.Detection|psychophysics.Detection-Class-Reference]] that computes the curve |
| `plotType` | `"DPrime"` | `DPrime`, `APrime`, `HitRate`, `FARate`, or `Criterion`. Setting it redraws from the curves already computed |
| `windowSize` | `0` | Trials in each window; `0` is cumulative. Setting it recomputes |
| `palettename` | `"lines"` | Colormap function for the lines, read **at construction** into `cm` |
| `Marker` / `MarkerSize` / `LineStyle` / `LineWidth` | `'.'` / `10` / `':'` / `1.5` | Line style. Setting one restyles the lines already drawn |
| `hAxes`, `hLines`, `hl_NewData` | | `SetAccess = private`. The axes, one line per series, the listener |
| `Curves` | `[]` | `SetAccess = private`. `psychObj.windowed(windowSize)` as last drawn |
| `cm` | | `SetAccess = private`. The line colours |
| `WINDOW_CHOICES` | `[0 10 20 50 100]` | `Constant`. The windows offered on the menu |

## Methods

| Method | Role |
|---|---|
| `SlidingWindowPerformancePlot(pObj, ax)` | `pObj` must be a `psychophysics.Detection`; `ax` defaults to `gca`. Builds the menu, attaches the `NewData` and tab-shown listeners, and draws |
| `update()` | Recompute `Curves` from the analysis and redraw |
| `plot()` | Redraw `Curves` as the selected metric, without recomputing |
| `delete()` | Release the listeners and the context menu |
| `getComponentSpec()` | **Static.** The *Sliding Window* palette entry: a classic axes, `requires = "psych"`, `psychTypes = "psychophysics.Detection"` — so a GUI whose analysis is a `psychophysics.Staircase` skips it rather than throwing |

## Defaults that are decisions

- **The curve is redrawn whole, never extended a point at a time.** Because it comes from `windowed()` over the analysis's `DATA`, a review scrubbed backwards, an offline analysis, and an `ExcludedTrials` change all show the right curve rather than one point per event received.
- **The X axis is trial number, not stimulus value.** This is the "is the animal still working" plot; [[gui.components.PsychPlot|gui.components.PsychPlot-Class-Reference]] is the "what can it hear" plot. A session usually wants both, and they read the same analysis object, so they agree on which trials count.
- **Cumulative is the default and the window is opt-in.** A cumulative curve is stable and easy to read; a sliding window is what you switch to when you suspect performance is drifting within the session.
- **Aborts, rate corrections and exclusions are the analysis's settings, not the plot's.** `windowed()` applies the object's `IncludeAborts`, `CorrectionMode` and `infCorrection`, which is what keeps this plot, the psychometric plot and the session summary from disagreeing. `TrialWindow` is the one Detection setting `windowed()` does not apply — the window is.
- **A′ takes the observed rates** whatever the correction mode: it is defined at 0 and 1, so correcting the rates would only bias it toward chance. That decision lives in `psychophysics.Metrics.fromCounts`.
- **Per trial only the line data change.** Lines are rebuilt only when the series change (a value first seen, a switch to or from the pooled false-alarm line); the legend, labels and title only when the series, metric or window do; the reference line is made once and moved. Rebuilding them every trial made each redraw re-lay out the axes. The reference line is held rather than looked up, because `HandleVisibility = 'off'` hides it from `findobj` — looked up by tag, a new one piled up on every redraw.
- **The redraw is display work, and is deferred.** The listener hands `update` to `epsych.EventHub.deferFor`: right after the next trial's `NewTrial` pulse during a session that defers display work, at once otherwise. On a hidden tab the update is skipped and caught up when the tab is shown. See [[Runtime-Performance]].

## Usage

```matlab
swp = gui.components.SlidingWindowPerformancePlot(D, axes(fig));   % D is a psychophysics.Detection
swp.plotType   = "HitRate";
swp.windowSize = 50;          % performance over the last 50 trials
```

From a behavior GUI: `obj.add('gui.components.SlidingWindowPerformancePlot', panel)`, which builds the axes inside the container and passes the GUI's analysis object.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — `windowed`, the curve itself
- [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]] — metrics against stimulus value
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] · [[gui.components.Performance Class Reference|gui.components.Performance-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
