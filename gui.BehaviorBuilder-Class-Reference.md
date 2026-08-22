# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.BehaviorBuilder` Class Reference

The design-time builder that generates `gui.BehaviorGUI` subclasses from a drag-and-drop layout: [obj/+gui/@BehaviorBuilder/BehaviorBuilder.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorBuilder/BehaviorBuilder.m).

This page is the class card. For using it, read [[Behavior-GUI-Builder]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class BehaviorBuilder {
        +Spec
        +SpecFile
        +Protocol
        +Parameters
        +Dirty
        +SelectedId
        +specNew()$
        +specValidate(spec)$
        +saveSpecFile(spec, path)$
        +writeCode(spec, specPath, outPath)$
        +componentCatalog()$
        +generateCode(spec)$
        +configureRegion(...)
    }

    class Protocol {
        +Interfaces
    }

    class BehaviorGUI {
        <<abstract>>
        #build(fig)*
    }

    class GeneratedGUI {
        #build(fig)
    }

    BehaviorBuilder --> Protocol : loaded to enumerate parameters
    BehaviorBuilder ..> GeneratedGUI : exports
    BehaviorGUI <|-- GeneratedGUI

    note for BehaviorBuilder "Handle class. The spec model and the code generator are HEADLESS STATICS — specNew, specValidate, saveSpecFile, writeCode — so the whole pipeline is testable with no window open."
```

`BehaviorBuilder` and `BehaviorGUI` are in the `gui` package, `Protocol` in `epsych`.

## Properties

| Property | Role |
|---|---|
| `Spec` | The layout spec (schema: `specNew`) |
| `SpecFile` | Path of the open `.eblt`; `''` when unsaved |
| `Protocol` | The loaded `epsych.Protocol`, or `[]` |
| `Parameters` | The flattened `hw.Parameter` array, or `[]` |
| `Dirty` | Unsaved changes |
| `SelectedId` | Id of the selected region; `''` for none |

All are `SetAccess = private`.

## The workflow

Load a protocol (`.eprot`) to enumerate its parameters, pick components from the palette, drag rectangles on the snap-to-grid canvas (an `images.roi.Rectangle`) to place them, and configure each region in its dialog.

The design **round-trips** through an `.eblt` layout-spec file (JSON) the builder can re-open, and exports a readable `gui.BehaviorGUI` subclass.

## Defaults that are decisions

- **The generated `build()` targets only the documented helper API** — `addControl`, `addButton`, `controlColumn`, `addMonitor`, … — plus guarded `obj.register(...)` natives, and **never emits lifecycle code**. That is what makes the output survive the SelfTest I6 empty-runtime launch exactly like a hand-written subclass.
- **The protocol is reduced to a `ParameterSnapshot`, never serialized objects.** That is what makes a moved protocol a *degraded mode* rather than a dead spec.
- **NaN is forbidden in the spec**, so `jsonencode` is exact and the round trip is lossless.
- **Duplicate component classes get explicit `PreferenceTag`s**, so two of a kind in one design do not share remembered state.
- **The spec model and codegen are headless statics.** `specNew` / `specValidate` / `saveSpecFile` / `writeCode` need no window, which is what `tmp/smoke_test_behaviorbuilder.m` exercises as the standing check.
- **Session Notes in its Button-only form is the one case that CLEARS a region's pop-out flag** — that button already opens the window a pop-out button would.

- **A component that cannot be placed is left off the palette rather than half-supported.** `gui.ParameterTracker` builds its own `uifigure`, so it has no region to occupy; `gui.OnlinePlot` is on the palette but its source is mandatory, because an empty one opens a `listdlg` at construction and a generated `build` must never block on a dialog.

> 🔑 **Adding a palette component is two edits** — one `componentCatalog.m` row and one emitter branch in `generateCode.m` — **or four if it carries options**: also a `defaultOptions` case and a `normalizeRegion_` case in `BehaviorBuilder.m` (which is where its validation lives), plus a dialog branch in `configureRegion.m`.

## Usage

```matlab
gui.BehaviorBuilder            % open an empty builder
gui.BehaviorBuilder(specFile)  % open an existing .eblt layout spec
```

Headlessly:

```matlab
spec = gui.BehaviorBuilder.specNew;
% ... fill spec.Regions ...
gui.BehaviorBuilder.saveSpecFile(spec, 'MyTask.eblt');
gui.BehaviorBuilder.writeCode(spec, 'MyTask.eblt', 'MyTaskGUI.m');
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — what it generates
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — what it reads parameters from
- [[Behavior-GUI-Builder]] · [[Behavior-GUI]] · [[Building-a-Behavior-GUI]]
- Repo doc: [gui_BehaviorBuilder.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorBuilder.md)
