# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `peripherals.NanoMotorControlGUI` Class Reference

The operator's window over `peripherals.NanoMotorControl` — jog, speed, a relative move, and a position readout: [obj/+peripherals/@NanoMotorControlGUI/NanoMotorControlGUI.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40NanoMotorControlGUI/NanoMotorControlGUI.m).

This page is the class card. For rig setup and the session-window entry point, read [[Video-and-Peripherals]]; for the protocol it drives, [[peripherals.NanoMotorControl|peripherals.NanoMotorControl-Class-Reference]].

> **Putting commutator controls inside a behavior GUI?** Use [[gui.components.NanoMotor|gui.components.NanoMotor-Class-Reference]] instead. It is this panel as a component, and it exists because of one difference: it opens no serial port until the operator presses **Connect**. This window connects from its constructor and rethrows, so a commutator that is switched off, unplugged, renumbered, or already being polled by another MATLAB takes the window with it — and a component built that way would take the whole behavior GUI.

## Table of contents

- [Class diagram](#class-diagram)
- [The panel](#the-panel)
- [Properties](#properties)
- [Menus](#menus)
- [Which way is CW?](#which-way-is-cw)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class NanoMotorControlGUI {
        +Parent
        +Port
        +AutoDetect
        +UpdatePeriod
        +DefaultSpeedRPM
        +DefaultMoveDeg
        +DefaultMoveUnits
        +Verbosity
        +AlwaysOnTop
        +SwapDirectionLabels
        +FigurePosition
        +FigureName
        +Motor
        +Figure
        +Grid
        -OwnsFigure
        -Busy
        -CleanupDone
        -JogActive
        -JogSign
        -SwapExplicit_
        -Tmr
        -connectMotor()
        -startTimer()
        -onTimerTick()
        -inferMotionStatus()
        -onJogDown(sign)
        -stopJog()
        -onMovePressed()
        -safeSend(fcn)
        -cleanup()
        -applyDirectionLabels()
        -resolveSwapDirectionLabels(opts)
        -adoptSwapFromDevice()
        -onSwapLabelsToggled()
        -rotationIcon(clockwise, sz, blendColor)$
    }

    class NanoMotor {
        +embeddable panel
    }

    class NanoMotorControl {
        +IsConnected
        +Verbosity
        +setRPM(rpm)
        +moveDeg(deg, rpm)
        +positionDeg()
        +moveQuery()
        +status()
        +stop()
    }

    class timer {
        +Period
        +ExecutionMode
    }

    NanoMotorControlGUI "1" o-- "0..1" NanoMotorControl : constructs and OWNS
    NanoMotorControlGUI "1" o-- "0..1" timer : owns, drives the readout
    NanoMotorControlGUI ..> NanoMotorControl : delete stops, disconnects
    NanoMotor ..> NanoMotorControlGUI : shares the SwapDirectionLabels preference

    note for NanoMotorControlGUI "Handle class. It POLLS — a timer at UpdatePeriod reads position and motion state, because the controller has no events to listen to. Connects from its constructor. Not a BehaviorGUI component and not a PopOut adopter."
```

`NanoMotorControlGUI` and `NanoMotorControl` are in the `peripherals` package; `NanoMotor` is `gui.components.NanoMotor`; `timer` is MATLAB's own.

## The panel

A six-row `uigridlayout`:

| Row | Controls |
|---|---|
| Status | A `uilamp` plus text — grey disconnected, yellow connecting/busy, green connected, blue moving, red error |
| Speed (RPM) | Numeric field, `[0 240]`, narrowed to the device's own `LIMRPM` at connect if it reports one |
| Jog | **CCW** and **CW**, click-to-toggle, each with a circular-arrow icon for the rotation it names (110 px row). Which label sits on which button is swappable — see [Which way is CW?](#which-way-is-cw) |
| **STOP** | Full width; halts a jog and any active move |
| Move | Amount, a `deg`/`rot` dropdown, and the **Move** button |
| Position (deg) | Commanded, open-loop, from `POSD?` |

Every control carries a tooltip naming what it does and, where it matters, which units it is in.

## Properties

All are constructor name–value arguments.

| Property | Default | Role |
|---|---|---|
| `Parent` | `[]` | A container to build into. Empty means the GUI creates and **owns** a `uifigure` |
| `Port` | `""` | Passed straight through to the controller |
| `AutoDetect` | `true` | Note this is the **opposite** of the controller's own default — a window opened with no port should find the device rather than fail |
| `UpdatePeriod` | `0.25` s | Readout timer period |
| `DefaultSpeedRPM` | `60` | Initial speed field value |
| `DefaultMoveDeg` | `90` | Initial move amount, always stated in degrees and converted if `DefaultMoveUnits` is `"rot"` |
| `DefaultMoveUnits` | `"deg"` | `"deg"` or `"rot"` |
| `Verbosity` | `"SILENT"` | The controller's verbosity; also settable from the menu while the window is open |
| `AlwaysOnTop` | `false` | Sets the hosting figure's `WindowStyle` |
| `SwapDirectionLabels` | none stated — see below | Exchange which jog button reads CW and which CCW. The constructor option deliberately has **no default**, so an unstated one falls back to the machine's remembered choice, then to the device. Assigning the property afterwards relabels the buttons at once |
| `FigurePosition` | `[100 100 420 320]` | Only used when the GUI owns the figure |
| `FigureName` | `"Nano Motor Control"` | Likewise |

`Motor` (the `peripherals.NanoMotorControl`), `Figure`, and `Grid` are `SetAccess = private`.

## Menus

A **NanoMotor** menu carries **Verbosity** (Silent / Info / Detailed, written through to `Motor.Verbosity`), **Window → Always on top**, and **Direction → Swap CW / CCW labels**. Each shows a check mark for the current state.

## Which way is CW?

Jog commands (`DIR`/`SPD`/`RPM`) act in **motor** direction, while `moveDeg` and `positionDeg` are output-shaft degrees the firmware already corrects with its gear `OutputDirSign`. On a drive that reverses, the jog buttons are therefore the half that reads backwards — the button marked CW turns the commutator counter-clockwise, and nothing else in the window is wrong.

The swap fixes that end rather than the wiring. It exchanges the two labels, their rotation icons, their tooltips, and the `Jogging CCW @ …` status line — **text only**. The buttons are `BtnJogNeg` and `BtnJogPos`, named for the motor direction each commands, and each keeps commanding it: a swap changes what the panel *says*, never what it sends, and `MOVE` and the position readout are untouched.

Where the setting comes from, most specific first (`resolveSwapDirectionLabels`, then `adoptSwapFromDevice`):

1. `SwapDirectionLabels=` stated at construction, or an assignment to the property afterwards.
2. The choice last made from the Direction menu, remembered **per machine** with `setpref` in the `epsych2_peripherals_NanoMotorControlGUI` group — a gearbox is a fact about the bench, not about one session.
3. Otherwise the controller's own `OutputDirSign`, read at `connect`: a negative sign swaps. This is a starting point rather than a choice, so it never outranks an operator's toggle.

[[gui.components.NanoMotor|gui.components.NanoMotor-Class-Reference]] reads and writes the same preference, so flipping the labels in either place settles it for the rig — the two must not disagree about one bench.

The circular-arrow icons are drawn by the static `rotationIcon` rather than shipped as image files, for the same reason as `gui.toolbarIcon`'s glyphs, but at 58 px for the jog row. Their soft edge is blended against the button they sit on, so they are redrawn whenever a button turns green for an active jog.

## Defaults that are decisions

- **The constructor connects, and a failed connect deletes everything before rethrowing.** `connectMotor` runs inside the constructor's `try`; on failure it sets the error status, runs the full `cleanup` — stopping the jog, killing the timer, disconnecting, deleting listeners — and rethrows. There is no half-built window holding an open serial port — and no window at all without a controller, which is why a behavior GUI embeds [[gui.components.NanoMotor|gui.components.NanoMotor-Class-Reference]] rather than this class.

- **Connecting also puts the controller into `USB` mode and enables the driver.** A panel whose buttons did nothing because the controller was still in `JOY` mode would be indistinguishable from a wiring fault.

- **The speed field's ceiling comes from the device when the device states one.** `connectMotor` reads `STATUS?` and narrows `Limits` to `LIMRPM`, clamping the current value down if it exceeded it. Otherwise the field's own `[0 240]` stands.

- **Jog is click-to-toggle, not press-and-hold.** Clicking **CW** starts continuous motion and turns the button green; clicking it again, clicking the other direction, or pressing **STOP** ends it. Press-and-hold would tie a motor that is physically turning to a mouse button whose release the figure may never see.

- **Changing the speed while jogging re-sends it immediately**, with the jog's own sign, so the field is a live control rather than a value read at the next start.

- **One transaction at a time: `Busy` gates both the timer and every button.** The controller's `send` is synchronous — write a line, block for the reply — so a timer tick landing inside a button's transaction would interleave two commands on one port and mismatch the replies. `safeSend` and `onTimerTick` both return immediately when `Busy` is set, which means a dropped readout tick, never a corrupted transaction.

- **`safeSend` turns a device error into the red lamp, not an exception.** A callback that throws in a `uifigure` prints a stack trace to the command window and leaves the panel looking fine; showing the truncated message on the status line is what tells the operator which command failed.

- **Motion state is inferred, not asked, while jogging.** `inferMotionStatus` reports the jog directly from `JogActive`/`JogSign` and only asks `MOVE?` when no jog is running — one fewer serial round trip on the path that runs four times a second.

- **`Move` stops first.** `onMovePressed` ends any jog and sends `STOP` before `MOVEDEG`, since a relative move issued on top of continuous motion is not a defined request. A speed of 0 means "the device's own default", so `moveDeg` is called without the rate argument rather than with zero.

- **Switching `deg`/`rot` converts the value rather than reinterpreting it.** 90 deg becomes 0.25 rot. The field's limits move with it — ±36000 deg, ±100 rot — and a value past the new ceiling is clamped rather than rejected.

- **Ownership decides teardown.** Given a `Parent`, the GUI attaches `ObjectBeingDestroyed` listeners to both the parent and its figure, and on cleanup deletes only the menu it added — the window belongs to the host. Owning its figure, it deletes the figure. Either way `cleanup` stops the motor and disconnects: closing the window is the operator's way of releasing the port.

- **It polls, and that is not a lapse.** The controller is a serial device with no events to listen to, so a readout has to ask. `UpdatePeriod` is the knob; `BusyMode` is effectively "drop" through the `Busy` gate.

- **This is not a [[gui.BehaviorGUI|gui.BehaviorGUI-Class-Reference]] component.** It takes no `RUNTIME`, adopts no [[gui.PopOut|gui.PopOut-Class-Reference]], and the only preference it keeps is the label swap — it is a standalone tool opened beside a session, which is why `Port` comes from the `ep_RunExpt_Commutator` preference group at the RunExpt launcher rather than from this class. The component form is [[gui.components.NanoMotor|gui.components.NanoMotor-Class-Reference]].

## Usage

```matlab
gui = peripherals.NanoMotorControlGUI(Port="COM6");
```

Embedded in an existing window, always on top, with the serial transcript on:

```matlab
f   = uifigure(Name="Rig 3");
gui = peripherals.NanoMotorControlGUI(Parent=f, Port="COM6", ...
        Verbosity="DETAILED", UpdatePeriod=0.5, DefaultMoveUnits="rot");
```

From the session window it is **Utilities → Peripherals... → Commutator GUI** (`Ctrl+G`), which reads the port from the `ep_RunExpt_Commutator` preference group (`COM6` until changed) and logs a failure rather than raising it.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[peripherals.NanoMotorControl Class Reference|peripherals.NanoMotorControl-Class-Reference]] — the serial protocol, the units, and the gearing
- [[gui.components.NanoMotor Class Reference|gui.components.NanoMotor-Class-Reference]] — the same controls as a behavior-GUI panel that connects only on demand
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — `LaunchCommutatorGUI`
- [[Video-and-Peripherals]] — rig setup, with a screenshot of this panel · [[Utilities]] · [[Running-a-Session]]
- Repo docs: [peripherals_NanoMotorControl.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_NanoMotorControl.md), [gui_NanoMotor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_NanoMotor.md)
