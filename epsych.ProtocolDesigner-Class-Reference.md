# `epsych.ProtocolDesigner` Class Reference

The window for building and editing an `epsych.Protocol`: [obj/+epsych/@ProtocolDesigner/ProtocolDesigner.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ProtocolDesigner/ProtocolDesigner.m).

This page is the class card. For designing a protocol, read [[Designing-Protocols]]; for the window control by control, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class ProtocolDesigner {
        +Protocol
        +Figure
        +CurrentProtocolPath
        +TableParams
        +TableCompiled
        +StatusBar
        +InterfaceFigure
        +OptionsFigure
        +PreviewFigure
        +CheckCalcFigure
        +refreshUI()
        +onNew()
        +onLoad()
        +onSave()
        +onSaveAs()
        +onCompile()
        +onAddInterface()
        +onAddModule()
        +onAddParam()
        +onParamEdited()
        +onFindReplaceParameterNames()
        +onShowParameterDependencyGraph()
        +onVersionHistory()
        +onReadHardwareParams()
        +onExportCompiledPreview()
        +normalizeConstantExpressions()
    }

    class Protocol {
        +Interfaces
        +COMPILED
        +compile()
        +validate()
        +save(filepath)
    }

    class StatusBar {
        +footer label
    }

    class compareProtocolVersions {
        +the modal diff window
    }

    ProtocolDesigner "1" o-- "1" Protocol : Protocol
    ProtocolDesigner "1" o-- "1" StatusBar
    ProtocolDesigner ..> compareProtocolVersions : Version History opens

    note for ProtocolDesigner "Handle class. Each tool DIALOG is tracked by a figure property and reused rather than duplicated — a second copy would leave the first one stale, holding the control handles."
```

`ProtocolDesigner` and `Protocol` are in the `epsych` package; `StatusBar` and `compareProtocolVersions` are in `gui`.

## The window

A toolbar over the parameter table. Interfaces, protocol options, the compiled preview, and the expression sweep each open in **their own dialog** from the toolbar, so the parameter table keeps the full window width.

| Property | Tracks |
|---|---|
| `InterfaceFigure` | The interfaces dialog |
| `OptionsFigure` | Protocol options |
| `PreviewFigure` | The compiled trial preview |
| `CheckCalcFigure` | The expression sweep / check-calculations dialog |

Each is a figure handle rather than a flag, which is what lets a repeat toolbar click **raise** the open window instead of building a duplicate that owns the control handles.

## Properties

All are `Hidden, SetAccess = protected` — the designer's internals are not API.

| Property | Role |
|---|---|
| `Protocol` | The `epsych.Protocol` currently bound |
| `CurrentProtocolPath` | Where it came from, for Save vs Save As |
| `Figure`, `MainPanel`, `ToolbarPanel` | The window and its two regions |
| `TableParams` | The parameter table |
| `TableCompiled` | The trial preview, populated after compilation |
| `StatusBar` | The footer `gui.components.StatusBar` |
| `FileMenu`, `RecentProtocolsMenu` | The menus |
| `Btn*` | The toolbar buttons |

## Methods

### File

`onNew`, `onLoad`, `onSave`, `onSaveAs`, `onOpenAsJSON`, `onExportProtocolToWorkspace`, `onVersionHistory`.

### Structure

`onAddInterface`, `onRemoveInterface`, `onModifyInterfaceOptions`, `onAddModule`, `onRemoveModule`, `onAddParam`, `onAddParamWithDefaults`, `onRemoveParam`, `onChangeSelectedParameterType`.

### Editing

`onParamSelected`, `onParamEdited`, `onFindParameterChanged`, `onFindReplaceParameterNames`, `planParameterNameReplacement`, `applyParameterNameReplacement`, `onShowSelectedParameterDetails`, `onBrowseSelectedFileParameter`.

### Compiling and checking

`onCompile`, `refreshCompiledPreview`, `getCompiledPreviewTableData`, `onExportCompiledPreview`, `onShowParameterDependencyGraph`, `onOpenCheckCalculationsDialog`, `refreshCheckCalculations`, `onReadHardwareParams`.

### Refresh

`refreshUI` reloads every visible control from the bound protocol; the per-area `refresh*` methods do the same for one tab or dialog.

## Defaults that are decisions

- **Tool dialogs are tracked and reused, never duplicated.** A second copy of the interfaces dialog would hold its own control handles while the first went stale — an editing window that silently stops taking effect.
- **The tools are dialogs rather than tabs.** The parameter table is the thing being worked on, and it gets the full window width; everything else is consulted and dismissed.
- **Constants are converted to fixed `Values`, on edit and on load.** A non-empty `Expression` is re-evaluated by `set.Value` on every dispatch and overrides the assigned value, so a literal constant left as an expression is a live recomputation of a number that never changes. `normalizeConstantExpressions` is what does the conversion.
- **A rename rewrites the expressions that reference the parameter.** `planParameterNameReplacement` computes what would change and `applyParameterNameReplacement` commits it, so the preview and the commit cannot disagree.
- **Version History opens a modal window** (`gui.compareProtocolVersions`), because it is opened from a modal dialog of its own — an ordinary window would be stranded behind its parent.
- **On `String` and `StimType` parameters an expression yields a 1-based index into `Values`**, not the value itself. `hw.Parameter.expressionSelectsIndex` is the single predicate deciding which meaning applies.

## Usage

```matlab
gui = epsych.ProtocolDesigner();            % empty
gui = epsych.ProtocolDesigner(protocolObj); % bound to an existing protocol
```

From the session window: **Utilities → Protocol Designer...** (`Ctrl+P`), or the toolbar's document-with-pencil tool.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — the model it edits
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — what opens it
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — expressions and index-selecting types
- [[Designing-Protocols]] · [[Protocol-Internals]]
- Repo doc: [ProtocolDesigner.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/ProtocolDesigner.md)
