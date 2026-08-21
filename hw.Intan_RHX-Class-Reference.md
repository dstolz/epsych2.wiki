# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Intan_RHX` Class Reference

🚧 The backend for Intan RHX acquisition software, driven over its TCP command server: [obj/+hw/@Intan_RHX/Intan_RHX.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Intan_RHX/Intan_RHX.m). **Under development.**

This page is the class card. For where electrophysiology fits in a session, read [[Video-and-Peripherals]] and [[Data-and-Save-Functions]].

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
        +prepareRecording(runtime)
    }

    class Intan_RHX {
        +IsConnected
        +Host
        +Port
        +Timeout
        +SettingsFile
        +SamplingRate
        +ControllerType
        +RecordingRootDir
        +ModeChangeTimeout
        +ModePollInterval
        +SettingsLoadWait
        +Module
        +mode
        +ActiveSamplingRate
        +ActiveFileTimestamp
        +ActiveRecordingFile
        +Type
        -client_
        #modeCache_
        #isStimRecord_
        +connect()
        +disconnect()
        +get_parameter(name, options)
        +set_parameter(name, value)
        +trigger(name)
        +prepareRecording(runtime)
        +selfTest(Invasive)
        +setModules(modules)
        +getCreationSpec()$
        #setup_interface()
        #close_interface()
        -sendGet_(param)
        -sendSet_(param, value)
        -sendExecute_(action, param)
        -waitForMode_(target)
        -applySettingsFile_()
        -deriveRecordingTarget_(root, dataFilename)
    }

    class Module {
        +Parameters
    }

    Interface <|-- Intan_RHX
    Intan_RHX "1" o-- "1" Module : 'RHX'

    note for Intan_RHX "A parameter's Name IS the RHX command word — get_parameter sends `get <Name>` directly. There is no descriptor scan and no hardware-name indirection."
