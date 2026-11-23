# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.NE1000` Class Reference

🚧 The backend for a New Era NE-1000 Multi-Phaser syringe pump over RS-232, driving it as a single-rate reward dispenser: [obj/+hw/@NE1000/NE1000.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40NE1000/NE1000.m). **Under development.**

This page is the class card. For the operator's side, read [[Video-and-Peripherals]] and the `gui.components.SyringePump` entry in [[Behavior-GUI-Components]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [The protocol, and what it forces](#the-protocol-and-what-it-forces)
- [Construction](#construction)
- [Properties](#properties)
- [Read caches and skipped writes](#read-caches-and-skipped-writes)
- [The parameter table](#the-parameter-table)
- [The TTL trigger](#the-ttl-trigger)
- [Connect-recovery and running offline](#connect-recovery-and-running-offline)
- [selfTest](#selftest)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +connect()*
        +get_parameter(name)*
        +set_parameter(name, value)*
        +trigger(name)*
        +connectionRecoveryLabel()
        +recoverConnection(fig)
        +canRunOffline()
    }

    class NE1000 {
        +Port
        +BaudRate
        +Address
        +Timeout
        +HW
        +AutoDetect
        +SyringeDiameter
        +RateUnits
        +TTLTrigger
        +TriggerMode
        +DispenseCacheInterval
        +SettingsCacheInterval
        +IsConnected
        +Module
        +mode
        +FirmwareVersion
        +LastAlarm
        +DispensedUnits
        +Type
        #linkReady_
        #busy_
        #dispCache_
        #lastGood_
        +connect()
        +disconnect()
        +get_parameter(name, options)
        +set_parameter(name, value)
        +holdsValue(p, deviceValue, value)
        +trigger(name)
        +selfTest(Invasive)
        +setModules(modules)
        +connectionRecoveryLabel()
        +recoverConnection(fig)
        +canRunOffline()
        +getCreationSpec()$
        +findPumpPort(options)$
        #setup_interface()
        #populateModule_(module)
        -transact_(cmd, options)
        -readOne_(wire, P)
        -readDispensed_()
        -pushTrigger_()
        -dropSetting_(wire)
    }

    class Module {
        +Parameters
    }

    Interface <|-- NE1000
    NE1000 "1" o-- "1" Module : one, fixed parameter table

    note for NE1000 "Master-slave over serialport. Every exchange is one synchronous transaction guarded by busy_, because MATLAB dispatches timer callbacks while a serialport read blocks."
```

## The protocol, and what it forces

The pump speaks Basic-mode ASCII (user manual #1200-01, firmware V3.923, §10): CR-terminated lines optionally prefixed with a 0–99 network address, and every reply is a packet `<STX><addr><status>[data]<ETX>` whose status character reports the pump's state with **every** exchange. Five properties of that protocol shape the whole class:

- **Strict master-slave.** The pump never transmits except in answer to a command, and will not accept a new command until it has begun answering the previous one. All I/O is therefore synchronous single transactions — and a transaction re-entered from a timer callback is **dropped** rather than interleaved. `gui.components.SyringePump` polls at 4 Hz and MATLAB runs timers while a `serialport` read blocks, so without the `busy_` guard the two exchanges consume each other's replies and desync the link.
- **A missing reply serves the last good value, never `[]`.** The trial-end sweep writes whatever comes back straight into `DATA`, so a dropped packet has to degrade to a stale number rather than to empty. Queries are resent once; commands never are.
- **Safe mode has to be escaped.** A pump left in Safe mode (CRC-framed packets) ignores bare ASCII, so `connect()` first sends the documented escape packet (§10.2.2). In Basic mode the pump accepts either framing, so the escape is harmless when it was not needed.
- **An alarm reply *is* the acknowledgment.** Alarms (stall, reset, program error) must be acknowledged before the pump accepts changes, and per the manual an alarm status carried in the reply to any valid command counts. `transact_` logs it and records it in `LastAlarm`.
- **Numeric data is "4 digits plus 1 decimal point"** (§10.2.1). `formatFloat_` renders every outgoing float to fit.

> The pump's **Pumping Program** — Phases, loops, event traps — is deliberately not modeled. This interface drives the pump the way a behavioral rig meters reward: one rate, one volume, start and stop. Program the Phase memory from PUMPTERM or the keypad if a multi-Phase program is needed.

## Construction

```matlab
I = hw.NE1000(port, BaudRate=19200, Address=0, SyringeDiameter=0, ...
              RateUnits='MH', TTLTrigger=false, TriggerMode='LE', ...
              Connect=true, AutoDetect=false, Timeout=1);
```

An empty `port` with `AutoDetect=true` probes the available ports with a `VER` query. `Connect=false` builds offline for a serialization round trip.

## Properties

### Connection

| Property | Default | Note |
|---|---|---|
| `Port` | `''` | e.g. `'COM4'` |
| `BaudRate` | `19200` | One of 300, 1200, 2400, 9600, 19200 |
| `Address` | `0` | Pump network address, 0–99 |
| `Timeout` | `1` | Transaction timeout, seconds |
| `AutoDetect` | `false` | Probe ports with `VER` at connect |
| `IsConnected` | Dependent | Port open **and** the pump answered `VER` |
| `HW` | `[]` | The `serialport` handle |

### Pump configuration

| Property | Default | Note |
|---|---|---|
| `SyringeDiameter` | `0` | Inside diameter in mm, 0–50, pushed at connect. It scales every rate and volume the pump computes and lives in the pump's **non-volatile memory**, so `0` means "trust what the pump has" |
| `RateUnits` | `'MH'` | `UM`/`MM`/`UH`/`MH` — µL or mL, per min or hr. Attached when writing `Rate`; changeable only while stopped |
| `TTLTrigger` | `false` | Whether pin 2 may start and stop the pump |
| `TriggerMode` | `'LE'` | The mode written when `TTLTrigger` is on |
| `DispenseCacheInterval` | `0.05` | TTL on the cached `DIS` read |
| `SettingsCacheInterval` | `0` | How long a **setting** the pump reported (`SETTING_WIRES`: `Rate`, `Volume`, `Diameter`, `Direction`, `TTLTrigger`) may answer the next read of it. `0` asks the pump every time. Code only — not saved with a protocol |

### Reported state

| Property | Note |
|---|---|
| `FirmwareVersion` | The `VER` reply, e.g. `'NE1000V3.923'` |
| `LastAlarm` | Most recent alarm character — `R` reset, `S` stall, `T` safe-mode timeout, `E` program error, `O` phase out of range. `''` when none |
| `DispensedUnits` | Units of the most recent `DIS` reply, `'UL'` or `'ML'`. **The pump picks them from the syringe diameter, not from `RateUnits`**, so a display labelling `VolumeInfused` must read them here |
| `mode` | Host-side; the pump has no session mode. Leaving `Record` or `Preview` stops it |

`DispenseCacheInterval` exists because **one `DIS` answers both `VolumeInfused` and `VolumeWithdrawn`**. The runtime's trial-end sweep over readable parameters therefore costs one round trip rather than two.

## Read caches and skipped writes

Every read is a blocking RS-232 transaction, and two things take them off the trial boundary:

- **`SettingsCacheInterval`** (off by default). A setting moves only when something writes it, yet the trial-end sweep reads `Rate` and `Volume` every trial and a `gui.components.SyringePump` panel reads all of them. With an interval set, `readOne_` serves a setting from what the pump last *actually reported* — never from a stand-in. A write of a setting drops its own entry; an alarm, a refused write, a reconnect and a `Diameter` write (which the pump answers by rescaling its rates and volume units) drop them all, through `dropSetting_`. Changing `RateUnits` does not: what is cached stays what the pump holds, in the units it reported. The one thing it cannot see is the pump's **keypad** — a setting changed there is reported, and recorded in the trial data, up to that many seconds late, which is why it is opt-in. `Status` and the dispensed volumes are never cached this way.
- **`holdsValue(p, deviceValue, value)`** is this backend's answer to `hw.Interface.SkipUnchangedWrites`. It answers only for `Rate` and `Volume`, the two a trial table rewrites every trial: they agree when they format to the same four digits the pump is sent (`formatFloat_`), and a `Rate` only when the pump reported it in the units this interface writes — the `RAT` reply's units are kept (`rateUnitsSeen_`), because the same number in other units is another rate. Everything else is always written. Each real reply is recorded as evidence with `P.noteDeviceRead(v, DeviceEpoch)`; a direct `set_parameter` clears that parameter's evidence, and dropping every setting bumps `DeviceEpoch`.

## The parameter table

Fixed, built by `populateModule_`, and laid out against the two filters described in [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — `trial table = Visible && Access ~= 'Read'`, `DATA sweep = Visible && ~isTrigger && Access ~= 'Write'`:

| Parameter | Visible | Access | Consequence |
|---|---|---|---|
| `Rate`, `Volume` | ✔ | `Any` | Trial config **and** a `DATA` field |
| `VolumeInfused`, `VolumeWithdrawn` | ✔ | `Read` | `DATA` field only |
| `Direction`, `Diameter`, `TTLTrigger` | ✘ | `Any` | Operator-facing through `set_parameter`/`get_parameter` only |
| `Status` | ✘ | `Read` | Live pump state from the reply's status character; `'Unknown'` when the pump did not answer |
| `Start`, `Stop`, `ClearVolume` | ✘ | trigger | For `gui.components.Triggers` and custom behavior GUIs |

`Rate` and `Volume` carry unit labels derived from `RateUnits` (`mL/hr` and `mL` by default), which is why changing units **converts** the value rather than reinterpreting it.

Writes to `Rate` first try `'<value><units>'` and fall back to the bare value, because the pump rejects a units-bearing `RAT` mid-dispense. That fallback is exactly why `gui.components.SyringePump` refuses a units change while the pump runs: the bare value would land in the *old* units.

## The TTL trigger

The pump's TTL Operational Trigger input (DB-9 pin 2) is split into two properties with different audiences:

- **`TTLTrigger`** is a parameter, a designer option, and an operator checkbox. `false` writes `TRG OF`; `true` writes `TriggerMode`.
- **`TriggerMode`** is **programmatic only** and appears in no GUI. The rig's wiring decides it, so it belongs to the paradigm's code, not to the operator.

The configuration is asserted at connect **and on every assignment**, because the pump remembers it through a power cycle: a pump left triggerable from the keypad is disabled unless the host asks for it. A floating trigger line must not dispense.

`TRIGGER_MODES` and `TRIGGER_LABELS` are index-aligned constants covering all twelve modes (`FT`, `FH`, `F2`, `LE`, `ST`, `T2`, `SP`, `P2`, `RL`, `RH`, `SL`, `SH`). `'OF'` is deliberately absent from the list — disabling the trigger is `TTLTrigger`'s job, so there is only one way to say it.

## Connect-recovery and running offline

`hw.NE1000` is the first backend to implement all three of `hw.Interface`'s connect-recovery hooks:

| Hook | Returns | Effect |
|---|---|---|
| `connectionRecoveryLabel()` | `'Select Serial Port...'` | RunExpt offers this button when `connect()` throws |
| `recoverConnection(fig)` | true to retry | Opens `gui.selectSerialPort` with `hw.NE1000.findPumpPort` as its probe |
| `canRunOffline()` | `true` | "Continue without it" is a coherent choice for this backend |

A pump that is off or on a renumbered COM port therefore gets the operator a port picker instead of ending the run, and may be left offline for one session — its transactions no-op while disconnected, so trial dispatch is **inert rather than broken**. `RunOffline` is cleared at the start of every connect pass, so the choice lasts one run.

> Picking a port by hand clears `AutoDetect`, or the connect-time rescan could pick a different pump in a daisy chain.

## `selfTest`

| Check | Reports |
|---|---|
| **NE1000 Port** | `info` when `AutoDetect` is on with no port set, `pass` when the configured port is present, `fail` when it is not or when no ports exist at all |
| **NE1000 Handshake** | `skip` without an invasive pass; otherwise connects and reports the firmware version, restoring the connection state it found |
| **NE1000 Alarm** | `warn` when the pump reports a latched alarm — a stall or a power interruption is exactly the thing an operator wants to know before a session, not during one |

## Defaults that are decisions

- **`SyringeDiameter = 0` means "do not touch it".** The diameter lives in the pump's non-volatile memory and scales everything it computes; overwriting it from a stale protocol would silently change every reward volume on the rig.
- **`RateUnits = 'MH'`** (mL/hr) matches the pump's own default, so an unset protocol and the pump's keypad agree.
- **`TriggerMode = 'LE'`** — rising edge starts, falling edge stops — maps a reward gate straight onto a rig's digital output line.
- **`TTLTrigger` defaults to `false` and is asserted at every connect.** The unsafe state is the one that happens by accident.
- **`Timeout = 1` s and one retry for queries only.** Resending a *command* to a pump could dispense twice.
- **`DispenseCacheInterval = 0.05` s** sits well under the runtime's tick, so a fresh trial-end sweep always re-reads.
- **`SettingsCacheInterval = 0`** — every read asks the pump. Caching settings would hide a keypad change from the trial data for the length of the interval, so it is something a paradigm asks for in code.

## Usage

```matlab
I = hw.NE1000('COM4');
I = hw.NE1000('', AutoDetect=true, SyringeDiameter=21.69);

I.set_parameter('Rate',   0.5);      % in RateUnits
I.set_parameter('Volume', 0.05);     % 0 = continuous
I.trigger('Start');
I.trigger('Stop');

disp(I.get_parameter('VolumeInfused'))
disp(I.DispensedUnits)               % 'UL' or 'ML' — the pump's choice
```

Handing start/stop to a rig digital line:

```matlab
I.TriggerMode = 'ST';                % falling edge starts, and only starts
I.TTLTrigger  = true;                % asserted immediately
```

An operator panel, with or without a pump in the protocol:

```matlab
gui.components.SyringePump(RUNTIME);            % see Behavior-GUI-Components
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the connect-recovery hooks and what `canRunOffline` obliges
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — the Visible/Access matrix the table is laid out against
- [[Video-and-Peripherals]] — reward delivery on a rig
- [[Behavior-GUI-Components]] — `gui.components.SyringePump`, the operator panel
- Repo doc: [hw_NE1000.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_NE1000.md)
