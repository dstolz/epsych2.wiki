# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.ParameterScatter` Class Reference

A generic X/Y/colour scatter over any two per-trial parameters, with an optional trend-line overlay: [obj/+gui/+components/@ParameterScatter/ParameterScatter.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40ParameterScatter/ParameterScatter.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]]; for the long-form reference, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [What can go on an axis](#what-can-go-on-an-axis)
- [Trend lines](#trend-lines)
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

    class ParameterScatter {
        +XParameter
        +YParameter
        +ColorParameter
        +Marker
        +MarkerSize
        +MarkerColor
        +MarkerAlpha
        +ColormapName
        +LogX
        +LogY
        +ShowGrid
        +TrendType
        +TrendWindow
        +TrendColor
        +ShowTrendStats
        +BoxID
        +AxesH
        +ScatterH
        +ColorbarH
        +TrendH
        +ContainerH
        +DropdownX
        +DropdownY
        +DropdownC
        +hl_NewData
        +getComponentSpec()$
        +update()
        +onNewData(src, event)
        +onSelectionChanged(src, event)
        #createPopOut_(container)
        #popOutHostContainer_()
    }

    class Runtime {
        +TRIALS
        +EVENTS
    }

    class BitMask {
        <<enumeration>>
    }

    PopOut <|-- ParameterScatter
    ParameterScatter --> Runtime : NewData from it or an analysis object, lists seeded from what it will record
    ParameterScatter ..> BitMask : decodes Response into outcome names

    note for ParameterScatter "Handle class. The category set only GROWS — a value's plotted position and colour stay fixed once assigned, even as new categories appear."
```

`PopOut` and `ParameterScatter` are in the `gui` package (`gui.components.ParameterScatter`), `Runtime` and `BitMask` in `epsych`; the diagram drops the prefixes. `$` marks a static method, `#` a protected one.

## What can go on an axis

X, Y, and an optional colour-by parameter are chosen from dropdowns at any time; the plot updates immediately, and a `NewData` listener refreshes it after every completed trial.

| Offered | Note |
|---|---|
| Any recorded numeric parameter | Excluded: parameters flagged `Visible = false`, array-valued, and write-only, and non-scalar `DATA` fields |
| **Trial Number** | Always offered — the chronological `DATA` index, not `TrialID` (the schedule ID) |
| **Response** | Offered whenever the experiment records a response code (a `RespCode`/`ResponseCode` field), even when that parameter is `Visible = false`. A **categorical** holding the decoded outcome name — Hit, Miss, CorrectReject, FalseAlarm, Abort, Undefined — rather than the raw bitmask. All six categories exist from the start, so an outcome keeps its position and colour across trials and sessions. The raw code stays selectable under its own name |
| Categorical (text) parameters | A scalar char/string `DATA` field, or a runtime parameter with `Type='String'` |

### Categorical axes

On a categorical axis, points sit at integer positions per distinct value seen so far, ticks are labelled with those values, and log scale is skipped for that axis. As a colour-by parameter, a categorical maps to one discrete colour per value, with the colorbar ticks labelled rather than a continuous scale.

**The set of known categories only grows**, so a value's plotted position or colour stays fixed once assigned, even as new categories appear — a point does not move because a new trial type turned up.

Each marker is outlined in a brighter shade of its own fill, so overlapping trials keep a visible boundary. The outline is a second scatter drawn over the first — one marker takes one `CData`, so face and edge cannot carry different colours on one object — and it is inert to the mouse, leaving datatips to the fill underneath.

## Trend lines

Right-click → **Trend Line** overlays a quick fit on the plotted points (`TrendType`):

| `TrendType` | Menu | Draws | Title with **Show Trend Statistics** |
|---|---|---|---|
| `'none'` (default) | None | nothing | — |
| `'linear'`, `'quadratic'`, `'cubic'` | Linear, Quadratic, Cubic | A least-squares polynomial, sampled as a smooth curve over the plotted x range | Line: slope, intercept, R², n. Higher order: fit name, R², n |
| `'movmean'` | Moving Average | A centred running mean over `TrendWindow` trials, taken over the points sorted by x; the window shrinks at the ends and is clamped to the point count | window and n |
| `'mean'`, `'median'` | Mean per X Value, Median per X Value | One marked point per distinct x | number of x values and n |

**Trend Window** (5, 10, 20, 50, 100 trials), **Trend Line Color ...**, and **Show Trend Statistics** are on the same menu.

- **Recomputed on every redraw, not cached.** Each option is one pass over the session or a two-to-four column least-squares solve, which costs less than deciding whether a cached result is still valid.
- **A categorical axis holds codes, not quantities.** Nothing is drawn against a categorical **y**, and over a categorical **x** only the per-value mean and median are drawn — a polynomial fitted to category codes would be a fit to their arbitrary order. Either way the line is hidden and the title cleared rather than raising an error, since the selection that supports a trend usually comes back a moment later. A polynomial also needs more distinct x values than coefficients, and is otherwise not drawn, so `polyfit` never warns once per trial.
- **Fitted in centred-and-scaled coordinates** (`polyfit`'s three-output form), so a level in dB against a frequency in Hz does not warn about conditioning on every redraw; the reported slope and intercept are brought back to the axes' units.
- **Sampled evenly in the space the axis displays**, so the curve stays smooth under **Log X**. The fit itself is always in data space.
- **The fit sees exactly the plotted points** — non-finite values, and points dropped for a missing colour-by value, are outside it.
- **The title is the trend's only while it filled it**: switching statistics off, or to a trend that has nothing to report, clears only a title this component set.

## Properties

| Property | Default | Role |
|---|---|---|
| `XParameter`, `YParameter` | `''` (auto) | The selected `DATA` field names, or `'Trial Number'` / `'Response'`. Setting one redraws immediately. An unavailable X falls back to Trial Number; an unavailable Y to the first other parameter |
| `ColorParameter` | `'(none)'` | Third parameter for marker colour; `'(none)'` (or empty) for a flat colour. Setting it redraws immediately |
| `Marker` | `'o'` | One of `o s d ^ v p h` |
| `MarkerSize` | `48` | Scatter `SizeData` |
| `MarkerColor` | `[0 .4 .8]` | Flat marker colour when there is no colour-by parameter |
| `MarkerAlpha` | `0.6` | Face and edge opacity |
| `ColormapName` | `'parula'` | Colormap in colour-by mode; the menu offers `parula turbo jet hot cool copper bone` |
| `LogX`, `LogY` | `false` | Log axes; ignored on a categorical axis |
| `ShowGrid` | `true` | Axes grid |
| `TrendType` | `'none'` | `'none'`, `'linear'`, `'quadratic'`, `'cubic'`, `'movmean'`, `'mean'`, `'median'` |
| `TrendWindow` | `20` | Moving-average span, in trials; positive integer |
| `TrendColor` | `[0.85 0.2 0.1]` | Trend line colour |
| `ShowTrendStats` | `true` | Report the fit in the axes title |
| `BoxID` | `[]` | Restrict `NewData` updates to these boxes; empty accepts all |

**Read-only** (`SetAccess = private`): `AxesH` (the axes), `ScatterH` (the scatter), `ColorbarH` (shown in colour-by mode), `TrendH` (the trend line, for a paradigm that wants to restyle it; created on the first redraw), `ContainerH` (the host), `DropdownX`/`DropdownY`/`DropdownC` (the selectors), and `hl_NewData` (the listener).

The aesthetic and trend properties have no set methods: after assigning one from code, call `update` to redraw. The right-click menu redraws and persists on its own.

## Methods

| Method | Role |
|---|---|
| `obj = gui.components.ParameterScatter(source, container, Name=Value)` | `source` is a `psychophysics` object (updates via its `Events` `NewData`), an `epsych.Runtime` (via `RUNTIME.EVENTS`), or a `DATA` struct array for offline use with no listener; anything else throws `gui:ParameterScatter:InvalidSource`. An empty `container` creates a `uifigure`. Options: `PreferenceTag`, `BoxID`, `XParameter`, `YParameter`, `ColorParameter` |
| `update()` | Refresh the selectable lists and redraw from the current data |
| `onNewData(src, event)` | The `NewData` callback: cache `event.Data.DATA`, unless `event.BoxID` is outside `BoxID`, and hand `update` to `epsych.EventHub.deferFor` — run after the next trial's dispatch during a session that defers display work, at once otherwise |
| `onSelectionChanged(src, event)` | The dropdown callback: apply all three selections, persist them, redraw |
| `delete()` | Release the listener and the context menu |
| `getComponentSpec()` | Static. How `gui.BehaviorGUI.add` builds it: label *Parameter Scatter*, category *Displays*, from the runtime and the parent; options `XParameter`, `YParameter`, `ColorParameter`, `BoxID`, `PreferenceTag` |

Protected, from `gui.PopOut`: `createPopOut_` builds a second scatter over the same source, seeded with the host's selections and — when the pop-out has no saved preferences of its own — its aesthetics and trend settings; `popOutHostContainer_` returns `ContainerH`.

## Defaults that are decisions

- **The lists are seeded from the runtime**, from the parameters it *will* record, so the dropdowns are populated before the first trial rather than filling in as data arrives.
- **`Response` decodes rather than plotting the raw bitmask.** A scatter of `uint32` mask values would be numerically meaningless; the outcome name is what an experimenter groups by.
- **Saved selections beat constructor arguments.** Selections passed to the constructor are the **first-session defaults only**; a saved one takes precedence. Both are *staged* and applied once the named parameter appears, since a GUI is typically built before the first trial, when the list is still empty and an immediate assignment would be validated away.
- **Selections, aesthetics, and trend settings persist** with `setpref`/`getpref` (group `epsych2_gui_ParameterScatter`), keyed to an explicit `PreferenceTag`, else the hosting figure's `Tag`, else its `Name`.
- **Each trial's value is read once and kept.** Within a session `DATA` only grows, so a redraw reads only the trials added since the last one; the caches are dropped when the trials are replaced rather than extended. The dropdown items are rewritten only when they change, because rewriting `Items` closes a list the operator has open. The list of selectable parameters is likewise kept for as long as the field lists it is computed from are unchanged — the set arithmetic was a sixth of the component's per-trial cost.
- **A graphics property is written only when its value changes** (`setIfChanged_`), and the matching `...Mode` is set to manual explicitly, since a skipped write no longer flips it. Writing marks the axes for another layout pass whether or not the value is new, and a redraw that rewrote some twenty-five properties every trial was most of what a trial cost this component. The colorbar's label object is fetched once per colorbar rather than read twice a redraw, because `ColorBar.Label` runs the colorbar's own getter on every read. See [[Runtime-Performance]].
- **The redraw is display work and is deferred; taking the data is not.** `onNewData` keeps `DATA` at once and lets the hub draw after the next `NewTrial` pulse, so a session with deferral on does not make the subject wait for the scatter.
- **It hosts in anything.** `uifigure`-family containers get a `uigridlayout`/`uidropdown` control row; a legacy figure gets equivalent `uicontrol` popupmenus with pixel resize handling.
- **A pop-out is a second independent scatter over the same data**, with its own axes, selections, and aesthetics under its own preference key; nothing it does reaches the host.

## Usage

```matlab
% From a behavior GUI
obj.add('gui.components.ParameterScatter', panel, ...
    XParameter='Trial Number', YParameter='Depth');

% Directly from the runtime
s = gui.components.ParameterScatter(obj.RUNTIME, panel, PreferenceTag='MyTaskGUI');
obj.register(s);

% Offline, from saved trial data
S = gui.components.ParameterScatter(DATA, uifigure);
S.XParameter     = 'FreqHz';
S.YParameter     = 'LevelDB';
S.ColorParameter = 'Response';   % decoded outcome name
S.TrendType      = 'movmean';    % aesthetics need an explicit update
S.TrendWindow    = 20;
S.update;
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — the outcome names `Response` decodes to
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]] · [[gui.components.History Class Reference|gui.components.History-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]]
- Repo doc: [gui_ParameterScatter.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterScatter.md)