```

## The RHX command grammar, and what it forces

Three properties of the TCP command interface shape the implementation:

- **`get` answers; `set` and `execute` do not.** A `get` returns `Return: <Name> <value>`; a `set` or `execute` replies **only on a syntax error** and is otherwise silent. Waiting for a reply after one would block until timeout — so writes here are **fire-and-forget**, and confirmation is done by polling `get` where it matters (`runmode`).
- **Values may not contain spaces.** The grammar allows exactly two words after `set`, so `filename.path`, `filename.basefilename`, and the settings-file path must be space-free. Paths use forward slashes, and both path setters normalize backslashes and reject embedded spaces on assignment rather than at send time.
- **`filename.*` and `loadsettingsfile` have no effect while the board is running.** The board is forced to Stop before either is sent.

`drainStale_` runs before every command, discarding any unsolicited response — which on this interface means a previously rejected command's error reply, arriving late.

## Protocol-level versus per-machine configuration

The split matters because one half travels in the `.eprot` and the other does not:

| Property | Serialized into `.eprot`? | Source of truth at connect |
|---|---|---|
| `SettingsFile` | ✔ (edited in ProtocolDesigner) | Loaded **into** RHX |
| `SamplingRate` | ✔ | The **hardware** — validated against the declaration, warns on a mismatch |
| `ControllerType` | ✔ | The **hardware** — `get type` wins and overwrites the declared value |
| `RecordingRootDir` | ✘ | Seeded by RunExpt from the `ep_RunExpt_Intan` preference group |

These are deliberately plain properties, **not `hw.Parameter`s**: they configure the acquisition software rather than varying per trial.

`ControllerType` gates two behaviors — `.rhs` versus `.rhd` file naming, and whether manual stim triggers are valid at all. `isStimRecord_` caches `strcmpi(ControllerType, 'ControllerStimRecord')`, and `trigger` warns **once** (a latch, not per trial) on a controller that cannot stim.

## Properties

| Property | Default | Role |
|---|---|---|
| `Type` | `"Intan_RHX"`, Constant | The `.eprot` serialization key |
| `Host`, `Port` | `'127.0.0.1'`, `5000` | The RHX command server |
| `Timeout` | `5` | TCP read/write timeout, seconds |
| `IsConnected` | `false` | Plain property; true while the socket is open |
| `Module` | one, `'RHX'` | Created at connect if absent |
| `mode` | | Maps to RHX `runmode`, cached in `modeCache_` |
| `ActiveSamplingRate` | `0` | Read back from RHX at connect |
| `ActiveFileTimestamp` | `''` | RHX's `_YYMMDD_HHMMSS` suffix for the active file |
| `ActiveRecordingFile` | `''` | Best-effort full path, assembled after recording starts |
| `ModeChangeTimeout` | `2` s | How long to confirm a `runmode` change |
| `ModePollInterval` | `0.25` s | Minimum between live `runmode` queries |
| `SettingsLoadWait` | `5` s | Pause after `loadsettingsfile` |

The three timing knobs are public so tests can shorten them.

## Parameters

There is **no descriptor scan**. A parameter's `Name` is used directly as the RHX command word — `get_parameter` sends `get <lower(Name)>` and `set_parameter` sends `set <lower(Name)> <value>` — so the parameter table is authored in the Protocol Designer against the RHX command reference.

A trigger parameter names its stim key in `UserData.TriggerKey`; `trigger` issues `execute manualstimtriggerpulse <key>`.

## `prepareRecording(runtime)`

The one `hw.Interface` optional hook this backend overrides. RunExpt calls it on every interface immediately before the mode write, while hardware is still stopped.

It points RHX at **subject 1's reserved data file** (`runtime.SessionDataFilename(1)`), mirroring the webcam recorder, so the `.rhd` pairs by prefix with the `.mat` and the `.ts`. The board is forced to Stop first — required because RHX ignores `filename.*` while running, and useful because it also prevents an operator-started recording from being silently adopted by `mode`'s `AbortSet`.

`deriveRecordingTarget_` splits the data filename into `<root>/<subject folder>` and a base name, with forward slashes throughout.

## `selfTest`

| Check | What it does |
|---|---|
| **Command server reachable** | A 1 s `tcpclient` probe to `Host:Port`, discarded immediately |
| **Recording root** | Path exists, contains no spaces. **Skipped with an explanation when RHX runs on another machine** — `isLocalHost_` decides |
| **Settings file** | Same, and must exist |
| **Board query** (invasive) | Connects, reports run mode, sample rate, controller type, and module count; restores the state it found |

The remote-host case is why the path checks report rather than fail: a path that is perfectly valid on the acquisition PC is not visible from the rig PC, and treating that as an error would make every two-machine setup fail its pre-flight.

## Defaults that are decisions

- **`Host` defaults to `127.0.0.1`.** The common setup is RHX and MATLAB on one machine; the two-machine case is what `isLocalHost_` exists for.
- **`SamplingRate = 0` means "unspecified"**, so a protocol that never declared a rate does not produce a spurious mismatch warning.
- **The hardware wins over the protocol** for sample rate and controller type. A protocol carries an *expectation*; the rack carries the truth, and a mismatch is worth a message but not a refusal.
- **`Timeout = 5` s, longer than the serial backends'.** A `get` may wait on RHX's own UI thread.
- **`RecordingRootDir` is not serialized.** A recording root is a property of the machine, not of the study — putting it in the `.eprot` would send one rig's drive letter to every other rig.
- **`trigger` warns once and continues** on a non-stim controller rather than erroring: a protocol shared between a Record rig and a Stim/Record rig should still run on both.

## Usage

```matlab
I = hw.Intan_RHX();                                   % localhost:5000
I = hw.Intan_RHX('rhx-pc', 5000, Timeout=5);
I = hw.Intan_RHX('localhost', 5000, Connect=false);   % offline round trip

I.SettingsFile = 'C:/rig/intan/32ch.xml';             % forward slashes, no spaces
I.connect();

disp(I.ActiveSamplingRate)
I.mode = hw.DeviceState.Record;                       % confirmed by polling runmode
disp(I.ActiveRecordingFile)
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract and the `prepareRecording` hook
- [[hw.VlcRecorder Class Reference|hw.VlcRecorder-Class-Reference]] — the other recorder named off the session data file
- [[Video-and-Peripherals]], [[Data-and-Save-Functions]], [[RunExpt-SelfTest]]
- Repo doc: [hw_Intan_RHX.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Intan_RHX.md)
