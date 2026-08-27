# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.MicrophonePlot` Class Reference

A simple live plot of one numeric parameter: [obj/+gui/+components/MicrophonePlot.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/MicrophonePlot.m).

This page is the class card. For the general-purpose plotting components, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class MicrophonePlot {
        +Parent
        +ParentFigure
        +axes
        +Parameter
        #h_line
        #h_timer
        #hl_mode
    }

    class GenericTimer {
        +start()
        +stop()
    }

    class Parameter {
        +Value
    }

    MicrophonePlot "1" o-- "1" GenericTimer : h_timer
    MicrophonePlot --> Parameter : polls Value
    MicrophonePlot ..> Parameter : hl_mode pauses below active

    note for MicrophonePlot "Handle class. It PAUSES ITSELF when the interface mode drops below active — a poller that kept reading a stopped rig would log failures at its refresh rate."
```

`MicrophonePlot` and `GenericTimer` are in the `gui` package, `Parameter` is `hw.Parameter`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Parent`, `ParentFigure`, `axes` | `SetAccess = immutable` | The container and the axes |
| `Parameter` | `AbortSet` | The `hw.Parameter` (or compatible) with a numeric `Value` |
| `h_line`, `h_timer`, `hl_mode` | `SetAccess = protected` | The line, the `gui.GenericTimer`, and the mode listener |

## Defaults that are decisions

- **It pauses automatically when the interface mode drops below active.** A poller that kept reading a stopped rig would log a failure at its own refresh rate — the same reasoning behind `gui.ParameterTracker`'s once-per-parameter logging.
- **It refreshes on a `gui.GenericTimer`** rather than its own `timer`, so the create-or-lookup and figure-lifetime guarantees apply.
- **`Parameter` is `AbortSet`**, so re-assigning the same parameter does not tear down and rebuild the line.
- **`Parent` defaults to `gcf`**, which suits its intended use as a quick scratch plot rather than an embedded component.

## Usage

```matlab
obj = gui.components.MicrophonePlot(Parameter);
obj = gui.components.MicrophonePlot(Parameter, ax);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.GenericTimer Class Reference|gui.GenericTimer-Class-Reference]] — the timer underneath
- [[gui.ParameterTracker Class Reference|gui.ParameterTracker-Class-Reference]] — the general parameter-vs-time plot
- [[Behavior-GUI-Components]]
