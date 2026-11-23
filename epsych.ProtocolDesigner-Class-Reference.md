# `epsych.ProtocolDesigner` Class Reference

The window for building and editing an `epsych.Protocol`: [obj/+epsych/@ProtocolDesigner/ProtocolDesigner.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ProtocolDesigner/ProtocolDesigner.m).

This page is the class card. For designing a protocol, read [[Designing-Protocols]]; for the window control by control, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [The window](#the-window)
- [Properties](#properties)
- [Methods](#methods)
- [Copying and moving parameters](#copying-and-moving-parameters)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class ProtocolDesigner {
        +Protocol
        +Figure
        +Toolbar
        +CurrentProtocolPath
        +TableParams
        +TableCompiled
        +StatusBar
        +InterfaceFigure
        +OptionsFigure
        +PreviewFigure
        +CheckCalcFigure
        +FindReplaceFigure
        +TransferFigure
        +refreshUI()
        +onNew()
        +onLoad()
        +onSave()
        +onSaveAs()
        +onCompile()
        +onAddInterface()
        +onRemoveInterface()
        +onAddModule()
        +onAddParam()
        +onParamEdited()
        +onFindReplaceParameterNames()
        +onCopyMoveParameters()
        +planParameterTransfer(parameters, targetModule)
        +applyParameterTransfer(plan)
        +onShowParameterDependencyGraph()
        +onVersionHistory()
        +onReadHardwareParams()
        +normalizeConstantExpressions()
        +onFigureKeyPress(evt)
        +openFromFile(fileName)$
    }

    class Protocol {
        +Interfaces
        +COMPILED
        +compile()
        +save(filename)
    }

    class StatusBar {
    }

    class compareProtocolVersions {
    }

    class toolbarIcon {
    }

    ProtocolDesigner "1" o-- "1" Protocol : Protocol
    ProtocolDesigner "1" o-- "1" StatusBar
    ProtocolDesigner ..> compareProtocolVersions : Version History opens
    ProtocolDesigner ..> toolbarIcon : every tool and button glyph

    note for ProtocolDesigner "Handle class. Each tool DIALOG is tracked by a figure property and reused rather than duplicated: a second copy would leave the first one stale, holding the control handles."
```

`ProtocolDesigner` and `Protocol` are in the `epsych` package; `StatusBar` is `gui.components.StatusBar`, and `compareProtocolVersions` and `toolbarIcon` are `gui` functions. The diagram drops the prefixes.

## The window

An icon toolbar over the parameter table. Interfaces, protocol options, the compiled preview, the expression sweep, Find and Replace, and Copy / Move each open in **their own dialog**, so the parameter table keeps the full window width.

The toolbar is a `uitoolbar` of `uipushtool`s (`Toolbar`, tools tagged `pd_tb_<name>` so a test can find one without its handle), matching the session window and the Subjects window. Glyphs come from `gui.toolbarIcon`, so the toolbox still ships no image files. Every tool fronts a menu item and its tooltip is that item's name plus its shortcut. Groups, left to right: New / Open / Save / Save As | Interfaces / Options | Compile / Preview / Check Calculations / Dependencies | Find and Replace | Keyboard Shortcuts / User Guide.

| Property | Tracks |
|---|---|
| `InterfaceFigure` | The interfaces dialog |
| `OptionsFigure` | Protocol options |
| `PreviewFigure` | The compiled trial preview |
| `CheckCalcFigure` | The expression sweep / check-calculations dialog |
| `FindReplaceFigure` | Find and Replace in parameter names |
| `TransferFigure` | Copy / Move Parameters |

Each is a figure handle rather than a flag, which is what lets a repeat click **raise** the open window instead of building a duplicate that owns the control handles.

## Properties

All are `Hidden, SetAccess = protected` — the designer's internals are not API.

| Property | Role |
|---|---|
| `Protocol` | The `epsych.Protocol` currently bound |
| `CurrentProtocolPath` | Where it came from, for Save vs Save As, and the file Version History reads |
| `Figure`, `MainPanel` | The window and the parameter panel |
| `Toolbar` | The `uitoolbar` (`buildToolbar`) |
| `FileMenu`, `RecentProtocolsMenu` | The menus |
| `Btn*` (toolbar) | `BtnNew`, `BtnLoad`, `BtnSave`, `BtnSaveAs`, `BtnOpenInterfaceDialog`, `BtnOpenOptionsDialog`, `BtnToolbarCompile`, `BtnOpenPreviewDialog`, `BtnOpenCheckCalcDialog`, `BtnShowDependencies`, `BtnFindReplace`, `BtnShortcuts`, `BtnUserGuide` — all `uipushtool` |
| `TableParams` | The parameter table |
| `TableCompiled` | The trial preview, populated after compilation |
| `StatusBar` | The footer `gui.components.StatusBar`, extended with designer-specific error phrases (`compile failed`, `copy failed`, `move failed`, ...) |
| `EditFindParam`, `ParamNameFilter` | The Find box and the text narrowing the parameter table |
| `FindReplace*`, `FindReplaceChanges` | The Find and Replace dialog's controls and the rename plan it last showed |
| `Transfer*`, `TransferChecked`, `TransferPlan` | The Copy / Move dialog's controls, the ticked rows (kept **by handle**, so switching the source module and back does not lose them), and the plan last shown |
| `CheckCalc*`, `CheckCalcReport` | The check-calculations dialog's controls and the last `sweepExpressions` report |
| `Selected*Row`, `SelectedParamCol`, `ParameterHandles` | Selection state and the parameter handles behind the table rows |
| `IsModified_` | Unsaved changes exist |

## Methods

Every `.m` file in the `@ProtocolDesigner` folder is a public method; helpers in its `private/` folder are not.

### File

`onNew`, `onLoad`, `onSave`, `onSaveAs`, `onOpenAsJSON`, `onExportProtocolToWorkspace`, `onVersionHistory`, `onEditInfo`, `onCloseRequest`, and the static `openFromFile(fileName)`, which loads a protocol, opens it, and records it in the recent-files menu.

### Structure

`onAddInterface`, `onRemoveInterface`, `onModifyInterfaceOptions`, `onAddModule`, `onRemoveModule`, `onAddParam`, `onAddParamWithDefaults`, `onRemoveParam`, `onChangeSelectedParameterType`, `onCopyMoveParameters`, `planParameterTransfer`, `applyParameterTransfer`.

### Editing

`onParamSelected`, `onParamEdited`, `onFindParameterChanged`, `focusParameterFind`, `setParameterNameFilter`, `onFindReplaceParameterNames`, `planParameterNameReplacement`, `applyParameterNameReplacement`, `onShowSelectedParameterDetails`, `onBrowseSelectedFileParameter`, `normalizeConstantExpressions`, `promptForParameterName`.

### Compiling and checking

`onCompile`, `refreshCompiledPreview`, `getCompiledPreviewTableData`, `onExportCompiledPreview`, `onShowParameterDependencyGraph`, `onOpenCheckCalculationsDialog`, `refreshCheckCalculations`, `onReadHardwareParams`.

### Dialogs, view and help

`onOpenInterfaceDialog`, `onOpenOptionsDialog`, `onOpenCompiledPreviewDialog`, `onToggleTableView`, `onTableViewModeChanged`, `onCycleColorBy`, `onInterfaceFilterChanged`, `onTargetInterfaceChanged`, `showKeyboardShortcuts`, `onOpenDocumentation`, `onFigureKeyPress`, `setStatus`, `suggestNextStep`.

### Refresh

`refreshUI` reloads every visible control from the bound protocol; the per-area `refresh*` methods (`refreshParameterTab`, `refreshInterfaceControls`, `refreshTransferPreview`, ...) do the same for one tab or dialog.

## Copying and moving parameters

**Copy / Move...** (button under the parameter table, `Ctrl+Shift+X`) copies or moves parameters from one module into another module, on the same interface or a different one. It opens on the module of the selected rows with those rows ticked, and **every change is previewed before it is applied**, because a transfer can rewrite expressions and overwrite parameters and there is no undo.

```matlab
plan = designer.planParameterTransfer([pA pB], targetModule, Mode='move');
[moved, problems] = designer.applyParameterTransfer(plan);
```

`planParameterTransfer(parameters, targetModule, Mode='copy', OnConflict='rename')` touches nothing and returns `Entries` (one per parameter: old and new name, status `copy`/`move`/`overwrite`/`skip`, old and new expression, hardware tag), `Rewrites` (other parameters whose expressions a move repoints) and `Warnings`. The rules it applies:

- **Expressions keep naming what they name now.** A reference to another parameter in the same transfer follows it, so a group copied together stays wired together; a bare sibling name that would stop being a sibling is qualified as `Module.Parameter`; and on a move, expressions elsewhere that named a moved parameter are repointed. A copy changes nothing outside the new parameters.
- **A name used anywhere else in the protocol is always renamed**, because `epsych.Protocol.compile` refuses duplicate names across the whole protocol — so a copy into another module is always renamed. A clash *inside* the target module is the caller's choice: `'rename'` (`Name_1`, ...), `'overwrite'` (the existing parameter takes the source's settings and keeps its handle, so its own references survive), or `'skip'`.
- **Renaming never changes which device tag a hardware parameter addresses.** On a target other than `hw.Software` each entry records its tag, stored as `UserData.HardwareName` when it differs from the new name.

`applyParameterTransfer(plan)` decides what survives of the original handle, since `hw.Parameter.Parent` is immutable: a move within one interface re-homes the **same handle**; a copy, or a move to another interface, builds a new parameter from the source's `toStruct`. Values are restored after every parameter is in place, under `epsych.Protocol.linkInterfacesForValueRestore`, so cross-interface expressions resolve whatever order the entries are in. A plan made before the protocol was edited throws `epsych:ProtocolDesigner:StalePlan` rather than half-applying. `problems` lists, one sentence each, what landed but is not right yet — a value that could not be restored, an expression that does not evaluate in its new home.

## Keyboard shortcuts

`onFigureKeyPress` handles them; **Keyboard Shortcuts** (`Ctrl+Shift+?`) lists them in the window.

| Keys | Action |
|---|---|
| `Ctrl+1` … `Ctrl+9` | Change the selected parameter's type (Float, Integer, Boolean, Buffer, Coefficient Buffer, String, File, StimType, Undefined) |
| `Ctrl+F` / `Ctrl+H` | Focus the Find box / Find and Replace in names |
| `Ctrl+S` / `Ctrl+Shift+S` | Save / Save As |
| `Ctrl+Shift+B` / `T` / `F` / `N` | Add a Boolean / trigger Boolean / Float / Integer parameter |
| `Ctrl+Shift+X` | Copy or move parameters |
| `Ctrl+Shift+R` / `D` | Remove the selected parameter / open its details |
| `Ctrl+Shift+C` / `V` / `K` / `G` | Compile / compiled preview / check calculations / dependency graph |
| `Ctrl+Shift+I` / `O` / `A` / `M` | Interfaces dialog / options dialog / add interface / add module |
| `Ctrl+Shift+L` / `Y` | Toggle simple/detailed view / cycle Color By |

## Defaults that are decisions

- **Tool dialogs are tracked and reused, never duplicated.** A second copy of the interfaces dialog would hold its own control handles while the first went stale — an editing window that silently stops taking effect.
- **The tools are dialogs rather than tabs, and the toolbar is a `uitoolbar`.** The parameter table is the thing being worked on, and it gets the full window width and height; everything else is consulted and dismissed.
- **A protocol always keeps one `hw.Software` interface.** `epsych.Protocol.removeInterface` swaps in an empty one when Software is removed, so "removing" it resets it, and the only interface cannot be removed at all. `onRemoveInterface` says which of the three happened rather than assuming a removal, then brings every control that names an interface back in step.
- **Constants are converted to fixed `Values`, on edit and on load.** A non-empty `Expression` is re-evaluated by `set.Value` on every dispatch and overrides the assigned value, so a literal constant left as an expression is a live recomputation of a number that never changes. `normalizeConstantExpressions` does the conversion, and a load that converted anything marks the protocol modified.
- **A rename rewrites the expressions that reference the parameter.** `planParameterNameReplacement` computes what would change and `applyParameterNameReplacement` commits it — the same plan-then-apply split Copy / Move uses — so the preview and the commit cannot disagree.
- **Version History** lists the versions the current file holds; an archived one can be compared with any other, opened as a working copy (loaded, marked modified, current path kept, so `Ctrl+S` saves it back as a new version), or restored through `epsych.Protocol.restoreVersion`. Comparing opens `gui.compareProtocolVersions` **modally** and does not close the history, because what changed is usually what decides whether to open or restore. The dialog has **no nested functions**: a nested callback handle kept its workspace — and the `onCleanup` in it — alive while the figure held it, so the modal dialog outlived its answer and the Restore confirmation opened unreachable behind it.
- **On `String` and `StimType` parameters an expression yields a 1-based index into `Values`**, not the value itself. `hw.Parameter.expressionSelectsIndex` is the single predicate deciding which meaning applies.

## Usage

```matlab
gui = epsych.ProtocolDesigner();                          % empty
gui = epsych.ProtocolDesigner(protocolObj);               % bound to an existing protocol
gui = epsych.ProtocolDesigner('MyProtocol.eprot');        % load a file
gui = epsych.ProtocolDesigner.openFromFile('MyProtocol.eprot');   % ... and add it to Recent
```

From the session window: **Utilities → Protocol Designer...** (`Ctrl+P`), or the toolbar's document-with-pencil tool.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — the model it edits
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — what opens it
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — expressions and index-selecting types
- [[Designing-Protocols]] · [[Protocol-Internals]]
- Repo doc: [ProtocolDesigner.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/ProtocolDesigner.md)
