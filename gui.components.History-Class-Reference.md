# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.History` Class Reference

The trial-by-trial history table: [obj/+gui/+components/@History/History.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40History/History.m).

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

    class History {
        +psychObj
        +ParametersOfInterest
        +ColumnFormats
        +ParameterColumnFormats
        +BitColors
        +SortByColumn
        +SortDirection
        +RowBlockSize
        +TableH
        +ContainerH
        +Data
        +Info
        +History(pObj, container, options)
        +build()
        +update()
        +getComponentSpec()$
        #createPopOut_(container)
        #popOutHostContainer_()
    }

    class Psych {
        <<abstract>>
        +DATA
        +Events
        +BitColors
        +responseCodes
    }

    class EventHub {
        +deferFor(source, owner, tag, fcn)$
    }

    class BitMask {
        <<enumeration>>
    }

    PopOut <|-- History
    History --> Psych : psychObj
    History ..> BitMask : responseBits(responseCodes) for row colour
    History ..> EventHub : NewData redraw deferred past the boundary

    note for History "Handle class. Three performance decisions shape it: the trial number is a COLUMN not a RowName, rows are padded to a block size, and column widths are weights it sets itself — all to avoid uitable view round-trips per trial."
```

`PopOut` and `History` are in the `gui` package, `Psych` in `psychophysics`, `BitMask` and `EventHub` in `epsych`.

## Properties

| Property | Default | Role |
|---|---|---|
| `psychObj` | | The linked `psychophysics` object. Setting it validates (`epsych.EventHub.valid_psych_obj`) and renders |
| `ParametersOfInterest` | | Data fields shown after Trial, Time and Response |
| `ColumnFormats` | | Optional `sprintf` formats for all displayed columns |
| `ParameterColumnFormats` | | Legacy `sprintf` formats, for `ParametersOfInterest` columns only |
| `BitColors` | | Optional response-colour override |
| `SortByColumn` | `"Time"` | Which column orders the rows |
| `SortDirection` | `"descend"` | Newest first |
| `RowBlockSize` | `50` | Rendered rows are padded to a multiple of this; `1` renders an exact count |
| `TableH`, `ContainerH` | `SetAccess = private` | The `uitable`, and the figure or panel hosting it |
| `Data`, `Info` | `SetAccess = private` | The rearranged table data, and its metadata (trial IDs, display order, decoded `ResponseBit`) |
| `hl_NewData` | `SetAccess = private` | The `NewData` listener on `psychObj.Events` |

## Methods

| Method | Role |
|---|---|
| `History(pObj, container, ColumnFormats=, BitColors=, PreferenceTag=)` | Build the table, restore saved preferences, and — given an analysis object — attach the `NewData` listener before assigning `psychObj`, so that assignment is the single initial render. An empty `container` creates a figure |
| `build()` | Create the underlying `uitable` (sortable, rearrangeable, weighted widths in a `uifigure`) and its context menu |
| `update()` | Refresh rows, order, labels, formats and colours from `psychObj.DATA`. Only the trials that arrived since the last call are built; the rest come from per-trial caches. Reentrancy-guarded |
| `delete()` | Release the listener and the context menu |
| `getComponentSpec()` | **Static.** The palette entry for [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]] (*Displays*, *Trial History*); it requires an analysis object, so a GUI without one skips it rather than throwing |
| `createPopOut_(container)` / `popOutHostContainer_()` | **Protected.** The `gui.PopOut` contract |

Response labels are decoded with `epsych.BitMask.responseBits(psychObj.responseCodes)` — the documented contract of every `psychophysics.Psych` — and colours default to `psychObj.BitColors` unless `BitColors` overrides them.

## Display behaviour

- **The newest trial is at the top** by default.
- Column headers are **sortable** and columns **rearrangeable** (`uifigure` containers), and the chosen sort and order are **reapplied on every trial update** rather than being reset.
- Right-click to show/hide parameter columns, or reset sorting and column order to their defaults.
- Column selection, order, and sort persist across sessions by `PreferenceTag`.
- Rows can be **coloured by decoded response bit**, for rapid session review.

## Defaults that are decisions

Four are pure performance, and all are counter-intuitive enough to be worth stating:

- **The chronological trial number is a leading `Trial` column, not a `uitable` `RowName`.** Every changed table property costs a view round-trip of **tens of milliseconds regardless of how many rows are shown**, so rewriting the row headers once per trial was pure cost.
- **Rows are rendered in blocks of `RowBlockSize`, padded with blank white rows.** A `uitable` whose row *count* changes makes the view rebuild its row model, which measures several times more than replacing cell contents at a fixed count. Padding pays that once per block instead of once per trial. Set `RowBlockSize = 1` for an exact count when the cost does not matter.
- **Column widths are weights the class measures itself, not `'auto'`.** With `'auto'` every `Data` assignment makes MATLAB measure each column's cell text and resend the column model — about half of what a per-trial table update cost on the rig. The table starts at equal shares (`'1x'`); after that each column's weight is the characters it holds (header plus three for the sort arrow), and a weight only ever grows, so the widths are written a handful of times a session (the first `CorrectReject`, the first four-digit latency) rather than at every trial. Equal shares alone truncated the long columns in anything but a maximized window.
- **The `NewData` redraw is display work, and is deferred.** The listener hands `update` to `epsych.EventHub.deferFor`, which runs it right after the next trial's `NewTrial` pulse when the session defers display work, or at once offline, standalone and in a review. `update` reads the analysis object's `DATA` when it runs, which is current either way, since analysis is never deferred. See [[Runtime-Performance]].

And one about scope:

- **Sorting and rearranging are reapplied, not reset.** An operator who sorted by response and then watched ten trials arrive should still be sorted by response.

## Usage

```matlab
h = gui.components.History(obj.Psych, panel);
obj.register(h);

h.ParametersOfInterest = ["ToneLevel" "ITIDur"];
h.SortByColumn = "Trial";
```

From a behavior GUI, build it and hand it to `register`: `obj.register(gui.components.History(obj.Psych, panel))`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]]
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — the response bits the row colours decode
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]]
