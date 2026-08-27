# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SessionGate` Class Reference

A "Begin Experiment" button that holds a session until the operator is at the rig: [obj/+gui/+components/@SessionGate/SessionGate.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SessionGate/SessionGate.m).

This page is the class card. For it in a GUI, see [[Behavior-GUI-Components]]; for the pattern in a paradigm of your own, [[Building-a-Behavior-GUI]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class SessionGate {
        +Released
        +ButtonH
        +RunningText
        +PreviewText
        +CompleteText
        +SessionGate(parent, options)
        +release()
        +wait(timeout) bool
        +attachRuntime(RUNTIME)
        +delete()
        -onModeChange_(ev)
        -retire_(text)
    }

    class BehaviorGUI {
        +add(cls, parent, options)
        +waitForSessionGate(timeout) bool
    }

    class EventHub {
        +ModeChange
    }

    class DeviceState {
        <<enumeration>>
        Record
        Preview
        Idle
    }

    BehaviorGUI ..> SessionGate : add builds and registers one
    SessionGate --> EventHub : ModeChange listener, from attachRuntime
    EventHub ..> DeviceState : NewMode

    note for SessionGate "Handle class. Fires GateOpened once. The button is never removed — releasing RETIRES it into a status line."
```

`SessionGate` and `BehaviorGUI` are in the `gui` package, `EventHub` in `epsych`, `DeviceState` in `hw`; the diagram drops the prefixes.

## Properties

| Property | Default | Role |
|---|---|---|
| `Released` | `false` | `SetAccess = private`. Whether the gate has opened — by a press, by `release`, or by a run mode arriving that says trials are already going |
| `ButtonH` | | `SetAccess = private`. The `uibutton`, for a caller that wants to restyle it |
| `RunningText` | `'Experiment Running'` | Retired label after a **Record** run starts |
| `PreviewText` | `'Preview Running'` | Retired label after a **Preview** run starts |
| `CompleteText` | `'Session Complete'` | Retired label once a run has finished |

Constructor options: `Text` (`'Begin Experiment'`), the three retired labels above, `Tooltip`, `FontSize` (`14`), `FontWeight` (`'bold'`), `BackgroundColor` (`[0.45 0.75 0.45]`).

## Methods

| Method | Role |
|---|---|
| `release()` | Open the gate. This is the button's own callback; calling it by hand starts a run without a click. Releasing an already-open gate does nothing |
| `wait(timeout)` | Block until the gate opens; returns whether it did. `timeout` defaults to `Inf`. Closing the window is the operator calling the run off, and returns `false` |
| `attachRuntime(RUNTIME)` | Wire a `ModeChange` listener so a run started without a press still retires the button. Replaces any previous listener |

## Events

| Event | Fires |
|---|---|
| `GateOpened` | Once, when the gate opens — however many times `release` is called. A host arming a rig off it cannot arm twice |

## Defaults that are decisions

- **The button and the wait are two halves in two places.** `add('gui.components.SessionGate', …)` belongs in `build`, `waitForSessionGate` in the subclass **constructor**. `build` runs from inside the base constructor, before the figure is shown, so blocking there would hold the session at a window nobody can click.
- **Blocking works because of the timer.** `epsych.RunExpt` builds the behavior GUI from the PsychTimer's `StartFcn`; `start()` does not return until that callback does, and a MATLAB timer will not fire its `TimerFcn` during another of its own callbacks. Blocking in the constructor therefore holds the entire trial loop, without the runtime needing to know a gate exists.
- **The wait `pause`s rather than spins.** Everything else in the window keeps working while it holds — for the syringe-pump paradigm this was extracted from, priming the line through [[gui.components.SyringePump Class Reference|gui.components.SyringePump-Class-Reference]]'s manual controls is most of what the operator does during the hold.
- **Releasing retires the button instead of removing it.** Removing it would reflow the layout mid-session; merely greying it would leave the operator unable to tell a Record run from a Preview or a finished one. Reusing the space it already occupies as a status line answers all three.
- **Preview is tested alongside Record everywhere.** It is a distinct `hw.DeviceState` — `RunExpt.PsychTimerStart` picks it from `RUNTIME.isTest` — and is not `isIdle`. Matching only `Record` leaves the button live and inert through every preview run, and an operator who cannot see that a run is a preview will believe data is being saved.
- **An idle mode arriving before anything ran leaves the gate armed.** That is a session waiting to be released, not one that finished; `CompleteText` is written only once something actually ran.
- **Never in a review.** `epsych.ReviewSession` has no session to hold, and blocking would hang it inside `feval` with a half-built window and no reachable button. `gui.BehaviorGUI.waitForSessionGate` returns immediately in `ReviewMode`; a caller driving this class directly must make the same check.

## Usage

In a `gui.BehaviorGUI` subclass — the button in `build`, the hold in the constructor:

```matlab
function obj = MyGUI(RUNTIME, options)
    arguments
        RUNTIME (1,1)
        options.WaitForBegin (1,1) logical = true
    end
    obj@gui.BehaviorGUI(RUNTIME, Name='My Task');
    if options.WaitForBegin
        obj.waitForSessionGate();       % <- the hold
    end
    if nargout == 0, clear obj; end
end

function build(obj, fig)
    g = uigridlayout(fig, [2 1]);
    obj.add('gui.components.SessionGate', g);              % <- the button
end
```

`waitForSessionGate` returns `true` immediately when the GUI has no gate, so a paradigm can drop the button without touching its constructor.

Standalone, in any container:

```matlab
gate = gui.components.SessionGate(panel, Text='Start When Ready');
gate.attachRuntime(RUNTIME);
if ~gate.wait(300), return; end         % five minutes, then give up
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] · [[gui.components.ModeIndicator Class Reference|gui.components.ModeIndicator-Class-Reference]] · [[gui.components.SyringePump Class Reference|gui.components.SyringePump-Class-Reference]]
- [[Behavior-GUI-Components]] · [[Building-a-Behavior-GUI]]
- Worked example: [examples/syringepump/PumpBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/syringepump/PumpBehaviorGUI.m)
- Repo doc: [gui_SessionGate.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionGate.md)
