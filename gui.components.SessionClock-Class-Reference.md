# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SessionClock` Class Reference

The compact status widget showing up to four live-updating time readouts, which stop with the session: [obj/+gui/+components/@SessionClock/SessionClock.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SessionClock/SessionClock.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Table of contents

- [Class diagram](#class-diagram)
- [The four lines](#the-four-lines)
- [Stopping with the session](#stopping-with-the-session)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class SessionClock {
        +ShowTimeSinceLastTrial
        +ShowTimeSinceFirstTrial
        +ShowSessionDuration
        +ShowClockTime
        +UpdatePeriod
        +Format
        +FontPresets
        +FontSize
        +IsStopped
        +PreferenceTag
        +LabelH
        +ContextMenuH
        +PanelH
        +GridH
        +getComponentSpec()$
        +attachRuntime(RUNTIME)
        +start()
        +stop()
        +refresh()
        +setFontSize(points)
        +sessionStopped(when)
        +sessionResumed()
        +delete()
        -Timer_
        -NewTrialListener_
        -ModeListener_
        -SessionStartTime_
        -FirstTrialTime_
        -LastTrialTime_
        -StopTime_
    }

    class Runtime {
        +StartTime
        +EVENTS
    }

    class DeviceState {
        <<enumeration>>
        Record
        Preview
        Pause
        Stop
        Idle
        Error
    }

    class BehaviorGUI {
        +add(cls, parent)
        +register(comp, name)
    }

    SessionClock --> Runtime : attachRuntime, listens for NewTrial and ModeChange
    SessionClock ..> DeviceState : a terminal mode holds, Record or Preview releases
    BehaviorGUI ..> SessionClock : builds or registers one for teardown

    note for SessionClock "Handle class with its own timer. The four lines are one LINES_ constant — key, property, menu text, prefix — so adding a readout is one struct entry."
```

`SessionClock` and `BehaviorGUI` are in the `gui` package (`gui.components.SessionClock`), `Runtime` in `epsych`, `DeviceState` in `hw` (members abridged to the ones this class reacts to); the diagram drops the prefixes. `$` marks a static method, `-` a private member.

## The four lines

| Line | Shows |
|---|---|
| `ShowTimeSinceLastTrial` | `Last trial:` time since the most recent trial began |
| `ShowTimeSinceFirstTrial` | `Since first trial:` duration since the **first** trial began |
| `ShowSessionDuration` | `Session duration:` duration since `RUNTIME.StartTime` (or the moment `attachRuntime` ran, when that is unset) |
| `ShowClockTime` | `Time:` the current wall-clock time, `HH:mm:ss` |

All four default to visible. They are also toggled from the right-click menu, and the choice persists. Session duration includes the setup time before trial one; *time since first trial* does not. A line with nothing to measure yet reads `--`.

## Stopping with the session

The three elapsed readouts **stop when the session does**, so after a run the clock reports how long it ran rather than how long ago it was.

`attachRuntime` wires a `ModeChange` listener. The first terminal mode — `Stop`, `Idle` or `Error`, anything `hw.DeviceState.isIdle` is true for — holds all three durations at that instant (`sessionStopped`). A stop broadcasts twice, `RunExpt`'s `Stop` when the operator presses it and `ep_TimerFcn_Stop`'s `Idle` once the timer winds up; the first is the stop instant and the second is ignored. `Pause` is neither: wall time passes during one, and the readouts keep counting. `Record` or `Preview` releases the hold (`sessionResumed`), which is what lets one clock survive a stop-and-rerun; the durations then continue from their existing origins. A `NewTrial` arriving while held is ignored rather than stamped at the stop instant.

The computer-time line is **never held** — a frozen wall clock would simply be wrong. So after a stop the refresh timer keeps running only while that line is shown; with it hidden, nothing on the widget can change and the timer stops, and showing the line again starts it.

A mode that is not an `hw.DeviceState` is ignored (logged at level 3) rather than failing the listener.

## Properties

| Property | Default | Role |
|---|---|---|
| `Show*` (four) | `true` | Which lines are shown. A change takes effect at the **next timer tick**, or immediately via `refresh()` |
| `UpdatePeriod` | `1` | Display refresh interval, in seconds |
| `Format` | `'hms'` | `'hms'`, `'ms'`, `'s'`, or a custom `sprintf` pattern receiving total seconds |
| `FontPresets` | `[10 12 14 16 20 24 28 36]` | Sizes offered as one-click entries on the Font Size menu |
| `FontSize` | `12` | `Dependent`. Applies **and persists** on set; clamped to `[6 72]` |
| `IsStopped` | `false` | `Dependent`. True while the elapsed readouts are held at a stopped session's last instant |
| `PreferenceTag` | host figure's `Tag` | `SetAccess = private`. The `getpref`/`setpref` group |
| `LabelH`, `ContextMenuH`, `PanelH`, `GridH` | | `SetAccess = private`. The labels (a struct keyed by line), menu, panel, and grid |

Constructor options: `PreferenceTag`, `UpdatePeriod`, `FontSize`, `FontColor` (`[0 0 0]`), and the four `Show*` flags. A saved visibility or font preference overrides the constructor's value.

## Methods

| Method | Role |
|---|---|
| `attachRuntime(RUNTIME)` | Wire the `NewTrial` and `ModeChange` listeners and take `StartTime`. Replaces any listeners already attached, and **releases a hold** left from an earlier session — attaching a runtime is what says this clock is timing a new one |
| `start()` / `stop()` | The host's request for ticks. `stop()` outranks the run mode: a clock stopped here does not start again because a session did. `start()` does not force a tick either — after a session stop, the timer runs only while the computer-time line is shown |
| `refresh()` | Apply the current `Show*` properties and redraw now, rather than at the next tick |
| `setFontSize(points)` | Same as assigning `FontSize`: clamp, apply, persist |
| `sessionStopped(when)` | Hold every elapsed readout at `when` (default now). Normally called by the `ModeChange` listener; a paradigm that ends a run some other way can call it. A second call while held is ignored |
| `sessionResumed()` | Release a hold and measure to the wall clock again |
| `delete()` | Delete the timer, both listeners, and the context menu |
| `getComponentSpec()` | Static. How `gui.BehaviorGUI.add` builds it: label *Session Clock*, category *Displays*, constructed from the container alone, then given the runtime and started; options `PreferenceTag`, `FontSize` |

## Defaults that are decisions

- **`PreferenceTag` defaults to the hosting figure's `Tag`**, which for a `gui.BehaviorGUI` subclass is that GUI's own `PreferenceTag` — so the remembered display is scoped **per behavior GUI** automatically, with nothing to configure.
- **Font size applies immediately; line visibility waits for the tick.** A font change is a direct manipulation an operator expects to see land; a visibility change is a layout change that the next redraw handles anyway. Once a stopped session has idled the timer, a programmatic `Show*` change needs `refresh()`.
- **Font size is clamped to `[6 72]`**, so no scripted or typed size can leave the clock unreadable.
- **A mode change never starts a clock nobody started.** The timer runs only when the host has called `start()` *and* something on the widget can still change.
- **The four lines are one `LINES_` constant** — key, property name, menu text, prefix — which is what makes the menu, the persistence, and the layout iterate one list instead of three.
- **Both the visibility and the font are settable two ways**, programmatically and from the menu, because the paradigm has an opinion about the default and the operator has one about *this* rig.

## Usage

```matlab
% From a behavior GUI: built, attached, started, and registered in one call
obj.add('gui.components.SessionClock', panel, FontSize=16);

% By hand
c = gui.components.SessionClock(parent);
c.attachRuntime(obj.RUNTIME);
c.start();
obj.register(c);

c.ShowClockTime = false;   % programmatic control
c.refresh();               % apply immediately
c.FontSize = 24;           % applies (and persists) at once
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.ElapsedTrialTimer Class Reference|gui.components.ElapsedTrialTimer-Class-Reference]] — the single-readout counterpart
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] · [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]]
- [[Runtime-and-Events]] — `ModeChange` and the other runtime events
- [[Behavior-GUI-Components]]
