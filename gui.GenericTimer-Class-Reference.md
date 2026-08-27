# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.GenericTimer` Class Reference

A thin wrapper around MATLAB timers for GUI refresh loops, tied to a figure's lifetime: [obj/+gui/GenericTimer.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/GenericTimer.m).

This page is the class card. It is infrastructure rather than a widget — several components on [[Behavior-GUI-Components]] use it internally.

## Class diagram

```mermaid
classDiagram
    direction LR

    class GenericTimer {
        +Period
        +StartFcn
        +TimerFcn
        +ErrorFcn
        +StopFcn
        +Timer
        +HFig
        +Name
        +GenericTimer(hFig, timerName)
        +start()
        +stop()
        +delete()
    }

    class Parameter_Monitor
    class MicrophonePlot

    Parameter_Monitor ..> GenericTimer : polls through one
    MicrophonePlot ..> GenericTimer

    note for GenericTimer "Handle class. Creation is really creation-OR-LOOKUP by name: a second construction with the same figure and name adopts the existing timer instead of starting a rival one."
```

All classes shown are in the `gui` package; the diagram drops the prefix.

## Properties

| Property | Default | Role |
|---|---|---|
| `Period` | `0.5` | Refresh interval, in seconds |
| `StartFcn`, `TimerFcn`, `ErrorFcn`, `StopFcn` | | The four callbacks |
| `Timer` | | The underlying MATLAB `timer` |
| `HFig` | | `SetAccess = private`. The figure the timer's life is tied to |
| `Name` | | `SetAccess = private`. The timer's name, which is also its lookup key |

## Methods

| Method | Role |
|---|---|
| `GenericTimer(hFig, timerName)` | Create **or look up** the named timer for this figure |
| `start()` / `stop()` | Lifecycle |
| `delete()` | Stops and disposes the timer |

## Defaults that are decisions

- **Create-or-lookup by name.** A GUI rebuilt, or a component constructed twice, would otherwise leave a second timer running against a dead figure — the classic way a MATLAB GUI ends up firing callbacks nobody can find.
- **The timer is tied to a figure**, not to the component, so closing the window is sufficient to stop it even if a component forgot to.
- **`Period` is validated positive and finite** at assignment, because a zero or `Inf` period is a hang rather than an error.

Components that own a poller (`gui.components.Parameter_Monitor`, `gui.components.MicrophonePlot`) build on this rather than calling `timer` directly, which is why registering them with a behavior GUI is enough to guarantee they stop.

## Usage

```matlab
t = gui.GenericTimer(hFig, 'myRefresh');
t.Period   = 0.25;
t.TimerFcn = @(~,~) obj.refresh();
t.start();
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]] · [[gui.components.MicrophonePlot Class Reference|gui.components.MicrophonePlot-Class-Reference]]
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the teardown registry that stops them
- [[GUI-Framework-Internals]]
