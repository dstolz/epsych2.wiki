# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SessionPerformance` Class Reference

The generic session performance summary — counts, rates, d′, criterion: [obj/+gui/+components/@SessionPerformance/SessionPerformance.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SessionPerformance/SessionPerformance.m).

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

    class SessionPerformance {
        +Analysis
        +TrialWindow
        +Metrics
        +FontSize
        +ValueColors
        +ContextMenu
        +setTrialWindow(w)
    }

    class SessionMetrics {
        +Results
        +TrialWindow
    }

    class TrialWindow {
        +all()$
        +lastN(n)$
        +firstN(n)$
        +range(a, b)$
        +parse(v)$
    }

    PopOut <|-- SessionPerformance
    SessionPerformance "1" o-- "1" SessionMetrics : Analysis does the computation
    SessionMetrics --> TrialWindow

    note for SessionPerformance "Handle class. The GUI computes NOTHING — psychophysics.SessionMetrics does, so the same numbers are available headlessly and offline."
```

`PopOut` and `SessionPerformance` are in the `gui` package, `SessionMetrics` and `TrialWindow` in `psychophysics`.

## Properties

| Property | Role |
|---|---|
| `Analysis` | The `psychophysics.SessionMetrics` doing the computation |
| `TrialWindow` | Which trials are included; accepts any `TrialWindow.parse` form |
| `Metrics` | The metric names displayed, in display order |
| `FontSize` | The **caption** size in points — see below |
| `ValueColors` | Struct mapping a metric `Kind` to a hex colour |
| `ContextMenu` | The right-click menu; host GUIs may append items |

## The trial window is a first-class setting

Which trials the metrics are computed from is **visible, not implicit**: the panel header always states the active window — *"Last 20 trials (28–47)"*.

Set it two ways:

```matlab
obj.TrialWindow = "all";       % every trial
obj.TrialWindow = 50;          % the last 50 trials
obj.TrialWindow = [20 100];    % trials 20 through 100
obj.setTrialWindow(psychophysics.TrialWindow.lastN(20))
```

or by the operator: right-click → **Trials Included**, which offers All Trials, a set of Last-N presets, and prompts for a custom last-N, first-N, or range.

## Defaults that are decisions

- **The panel computes nothing.** `psychophysics.SessionMetrics` does, which is what makes the same numbers reproducible headlessly and offline — a plot and a paper agree because they call the same object.
- **The active window is always stated in the header.** A d′ is meaningless without knowing what it was computed over, and a summary panel that quietly changed scope would be worse than none.
- **`FontSize` is the caption size and scales the whole panel**: values render 2 pt larger, the supporting counts 2 pt smaller, the header 1 pt smaller. One setting, proportional result.
- **A pop-out carries its own trial window and its own metric selection.** Watching the last 20 trials in a second window leaves the embedded panel showing the whole session — which is the point of having two.
- **Window, metric selection, and font size all persist** by `PreferenceTag`, matching `gui.components.NextTrial` and `gui.components.ParameterScatter`.
- **Aborts are excluded from rate denominators by default**, following the analysis object — an abort is a lapse of engagement, not a wrong answer. `IncludeAborts` changes it.

> 🔑 **This panel does not apply to a forced choice.** `psychophysics.SessionMetrics` assumes the stimulus/catch split of a detection task, which an N-AFC does not have — which is why `TwoAFCBehaviorGUI` carries no `gui.components.SessionPerformance`.

## Usage

```matlab
p = gui.components.SessionPerformance(obj.RUNTIME, panel);
obj.register(p);
p.TrialWindow = 20;
```

From a behavior GUI: `obj.add('gui.components.SessionPerformance', panel, Metrics=..., TrialWindow=...)`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.History Class Reference|gui.components.History-Class-Reference]] · [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
- Repo doc: [gui_SessionPerformance.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionPerformance.md)
