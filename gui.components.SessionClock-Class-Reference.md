# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SessionClock` Class Reference

The compact status widget showing up to four live-updating time readouts: [obj/+gui/+components/@SessionClock/SessionClock.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SessionClock/SessionClock.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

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
        +PreferenceTag
        +LabelH
        +ContextMenuH
        +PanelH
        +GridH
        +attachRuntime(RUNTIME)
        +start()
        +stop()
        +refresh()
        +delete()
        -Timer_
        -NewTrialListener_
        -SessionStartTime_
        -FirstTrialTime_
        -LastTrialTime_
    }

    class Runtime {
        +StartTime
        +EVENTS
    }

    class BehaviorGUI {
        +register(comp, name)
    }

    SessionClock --> Runtime : attachRuntime, listens for NewTrial
    BehaviorGUI ..> SessionClock : registers one for teardown

    note for SessionClock "Handle class with its own timer. The four lines are one LINES_ constant — key, property, menu text, prefix — so adding a readout is one struct entry."
```

`SessionClock` and `BehaviorGUI` are in the `gui` package, `Runtime` in `epsych`.

## The four lines

| Line | Shows |
|---|---|
| `ShowTimeSinceLastTrial` | Time since the most recent trial began |
| `ShowTimeSinceFirstTrial` | Duration since the **first** trial began |
| `ShowSessionDuration` | Duration since `RUNTIME.StartTime` |
| `ShowClockTime` | The current wall-clock time |

All four default to visible. They are also toggled from the right-click menu, and the choice persists.

The first two differ in a way that matters on a rig: session duration includes the setup time before trial one, and *time since first trial* does not.

## Properties

| Property | Default | Role |
|---|---|---|
| `Show*` (four) | `true` | Which lines are shown. A change takes effect on the **next timer tick**, or immediately via `refresh()` |
| `UpdatePeriod` | `1` | Display refresh interval, in seconds |
| `Format` | `'hms'` | `'hms'`, `'ms'`, `'s'`, or a custom `sprintf` pattern receiving total seconds |
| `FontPresets` | `[10 12 14 16 20 24 28 36]` | Sizes offered as one-click entries on the Font Size menu |
| `FontSize` | `12` | `Dependent`. Applies **and persists** on set |
| `PreferenceTag` | host figure's `Tag` | `SetAccess = private`. The `getpref`/`setpref` group |
| `LabelH`, `ContextMenuH`, `PanelH`, `GridH` | | `SetAccess = private`. The graphics |

## Methods

| Method | Role |
|---|---|
| `attachRuntime(RUNTIME)` | Wire the `NewTrial` listener and take `StartTime` |
| `start()` / `stop()` | The refresh timer |
| `refresh()` | Apply a visibility change immediately rather than at the next tick |

## Defaults that are decisions

- **`PreferenceTag` defaults to the hosting figure's `Tag`**, which for a `gui.BehaviorGUI` subclass is that GUI's own `PreferenceTag` — so the remembered display is scoped **per behavior GUI** automatically, with nothing to configure.
- **Font size applies immediately; line visibility waits for the tick.** A font change is a direct manipulation an operator expects to see land; a visibility change is a layout change that the next redraw handles anyway.
- **Font size is clamped to `[6 72]`**, so no scripted or typed size can leave the clock unreadable.
- **The four lines are one `LINES_` constant** — key, property name, menu text, prefix — which is what makes the menu, the persistence, and the layout iterate one list instead of three.
- **Both the visibility and the font are settable two ways**, programmatically and from the menu, because the paradigm has an opinion about the default and the operator has one about *this* rig.

## Usage

```matlab
c = gui.components.SessionClock(parent);
c.attachRuntime(obj.RUNTIME);
c.start();
obj.register(c);

c.ShowClockTime = false;   % programmatic control
c.refresh();               % apply immediately
c.FontSize = 24;           % applies (and persists) at once
```

From a behavior GUI, build it and hand it to `register`, as the usage above does.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.ElapsedTrialTimer Class Reference|gui.components.ElapsedTrialTimer-Class-Reference]] — the single-readout counterpart
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] · [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]]
- [[Behavior-GUI-Components]]
