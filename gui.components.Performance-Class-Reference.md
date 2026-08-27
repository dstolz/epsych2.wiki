# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Performance` Class Reference

A table summarizing behavioral performance per stimulus value: [obj/+gui/+components/@Performance/Performance.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40Performance/Performance.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class Performance {
        +psychObj
        +ParametersOfInterest
        +SortDirection
        +TargetTrialType
        +TableH
        +ContainerH
        +ColumnName
        +Data
        +Info
        +hl_NewData
        +build()
        +update(src, event)
    }

    class Detection {
        +Events
    }

    class BitMask {
        <<enumeration>>
        TrialType_0
    }

    Performance --> Detection : psychObj
    Performance --> BitMask : TargetTrialType selects the scored trials

    note for Performance "Handle class. TargetTrialType is the seam that makes it work outside a one-target paradigm — every row is computed over the trials carrying that bit."
```

`Performance` is in the `gui` package, `Detection` in `psychophysics`, `BitMask` in `epsych`.

## Properties

| Property | Default | Role |
|---|---|---|
| `psychObj` | | The linked psychophysics object. **Its setter rewires the listener** |
| `ParametersOfInterest` | | The fields shown as key independent variables |
| `SortDirection` | `"descend"` | |
| `TargetTrialType` | `epsych.BitMask.TrialType_0` | **The trial type the table counts and scores** |
| `TableH`, `ContainerH`, `ColumnName`, `Data`, `Info`, `hl_NewData` | | `SetAccess = private` |

## Defaults that are decisions

- **`TargetTrialType` exists so a paradigm is not stuck with someone else's trials.** Every row is computed over the trials carrying that bit, so anything with more than one target category — or a protocol that numbers them differently — sets it here rather than silently scoring the wrong subset.
- **`TrialType_0` is the default** because it is what a single-target detection protocol uses, which is the common case.
- **Rows sort descending by default**, putting the strongest stimulus first, which is the order a psychometric table is usually read in.
- **This is the per-stimulus-value table; [[gui.components.SessionPerformance|gui.components.SessionPerformance-Class-Reference]] is the whole-session summary.** They answer different questions and both are usually on screen.

## Usage

```matlab
p = gui.components.Performance(obj.Psych, panel);
p.TargetTrialType = epsych.BitMask.TrialType_1;
obj.register(p);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] — the session-level summary
- [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]] — the same numbers as a plot
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]]
