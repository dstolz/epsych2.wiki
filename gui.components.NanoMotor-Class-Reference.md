# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.NanoMotor` Class Reference

The operator panel for the Arduino Nano DM320T stepper controller — the motorized commutator — built to sit inside a behavior GUI: [obj/+gui/+components/@NanoMotor/NanoMotor.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40NanoMotor/NanoMotor.m).

This page is the class card. For the driver and its firmware, read [[peripherals.NanoMotorControl|peripherals.NanoMotorControl-Class-Reference]]; for rig setup, [[Video-and-Peripherals]]; for the long-form rationale, the repo doc linked at the bottom.

> 🚧 **Under development**, like the `peripherals.NanoMotorControl` driver it wraps. It is exercised headlessly with no controller attached; the connected paths have not been run against a board from this component.

## Table of contents

- [Class diagram](#class-diagram)
- [The panel](#the-panel)
- [What it is built over](#what-it-is-built-over)
- [Properties](#properties)
- [Methods](#methods)
- [Sections](#sections)
- [Which way is CW?](#which-way-is-cw)
- [The readout](#the-readout)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class PopOut {
        <<abstract>>
        +popOut()
        #createPopOut_(container)*
        #popOutHostContainer_()
    }

    class NanoMotor {
        +SpeedRPM
        +MoveAmount
        +MoveUnits
        +Verbosity
        +SwapDirectionLabels
        +Sections
        +Port
        +Motor
        +Parent
        +UpdatePeriod
        +PositionDeg
        +Status
        +Timer
        +ContextMenu
        +IsConnected
        +IsJogging
        +IsButtonOnly
        +SECTIONS
        +getComponentSpec()$
        +connect()
        +disconnect()
        +detectPort()
        +refreshPorts()
        +jog(direction)
        +stopJog()
        +stopMotion()
        +move()
        +zeroPosition()
        +show(names)
        +hide(names)
        +isSectionVisible(name)
        +refresh()
        +startPolling()
        +stopPolling()
    }

    class NanoMotorControl {
        +Port
        +IsConnected
        +OutputDirSign
        +connect()
        +setRPM(rpm)
        +moveDeg(deg, rpm)
        +stop()
        +zero()
        +positionDeg()
        +moveQuery()
        +findControllerPort()
    }

    class Runtime {
        +ReviewMode
        +NOTES
    }

    PopOut <|-- NanoMotor
    NanoMotor --> NanoMotorControl : drives the one handed in, or one it constructs
    NanoMotor --> Runtime : records actions in NOTES, honours ReviewMode

    note for NanoMotor "Handle class. Constructing it opens NO serial port: the link opens only on connect(). A panel deletes the controller on teardown only when it created it."
```

`PopOut` and `NanoMotor` are in the `gui` package (`gui.components.NanoMotor`), `NanoMotorControl` in `peripherals`, `Runtime` in `epsych`; the diagram drops the prefixes. `$` marks a static method, `#` a protected one.

## The panel

![gui.components.NanoMotor](images/components/NanoMotor.png)

*The panel as it always opens: no port selected, not connected, and every motion control dead until **Connect** opens the link.*

It is `peripherals.NanoMotorControlGUI`'s job in a component's shape, and differs from that window in three ways:

- **It never opens the serial port on its own.** The constructor makes the driver object and stops there — a `peripherals.NanoMotorControl` costs no port until something calls `connect()` on it. The old window connected from its constructor and rethrew, so a commutator that was switched off, unplugged, renumbered, or already being polled by another MATLAB took the window with it; a component that behaved that way would take the whole behavior GUI. A failed connect is reported on the panel's own status line and logged, never thrown out of a button callback.
- **One column of short rows, no label column.** Units live inside the fields (`60 RPM`), the buttons say what they do, and the port row doubles as the connection control, so the panel is about 150 px tall against the old window's 320.
- **It is a [[gui.PopOut|gui.PopOut-Class-Reference]].** The same panel opens in a window of its own (320 × 230, titled *Motor Control*) from the right-click menu, from `gui.BehaviorGUI.addPopOutButton`, or from the component toolbar — and with `ButtonOnly=true` the instance *is* just that button.

The status lamp is grey when disconnected, yellow while connecting or probing, green when connected, blue while moving, and red on an error.

## What it is built over

`gui.components.NanoMotor(source, container, Name=Value)`:

| `source` | The panel drives |
|---|---|
| a `peripherals.NanoMotorControl` | that controller, borrowed |
| an `epsych.Runtime` (what `gui.BehaviorGUI.add` passes) | a disconnected controller it constructs itself |
| `[]` | the same, so the panel opens with no session at all |

A runtime is kept for two things, neither of them hardware: every operator action is written to `RUNTIME.NOTES` through `epsych.SessionNotes.log`, and a runtime in `ReviewMode` stands the whole panel down — the status reads *Review (hardware offline)*, every control is disabled, and every method that would touch the hardware logs and returns.

`container` defaults to a new `uifigure` named *Motor Control*.

## Properties

| Property | Attributes | Default | Role |
|---|---|---|---|
| `SpeedRPM` | | `60` | Jog speed in **motor** RPM, and the speed a move is sent at. `0` means the controller's own speed for a move; a jog at `0` is sent at 1 RPM. The field is limited to `[0 LimitRPM]`, where the ceiling (240 until told otherwise) is read from the controller on connect and `SpeedRPM` clamped to it |
| `MoveAmount` | | `90` | Move magnitude in `MoveUnits`; signed, negative moves the other way. Limited to ±36000 deg / ±100 rot |
| `MoveUnits` | | `'deg'` | Output-shaft `'deg'`, or whole revolutions `'rot'`. Changing it **converts** `MoveAmount` — 90 deg becomes 0.25 rot — so the move stays the same size |
| `Verbosity` | | `'SILENT'` | The driver's print level: `'SILENT'`, `'INFO'`, or `'DETAILED'` (the full serial transcript) |
| `SwapDirectionLabels` | | see [below](#which-way-is-cw) | Exchange what the two jog buttons *say*, never what they send |
| `Sections` | | all | The parts of the panel shown — see [Sections](#sections) |
| `Port` | `Dependent` | driver's, else remembered | The serial port selected in the panel. Setting it selects; nothing is opened until `connect` |
| `IsConnected` | `Dependent` | | True while the serial link is open |
| `IsJogging` | `Dependent` | | True while a jog this panel started is running |
| `IsButtonOnly` | `Dependent` | | True when this instance is just the button |
| `Motor` | `SetAccess = private` | | The `peripherals.NanoMotorControl` being driven |
| `Parent` | `SetAccess = private` | | The container supplied at construction |
| `UpdatePeriod` | `SetAccess = private` | `0.5` | Readout period, seconds |
| `PositionDeg` | `SetAccess = private` | `NaN` | Output-shaft degrees as of the last poll |
| `Status` | `SetAccess = private` | | Status text as of the last poll |
| `Timer` | `SetAccess = private` | | The readout timer |
| `ContextMenu` | `SetAccess = private` | | The right-click menu; a host GUI may append items |
| `SECTIONS` | `Constant` | | `["Link" "Detect" "Status" "Position" "Zero" "Speed" "Jog" "Stop" "Move"]`, in layout order |

Constructor-only options: `ButtonOnly` (`false`), `Text` (the button's label, `'Motor'`), `UpdatePeriod`, `FontSize` (`12`), and `PreferenceTag` (default: the hosting figure's `Tag`, else its `Name`). `Port`, `SpeedRPM`, `MoveAmount`, `MoveUnits`, `Verbosity`, `SwapDirectionLabels` and `Sections` carry **no `arguments` defaults**, so an option the caller did not name is absent and the operator's remembered value fills it — see [Defaults that are decisions](#defaults-that-are-decisions).

## Methods

| Method | Sends | Notes |
|---|---|---|
| `connect()` | open the port, `MODE USB`, `EN 1` | The only thing in the class that opens the port. Already connected on the selected port: no-op; on another: disconnects first. No port selected: runs `detectPort` instead |
| `disconnect()` | `STOP`, close | Every setting stays in the panel for the next connect |
| `port = detectPort()` | probes every serial port | Selects the first port a controller greets from and connects; returns `''` when none answered. Slow by construction — opening a port resets the Nano, so each candidate is left to boot (2 s by default) before it is read |
| `refreshPorts()` | — | Re-read the port list into the dropdown. The selected port and the one in use are kept in the list even when the machine no longer reports them as available |
| `jog(direction)` | `RPM ±SpeedRPM` | `-1`/`'ccw'` or `+1`/`'cw'` — the **motor** direction. Calling it for the direction already running stops the jog, which is what clicking the lit button does. Any other string throws `gui:components:NanoMotor:BadDirection` |
| `stopJog()` | `RPM 0` | No-op when no jog is running |
| `stopMotion()` | `STOP` | Ends a jog and cancels any move — sent even when the panel believes nothing is running, since this is the button an operator reaches for |
| `move()` | `STOP`, then `MOVEDEG` | `MoveAmount` in `MoveUnits`, at `SpeedRPM`. A running jog is stopped first |
| `zeroPosition()` | `STOP`, then `ZERO` | Makes the current position the zero reference |
| `show(names)` / `hide(names)` | — | Add or remove sections; accepts names and aliases |
| `tf = isSectionVisible(name)` | — | For an alias, true only when every member is shown |
| `refresh()` | `POSD?` | Read the position now, outside the timer |
| `startPolling()` / `stopPolling()` | — | Resume or pause the readout |
| `getComponentSpec()` | — | Static. How `gui.BehaviorGUI.add` builds it: label *Motor Control*, category *Add-ons*, built from the runtime and the parent. It declares **no default key chord** — these controls turn a motor, and a keystroke is the wrong way to start one |

Protected, from `gui.PopOut`: `createPopOut_` builds a second panel over the **same** controller — borrowed, so closing the pop-out leaves the link open — and hands it the host's session separately, so a pop-out's actions are still recorded and a review still stands it down. `popOutHostContainer_` returns `Parent`.

Every motion command needs an open link: without one it sets *Not connected* and returns. Every command goes out behind a busy flag, and one issued while another is in flight is **skipped**, not queued — the driver reads one reply per command, and two readers consume each other's replies, which surfaces as `NanoMotorControl:Timeout` on both.

A running jog follows the speed field — the one setting that acts immediately. Everything else is written only when its button is pressed.

With a session behind it, `connect`, `disconnect`, each jog (direction and speed), `stopJog`, `STOP`, each move, and a zero are written to `RUNTIME.NOTES`, so a commutator turned mid-session is in every subject's data file. The polled position is not.

## Sections

| Row | Sections | Holds |
|---|---|---|
| Link | `Link`, `Detect` | Port dropdown, **Detect**, **Connect**/**Disconnect** |
| Status | `Status` | Lamp and one line of state |
| Position | `Position`, `Zero` | Output-shaft degrees, **Zero** |
| Jog | `Speed`, `Jog`, `Stop` | Speed in RPM, **CCW**, **CW**, **STOP** |
| Move | `Move` | Amount, `deg`/`rot`, **Move** |

Group aliases — `Connection` (`Link`, `Detect`), `Readout` (`Status`, `Position`, `Zero`), `Motion` (`Speed`, `Jog`, `Stop`, `Move`), plus `All` and `None` — are expanded on assignment, so `Sections` always reads back as individual names in layout order. A name that is not a section is logged and skipped, so a typo in a build method cannot stop the GUI opening. A row whose sections are all hidden collapses to zero height; every row is built whatever `Sections` says, so toggling one costs no teardown and **a hidden control keeps its value and bindings**.

Everything the panel does stays reachable from the right-click menu when its row is hidden: **Show** (a checkbox per section, *Show All*, *Reset to Default*), **Port** (the port list and Connect/Disconnect), **Driver Messages**, **Refresh Port List**, **Detect Controller...**, **Zero Position**, **Swap CW / CCW Labels**, and the pop-out items.

## Which way is CW?

A jog commands the **motor**, while the position readout and a move are output-shaft quantities the firmware has already corrected with its gear `OutputDirSign`. On a drive that reverses, the jog buttons are the half that reads backwards — the button marked CW turns the commutator counter-clockwise — and nothing else in the panel is wrong.

`SwapDirectionLabels`, and **Swap CW / CCW Labels** in the menu, exchange the buttons' text and tooltips only. Each keeps commanding the motor direction it always did; their `Tag`s (`NanoMotorJogNeg`, `NanoMotorJogPos`) name that direction, and so does `jog(±1)`.

Where the setting comes from, most specific first:

1. `SwapDirectionLabels` stated at construction, or assigned afterwards.
2. The choice last made from the menu, remembered **machine-wide** in `peripherals.NanoMotorControlGUI`'s preference group (`epsych2_peripherals_NanoMotorControlGUI`, key `SwapDirectionLabels`) rather than this panel's per-tag one — a gearbox is a fact about the bench, and the two windows must not disagree about the same rig.
3. Otherwise the controller's own `OutputDirSign`, read by `connect()`. That is a starting point, not a choice, so a later toggle still outranks it.

## The readout

The position comes from `POSD?` on the panel's own `fixedSpacing` timer, every `UpdatePeriod` seconds, and **only while the link is open, the session is not a review, and a `Status` or `Position` section is shown** — a disconnected panel costs the controller no serial traffic. `MOVE?` is asked only while a move the panel sent is believed to be running; a jog is something the panel started itself and needs no query.

Two failure modes are told apart. `NanoMotorControl:DeviceBusy` is the firmware protecting its step timing, and reads as *Moving (controller busy)*, not as an error. Anything else counts: after **three consecutive failures** the readout stops and says *Readout stopped (no reply)*, because each failure costs a serial timeout (2 s by default) and a controller that has gone away would otherwise stall the GUI once per period. The same message is logged once, not once per tick. Reconnecting resumes the readout.

## Defaults that are decisions

- **Nothing is connected at construction, ever** — not for a handed-in controller either. One handed in already open is shown and polled, but connecting is the operator's business or a paradigm's explicit `connect()`.
- **A panel deletes the controller only when it created it.** One handed in — by a session, or by the panel a pop-out came from — outlives the window, which is what lets a pop-out and its host drive one link. Two `add` calls therefore make **two** drivers, and only the first to connect gets the port; a GUI that wants a panel and a button over one controller hands the second the first's `Motor` (below).
- **Operator changes persist by `PreferenceTag`; programmatic ones do not.** The speed, move amount and units, driver messages, and the section layout are remembered (group `epsych2_gui_NanoMotor`) only when changed from the panel or its menu — a value a paradigm assigned is the paradigm's to reassert. The port follows the same rule: it is remembered when the operator picks it from the dropdown or the Port menu, or when pressing **Detect** (or **Connect** with no port chosen) finds one — not when a paradigm assigns `Port` or calls `detectPort` itself. Resolution at construction is: what the caller stated, else what the operator left behind, else the built-in default; a remembered value that no longer validates falls back to the default.
- **`Sections` given to the constructor is the *default* layout.** A selection the operator made from the menu in an earlier session wins, and *Reset to Default* returns to the constructor's layout and forgets the operator's.
- **A remembered speed above this controller's ceiling is seeded through the field's limits** rather than assigned straight, since `uieditfield` refuses an out-of-range value outright and would abort the build.
- **The `ButtonOnly` form has no panel, timer, or readout of its own.** Its button opens the ordinary pop-out, so the window remembers its position, can be pinned on top, raises rather than duplicating, and closes with the GUI; deleting the button deletes the instance.

## Usage

```matlab
% Inside a gui.BehaviorGUI build method
obj.add('gui.components.NanoMotor', panelRig);

% Just a button; the panel lives in the window it opens
obj.add('gui.components.NanoMotor', toolRow, ButtonOnly=true);

% Only the link and the jog controls, on a known port
obj.add('gui.components.NanoMotor', panelRig, ...
    Port='COM6', Sections=["Link","Status","Speed","Jog","Stop"]);

% A panel and a button over ONE controller
p = obj.add('gui.components.NanoMotor', panelRig);
obj.register(gui.components.NanoMotor(p.Motor, toolRow, ButtonOnly=true));

% Standalone, no session
f = uifigure('Name','Commutator');
m = gui.components.NanoMotor([], f);
m.hide("Detect")          % the port is known; never probe
m.connect();
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[peripherals.NanoMotorControl Class Reference|peripherals.NanoMotorControl-Class-Reference]] — the driver, its serial protocol, and the firmware
- [[peripherals.NanoMotorControlGUI Class Reference|peripherals.NanoMotorControlGUI-Class-Reference]] — the standalone window this panel is the component form of
- [[gui.components.SyringePump Class Reference|gui.components.SyringePump-Class-Reference]] — the same shape for the reward pump
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.ComponentToolbar Class Reference|gui.components.ComponentToolbar-Class-Reference]] · [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]]
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] · [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]]
- [[Video-and-Peripherals]] · [[Behavior-GUI-Components]]
- Repo docs: [gui_NanoMotor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_NanoMotor.md), [peripherals_NanoMotorControl.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_NanoMotorControl.md)
