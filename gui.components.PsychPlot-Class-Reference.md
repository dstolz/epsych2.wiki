# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.PsychPlot` Class Reference

The online psychometric summary plot — one metric (d′, A′, hit rate, false-alarm rate, criterion, B″) against the stimulus value: [obj/+gui/+components/@PsychPlot/PsychPlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40PsychPlot/PsychPlot.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]]; for the analysis behind it, [[Training-and-Online-Analysis]] and [[psychophysics.Detection|psychophysics.Detection-Class-Reference]].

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
        +hl_NewData
        +ValidPlotTypes
        +PsychPlot(pObj, ax)
        +update_plot()
        +update_parameter(hObj, event)
        +setup_xaxis_label()
        +setup_yaxis_label()
        +getComponentSpec()$
        #createPopOut_(container)
        #popOutHostContainer_()
    }

    class Detection {
        +Events
        +Results
        +Parameter
        +ParameterField
        +metric(name)
        +candidateParameters()
        +sourceLabel()
    }

    class EventHub {
        +deferFor(source, owner, tag, fcn)$
    }

    PopOut <|-- PsychPlot
    PsychPlot --> Detection : psychObj, listens to its Events.NewData
    PsychPlot ..> Detection : x-label click sets Parameter
    PsychPlot ..> EventHub : redraw deferred past the boundary

    note for PsychPlot "Handle class. Everything drawn comes from Detection.Results in one read, so values and metric cannot disagree. The plot READS the analysis; the only thing it ever sets is Parameter, at the operator's request."
```

`PopOut` and `PsychPlot` are in the `gui` package (`gui.components.PsychPlot`), `Detection` in `psychophysics`, `EventHub` in `epsych`; the diagram drops the prefixes.

## What it draws

One point per stimulus value in `psychObj.Results.Values`, joined by a line, with the y value from `psychObj.metric(PlotType)`. **Marker size follows the trials behind each point** (`Results.N.Trials`), so a value resting on three trials does not look as settled as one resting on thirty. The subtitle counts the stimulus trials, the title is the analysis's `sourceLabel()` (`"Subject [box]"`), and a reference line marks the landmark each metric is read against:

| `PlotType` | Reference line | Y limits |
|---|---|---|
| `DPrime` (default) | d′ = 1 | fitted to the data and the line |
| `APrime` | chance, 0.5 | `[0 1]` |
| `Criterion`, `BPrimePrime` | no bias, 0 | fitted to the data and the line |
| `HitRate`, `FARate` | none | `[0 1.05]` |

`FARate` is the pooled catch-trial rate, repeated once per stimulus value: every catch trial goes into one pool whatever value it recorded.

**Click the y label** to choose the metric. **Click the x label** to choose which `DATA` field the analysis groups stimulus trials by — the list is `psychObj.candidateParameters()`, and the choice is written to `psychObj.Parameter`, so every other display over the same analysis follows. Right-click the axes for **Open in Separate Window**; nothing else is on the menu.

## Properties

| Property | Default | Role |
|---|---|---|
| `ax` | `gca` | The target axes — a **classic** `axes`, not a `uiaxes` |
| `psychObj` | | The [[psychophysics.Detection|psychophysics.Detection-Class-Reference]]. Setting it redraws |
| `PlotType` | `'DPrime'` | One of `ValidPlotTypes`. Setting it redraws |
| `LineColor` / `MarkerColor` | two-row defaults | Line and marker colours; the first row is used |
| `logx` | `false` | Log-scale the stimulus axis |
| `ParameterName` | | `Dependent` — `psychObj.ParameterName`, the x-axis label |
| `LineH`, `ScatterH`, `hl_NewData` | | `SetAccess = private`. The line, the marker scatter, and the listener |
| `ValidPlotTypes` | | `Constant`: `DPrime`, `APrime`, `HitRate`, `FARate`, `Criterion`, `BPrimePrime` |

## Methods

| Method | Role |
|---|---|
| `PsychPlot(pObj, ax)` | `pObj` must be a `psychophysics.Detection`. Attaches the `NewData` listener and a tab-shown listener, and builds the context menu |
| `update_plot()` | Redraw from `psychObj.Results`. Writes a label, title, limit or reference line only when its value changed |
| `update_parameter(hObj, event)` | The axis-label click: picks the metric (`ordinate`) or the analysis's grouping field (`abscissa`) |
| `setup_xaxis_label()` / `setup_yaxis_label()` | (Re)create the clickable axis labels |
| `delete()` | Release the listeners and the context menu |
| `getComponentSpec()` | **Static.** The *Psych Plot* palette entry: `requires = "psych"` and `psychTypes = "psychophysics.Detection"`, so a GUI whose analysis is a `psychophysics.Staircase` skips it. It draws into a classic axes that `gui.BehaviorGUI.add` makes inside the container, so pass a panel or grid cell, never an axes of your own |
| `createPopOut_(container)` / `popOutHostContainer_()` | **Protected.** A second plot on the same analysis, in a new classic axes, copying colours, `logx` and `PlotType` |

## Defaults that are decisions

- **Reading never writes.** The plot reads `Results` and `metric()` and never sets the analysis's trial types or window. An older `Detection` set its target trial type inside its getters, so a PsychPlot sharing the object with a sliding-window plot read values over one set of trials and rates over another.
- **It listens to the analysis object's `Events.NewData`, not the runtime's.** That is the second event layer, fired *after* the analysis has recomputed — on every trial and on every change of the analysis's settings — so the plot never draws from a half-updated analysis.
- **The redraw is display work, and is deferred.** The listener hands `update_plot` to `epsych.EventHub.deferFor`: during a session that defers display work it runs right after the next trial's `NewTrial` pulse, otherwise at once. The analysis itself is never deferred. See [[Runtime-Performance]].
- **On a hidden tab it does not draw at all.** The redraw is skipped and marked stale, and caught up when the tab is shown (`gui.isShown` / `gui.onShown`).
- **The reference line is held, not looked up.** It is `HandleVisibility = 'off'`, which `findobj` cannot see; looked up by tag it was never found and stayed at 1 whatever the metric.
- **`DPrime` is the default plot type.** It is the summary an experimenter watches; the rates are what you switch to when d′ looks wrong and you want to know which half moved.
- **A′ takes the observed rates under every correction mode.** It is nonparametric, chance 0.5, and defined at rates of 0 and 1 — correcting the rates would only bias it toward chance. That decision lives in `psychophysics.Metrics.fromCounts`, not here.
- **A pop-out is a second independent plot** of the same analysis, with its own metric and axis scaling — which is how you watch d′ and hit rate at once. Its x-axis grouping is the analysis's, so it is shared.

## Usage

```matlab
p = gui.components.PsychPlot(obj.Psych, ax);   % obj.Psych is a psychophysics.Detection
p.PlotType = 'HitRate';
p.logx = true;
obj.register(p);
```

From a behavior GUI, `obj.add('gui.components.PsychPlot', panel)` builds it over the GUI's analysis object and registers it. When the session's analysis is not a `Detection` — or there is none — `add` skips it with a debug-level message rather than throwing, which is what the spec's `psychTypes` is for.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — `Results`, `metric`, `candidateParameters`
- [[gui.components.SlidingWindowPerformancePlot Class Reference|gui.components.SlidingWindowPerformancePlot-Class-Reference]] — the same metrics against trial number
- [[gui.components.Performance Class Reference|gui.components.Performance-Class-Reference]] — the same numbers as a table
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
