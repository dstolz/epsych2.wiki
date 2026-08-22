# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `peripherals.NanoMotorControl` Class Reference

The serial interface to the Arduino Nano DM320T stepper controller — in this lab, the motorized commutator that keeps a tether from twisting: [obj/+peripherals/@NanoMotorControl/NanoMotorControl.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40NanoMotorControl/NanoMotorControl.m).

This page is the class card. For setting the commutator up on a rig, read [[Video-and-Peripherals]]; for its window, [[peripherals.NanoMotorControlGUI|peripherals.NanoMotorControlGUI-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Units, and why there are two of them](#units-and-why-there-are-two-of-them)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class NanoMotorControl {
        +Port
        +BaudRate
        +AutoDetect
        +GreetingPattern
        +StepsPerRev
        +GearDriverTeeth
        +GearDrivenTeeth
        +OutputDirSign
        +SyncGearOnConnect
        +RaiseOnErr
        +Verbosity
        +LastCommand
        +LastReply
        +LastError
        +LastGreeting
        +IsConnected
        +OutputRevPerMotorRev
        +connect(options)
        +disconnect()
        +findControllerPort()
        +send(cmd, options)
        +enable(tf)
        +mode(modeName)
        +dir(dirName)
        +setRPM(rpm)
        +setSpeedSteps(sps)
        +stop()
        +cancel()
        +zero()
        +positionSteps()
        +positionDeg()
        +status()
        +moveQuery()
        +moveDeg(deg, rpm)
        +gearQuery()
        +setGear(driver, driven, outDir)
        +syncGear()
        +stepsToDeg(steps)
        +degToSteps(deg)
    }

    class serialport {
        +Timeout
        +NumBytesAvailable
    }

    class NanoMotorControlGUI {
        +Motor
        +UpdatePeriod
    }

    NanoMotorControl "1" o-- "0..1" serialport : owns while connected
    NanoMotorControlGUI --> NanoMotorControl : constructs and drives one

    note for NanoMotorControl "Handle class, NOT an hw Interface. It is not part of a protocol and contributes no trial-table columns — it is a standalone peripheral driven beside a session."
```

`NanoMotorControl` and `NanoMotorControlGUI` are in the `peripherals` package; `serialport` is MATLAB's own. The `*Query` read-back methods and the narrower timing options are elided from the diagram — the tables below carry them.

## Units, and why there are two of them

The firmware speaks two coordinate systems, and so does this class. Mixing them up is the one way to command a move ten times too far.

| Kind of command | Units | Methods |
|---|---|---|
| **Continuous motion** | *motor* direction, motor microsteps/s or motor RPM | `dir`, `setRPM`, `setSpeedSteps`, `setLimitRPM` |
| **Relative motion and position** | *output-shaft* degrees, after gearing | `moveDeg`, `positionDeg` |
| **Raw position** | motor microsteps | `positionSteps` |

The firmware converts output degrees to motor microsteps using its configured gear ratio (`GEAR`) and `OUTDIR` sign. `stepsToDeg`/`degToSteps` reproduce that conversion locally, which is only correct while the local `Gear*` properties match the device — hence `SyncGearOnConnect`.

`positionDeg` is **commanded, open-loop** position: it is what the controller believes it has done, not a measurement. There is no encoder in this loop.

## Properties

### Connection

| Property | Default | Role |
|---|---|---|
| `Port` | `""` | `"COM6"`, `/dev/ttyACM0`, … Empty makes `connect` fall back to `AutoDetect` |
| `BaudRate` | `115200` | Set before connecting; changing it afterwards requires a reconnect |
| `Timeout` | `2` s | Port open timeout, and the default for `send`/`readLine` |
| `Terminator` | `"LF"` | The sketch accepts CR or LF |
| `BootDelay` | `2` s | Pause after opening the port, before reading anything — an Arduino resets on port open |
| `AutoDetect` | `false` | Scan every available port for the greeting |
| `ReadGreeting` | `true` | Collect the boot lines into `LastGreeting` |
| `GreetingPattern` | `"DM320T stepper controller ready"` | The substring `findControllerPort` matches on |

### Gearing and conversion

| Property | Default | Role |
|---|---|---|
| `StepsPerRev` | `200*64` | Motor microsteps per motor revolution (full steps × microstepping) |
| `GearDriverTeeth` / `GearDrivenTeeth` | `1` / `1` | Local copy of the firmware's gear ratio |
| `OutputDirSign` | `1` | `+1` or `-1`: motor CW drives output CW or CCW |
| `SyncGearOnConnect` | `true` | Populate the three above from the device at `connect` |
| `OutputRevPerMotorRev` | dependent | `GearDriverTeeth / GearDrivenTeeth` |

### Behavior and reporting

| Property | Default | Role |
|---|---|---|
| `RaiseOnErr` | `true` | A reply beginning `ERR` raises `NanoMotorControl:DeviceError` |
| `Verbosity` | `"SILENT"` | `"SILENT"`, `"INFO"` (lay-language messages for state-changing actions), `"DETAILED"` (full serial transcript) |
| `HelpQuietTime` | `0.25` s | Multi-line reads end after this long without new bytes |
| `PollPause` | `0.01` s | Sleep between `NumBytesAvailable` checks during a multi-line read |
| `IsConnected` | dependent | A valid `serialport` object exists |

`LastCommand`, `LastReply`, `LastError`, and `LastGreeting` are `SetAccess = private` and are the record of the last transaction — `LastError` holds the most recent `ERR` reply and is not cleared by a subsequent success.

Every property above is also a constructor name–value argument.

## Methods

### Connection

| Method | Behavior |
|---|---|
| `connect(Port=, AutoDetect=, ReadGreeting=, SyncGear=)` | Each option defaults to the corresponding property. Returns the greeting lines. **Idempotent** — already connected returns `LastGreeting` and does nothing |
| `disconnect()` | Flush, delete the port, clear the handle. Safe when not connected; called from `delete` |
| `listPorts()` | `serialportlist("available")` |
| `findControllerPort()` | Open each available port in turn, wait `BootDelay`, and return the first whose banner contains `GreetingPattern`. `""` when none matches |

### The transaction primitive

`reply = send(cmd, ExpectOk=false, Timeout=obj.Timeout, FlushBefore=true)` is what every other command is built from: flush, write one line, read one line, record it, and check it. It assumes **one line of reply per command** — `help()` and the boot greeting are the exceptions, and they go through the multi-line reader instead.

### Motion and state

| Method | Sends | Notes |
|---|---|---|
| `enable(tf)` / `enableQuery()` | `EN` | Driver enable |
| `mode(name)` / `modeQuery()` | `MODE` | `"USB"`, `"JOY"`, `"AUTO"` |
| `dir(name)` / `dirQuery()` | `DIR` | `CW` / `CCW` |
| `setRPM(rpm)` / `rpmQuery()` | `DIR` then `RPM` | Motor RPM; sign selects direction |
| `setSpeedSteps(sps)` / `speedStepsQuery()` | `DIR` then `SPD` | Motor microsteps/s; sign selects direction |
| `setLimitRPM(rpm)` / `limitRPMQuery()` | `LIMRPM` | Speed ceiling the device enforces |
| `stop()` | `STOP` | Halts continuous motion and any active move |
| `cancel()` | `CANCEL` | Abandons an in-flight `MOVE` |
| `zero()` | `ZERO` | Resets the position counter |
| `positionSteps()` / `positionDeg()` | `POS?` / `POSD?` | Motor microsteps / output-shaft degrees |
| `status()` | `STATUS?` | Key–value struct; opportunistically syncs the gear fields when the reply carries them |
| `moveQuery()` | `MOVE?` | Struct with `Active` and, when moving, `REMDEG` |
| `moveDeg(deg, rpm)` | `MOVEDEG` | Output degrees; `rpm` optional — omitted, the device uses its own default |

### Gearing

`gearQuery()` reads `GEAR?` and writes the answer back onto the local `Gear*` properties. `setGear(driver, driven, outDir)` writes it (teeth counts are rounded; `outDir` optional), then re-reads the echoed values so the local copy reflects what the device actually took. `syncGear()` tries `GEAR?` and falls back to `STATUS?`.

### Conversion (no I/O)

`stepsToDeg`, `degToSteps`, `stepsPerSecondToRPM`, `rpmToStepsPerSecond` — pure arithmetic over `StepsPerRev`, `OutputRevPerMotorRev`, and `OutputDirSign`.

## Defaults that are decisions

- **`setRPM` and `setSpeedSteps` send `DIR` before the speed.** The firmware only flips direction when the argument is *negative*; a positive argument does not explicitly set CW. Sending the direction first is what makes `setRPM(60)` mean CW rather than "whatever direction it was last going". A zero argument sends no `DIR` at all, since stopping has no direction.

- **`RaiseOnErr` defaults to `true`.** An `ERR` reply is recorded in `LastError` either way; raising is what stops a script from continuing as though a rejected command had been accepted. Set it false and check `LastError` when driving the controller from a callback that must not throw.

- **`AutoDetect` defaults to `false`, but an empty `Port` triggers it anyway.** Scanning opens every available port in turn and waits `BootDelay` at each, which resets any Arduino sitting on one — so it is opt-in, except where there is no alternative.

- **`BootDelay` is 2 s and is paid on every port opened.** Opening the port resets the board; reading before it has booted returns nothing, and during a scan would make a correct controller look like the wrong one.

- **`SyncGearOnConnect` is `true`, and a failure to sync is swallowed.** The local `Gear*` values only matter for the local conversion helpers, so a controller that does not answer `GEAR?` leaves the defaults standing rather than failing the connect.

- **`Verbosity` is `"SILENT"`, and it is the class's own scale, not `vprintf`'s.** `"DETAILED"` prints the full serial transcript, which is the thing to reach for when the controller is answering but not doing what was asked.

- **This is not an `hw.Interface`.** The commutator is not part of a protocol: it contributes no trial-table column and no per-trial data, and it is driven beside a session rather than by one. That is why it lives in `peripherals` and why nothing in [[Writing-a-Hardware-Backend]] applies to it.

## Usage

```matlab
motor = peripherals.NanoMotorControl(Port="COM6", AutoDetect=true);
motor.connect();
motor.mode("USB");
motor.enable(true);

motor.setRPM(60);            % motor RPM, continuous, CW
motor.stop();

motor.moveDeg(90, 120);      % +90 OUTPUT degrees at 120 motor RPM
p = motor.positionDeg();     % commanded, open-loop, output degrees

motor.disconnect();
```

Finding a controller when the port is not known, and watching the traffic:

```matlab
motor = peripherals.NanoMotorControl(Verbosity="DETAILED");
port  = motor.findControllerPort();     % "" if none answers
motor.connect(Port=port);
disp(motor.help())                      % multi-line; not a send() transaction
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[peripherals.NanoMotorControlGUI Class Reference|peripherals.NanoMotorControlGUI-Class-Reference]] — the operator's window over this class
- [[peripherals.PumpCom Class Reference|peripherals.PumpCom-Class-Reference]] — the other standalone serial peripheral
- [[Video-and-Peripherals]] — rig setup, including where **Utilities → Commutator GUI** (`Ctrl+G`) lives · [[Utilities]]
- Repo doc: [peripherals_NanoMotorControl.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_NanoMotorControl.md)
