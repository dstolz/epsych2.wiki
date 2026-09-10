# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `peripherals.NanoMotorControl` Class Reference

The serial interface to the Arduino Nano DM320T stepper controller — in this lab, the motorized commutator that keeps a tether from twisting: [obj/+peripherals/@NanoMotorControl/NanoMotorControl.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40NanoMotorControl/NanoMotorControl.m).

This page is the class card. For setting the commutator up on a rig, read [[Video-and-Peripherals]]; for its window, [[peripherals.NanoMotorControlGUI|peripherals.NanoMotorControlGUI-Class-Reference]]; for the same controls embedded in a behavior GUI, [[gui.components.NanoMotor|gui.components.NanoMotor-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Units, and why there are two of them](#units-and-why-there-are-two-of-them)
- [Properties](#properties)
- [Methods](#methods)
- [Errors](#errors)
- [Firmware](#firmware)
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
        +DisableSerialQuietOnConnect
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
        +setSerialQuiet(tf)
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
        #transact_(cmd, timeoutSec, flushBefore)
    }

    class serialport {
        +Timeout
        +NumBytesAvailable
    }

    class NanoMotorControlGUI {
        +Motor
        +UpdatePeriod
    }

    class NanoMotor {
        +embeddable panel
    }

    NanoMotorControl "1" o-- "0..1" serialport : owns while connected
    NanoMotorControlGUI --> NanoMotorControl : constructs and drives one
    NanoMotor --> NanoMotorControl : drives one, connected only on Connect

    note for NanoMotorControl "Handle class, NOT an hw Interface. It is not part of a protocol and contributes no trial-table columns — it is a standalone peripheral driven beside a session. One reader per port: two callers polling one controller consume each other's replies."
```

`NanoMotorControl` and `NanoMotorControlGUI` are in the `peripherals` package; `NanoMotor` is `gui.components.NanoMotor`; `serialport` is MATLAB's own. The `*Query` read-back methods and the narrower timing options are elided from the diagram — the tables below carry them.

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
| `DisableSerialQuietOnConnect` | `true` | `connect` sends `SERQUIET 0`, so the firmware answers queries with values rather than `BUSY` while the motor moves. A firmware that predates the command answers `ERR`, which is ignored |
| `RaiseOnErr` | `true` | A reply beginning `ERR` raises `NanoMotorControl:DeviceError`, and a `BUSY` reply raises `NanoMotorControl:DeviceBusy` |
| `Verbosity` | `"SILENT"` | `"SILENT"`, `"INFO"` (lay-language messages for state-changing actions), `"DETAILED"` (full serial transcript) |
| `HelpQuietTime` | `0.25` s | Multi-line reads end after this long without new bytes |
| `PollPause` | `0.01` s | Sleep between `NumBytesAvailable` checks during a multi-line read |
| `IsConnected` | dependent | A valid `serialport` object exists |

`LastCommand`, `LastReply`, `LastError`, and `LastGreeting` are `SetAccess = private` and are the record of the last transaction — `LastError` holds the most recent `ERR` or `BUSY` reply and is not cleared by a subsequent success (only `connect` clears it).

Every settable property above — all but the two dependent ones — is also a constructor name–value argument.

## Methods

### Connection

| Method | Behavior |
|---|---|
| `connect(Port=, AutoDetect=, ReadGreeting=, SyncGear=, DisableSerialQuiet=)` | Each option defaults to the corresponding property. Opens the port, waits `BootDelay`, reads the greeting, turns `SERQUIET` off, then syncs the gearing — a failure of either of the last two is swallowed. Returns the greeting lines. **Idempotent** — already connected returns `LastGreeting` and does nothing. No controller found raises `NanoMotorControl:NoDevice` |
| `disconnect()` | Flush, delete the port, clear the handle. Safe when not connected; called from `delete` |
| `listPorts()` | `serialportlist("available")` |
| `findControllerPort()` | Open each available port in turn, wait `BootDelay`, and return the first whose banner contains `GreetingPattern`. `""` when none matches |

### The transaction primitive

`reply = send(cmd, ExpectOk=false, Timeout=obj.Timeout, FlushBefore=true)` is what every other command is built from: flush, write one line, read one line, record it, and check it. It assumes **one line of reply per command** — `help()` and the boot greeting are the exceptions, and they go through the multi-line reader instead.

The round trip itself is the protected `transact_(cmd, timeoutSec, flushBefore)`; `send` applies the reply policy on top — the `ERR` and `BUSY` checks, `ExpectOk`, and the `Last*` record. The split exists so a subclass can answer without a port and exercise that policy: `tmp/NanoMotorControl_Mock` overrides `transact_` with canned replies, which is how `tmp/smoke_test_nanomotor_protocol.m` runs with no Nano attached.

### Motion and state

| Method | Sends | Notes |
|---|---|---|
| `enable(tf)` / `[permitted, actual] = enableQuery()` | `EN` / `EN?` | Driver enable. The firmware answers `EN <permitted> ACTUAL <driverEnabled>`: `permitted` is the EN flag (motion allowed), `actual` whether the driver is enabled right now — the two differ because the firmware enables the driver only around motion. Firmware without the `ACTUAL` field reports `actual = permitted` |
| `mode(name)` / `modeQuery()` | `MODE` | `"USB"`, `"JOY"`, `"AUTO"` |
| `dir(name)` / `dirQuery()` | `DIR` | `CW` / `CCW` |
| `setRPM(rpm)` / `rpmQuery()` | `DIR` then `RPM` | Motor RPM; sign selects direction |
| `setSpeedSteps(sps)` / `speedStepsQuery()` | `DIR` then `SPD` | Motor microsteps/s; sign selects direction |
| `setLimitRPM(rpm)` / `limitRPMQuery()` | `LIMRPM` | Speed ceiling the device enforces |
| `setSerialQuiet(tf)` / `serialQuietQuery()` | `SERQUIET` | With it on, the firmware answers `BUSY` to `POS?`/`POSD?`/`STATUS?`/`MOVE?`/`GEAR?`/`HELP` while the motor moves, so serial traffic cannot disturb step timing. `connect` turns it off; turn it on only for a run where timing beats telemetry |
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

## Errors

Every failure has its own identifier, so a caller can tell "ask again later" from "the controller is gone":

| Identifier | Raised when |
|---|---|
| `NanoMotorControl:DeviceError` | The reply begins `ERR` (only with `RaiseOnErr`) |
| `NanoMotorControl:DeviceBusy` | The reply is `BUSY` — `SERQUIET` is on and the motor is moving. Retry, or turn `SERQUIET` off (only with `RaiseOnErr`) |
| `NanoMotorControl:ParseError` | Any other reply that will not parse as what the method expected |
| `NanoMotorControl:Timeout` | No line at all within the timeout. `readline` returns an empty on timeout, which would otherwise surface as a *"Value must be a scalar"* failure naming the wrong problem |
| `NanoMotorControl:UnexpectedReply` | `ExpectOk=true` and the reply did not begin `OK` |
| `NanoMotorControl:NotConnected` | A command before `connect` |
| `NanoMotorControl:NoDevice` | `connect` scanned and found no controller |
| `NanoMotorControl:InvalidGear` | `degToSteps` with a gear configuration that divides by zero |

**One reader at a time.** A second caller sending to a controller that a window is already polling makes the two consume each other's replies, which surfaces as `NanoMotorControl:Timeout` on both. The usual causes of a timeout are exactly that and a controller that has gone away.

## Firmware

The Arduino sketch is [obj/+peripherals/@NanoMotorControl/sketch_NanoMotorControl/](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40NanoMotorControl/sketch_NanoMotorControl/sketch_NanoMotorControl.ino), and there is **one** of it: the Arduino IDE concatenates every `.ino` in a sketch folder, so a second variant beside it does not build. Its header comment documents the whole ASCII protocol, including `ENDELAY <ms>` (delay between asserting ENA and the first step pulse), which this class has no wrapper for — reach it through `send`.

Two rules in the sketch exist because of this class:

- **Floats are rendered with `dtostrf`, never `%f`.** The Arduino AVR core links avr-libc's integer-only `vfprintf`, which emits a bare `?` for a float conversion. A sketch formatting `POSD` with `%f` answers `POSD ?`, and every `positionDeg()` — including a GUI's poll — raises `NanoMotorControl:ParseError`.
- **`SERQUIET` defaults to 0.** A polling host needs values, not `BUSY`. `connect` also sends `SERQUIET 0` itself unless `DisableSerialQuietOnConnect` is false.

Replies are formatted straight into the outbound queue from PROGMEM format strings, which keeps a board with 2 KB of RAM clear of its stack, and must not be dropped or reordered — the host reads exactly one line per command.

## Defaults that are decisions

- **`setRPM` and `setSpeedSteps` send `DIR` before the speed.** The firmware only flips direction when the argument is *negative*; a positive argument does not explicitly set CW. Sending the direction first is what makes `setRPM(60)` mean CW rather than "whatever direction it was last going". A zero argument sends no `DIR` at all, since stopping has no direction.

- **`RaiseOnErr` defaults to `true`.** An `ERR` or `BUSY` reply is recorded in `LastError` either way; raising is what stops a script from continuing as though a rejected command had been accepted. Set it false and check `LastError` when driving the controller from a callback that must not throw.

- **`DisableSerialQuietOnConnect` is `true`.** This class, and every window over it, polls `positionDeg()` several times a second and needs values back. `SERQUIET` exists to keep serial traffic from disturbing step timing, so a run where timing matters more than telemetry sets the option false and calls `setSerialQuiet(true)` — and then has to handle `NanoMotorControl:DeviceBusy`.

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
- [[gui.components.NanoMotor Class Reference|gui.components.NanoMotor-Class-Reference]] — the same controls as a behavior-GUI panel, which opens no port until Connect
- [[peripherals.PumpCom Class Reference|peripherals.PumpCom-Class-Reference]] — the other standalone serial peripheral
- [[Video-and-Peripherals]] — rig setup, including where **Utilities → Peripherals... → Commutator GUI** (`Ctrl+G`) lives · [[Utilities]]
- Repo docs: [peripherals_NanoMotorControl.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_NanoMotorControl.md), [gui_NanoMotor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_NanoMotor.md)
