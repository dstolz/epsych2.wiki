# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.ElapsedTrialTimer` Class Reference

A counter tracking elapsed time since the last completed trial, with an optional label: [obj/+gui/+components/@ElapsedTrialTimer/ElapsedTrialTimer.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40ElapsedTrialTimer/ElapsedTrialTimer.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class ElapsedTrialTimer {
        +UpdatePeriod
        +Format
        +Prefix
        +Label
        +ElapsedTime
        +attachRuntime(RUNTIME)
        +reset()
        +applyStyle(options)
        +start()
        +stop()
        +delete()
        -LastTrialTime_
        -Timer_
        -Listener_
        -HasLabel_
    }

    class EventHub {
        +NewData
    }

    class BehaviorGUI {
        +register(comp, name)
    }

    EventHub <.. ElapsedTrialTimer : listens for NewData, resets on each
    BehaviorGUI ..> ElapsedTrialTimer : registers one for teardown

    note for ElapsedTrialTimer "Handle class. Usable with NO parent at all — HasLabel_ false, no graphics, just ElapsedTime for a paradigm to read."
```

`ElapsedTrialTimer` and `BehaviorGUI` are in the `gui` package, `EventHub` in `epsych`.

## Properties

| Property | Default | Role |
|---|---|---|
| `UpdatePeriod` | `0.5` | Timer refresh interval, in seconds |
| `Format` | `'hms'` | `'hms'` → `HH:MM:SS`, `'ms'` → `MM:SS`, `'s'` → `SS.f`, or a custom `sprintf` pattern receiving one double (total seconds) |
| `Prefix` | `'Last trial: '` | Text prepended to the formatted time |
| `Label` | | `SetAccess = private`. The `uilabel` handle; **empty when no parent was given** |
| `ElapsedTime` | `duration(0,0,0)` | `SetAccess = private`. Time since the last trial completion, as a `duration` |

## Methods

| Method | Role |
|---|---|
| `attachRuntime(RUNTIME)` | Wire the listener to `RUNTIME.EVENTS` `NewData` events |
| `reset()` | Reset the clock to the current instant |
| `applyStyle(FontSize=, FontColor=, FontWeight=)` | Push styling to the label after construction |
| `start()` / `stop()` | The refresh timer |

## Defaults that are decisions

- **The parent is optional, and the component is useful without one.** With no parent it creates no graphics and simply exposes `ElapsedTime` — so a paradigm that needs "how long since the last trial" for a contingency reads it without putting anything on screen.
- **It resets on `NewData`, not `NewTrial`.** The question it answers is time since a trial *completed*, which is the interval an operator watching for a stalled subject cares about.
- **`LastTrialTime_` starts as `NaT`**, so "never" is distinguishable from "just now" before the first trial.
- **The display refresh is a timer, separate from the event.** The event sets the origin; the timer only redraws, so the readout advances between trials rather than freezing until the next one.

## Usage

```matlab
t = gui.components.ElapsedTrialTimer;                        % standalone, no GUI label
t = gui.components.ElapsedTrialTimer(fig);                   % with a label in a figure
t = gui.components.ElapsedTrialTimer(fig, FontSize=14, Prefix='ITI: ');
t.attachRuntime(RUNTIME);
t.start;

elapsed = t.ElapsedTime;                          % query programmatically
```

From a behavior GUI, build it and hand it to `register`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.SessionClock Class Reference|gui.components.SessionClock-Class-Reference]] — the four-line counterpart
- [[gui.components.ModeIndicator Class Reference|gui.components.ModeIndicator-Class-Reference]] · [[gui.GenericTimer Class Reference|gui.GenericTimer-Class-Reference]]
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]]
- [[Behavior-GUI-Components]]
