# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.DeviceState` Class Reference

The enumeration that types every backend's `mode` property — what a piece of hardware is doing right now: [obj/+hw/DeviceState.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/DeviceState.m).

This page is the class card. For how a session drives modes, read [[Trial-Lifecycle]] and [[Running-a-Session]].

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class DeviceState {
        <<enumeration>>
        Idle = 0
        Standby = 1
        Preview = 2
        Record = 3
        Stop = 4
        Pause = 5
        Error = -1
        +asString()
        +isIdle()
    }

    class Interface {
        <<abstract>>
        +mode
    }

    Interface ..> DeviceState : mode is typed by

    note for DeviceState "Derives from int8, so a state compares and orders as a number: `mode > hw.DeviceState.Idle` is the shipped test for 'the device should be running'."
```

## Members

| Member | Value | Meaning |
|---|---|---|
| `Idle` | `0` | Connected and doing nothing. The resting state |
| `Standby` | `1` | Armed — circuit loaded and running, but the session has not started |
| `Preview` | `2` | Acquiring or displaying without writing data to disk |
| `Record` | `3` | Acquiring and recording |
| `Stop` | `4` | Deliberately halted |
| `Pause` | `5` | Suspended, to be resumed |
| `Error` | `-1` | The device reported a fault |

## Why it derives from `int8`

`classdef DeviceState < int8` makes a state both a name and a number, and both readings are used:

- **Ordering is the running test.** `if mode > hw.DeviceState.Idle` is how `hw.TDT_RPcox` decides between `HW.run` and `HW.halt`, and how `close_interface` decides whether it has anything to stop. `Idle` and `Error` sit at or below zero for exactly this reason.
- **The number is the wire value.** `hw.TDT_Synapse` writes `obj.HW.setMode(double(mode))` and reads `hw.DeviceState(obj.HW.getMode())` straight back; `hw.Teensy` sends `MODE %d` with `int8(m)`. Renumbering a member would change a protocol on the wire, not only in MATLAB.

Backends whose device has no session concept of its own — `hw.NE1000`, `hw.Software`, `hw.Replay` — keep `mode` host-side and give it whatever meaning their hardware allows. The pump, for instance, stops when the session leaves `Record` or `Preview`.

## Methods

| Method | Returns |
|---|---|
| `asString()` | The enumeration name as a `string` scalar |
| `isIdle()` | True for `Idle`, `Stop`, or `Error` — the three terminal or inactive states |

`isIdle` groups `Error` with the inactive states on purpose: a faulted device is not doing anything either, and teardown paths need one test rather than three.

## How `mode` is declared

Every concrete backend declares `mode` as `SetObservable` and `AbortSet`, which the abstract base requires:

```matlab
properties (SetObservable, AbortSet)
    mode
end
```

- **`SetObservable`** is what lets GUIs listen for a state change instead of polling. `gui.components.Parameter_Control` greys itself out on an interface mode of `Idle`, which is how `epsych.ReviewSession` disables the controls without a review-specific code path.
- **`AbortSet`** suppresses the notification when the state did not actually change. It is also why several backends transition `Standby → Idle` only *after* `build` returns: a control constructed at `Idle` would never see a transition that had already happened.

Most backends back `mode` with a `get`/`set` pair over a private `ModeState_` cache, so a read while offline reports the last known state rather than throwing, and a read while connected asks the device.

## Usage

```matlab
I.mode = hw.DeviceState.Record;      % writes through to the device
disp(char(I.mode))                   % 'Record'
disp(I.mode.asString())              % "Record"

if I.mode.isIdle()
    vprintf(1, '%s is not running', I.displayLabel())
end

% The shipped "should be running" test
if I.mode > hw.DeviceState.Idle
    ...
end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — where `mode` is declared abstract
- [[Trial-Lifecycle]], [[Runtime-and-Events]] — who writes the mode and when
- `PRGMSTATE` — the *session's* state machine, which is a separate enumeration; a session in `RUNNING` drives its interfaces to `Record`
- Repo doc: [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md)
