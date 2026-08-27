# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.Triggers` Class Reference

A table of TDT trigger tags with click-to-fire: [obj/+gui/+components/@Triggers/Triggers.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40Triggers/Triggers.m).

This page is the class card. It is TDT-specific — see [[Behavior-GUI-Components]] for the general components.

## Class diagram

```mermaid
classDiagram
    direction LR

    class Helper {
        <<sealed>>
        +update_highlight(...)$
        +timed_color_change(...)$
    }

    class Triggers {
        +BoxID
        +ContainerH
        +TableH
        +Triggers(RUNTIME, TDTActiveX, container, BoxID)
        +build(RUNTIME)
    }

    class Runtime {
        +TDT
        +TRIGGERS
    }

    Helper <|-- Triggers
    Triggers --> Runtime : reads RUNTIME.TDT.triggers

    note for Triggers "Handle class inheriting gui.Helper for its highlight and flash utilities. Built on RUNTIME.TDT.triggers and the ActiveX handles, so it is TDT-only."
```

`Helper` and `Triggers` are in the `gui` package, `Runtime` in `epsych`.

## Properties

| Property | Default | Role |
|---|---|---|
| `BoxID` | `1` | The trial/box index used to pick module trigger definitions |
| `ContainerH`, `TableH` | | `SetAccess = private`. The container and the table |

## Methods

| Method | Role |
|---|---|
| `Triggers(RUNTIME, TDTActiveX, container, BoxID)` | Construct |
| `build(RUNTIME)` | Populate the table from the current runtime trigger configuration |

## Defaults that are decisions

- **`build` is public and re-callable.** A recompile changes the trigger set, so the table has to be rebuildable without reconstructing the component.
- **`BoxID` picks the module trigger definitions**, so on a multi-box rig one table shows one box's triggers rather than an ambiguous merge.
- **It inherits `gui.Helper`** rather than calling its statics, which is one of the reasons those three signal-detection forwarders on `gui.Helper` are kept — it is an inherited mixin as well as public API.

> ⚠️ **Firing a trigger by hand drives real hardware.** This is a debugging aid for a rig you are standing at, not a control an operator should have during a session.

## Usage

```matlab
obj = gui.components.Triggers(RUNTIME, TDTActiveX);
obj = gui.components.Triggers(RUNTIME, TDTActiveX, container, 2);
obj.build(RUNTIME);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.Helper Class Reference|gui.Helper-Class-Reference]] — the base it inherits
- [[gui.components.OnlinePlot Class Reference|gui.components.OnlinePlot-Class-Reference]] — the other TDT-specific component
- [[gui.ParameterDebugger Class Reference|gui.ParameterDebugger-Class-Reference]] — the backend-agnostic way to fire a trigger
- [[Behavior-GUI-Components]] · [[Hardware-Abstraction-Layer]]
