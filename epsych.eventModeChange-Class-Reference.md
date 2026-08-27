# `epsych.eventModeChange` Class Reference

The event payload carried by `ModeChange`: [obj/+epsych/eventModeChange.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/eventModeChange.m).

This page is the class card. For what the event means and when to listen for it, read [[Runtime-and-Events]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class EventData {
        <<abstract>>
    }

    class eventModeChange {
        +NewMode
        +eventModeChange(newMode)
    }

    class DeviceState {
        <<enumeration>>
        Idle
        Standby
        Preview
        Record
        Stop
        Error
    }

    class EventHub {
        +ModeChange
    }

    EventData <|-- eventModeChange
    EventHub ..> eventModeChange : ModeChange carries one
    eventModeChange --> DeviceState : NewMode is typically one

    note for eventModeChange "The constructor guards on nargin, so a no-argument construction leaves NewMode empty rather than erroring."
```

`EventData` is MATLAB's `event.EventData`, `DeviceState` is `hw.DeviceState`, and the other two are in the `epsych` package.

## Inheritance

| Superclass | Buys |
|---|---|
| `event.EventData` | The payload slot in MATLAB's `notify`, reaching a listener as `event` in `@(src, event)` |

## Properties

| Property | Role |
|---|---|
| `NewMode` | The new device/runtime mode, typically an [[hw.DeviceState|hw.DeviceState-Class-Reference]]. Untyped, so a paradigm may signal a mode of its own |

## Defaults that are decisions

- **`NewMode` is untyped rather than declared `hw.DeviceState`.** The event is the runtime's general "the session changed state" channel; constraining the property would rule out a paradigm signalling something the enumeration does not name.
- **The constructor guards on `nargin`.** A no-argument `epsych.eventModeChange()` yields an empty `NewMode` rather than an error, so the class stays constructible in a test or a default-initialised array.
- **Components react to the transition, not to a poll.** `gui.components.Parameter_Control` greys itself out at `Idle`/`Standby` on the strength of this, which is also why a review moves its backends `Standby → Idle` only *after* the window is built: `mode` is `AbortSet`, so a control built at `Idle` would never see the change.

## Usage

```matlab
hl = addlistener(RUNTIME.EVENTS, 'ModeChange', @(src, event) onModeChange(src, event));

function onModeChange(~, event)
    if event.NewMode.isIdle()
        % the session has stopped — stop polling, freeze the display
    end
end
```

A `gui.BehaviorGUI` subclass gets this as the `onModeChange` hook instead, wired and unwired by the base class.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] — what fires it
- [[epsych.TrialsData Class Reference|epsych.TrialsData-Class-Reference]] — the other payload
- [[hw.DeviceState Class Reference|hw.DeviceState-Class-Reference]] — the enumeration `NewMode` usually holds
- [[Runtime-and-Events]] · [[Trial-Lifecycle]]
- Repo doc: [Event_Notifications.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/Event_Notifications.md)
