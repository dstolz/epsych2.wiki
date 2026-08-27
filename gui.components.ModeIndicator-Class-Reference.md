# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.ModeIndicator` Class Reference

The lamp-and-label component reflecting the current `hw.DeviceState`: [obj/+gui/+components/@ModeIndicator/ModeIndicator.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40ModeIndicator/ModeIndicator.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class ModeIndicator {
        +Lamp
        +Label
        +ModeIndicator(parent, FontSize)
        +setState(mode)
        +attachRuntime(RUNTIME)
        +delete()
        -Listener_
        -STATE_MAP_$
        -buildStateMap_()$
        -lookupState_(mode)$
    }

    class DeviceState {
        <<enumeration>>
        Idle
        Standby
        Preview
        Record
        Stop
        Pause
        Error
    }

    class eventModeChange {
        +NewMode
    }

    class BehaviorGUI {
        +register(comp, name)
    }

    ModeIndicator --> DeviceState : lamp colour and text per state
    ModeIndicator <.. eventModeChange : ModeChange drives it
    BehaviorGUI ..> ModeIndicator : registers one for teardown

    note for ModeIndicator "Handle class. Drivable two ways — attachRuntime for the event, or setState directly, which is what makes it usable in a GUI with no session behind it."
```

`ModeIndicator` and `BehaviorGUI` are in the `gui` package, `DeviceState` in `hw`, `eventModeChange` in `epsych`.

## The states

`STATE_MAP_` is a `containers.Map` from the `hw.DeviceState` `int8` value to a colour and a label:

| State | Value | Lamp | Label |
|---|---|---|---|
| `Idle` | 0 | grey | Idle |
| `Standby` | 1 | yellow | Standby |
| `Preview` | 2 | blue | Preview |
| `Record` | 3 | green | Recording |
| `Stop` | 4 | red | Stopped |
| `Pause` | 5 | orange | Paused |
| `Error` | −1 | dark red | Error |

The **labels are not the enumeration names**: `Record` reads "Recording", `Stop` reads "Stopped". The enumeration names a state; the lamp describes what the rig is doing.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Lamp` | `SetAccess = private` | The `uilamp` handle |
| `Label` | `SetAccess = private` | The `uilabel` handle |

## Methods

| Method | Role |
|---|---|
| `ModeIndicator(parent, FontSize=)` | Build into any UI container. `FontSize` defaults to 11 |
| `setState(mode)` | Drive it directly |
| `attachRuntime(RUNTIME)` | Auto-wire `ModeChange` events |

## Defaults that are decisions

- **An unknown state falls back to grey plus `mode.asString()`** rather than erroring. A backend or a paradigm signalling a state the map does not name still gets a readable indicator — the same reason `epsych.eventModeChange.NewMode` is untyped.
- **It can be driven without a runtime.** `setState` is public, so a builder preview, a smoke test, or a GUI with no session attached still shows something.
- **The colour map is a `Constant`**, evaluated once, so every indicator in every window agrees on what green means.

## Usage

```matlab
ind = gui.components.ModeIndicator(fig);
ind = gui.components.ModeIndicator(gridCell, FontSize=13);
ind.setState(hw.DeviceState.Record);
ind.attachRuntime(RUNTIME);   % auto-wires ModeChange events
```

From a behavior GUI, build it and hand it to `register`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.DeviceState Class Reference|hw.DeviceState-Class-Reference]] — the enumeration it renders
- [[epsych.eventModeChange Class Reference|epsych.eventModeChange-Class-Reference]] — the event that drives it
- [[gui.components.StatusBar Class Reference|gui.components.StatusBar-Class-Reference]] · [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]]
- [[Behavior-GUI-Components]]
