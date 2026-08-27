# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `peripherals.PumpCom` Class Reference

The older syringe-pump controller: a standalone serial object that configures a pump for infusion and mirrors a handful of its settings as observable MATLAB properties: [obj/+peripherals/@PumpCom/PumpCom.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40PumpCom/PumpCom.m).

This page is the class card. For reward delivery on a current rig, read [[Video-and-Peripherals]].

> ⚠️ **`hw.NE1000` supersedes this class for a protocol-managed session.** `PumpCom` predates the `hw.Interface` layer: it is not part of a protocol, so it contributes no trial-table column and no per-trial data, and nothing in the runtime dispatches to it. It remains available and unchanged. For a pump the protocol drives — with a designer entry, an operator panel (`gui.components.SyringePump`), connect-failure recovery, and a TTL trigger the trial table can write — read [[hw.NE1000 Class Reference|hw.NE1000-Class-Reference]].

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [The GUI helpers](#the-gui-helpers)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class PumpCom {
        +PumpRate
        +PumpUnits
        +PumpOperationalTrigger
        +SyringeDiameter
        +hVolumeDispensed
        +hPumpRate
        +VolumeDispensed
        +PumpFirmwareVersion
        #Device
        #Port
        #BaudRate
        #DataBits
        #StopBits
        #Codes
        #hl
        +mode_change(src, event)
        +default_reset()
        +send_command(cmd, val)
        +read()
        +establish_serial_com()
        +prop_update(hObj, evt)
        +prop_read(hObj, evt)
        +create_gui(parent)
        +create_VolumeDispensed_field(parent)
        +create_PumpRate_field(parent)
        +gui_update(hObj, event)
        +available_ports()$
        +kill_gui_timer()$
    }

    class serialport {
        +Tag
        +Timeout
        +NumBytesAvailable
    }

    class Runtime {
        +mode
    }

    class proplistener

    class NE1000 {
        +Type
        +connect()
    }

    PumpCom "1" o-- "0..1" serialport : owns, Tag Pump
    PumpCom "1" o-- "3" proplistener : PostSet, PreGet, and Runtime mode
    PumpCom ..> Runtime : listens to mode; closes the port below online
    NE1000 ..> PumpCom : supersedes

    note for PumpCom "Handle class, NOT an hw Interface. Writes reach the pump through property listeners — assigning PumpRate is what sends RAT."
```

`PumpCom` is in the `peripherals` package, `Runtime` in `epsych`, `NE1000` in `hw`; `serialport` and `proplistener` are MATLAB's own. `$` marks a static member, `#` a protected one.

## Properties

### Mirrored pump settings

`SetObservable` **and** `GetObservable` — the listeners installed in the constructor are the entire read/write path to the device.

| Property | Default | Pump command | Role |
|---|---|---|---|
| `PumpRate` | `0.7` | `RAT` | Infusion rate value, positive |
| `PumpUnits` | `'MM'` | `RAT` | Two characters from `UM`, `MM`, `UH`, `MH` — µL or mL, per minute or per hour |
| `PumpOperationalTrigger` | `'LE'` | `TRG` | Trigger mode code |
| `SyringeDiameter` | `21.69` | `DIA` | Inner diameter, mm, positive |

`hVolumeDispensed` and `hPumpRate` sit in the same block and hold the two UI handles `create_gui` builds.

### Queried on demand

| Property | Attributes | Role |
|---|---|---|
| `VolumeDispensed` | `Dependent` | Sends `DIS`, waits for 19 bytes, parses the value after the last `I`. `NaN` on timeout or an unparseable reply |
| `PumpFirmwareVersion` | `Dependent` | Sends `VER`, waits for 15 bytes, returns the reply body |

### Connection

`Device`, `Port`, `BaudRate` (`19200`), `DataBits` (`8`), and `StopBits` (`1`) are `SetAccess = protected`. `Codes` (the property-name → command mapping, with the byte count and reply character range for each) and `hl` (the three listeners) are protected and hidden.

## Methods

| Method | Behavior |
|---|---|
| `PumpCom(RUNTIME, Port, BaudRate)` | Opens the port, runs the initialization sequence, and installs the three listeners. `RUNTIME` is used only for its `mode` listener |
| `default_reset()` | Rebuilds `Codes` — the command, expected byte count, and reply character range for each mirrored property |
| `establish_serial_com()` | Deletes any `serialport` already tagged `Pump`, opens the port with `Timeout = 0.1` and a `CR` terminator, and sends the initialization sequence |
| `send_command(cmd)` / `send_command(cmd, val)` | Flush, then write one line. A numeric `val` is formatted `%0.2f`, a char `%s`, anything else `%g` |
| `read()` | Return every available byte as `char`. `''` when nothing is waiting |
| `mode_change(src, event)` | Runtime `mode` `PostSet` callback: below online mode, kill the GUI timer and delete the port |
| `prop_update(hObj, evt)` | `PostSet` callback: send this property's command with its new value |
| `prop_read(hObj, evt)` | `PreGet` callback: send this property's query and parse the reply against its `Codes` entry |
| `available_ports()` | **Static.** `serialportlist("available")` |
| `kill_gui_timer()` | **Static.** Stop and delete every timer tagged `PumpComTimer` |

