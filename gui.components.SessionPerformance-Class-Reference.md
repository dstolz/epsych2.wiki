# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SessionPerformance` Class Reference

The generic session performance summary — counts, rates, d′, criterion: [obj/+gui/+components/@SessionPerformance/SessionPerformance.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SessionPerformance/SessionPerformance.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]]; for the analysis behind it, [[Training-and-Online-Analysis]].

## Table of contents

- [Class diagram](#class-diagram)
- [What it is built over](#what-it-is-built-over)
- [The trial window is a first-class setting](#the-trial-window-is-a-first-class-setting)
- [Metric selection and order](#metric-selection-and-order)
- [Trial counts beside each value](#trial-counts-beside-each-value)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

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
        +ShowDetail
        +ValueColors
        +LabelColor
        +HeaderColor
        +WindowPresets
        +FontPresets
        +Parent
        +GridH
        +HeaderH
        +ContextMenu
        +getComponentSpec()$
        +setTrialWindow(w)
        +setMetrics(names)
        +setMetricOrder(order)
        +reorderMetrics()
        +setFontSize(points)
        +setShowDetail(tf)
        +refresh()
        +summaryText()
        #createPopOut_(container)
        #popOutHostContainer_()
    }

    class SessionMetrics {
        +Results
        +TrialWindow
        +IncludeAborts
        +metric(name)
        +metricNames()$
        +defaultMetrics()$
    }

    class TrialWindow {
        +allTrials()$
        +lastN(n)$
        +firstN(n)$
        +range(a, b)$
        +parse(v)$
    }

    PopOut <|-- SessionPerformance
    SessionPerformance "1" o-- "1" SessionMetrics : Analysis, read through metric()
    SessionMetrics --> TrialWindow

    note for SessionPerformance "Handle class. The GUI computes NOTHING — psychophysics.SessionMetrics does, so the same numbers are available headlessly and offline."
```

`PopOut` and `SessionPerformance` are in the `gui` package (`gui.components.SessionPerformance`), `SessionMetrics` and `TrialWindow` in `psychophysics`; the diagram drops the prefixes. `$` marks a static method, `#` a protected one.

## What it is built over

`gui.components.SessionPerformance(source, container, Name=Value)`, where `source` is one of:

| `source` | `Analysis` is |
|---|---|
| a `psychophysics.SessionMetrics` | that object, used as is and left alone on teardown |
| any other `psychophysics` analysis object | a new `SessionMetrics` over the same runtime (or, offline, the same `DATA`), with that object's stimulus and catch trial types |
| an `epsych.Runtime` | a new `SessionMetrics` over the runtime |
| a per-trial `DATA` struct array | a new `SessionMetrics` over it, for offline review |

"Any other `psychophysics` analysis object" means a `psychophysics.Psych` subclass — [[psychophysics.Detection|psychophysics.Detection-Class-Reference]] included, now that it is one; its `StimulusTrialType` and `CatchTrialType` are what the new analysis is given.

An analysis this component created is deleted with it. `container` must be a `uifigure`-based host (`uipanel`, `uigridlayout`, or `uifigure`). The panel refreshes from the analysis object's `NewData` rebroadcast, which fires *after* it has recomputed, so it never depends on listener ordering. Writing the labels is display work, so that refresh goes through `epsych.EventHub.deferFor`: during a session that defers display work it runs right after the next trial's `NewTrial` pulse, otherwise at once. The analysis itself is never deferred.

## The trial window is a first-class setting

Which trials the metrics are computed from is **visible, not implicit**: the panel header always states the active window — *"Last 20 trials (28–47)"*.

Set it two ways:

```matlab
obj.TrialWindow = "all";       % every trial
obj.TrialWindow = 50;          % the last 50 trials
obj.TrialWindow = [20 100];    % trials 20 through 100
obj.setTrialWindow(psychophysics.TrialWindow.lastN(20))
```

or by the operator: right-click → **Trials Included**, which offers All Trials, the `WindowPresets` Last-N entries, and prompts for a custom last-N, first-N, or range.

## Metric selection and order

**Which** metrics are shown is `Metrics` — any subset of `psychophysics.SessionMetrics.metricNames`, set by `setMetrics` or the right-click **Show Metric** menu. Unknown names are dropped with a message rather than throwing, so a saved selection from an older catalogue cannot stop a GUI from opening.

**In what order** is the operator's too. **Reorder Metrics...** on the same menu opens a small modal list — top of the list is the top of the panel — with **Move Up** / **Move Down**; `setMetricOrder` does the same from code:

```matlab
P.setMetricOrder(["DPrime","HitRate"]);   % these two lead; the rest follow
P.setMetricOrder([4 3 2 1]);              % or a permutation of the selection
```

It rearranges only what is already displayed. A name the panel is not showing is ignored, and a displayed metric the order never named keeps its relative place at the end — which is what lets a remembered order survive a change of selection. A numeric order that is not a permutation of the selection is refused with a message.

Until an order is chosen by hand, the rows stay in **catalogue order**, so a metric switched on from Show Metric lands where the panel has always shown it. Once one has been chosen, a newly shown metric is **appended** instead: re-sorting would silently discard the arrangement the operator just made. `setMetricOrder` marks the arrangement as hand-made even when the order it is given is unchanged; **Reset to Defaults** returns to catalogue order, the default metrics, and all trials.

## Trial counts beside each value

Every row also states the trials its value rests on — `Hit Rate  72.7%  8/11`. A rate is divided by the trials the subject **answered**, not by every trial in the window, so the same percentage reads very differently at 8/11 and at 80/110. A sensitivity index rests on two rates and shows both fractions: `d'  1.42  H 8/11  FA 2/8`.

The counts come from the fourth output of `psychophysics.SessionMetrics.metric` — `[value, text, detail, support]`, where `support` is one record (`Tag`, `Num`, `Den`) per fraction — so the panel lays out numbers rather than parsing text.

They sit in columns of their own: the numerator right-aligned in one label and `/denominator` left-aligned in the next, with zero column spacing so the two halves touch. Every slash falls on one vertical line and the digits stack by place value whatever their widths — padding one string would only work in a monospaced font. The second-fraction column exists only while a displayed metric has one, so a panel with no sensitivity index spends no width on it.

`ShowDetail = false`, `setShowDetail(false)`, or right-click **Show Trial Counts** hides them; the choice persists, and **Reset to Defaults** turns them back on.

## Properties

| Property | Attributes | Default | Role |
|---|---|---|---|
| `TrialWindow` | `Dependent` | all trials | Which trials are included; accepts any `TrialWindow.parse` form. Stored on `Analysis`, so setting it recomputes |
| `Metrics` | `Dependent` | `SessionMetrics.defaultMetrics()` | The metric names displayed, **in display order** |
| `FontSize` | `Dependent` | `12` | The **caption** size in points, clamped to `[6 72]` — see below |
| `ShowDetail` | `Dependent` | `true` | The trial counts beside each value. Setting it rebuilds the rows (the counts are columns) and persists |
| `ValueColors` | | hit green, miss red, correct reject blue, false alarm orange, abort olive, sensitivity teal, counts grey | Struct mapping a metric `Kind` to a hex colour — the same semantic hues `gui.components.History` uses |
| `LabelColor` | | `"#6b6b6b"` | Metric caption colour |
| `HeaderColor` | | `"#31708f"` | Trial-window header colour |
| `WindowPresets` | | `[10 20 50 100]` | Trial counts offered as one-click Last-N entries |
| `FontPresets` | | `[10 12 14 16 20 24]` | Caption sizes offered as one-click entries |
| `Analysis` | `SetAccess = private` | | The `psychophysics.SessionMetrics` doing the computation |
| `Parent` | `SetAccess = private` | | The container supplied at construction |
| `GridH`, `HeaderH` | `SetAccess = private` | | The row grid and the header label |
| `ContextMenu` | `SetAccess = private` | | The right-click menu; host GUIs may append with `uimenu(obj.ContextMenu, ...)` |

Constructor options: `Metrics`, `TrialWindow`, `FontSize`, `ShowHeader` (`true`), `ShowDetail` (`true`, the trial counts), and `PreferenceTag` (default: the hosting figure's `Tag`, else its `Name`). A saved window, selection, order, size, or trial-count choice takes precedence over the constructor's; a preference written before the counts could be turned off leaves the constructor's `ShowDetail` alone.

## Methods

| Method | Role |
|---|---|
| `setTrialWindow(w)` | Choose the trials summarized; persists like a menu selection |
| `setMetrics(names)` | Choose the metrics displayed, in the order given; persists. Leaves a hand-made order flag alone, so removing and re-adding a metric does not cost the operator their arrangement |
| `setMetricOrder(order)` | Rearrange the displayed metrics — names or a permutation, top row first; persists |
| `reorderMetrics()` | The **Reorder Metrics...** dialog behind `setMetricOrder`. Cancelling changes nothing; a pinned host window is unpinned for the dialog's duration so it does not sit over it |
| `setFontSize(points)` | Set the caption size (clamped to 6–72 pt); persists |
| `setShowDetail(tf)` | Show or hide the trial counts (what `ShowDetail = tf` calls). Rebuilds the rows — nothing is recomputed; persists |
| `refresh()` | Redraw the header and every value from the current results |
| `s = summaryText()` | Plain-text summary of what is displayed (also on **Copy Summary**) |
| `delete()` | Release listeners and the menu, delete an owned analysis, and delete the grid this component installed — a container accepts one layout manager, and leaving it would block a replacement panel |
| `getComponentSpec()` | Static. How `gui.BehaviorGUI.add` builds it: label *Session Performance*, category *Displays*, over the analysis object when there is one, else the runtime; options `Metrics`, `FontSize`, `ShowHeader`, `ShowDetail`, `PreferenceTag` |

Protected, from `gui.PopOut`: `createPopOut_` builds a second panel over the same trials with an analysis object **of its own** — sharing one would make a trial-window change in the pop-out rewrite the embedded panel's numbers — seeded with the host's selection, order, window, size, header and trial-count settings. A hand-made host order arrives as a hand-made order there too. `popOutHostContainer_` returns `Parent`.

The right-click menu: **Trials Included**, **Show Metric**, **Reorder Metrics...**, **Font Size** (the presets, **Larger**/**Smaller** in 2 pt steps, **Custom...**), **Show Trial Counts**, **Copy Summary**, **Reset to Defaults**, and the pop-out items.

## Defaults that are decisions

- **The panel computes nothing.** `psychophysics.SessionMetrics` does, which is what makes the same numbers reproducible headlessly and offline — a plot and a paper agree because they call the same object.
- **The active window is always stated in the header.** A d′ is meaningless without knowing what it was computed over, and a summary panel that quietly changed scope would be worse than none.
- **`FontSize` is the caption size and scales the whole panel**: values render 2 pt larger, the supporting counts 2 pt smaller, the header 1 pt smaller. One setting, proportional result.
- **A pop-out carries its own trial window, metric selection, and order.** Watching the last 20 trials in a second window leaves the embedded panel showing the whole session — which is the point of having two.
- **A count states what the metric was DIVIDED by**, not the window's trial count — answered stimulus trials for a hit rate. That is the number that says how much a percentage can be trusted.
- **Window, metric selection, metric order, font size, and the trial-count choice all persist** with `setpref`/`getpref` (group `epsych2_gui_SessionPerformance`), keyed by `PreferenceTag`, matching `gui.components.NextTrial` and `gui.components.ParameterScatter`. The saved metric list carries the order along with the selection; a preference written before the order was rearrangeable is read as catalogue order.
- **Aborts are excluded from rate denominators by default** — an abort is a lapse of engagement, not a wrong answer. That is `IncludeAborts` on the `Analysis` object: pass a `psychophysics.SessionMetrics` built with it, or set `p.Analysis.IncludeAborts` and call `p.refresh()` — the panel redraws on the analysis's `NewData` and on a `TrialWindow` change, not on this one. A panel that builds its own analysis over another analysis object takes that object's trial types but not its `IncludeAborts`.

> 🔑 **This panel does not apply to a forced choice.** `psychophysics.SessionMetrics` assumes the stimulus/catch split of a detection task, which an N-AFC does not have — which is why `TwoAFCBehaviorGUI` carries no `gui.components.SessionPerformance`.

## Usage

```matlab
% In a gui.BehaviorGUI subclass's build(fig)
obj.Performance = obj.add('gui.components.SessionPerformance', panelPerformance, ...
    Metrics=["HitRate","FARate","AbortRate","DPrime"], FontSize=12);
obj.Performance.TrialWindow = 20;              % summarize the last 20 trials
obj.Performance.setMetricOrder("DPrime");      % the metric being watched on top
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.History Class Reference|gui.components.History-Class-Reference]] · [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]] · [[Psychophysics-Framework]]
- Repo doc: [gui_SessionPerformance.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionPerformance.md)
