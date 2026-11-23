# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Performance` Class Reference

A table summarizing behavioral performance per stimulus value: [obj/+gui/+components/@Performance/Performance.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40Performance/Performance.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]]. It is the legacy per-value table: [[gui.components.SessionPerformance|gui.components.SessionPerformance-Class-Reference]] owns the *Performance* palette type now, and this class stays because screenshot tooling and older GUIs still build it.

## Class diagram

```mermaid
classDiagram
    direction LR

    class Performance {
        +psychObj
        +ParametersOfInterest
        +SortDirection
        +TableH
        +ContainerH
        +ColumnName
        +Data
        +Info
        +hl_NewData
        +Performance(pObj, container)
        +build()
        +update()
        +getComponentSpec()$
    }

    class Detection {
        +Events
        +Results
        +StimulusTrialType
    }

    Performance --> Detection : psychObj, reads Results
    Detection ..> Performance : NewData

    note for Performance "Handle class, not a gui.PopOut. It READS the analysis and never sets it: which trials are stimulus trials is Detection's StimulusTrialType."
```

`Performance` is in the `gui.components` package, `Detection` in `psychophysics`; the diagram drops the prefixes.

## Properties

| Property | Default | Role |
|---|---|---|
| `psychObj` | | The linked `psychophysics.Detection`. Its setter validates (`epsych.EventHub.valid_psych_obj`) and redraws; it does **not** move the listener, which the constructor attaches once |
| `ParametersOfInterest` | | Label for the first column (the stimulus value); the other three are `# Trials`, `d'`, `Hit Rate` |
| `SortDirection` | `"descend"` | Row order by stimulus value: `"descend"` or `"ascend"` |
| `TableH`, `ContainerH`, `ColumnName`, `Data`, `Info`, `hl_NewData` | | `SetAccess = private` |

## Methods

| Method | Role |
|---|---|
| `Performance(pObj, container)` | Build the table (an empty `container` creates a classic figure), then link `pObj` and listen to its `Events.NewData` |
| `build()` | Create the `uitable` |
| `update()` | One row per value of `psychObj.Results.Values`: the value, `Results.N.Trials`, `Results.DPrime`, and `100 * Results.Rate.Hit` |
| `delete()` | Release the listener |
| `getComponentSpec()` | **Static.** Type `LegacyPerformance`, `psychTypes = "psychophysics.Detection"`, and `placeable = false` — kept off the [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]] palette, since two specs claiming the *Performance* type would make the catalog lookup ambiguous |

## Defaults that are decisions

- **The table reads the analysis and never sets it.** Every number comes from [[psychophysics.Detection|psychophysics.Detection-Class-Reference]]'s `Results`, so the table and every other display over that object agree on which trials are stimulus trials (`StimulusTrialType`, a Detection setting). An older version wrote its own target trial type onto the shared object as it drew, so two displays over one analysis could each score a different subset.
- **Every stimulus value keeps its row.** An undefined d' (no catch trials yet) or hit rate (every trial at that value aborted) reads `--`. Dropping NaN rows hid levels that had real trials behind them.
- **The data is a cellstr, not a string array**, because the default container is a classic figure, whose `uitable` refuses strings.
- **Rows sort descending by default**, putting the strongest stimulus first, which is the order a psychometric table is usually read in.
- **This is the per-stimulus-value table; [[gui.components.SessionPerformance|gui.components.SessionPerformance-Class-Reference]] is the whole-session summary.** They answer different questions.

## Usage

```matlab
p = gui.components.Performance(obj.Psych, panel);   % obj.Psych is a psychophysics.Detection
p.SortDirection = "ascend";
obj.register(p);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — the `Results` it shows
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] — the session-level summary
- [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]] — the same numbers as a plot
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]]