The initialization sequence, sent on every `establish_serial_com`, is: `STP` (stop), `DIA` (syringe diameter), `RAT` (rate and units), `INF` (infuse direction), `VOL 0`, `LN on`, `TRG` (trigger mode), `CLDINF` (clear the dispensed-infusion counter).

## The GUI helpers

`create_gui(parent)` builds a two-row panel — a dispensed-volume label and a rate field — in a container you supply, or in a small `uifigure` it creates. `create_VolumeDispensed_field` and `create_PumpRate_field` build the two halves and can be called separately to place them in an existing layout.

The volume label is driven by a `timer` named and tagged `PumpComTimer`: `Period = 1` s, `ExecutionMode = 'fixedSpacing'`, `BusyMode = 'drop'`, `TasksToExecute = inf`. Creating the field first stops and deletes any existing timer with that tag.

## Defaults that are decisions

- **Assignment is the write path; there is no setter.** `PumpRate = 0.5` fires the `PostSet` listener, which sends `RAT`. That is why the four mirrored properties are `SetObservable` and why `Codes` has to name a command for each: adding a fifth mirrored setting means adding a `Codes` entry, not writing a method.

- **`prop_read` is a `PreGet` listener, so its return value goes nowhere.** Reading `PumpRate` therefore hands back the value MATLAB is holding; the query the listener issues is what puts the pump's own answer in the input buffer. The two *dependent* properties — `VolumeDispensed` and `PumpFirmwareVersion` — are the ones whose getter actually returns what the device said.

- **`get.Device` reopens the port when the handle is empty.** That is what makes `mode_change`'s deletion recoverable: leaving online operation releases the port, and the next access re-establishes it — running the whole initialization sequence again.

- **The port is released when the session leaves online mode**, not when the object is destroyed. A pump held open by a finished session is a port the next session cannot have.

- **Opening the port deletes any `serialport` already tagged `Pump`.** A stale MATLAB handle on the same device is the common reason a reconnect fails, and the tag is how this class finds one to clear.

- **The GUI timer is found by tag, globally.** `kill_gui_timer` is static and deletes *every* `PumpComTimer`, and `create_VolumeDispensed_field` clears one before making its own — so one MATLAB session supports one pump readout at a time.

- **The volume label is rewritten only when the value changes**, tracked in a `persistent` in `gui_update` — which, being persistent to the method rather than to the instance, is shared by every `PumpCom` in the session. A failed read writes `ERROR` and leaves the timer running.

- **The rate field's unit suffix is fixed at `mL/min`.** The code that would derive it from `PumpUnits` is present but commented out, so changing `PumpUnits` to `UM` changes what the pump does without changing the label. Its limits are `[0 10]`, both ends exclusive.

- **`delete` never throws.** It deletes the listeners, the port, and the timer inside one `try`, warning on failure — a destructor that raised would leave the port open with no handle to it.

## Usage

```matlab
pump = peripherals.PumpCom(RUNTIME, "COM4", 19200);
pump.SyringeDiameter = 21.69;     % sends DIA
pump.PumpRate = 0.50;             % sends RAT
pump.create_gui();

v   = pump.VolumeDispensed;       % queries DIS; NaN on timeout
ver = pump.PumpFirmwareVersion;   % queries VER

peripherals.PumpCom.available_ports()
```

All three constructor arguments are expected: `Port` and `BaudRate` are read inside the `nargin` guards, so a call with fewer will not resolve them.

Embedding the two controls in an existing layout rather than a window of their own:

```matlab
g = uigridlayout(myPanel, [2 1]);
pump.hVolumeDispensed = pump.create_VolumeDispensed_field(g);
pump.hPumpRate        = pump.create_PumpRate_field(g);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.NE1000 Class Reference|hw.NE1000-Class-Reference]] — the current pump backend, driven by the protocol
- [[gui.components.SyringePump Class Reference|gui.components.SyringePump-Class-Reference]] — the operator panel over `hw.NE1000`
- [[peripherals.NanoMotorControl Class Reference|peripherals.NanoMotorControl-Class-Reference]] — the other standalone serial peripheral
- [[Video-and-Peripherals]] — reward delivery on a rig · [[Hardware-Abstraction-Layer]] — the layer this class predates
- Repo doc: [peripherals_PumpCom.md](https://github.com/dstolz/epsych2/blob/master/documentation/peripherals/peripherals_PumpCom.md)
