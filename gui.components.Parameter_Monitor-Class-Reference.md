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
        +BooleanStyle
        +LayoutColumns
        +LabelPosition
        +FontSize
        +LampOnColor
        +LampOffColor
        +HighlightOnChange
        +HighlightColor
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
        +update_gui()
    }

    class Parameter {
        +Value
        +ValueStr
        +Min
        +Max
        +Description
    }

    PopOut <|-- Parameter_Monitor
    Parameter_Monitor --> Parameter : polls an array of them

    note for Parameter_Monitor "Handle class with its own timer — this is the POLLING display. gui.ParameterDebugger is the on-demand one, safe to leave open beside a running session."
```

`PopOut` and `Parameter_Monitor` are in the `gui` package, `Parameter` is `hw.Parameter`.

## The three display types

| `type` | Renders as |
|---|---|
| `"table"` (default) | A `uitable` with `Parameter` / `Value` columns, plus any optional property columns from `Columns` |
| `"graphical"` | A per-parameter widget dashboard: Boolean → `uilamp`, bounded numeric → gauge, everything else → a bold value label |
| `"text"` | A text block, one line per parameter |

### Graphical

Each parameter renders as a (label, widget) pair in a scrollable `uigridlayout`; `LayoutColumns` sets how many columns of parameters, and they fill down each column first.

Widget styles are `"lamp"` (on/off from `Value ~= 0`), `"label"` (bold, showing `ValueStr`), `"gauge"` (semicircular — **requires finite `Min`/`Max`**), or `"auto"` (Boolean → `BooleanStyle`, everything else → label). Tooltips come from `Parameter.Description` automatically, and value labels briefly highlight on change, clearing at the next poll in which the value is stable.

Requires a `uifigure`-based parent, since `uilamp` and `uilabel` are `uifigure` components.

### Table

All columns are read-only and auto-sized. Headers are **sortable** and columns **rearrangeable** (`uifigure` containers only), and the chosen sort and arrangement **persist across sessions** by `PreferenceTag` — the sort is reapplied on every poll rather than being reset.

## Properties

| Property | Default | Role |
|---|---|---|
| `Parameters` | empty | The `hw.Parameter` array in display order, hidden ones included |
| `VisibleParameters` | | `Dependent` — those currently shown |
| `Columns` | empty | Extra property columns (`type="table"` only) |
| `pollPeriod` | `1` | Seconds. Change through `setPollPeriod` |
| `type` | `"table"` | |
| `BooleanStyle` | `"lamp"` | What `"auto"` picks for a Boolean |
| `LayoutColumns` | `1` | |
| `LabelPosition` | `"left"` | |
| `LampOnColor` / `LampOffColor` | green / grey | |
| `HighlightOnChange` / `HighlightColor` | `true` / pale yellow | |
| `ContextMenu` | | Exposed so a host GUI can **append** its own items — the built-ins are rebuilt on each open, so append rather than replace |

## Methods

`add_parameter`, `remove_parameter`, `set_parameter_visible`, `show_all_parameters`, `move_parameter`, `set_parameter_color`, `clear_parameter_color`, `start`, `stop`, `setPollPeriod`, `poll_parameters`, `update_gui`.

## Defaults that are decisions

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
