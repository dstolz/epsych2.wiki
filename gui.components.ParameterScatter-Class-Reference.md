# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.ParameterScatter` Class Reference

A generic X/Y/colour scatter over any two per-trial parameters: [obj/+gui/+components/@ParameterScatter/ParameterScatter.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40ParameterScatter/ParameterScatter.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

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
        +ContextMenu
        +ParameterScatter(source, container, options)
        +update()
    }

    class Runtime {
        +TRIALS
        +EVENTS
    }

    class BitMask {
        <<enumeration>>
    }

    PopOut <|-- ParameterScatter
    ParameterScatter --> Runtime : seeded from the parameters it will record
    ParameterScatter ..> BitMask : decodes Response into outcome names

    note for ParameterScatter "Handle class. The category set only GROWS — a value's plotted position and colour stay fixed once assigned, even as new categories appear."
```

`PopOut` and `ParameterScatter` are in the `gui` package, `Runtime` and `BitMask` in `epsych`.

## What can go on an axis

X, Y, and an optional colour-by parameter are chosen from dropdowns at any time; the plot updates immediately, and a `NewData` listener refreshes it after every completed trial.

| Offered | Note |
|---|---|
| Any recorded numeric parameter | Excluded: parameters flagged `Visible = false`, array-valued, and write-only |
| **Trial Number** | Always offered — the chronological `DATA` index |
| **Response** | Offered whenever the experiment records a response code (a `RespCode`/`ResponseCode` field). A **categorical** holding the decoded outcome name — Hit, Miss, CorrectReject, FalseAlarm, Abort, Undefined — rather than the raw bitmask |
| Categorical (text) parameters | A scalar char/string `DATA` field, or a runtime parameter with `Type='String'` |

### Categorical axes

On a categorical axis, points sit at integer positions per distinct value seen so far, ticks are labelled with those values, and log scale is skipped for that axis. As a colour-by parameter, a categorical maps to one discrete colour per value, with the colorbar ticks labelled rather than a continuous scale.

**The set of known categories only grows**, so a value's plotted position or colour stays fixed once assigned, even as new categories appear — a point does not move because a new trial type turned up.

## Defaults that are decisions

- **The lists are seeded from the runtime**, from the parameters it *will* record, so the dropdowns are populated before the first trial rather than filling in as data arrives.
- **`Response` decodes rather than plotting the raw bitmask.** A scatter of `uint32` mask values would be numerically meaningless; the outcome name is what an experimenter is actually grouping by.
- **Saved selections beat constructor arguments.** Selections passed to the constructor are the **first-session defaults only**; a saved one takes precedence, because the operator's last choice is more current than the paradigm author's guess.
- **It hosts in anything.** `uifigure`-family containers get a `uigridlayout`/`uidropdown` control row; a legacy figure gets equivalent `uicontrol` popupmenus — so the same component works in a modern behavior GUI and in an older one.
- **A pop-out is a second independent scatter over the same data**, with its own axes and its own parameter selection.

## Usage

```matlab
s = gui.components.ParameterScatter(obj.RUNTIME, panel, ...
        XParameter='Trial Number', YParameter='Depth');
obj.register(s);
```

From a behavior GUI, build it and hand it to `register`, as the usage above does.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — the outcome names `Response` decodes to
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.PsychPlot Class Reference|gui.components.PsychPlot-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Training-and-Online-Analysis]]
