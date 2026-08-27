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
        +openSpec(filename)
        +saveSpec(saveAs)
        +loadProtocol(filename)
        +addRegion(type, rowSpan, colSpan)
        +removeRegion(id)
        +configureRegion(id, isNew)
        +buildUI()
        +drawCanvas()
        +exportCode()
        +specNew()$
        +specValidate(spec)$
        +loadSpecFile(path)$
        +saveSpecFile(spec, path)$
        +componentCatalog()$
        +catalogEntry(type)$
        +defaultOptions(type)$
        +snapshotFromParameters(params)$
        +defaultControlType(snapRow)$
        +generateCode(spec, specFile)$
        +writeCode(spec, specFile, mFile)$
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

`BehaviorBuilder` and `BehaviorGUI` are in the `gui` package, `Protocol` in `epsych`. `$` marks the statics.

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

## The component palette

`componentCatalog` is the one table of placeable types — it drives the palette, the tooltips, the placeholder labels, the psych gating, the pop-out checkbox, and codegen dispatch.

| Category | Components |
|---|---|
| Controls | Control Column, Button Row |
| Displays | Parameter Monitor, Next Trial, Session Performance, Parameter Scatter, Trial History\*, Psych Plot\*, Staircase Plot\*, Sliding Window\*, Online Plot, **Buffer Plot**, Session Clock, Trial Timer, Mode Indicator |
| Add-ons | Session Notes, Syringe Pump, Screen Capture, Session Gate, Phase Selector, Status Bar, Filename Field |

\* requires a psych analysis. A pop-out button can be added to any `gui.PopOut` adopter from the inspector checkbox.

**Online Plot and Buffer Plot are the two opposite cases**, and the pair is worth reading together:

- **Online Plot** must name at least one source. Left empty, `gui.components.OnlinePlot` opens a `listdlg` at construction, and a generated `build` must never block on a dialog — so validation *refuses* a sourceless region rather than generating one.
- **Buffer Plot** has nothing to insist on: an empty buffer list is a real answer, because `gui.components.BufferPlot` then plots the session's own `Buffer` parameters. Its dialog sets the buffers, the sample rate (`0` keeps the x axis in buffer samples), the layout (`overlay` / `stacked`), and how many past trials are drawn. Two decisions in that branch: the layout is validated in `normalizeRegion_` rather than at run time, because a bad value in a hand-edited spec would otherwise pass `specValidate` and then throw `mustBeMember` inside the generated `build()` — killing the behavior GUI at session start, and the config dialog too, since `uidropdown` rejects a `Value` not in `Items`; and the sample rate is emitted with `mat2str`, not `%g`, since `%g`'s six significant digits would bake a TDT rate (24414.0625) in wrong. With no snapshot buffers the list box is disabled and a stored `Buffers` list **survives** rather than being wiped by a dialog that could not display it.

## Defaults that are decisions

- **The generated `build()` targets only the documented DSL** — `obj.add('gui.components.X', …)`, plus `addControl`, `addButton`, `controlColumn` and `addUpdateButton` — plus guarded `obj.register(...)` natives for the three types with no component class, and **never emits lifecycle code**. That is what makes the output survive the SelfTest I6 empty-runtime launch exactly like a hand-written subclass.
- **The protocol is reduced to a `ParameterSnapshot`, never serialized objects.** That is what makes a moved protocol a *degraded mode* rather than a dead spec.
- **NaN is forbidden in the spec**, so `jsonencode` is exact and the round trip is lossless.
- **Duplicate component classes get explicit `PreferenceTag`s**, so two of a kind in one design do not share remembered state.
- **The spec model and codegen are headless statics.** `specNew` / `specValidate` / `saveSpecFile` / `writeCode` need no window, which is what `tmp/smoke_test_behaviorbuilder.m` exercises as the standing check.
- **Session Notes in its Button-only form is the one case that CLEARS a region's pop-out flag** — that button already opens the window a pop-out button would.

- **A component that cannot be placed is left off the palette rather than half-supported.** `gui.ParameterTracker` builds its own `uifigure`, so it has no region to occupy; `gui.components.RegenerateTrial` is deliberately absent because this builder is for operators assembling a GUI without writing code, who should not get a trial-interrupting button by accident.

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
- [[gui.components.BufferPlot Class Reference|gui.components.BufferPlot-Class-Reference]] · [[gui.components.OnlinePlot Class Reference|gui.components.OnlinePlot-Class-Reference]] — the two palette entries with opposite validation
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — what it reads parameters from
- [[Behavior-GUI-Builder]] · [[Behavior-GUI]] · [[Building-a-Behavior-GUI]]
- Repo doc: [gui_BehaviorBuilder.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorBuilder.md)
