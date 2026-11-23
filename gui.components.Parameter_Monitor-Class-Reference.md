# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Parameter_Monitor` Class Reference

Polls `hw.Parameter` objects and displays their current values: [obj/+gui/+components/@Parameter_Monitor/Parameter_Monitor.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40Parameter_Monitor/Parameter_Monitor.m).

This page is the class card. For it in a GUI, with screenshots of both display types, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class PopOut {
        <<abstract>>
        +popOut()
        #createPopOut_(container)*
    }

    class Parameter_Monitor {
        +Parent
        +Parameters
        +VisibleParameters
        +ParameterValues
        +ParameterNames
        +Columns
        +pollPeriod
        +Timer
        +handle
        +ContextMenu
        +type
        +Widgets
        +Styles
        +Colors
        +LayoutColumns
        +FontSize
        +SortByColumn
        +SortDirection
        +getComponentSpec()$
        +add_parameter(parameter)
        +remove_parameter(parameter)
        +set_parameter_visible(name, tf)
        +show_all_parameters()
        +move_parameter(name, delta)
        +set_parameter_color(name, options)
        +clear_parameter_color(name)
        +start()
        +stop()
        +setPollPeriod(seconds)
        +poll_parameters()
        +update_parameters()
        +update_gui()
        -readValues_(P)
    }

    class Parameter {
        +Value
        +Values
        +Access
        +Min
        +Max
        +Description
        +formatValue(v)
    }

    class ReadPlan {
        +matches(P)
        +read()
    }

    PopOut <|-- Parameter_Monitor
    Parameter_Monitor --> Parameter : monitors an array of them
    Parameter_Monitor --> ReadPlan : one batched read per interface per poll
    ReadPlan ..> Parameter : get_parameter(array)

    note for Parameter_Monitor "Handle class with its own timer — this is the POLLING display. gui.ParameterDebugger is the on-demand one, safe to leave open beside a running session."
