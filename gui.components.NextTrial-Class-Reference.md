# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.NextTrial` Class Reference

The generic "upcoming trial" display: [obj/+gui/+components/@NextTrial/NextTrial.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40NextTrial/NextTrial.m).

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

    class NextTrial {
        +SelectedFields
        +AvailableFields
        +FontSize
        +FontPresets
        +Parent
        +TableH
        +ContextMenu
        +NextTrial(source, container, options)
        +setFields(fields)
        +setFontSize(points)
        +getComponentSpec()$
        #createPopOut_(container)
        #popOutHostContainer_()
        -seedFromRuntime_()
    }

    class TrialsData {
        +Data
    }

    class Runtime {
        +TRIALS
    }

    PopOut <|-- NextTrial
    NextTrial <.. TrialsData : refreshed from every NewTrial
    NextTrial ..> Runtime : seedFromRuntime_ at construction

    note for NextTrial "Handle class. It SEEDS FROM RUNTIME.TRIALS at construction, because trial 1 is dispatched before the behavior GUI exists — its NewTrial event predates the listener."
```

`PopOut` and `NextTrial` are in the `gui` package, `TrialsData` and `Runtime` in `epsych`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `SelectedFields` | `Dependent` | The `validName`s currently displayed |
| `AvailableFields` | `Dependent` | The `validName`s declared by the most recent `NewTrial` |
| `FontSize` | `Dependent` | Table font size in points |
| `FontPresets` | public, default `[10 12 14 16 20 24 28 36]` | Sizes offered as one-click entries on the Font Size menu |
| `Parent` | `SetAccess = private` | The hosting container supplied at construction |
| `TableH` | `SetAccess = private` | The `uitable` showing the upcoming trial |
| `ContextMenu` | `SetAccess = private` | The right-click menu; host GUIs may append items |
| `hl_NewTrial` | `SetAccess = private` | The `NewTrial` listener |

## Methods

| Method | Role |
|---|---|
| `NextTrial(source, container, Fields=, Formatters=, FontSize=, PreferenceTag=)` | Construct and attach the `NewTrial` listener. `source` is an `epsych.Runtime` (listens on `RUNTIME.EVENTS`) or an `epsych.EventHub`. `FontSize` defaults to 16; a size or field selection saved for the `PreferenceTag` takes precedence over the constructor's |
| `setFields(fields)` | Choose the displayed fields programmatically |
| `setFontSize(points)` | Set the table font size (what `obj.FontSize = ...` calls) and save it |
| `getComponentSpec()` | **Static.** The `gui.ComponentSpec` that puts it on [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]]'s palette under *Displays*, with `Fields`, `FontSize` and `PreferenceTag` options |
| `delete()` | Release the listener and the context menu |
| `createPopOut_(container)` / `popOutHostContainer_()` | **Protected.** The `gui.PopOut` contract: a sibling over the same source, seeded from this one's fields, formatters and font size |

## Fields and formatting

Fields are named by `validName`, matching `epsych.TrialsData.Data.writeParamIdx` — the `NewTrial` payload.

Which are shown is set **programmatically** (`Fields=`, or `setFields`) **and/or by the operator**, through a right-click *Show Field* menu. The selection persists by `PreferenceTag`, the same pattern `gui.components.ParameterScatter` and `gui.components.Parameter_Monitor` use.

Values render with `str`/`num2str` by default. A per-field `Formatters` map (`validName` → `function_handle(rawValue)` → char/string) overrides that — for instance to decode a numeric trial-type code into a label.

## Defaults that are decisions

- **The constructor seeds from `RUNTIME.TRIALS` rather than waiting for an event.** Trial 1 is dispatched *before* the behavior GUI is launched, so its `NewTrial` event predates the listener — without the seed, the first trial of every session would go unshown.
- **That seed is also why an empty `NextTrialID` matters.** `seedFromRuntime_` indexes the trial table with it; empty yields zero elements and throws. It is the reason `epsych.ReviewSession` runs `seek` *before* launching the GUI.
- **With no runtime trials yet** — a GUI built before a run — only the constructor's `Fields` (or a saved selection) are known, and the table stays blank until the first event supplies the compiled trial table and the field names it declares.
- **With no `Fields` given and nothing saved, every declared field is shown** once the first trial is compiled. Showing everything is the recoverable default; showing nothing looks broken.
- **Font size is settable both ways** — `obj.FontSize = 22` or the right-click menu — and is saved with the field selection, so an operator who sized the table to be read from across the room gets it back next session.
- **The table's columns are two equal shares (`ColumnWidth = '1x'`), not `'auto'`.** With `'auto'` MATLAB measures every cell's text and resends the column model at each `Data` assignment — once per trial here, inside the trial boundary. See [[Runtime-Performance]].
- **The pop-out is the across-the-room readout.** A second window over the same data can carry a large font and every field while the embedded table keeps its compact selection.

## Usage

```matlab
n = gui.components.NextTrial(obj.RUNTIME, panel, Fields=["ToneLevel" "TrialType"]);
obj.register(n, 'Upcoming');

n.setFields(["ToneLevel"]);
n.FontSize = 22;
```

From a behavior GUI: `obj.add('gui.components.NextTrial', panel, Fields=...)`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.TrialsData Class Reference|epsych.TrialsData-Class-Reference]] — the payload it reads
- [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]] — why seeding order matters
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.History Class Reference|gui.components.History-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Trial-Lifecycle]]
