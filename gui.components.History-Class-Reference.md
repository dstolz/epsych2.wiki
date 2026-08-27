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
        +build()
        +update()
    }

    class Psych {
        <<abstract>>
        +DATA
    }

    class BitMask {
        <<enumeration>>
    }

    PopOut <|-- History
    History --> Psych : psychObj
    History ..> BitMask : row colour by decoded response bit

    note for History "Handle class. Two performance decisions shape it: the trial number is a COLUMN not a RowName, and rows are padded to a block size — both to avoid uitable view round-trips per trial."
```

`PopOut` and `History` are in the `gui` package, `Psych` in `psychophysics`, `BitMask` in `epsych`.

## Properties

| Property | Default | Role |
|---|---|---|
| `psychObj` | | The linked `psychophysics` object |
| `ParametersOfInterest` | | Data fields shown after Trial, Time and Response |
| `ColumnFormats` | | Optional `sprintf` formats for all displayed columns |
| `ParameterColumnFormats` | | Legacy `sprintf` formats, for `ParametersOfInterest` columns only |
| `BitColors` | | Optional response-colour override |
| `SortByColumn` | `"Time"` | Which column orders the rows |
| `SortDirection` | `"descend"` | Newest first |
| `RowBlockSize` | `50` | Rendered rows are padded to a multiple of this; `1` renders an exact count |

## Display behaviour

- **The newest trial is at the top** by default.
- Column headers are **sortable** and columns **rearrangeable** (`uifigure` containers), and the chosen sort and order are **reapplied on every trial update** rather than being reset.
- Right-click to show/hide parameter columns, or reset sorting and column order to their defaults.
- Column selection, order, and sort persist across sessions by `PreferenceTag`.
- Rows can be **coloured by decoded response bit**, for rapid session review.

## Defaults that are decisions

Two are pure performance, and both are counter-intuitive enough to be worth stating:

- **The chronological trial number is a leading `Trial` column, not a `uitable` `RowName`.** Every changed table property costs a view round-trip of **tens of milliseconds regardless of how many rows are shown**, so rewriting the row headers once per trial was pure cost.
- **Rows are rendered in blocks of `RowBlockSize`, padded with blank white rows.** A `uitable` whose row *count* changes makes the view rebuild its row model, which measures several times more than replacing cell contents at a fixed count. Padding pays that once per block instead of once per trial. Set `RowBlockSize = 1` for an exact count when the cost does not matter.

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