```

`PopOut` and `Parameter_Monitor` are in the `gui` package; `Parameter` and `ReadPlan` are `hw.Parameter` and `hw.ReadPlan`. The diagram drops the prefixes, and the graphical display's styling properties (lamp and highlight colours, `BooleanStyle`, `LabelPosition`) and the two constants are in the table below.

## The three display types

| `type` | Renders as |
|---|---|
| `"table"` (default) | A `uitable` with `Parameter` / `Value` columns, plus any optional property columns from `Columns` |
| `"graphical"` | A per-parameter widget dashboard: Boolean → `uilamp`, bounded numeric → gauge, everything else → a bold value label |
| `"text"` | A text block, one line per parameter |

### Graphical

Each parameter renders as a (label, widget) pair in a scrollable `uigridlayout`; `LayoutColumns` sets how many columns of parameters, and they fill down each column first.

Widget styles are `"lamp"` (on/off from `Value ~= 0`), `"label"` (bold, showing the value as `ValueStr` would format it), `"gauge"` (semicircular — **requires finite `Min`/`Max`**), or `"auto"` (Boolean → `BooleanStyle`, everything else → label). Tooltips come from `Parameter.Description` automatically, and value labels briefly highlight on change, clearing at the next poll in which the value is stable.

Requires a `uifigure`-based parent, since `uilamp` and `uilabel` are `uifigure` components.

### Table

All columns are read-only and sized to their content by a character-count heuristic. `Columns` adds property columns from `SUPPORTED_COLUMNS` — `Type`, `Description`, `UpdateEveryTrial`, `SetOnce`, `Expression`, `isRandom`, `Min`, `Max`; it is ignored, with a level-2 message, for any other `type`. Headers are **sortable** and columns **rearrangeable** (`uifigure` containers only), and the chosen sort and arrangement **persist across sessions** by `PreferenceTag` — the sort is reapplied on every poll rather than being reset.

## Properties

| Property | Default | Role |
|---|---|---|
All but the last two rows are `SetAccess = private`, set through the constructor options of the same name or through the methods.

| Property | Default | Role |
|---|---|---|
| `Parent` | | The graphics parent supplied at construction |
| `Parameters` | empty | The `hw.Parameter` array in display order, hidden ones included |
| `VisibleParameters` | | `Dependent` — those currently shown |
| `ParameterNames` / `ParameterValues` | | Names and display strings of the visible parameters as of the last poll |
| `Columns` | empty | Extra property columns (`type="table"` only) |
| `pollPeriod` | `1` | Seconds. Change through `setPollPeriod` |
| `Timer`, `handle` | | The polling `timer`, and the display element (`uitable`, text `uicontrol`, or widget grid) |
| `type` | `"table"` | `"table"`, `"graphical"` or `"text"` |
| `Widgets` | | `type="graphical"`: one record per widget — parameter, resolved style, handles, cached colours, last rendered value |
| `Styles` / `Colors` | `struct()` | Per-parameter style overrides and colour overrides, keyed by parameter name |
| `BooleanStyle` | `"lamp"` | What `"auto"` picks for a Boolean: `"lamp"` or `"label"` |
| `LayoutColumns` | `1` | Columns of (label, widget) pairs |
| `LabelPosition` | `"left"` | `"left"`, `"above"` or `"none"` |
| `FontSize` | `[]` | Empty = the component default |
| `LampOnColor` / `LampOffColor` | green / grey | |
| `HighlightOnChange` / `HighlightColor` | `true` / pale yellow | |
| `ContextMenu` | | Exposed so a host GUI can **append** its own items — the built-ins are rebuilt on each open, so append rather than replace |
| `SortByColumn` | `""` | Public. The column ordering table rows; `""` = display order |
| `SortDirection` | `"ascend"` | Public. `"ascend"` or `"descend"` |
| `SUPPORTED_COLUMNS`, `SUPPORTED_STYLES` | | `Constant`. What `Columns` and a `Styles` entry may name |

## Methods

| Method | Role |
|---|---|
| `Parameter_Monitor(parent, Parameters, pollPeriod=, type=, Columns=, PreferenceTag=, FontSize=, Styles=, Colors=, BooleanStyle=, LayoutColumns=, LabelPosition=, LampOnColor=, LampOffColor=, HighlightOnChange=, HighlightColor=)` | Load saved preferences, build the display and its menu, poll once so it opens populated, and **start the timer**. An empty `parent` builds nothing |
| `add_parameter(parameter)` / `remove_parameter(parameter)` | Grow or shrink the monitored set |
| `set_parameter_visible(name, tf)` / `show_all_parameters()` | Hide or show; a hidden parameter is not polled |
| `move_parameter(name, delta)` | Reorder; clears an active table sort, since reordering is a manual arrangement |
| `set_parameter_color(name, OnColor=, OffColor=, Color=)` / `clear_parameter_color(name)` | Per-widget colour override (`type="graphical"`; a no-op otherwise): lamp on/off colours, or a label's font colour. Applied at once and persisted |
| `start()` / `stop()` | Start or stop polling |
| `setPollPeriod(seconds)` | Change the period, restarting the timer if it was running |
| `poll_parameters()` | One poll: `update_parameters` then `update_gui` — what the timer runs |
| `update_parameters()` | Refresh `ParameterNames` and (except in `graphical`, which reads per widget) `ParameterValues` |
| `update_gui()` | Render the current values into the display |
| `delete()` | Stop and delete the timer, the display-destroyed listener, and the context menu |
| `getComponentSpec()` | **Static.** The *Parameter Monitor* palette entry for [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]]. Takes the container first and the parameters second; names are resolved against the GUI's parameter set and misses are dropped individually, so a protocol missing one still gets a monitor of the rest |
| `createPopOut_(container)` / `popOutHostContainer_()` | **Protected.** The `gui.PopOut` contract |

## Defaults that are decisions

- **Values are read in one batch per interface, not one property get per parameter.** `readValues_` keeps an [[hw.ReadPlan|hw.ReadPlan-Class-Reference]] over the readable parameters shown — rebuilt only when that set changes (hide, show, reorder) — and reads it with one `get_parameter(array)` per interface. At a 0.1 s poll over a dozen parameters the per-parameter reads were a few hundred device round trips a second, all session, on the thread the trial loop runs on. Values are then formatted with `hw.Parameter.formatValue`, which is what `ValueStr` would have shown. The graphical display reads every widget's parameter in that same single pass.
- **A write-only parameter is not read at all.** It has nothing to read back, and `hw.Parameter.get.Value` logs a critical record for trying. It shows its first design-time level, as `ValueStr` does.
- **`ParameterNames` is rebuilt only when the visible list changes**, not at every poll — rebuilding it each time was a sixth of a 0.1 s poll on the rig.

- **Redraw only on change.** Every display type compares the current value to the last rendered one and touches graphics only when something actually changed, so a fast `pollPeriod` does not continuously redraw an unchanging display.
- **This is the polling display, and that is the whole distinction from [[gui.ParameterDebugger|gui.ParameterDebugger-Class-Reference]].** The debugger reads only on demand, which is what makes it safe to leave open beside a running experiment; this one is for the handful of values you want watched.
- **Resolved lamp colours are cached at build time** in `Widgets`, so a per-poll update needs no lookup. A label's original `FontColor` is captured before any override, so clearing an override restores it rather than guessing a default.
- **Hidden parameters stay in `Parameters`.** Visibility is a display choice, so re-showing one does not have to re-resolve it.
- **The context menu is rebuilt on each open**, which is why a host appends rather than replaces.

## Usage

```matlab
m = gui.components.Parameter_Monitor(parent, params);
m = gui.components.Parameter_Monitor(parent, params, type="graphical", LayoutColumns=2);
m.setPollPeriod(0.5);
m.start();
```

From a behavior GUI: `obj.add('gui.components.Parameter_Monitor', p, {'InTrial','RespCode'}, pollPeriod=0.5)` — and a registered monitor stops polling when the session stops.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.ParameterDebugger Class Reference|gui.ParameterDebugger-Class-Reference]] — the on-demand counterpart
- [[gui.components.Parameter_Control Class Reference|gui.components.Parameter_Control-Class-Reference]] · [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]]
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Parameter-Files-and-Phases]]
