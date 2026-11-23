# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SessionClock` Class Reference

The compact status widget showing up to four live-updating time readouts, all of which stop with the session: [obj/+gui/+components/@SessionClock/SessionClock.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SessionClock/SessionClock.m).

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
        +PrefixH
        +ContextMenuH
        +PanelH
        +GridH
        +getComponentSpec()$
        +attachRuntime(RUNTIME)
        +start()
        +stop()
        +refresh()
        +setFontSize(points)
        +resetSessionDuration()
        +sessionStopped(when)
        +sessionResumed()
        +delete()
        -Timer_
        -Runtime_
        -SessionStartTime_
        -StopTime_
        -tick_()
    }

    class Runtime {
        +StartTime
        +EVENTS
        +NOTES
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

    SessionClock --> Runtime : attachRuntime, listens for NewTrial and ModeChange, notes a reset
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

Each row is **two labels**: the caption left-justified in a `fit` column and the time right-justified beside it, so the digits stay aligned as they change. `PrefixH` holds the captions and `LabelH` the times, both keyed by line.

The right-click menu also offers **Reset Session Duration to 0** (`resetSessionDuration`). Only that line moves — the time since the first and the last trial are facts about trials and keep their origins — and the reset is written to `RUNTIME.NOTES` through `epsych.SessionNotes.log`, since nothing else in the data file would show that the duration was not measured from the session start. On a stopped session the new origin is the stop instant, so the held line reads 0.

## Stopping with the session

**Every readout stops when the session does**: the three durations report how long the session ran rather than how long ago it was, and the computer-time line reads when it ended.

`attachRuntime` wires a `ModeChange` listener. The first terminal mode — `Stop`, `Idle` or `Error`, anything `hw.DeviceState.isIdle` is true for — holds all four lines at that instant (`sessionStopped`), and with nothing left to move the refresh timer stops. A stop broadcasts twice, `RunExpt`'s `Stop` when the operator presses it and `ep_TimerFcn_Stop`'s `Idle` once the timer winds up; the first is the stop instant and the second is ignored. `Pause` is neither: wall time passes during one, and the readouts keep counting. `Record` or `Preview` releases the hold (`sessionResumed`) and restarts the timer, which is what lets one clock survive a stop-and-rerun; the durations then continue from their existing origins. A `NewTrial` arriving while held is ignored rather than stamped at the stop instant.

A mode that is not an `hw.DeviceState` is ignored (logged at level 3) rather than failing the listener.

## Properties

| Property | Default | Role |
|---|---|---|
| `Show*` (four) | `true` | Which lines are shown. A programmatic change takes effect at `refresh()`; the menu toggles apply at once |
| `UpdatePeriod` | `1` | Display refresh interval, in seconds |
| `Format` | `'hms'` | `'hms'`, `'ms'`, `'s'`, or a custom `sprintf` pattern receiving total seconds |
| `FontPresets` | `[10 12 14 16 20 24 28 36]` | Sizes offered as one-click entries on the Font Size menu |
| `FontSize` | `12` | `Dependent`. Applies **and persists** on set; clamped to `[6 72]` |
| `IsStopped` | `false` | `Dependent`. True while the elapsed readouts are held at a stopped session's last instant |
| `PreferenceTag` | host figure's `Tag` | `SetAccess = private`. The `getpref`/`setpref` group |
| `LabelH`, `PrefixH` | | `SetAccess = private`. The right-justified time labels and the left-justified caption labels, each a struct keyed by line |
| `ContextMenuH`, `PanelH`, `GridH` | | `SetAccess = private`. The menu, panel, and two-column grid |

Constructor options: `PreferenceTag`, `UpdatePeriod`, `FontSize`, `FontColor` (`[0 0 0]`), and the four `Show*` flags. A saved visibility or font preference overrides the constructor's value.

## Methods

| Method | Role |
|---|---|
| `attachRuntime(RUNTIME)` | Wire the `NewTrial` and `ModeChange` listeners and take `StartTime`. Replaces any listeners already attached, and **releases a hold** left from an earlier session — attaching a runtime is what says this clock is timing a new one |
| `start()` / `stop()` | The host's request for ticks. `stop()` outranks the run mode: a clock stopped here does not start again because a session did. `start()` does not force a tick either — after a session stop the timer stays off until a run releases the hold |
| `refresh()` | Apply the current `Show*` properties and redraw now. The timer's tick does **not** do this (below) |
| `setFontSize(points)` | Same as assigning `FontSize`: clamp, apply, persist |
| `resetSessionDuration()` | Restart the Session Duration line from 0 now and note it in `RUNTIME.NOTES` (when a runtime is attached). The other lines keep their origins |
| `sessionStopped(when)` | Hold every readout, computer time included, at `when` (default now) and stop the refresh timer. Normally called by the `ModeChange` listener; a paradigm that ends a run some other way can call it. A second call while held is ignored |
| `sessionResumed()` | Release a hold and measure to the wall clock again |
| `delete()` | Delete the timer, both listeners, and the context menu |
| `getComponentSpec()` | Static. How `gui.BehaviorGUI.add` builds it: label *Session Clock*, category *Displays*, constructed from the container alone, then given the runtime and started; options `PreferenceTag`, `FontSize` |

## Defaults that are decisions

- **`PreferenceTag` defaults to the hosting figure's `Tag`**, which for a `gui.BehaviorGUI` subclass is that GUI's own `PreferenceTag` — so the remembered display is scoped **per behavior GUI** automatically, with nothing to configure.
- **The once-a-second tick rewrites only text, and only text that changed.** Which lines show, their row heights and the menu's check marks follow the `Show*` properties, and everything that changes those through the menu redraws in full itself. Re-applying them every tick cost more than the text did — eight visibility writes, a layout write and a menu search every second of every session, each one more for the window to repaint. The consequence: **a programmatic `Show*` change needs `refresh()`**; the tick will not pick it up.
- **Font size applies immediately**, since it is a direct manipulation an operator expects to see land.
- **A stopped session holds the computer time too.** With every line held, nothing on the widget can change, so the timer stops rather than repainting the same text into the night.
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
