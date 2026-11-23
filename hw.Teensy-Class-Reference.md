# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Teensy` Class Reference

🚧 The backend for a Teensy 4.x microcontroller running the EPsychTeensy firmware, over USB serial: [obj/+hw/@Teensy/Teensy.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Teensy/Teensy.m). **Under development.**

This page is the class card. For the state-machine programs the board runs, read [[Teensy-Program-Model]] and [[Teensy-Trial-Designer]].

## Table of contents

- [Class diagram](#class-diagram)
- [What the board owns](#what-the-board-owns)
- [The wire protocol](#the-wire-protocol)
- [Properties](#properties)
- [Parameter I/O](#parameter-io)
- [Write coalescing and the read snapshot](#write-coalescing-and-the-read-snapshot)
- [Events and clock sync](#events-and-clock-sync)
- [Programs on the board](#programs-on-the-board)
- [The transport seam](#the-transport-seam)
- [Discovery](#discovery)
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
    }

    class Teensy {
        +Port
        +BaudRate
        +Timeout
        +HW
        +AutoDetect
        +DeviceSerial
        +BootDelay
        +ModePollInterval
        +SnapshotInterval
        +CoalesceWrites
        +IsConnected
        +Module
        +mode
        +FirmwareVersion
        +BoardType
        +ProtocolVersion
        +BoxIDs
        +ClockOffset
        +ClockUncertainty
        +Type
        #linkReady_
        #snapshot_
        #pendingWrites_
        #eventBuffer_
        +connect()
        +disconnect()
        +get_parameter(name, options)
        +set_parameter(name, value)
        +trigger(name)
        +flushWrites()
        +snapshotInvalidate()
        +drainEvents()
        +syncClock(nSamples)
        +sendProgramBlock(lines)
        +readProgramBlock()
        +selfTest(Invasive)
        +readHardwareParameters(module, Mode)
        +canReadHardwareParameters(module)
        +setModules(modules)
        +getCreationSpec()$
        +findBoardPort(options)$
        #setup_interface()
        #populateModuleParametersFromDescriptor(module, lines, options)
        -transact_(cmd)
        -transactBlock_(cmd, blockName)
        -refreshSnapshot_()
    }

    class Module {
        +Parameters
    }
    class Compiler

    Interface <|-- Teensy
    Teensy "1" o-- "1" Module : built from the board's own descriptor
    Compiler ..> Teensy : teensy.Compiler uploads via sendProgramBlock

    note for Teensy "PROTOCOL_VERSION = 1 and MAX_LINE_LENGTH = 240 must stay in sync with firmware/EPsychTeensy (Config.h LINE_BUFFER_LEN)."
```

## What the board owns

The board owns the **millisecond-scale parts of a trial** — debounced input detection, output pulse timing, and optionally the trial contingency itself — so response latencies do not inherit MATLAB timer jitter. That division is the reason this backend exists rather than a digital-I/O interface: what runs on the Teensy is not merely fast, it is off the host's scheduler entirely.

The contingency itself is authored as a state table by `teensy.Program` ([[Teensy-Program-Model]]) and compiled by `teensy.Compiler` into the wire records documented in [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md). This class is the transport underneath that.

## The wire protocol

Newline-terminated ASCII, and three properties shape everything above it:

- **Every command produces exactly ONE reply line, or a BEGIN/END block.** The firmware never emits unsolicited output, which is what keeps the synchronous request/response model valid — and what makes this backend fundamentally simpler than [[hw.Bpod|hw.Bpod-Class-Reference]], whose device is a push stream.
- **Input events are timestamped on-device to the microsecond but DELIVERED by polling.** `SNAP` carries latched state for the per-tick poll; `EVT?` drains the precise timestamped history.
- **Values may not contain spaces** — the `SETM` grammar is space-delimited — so arrays are comma-separated with no spaces.

`connect()` **warns on a protocol major mismatch** rather than failing, because a mismatched grammar fails as garbled replies rather than as a clean error, and saying so early is the only useful diagnosis.

## Properties

### Connection

| Property | Default | Note |
|---|---|---|
| `Port` | `''` | e.g. `'COM6'` or `'/dev/ttyACM0'` |
| `BaudRate` | `115200` | **Nominal only** — USB CDC ignores it |
| `Timeout` | `1` s | Transaction timeout |
| `AutoDetect` | `false` | Scan ports for a board by its boot greeting |
| `DeviceSerial` | `''` | Expected serial, to disambiguate during `AutoDetect` |
| `BootDelay` | `1.5` s | A native-USB Teensy re-enumerates when the port opens; commands sent before it finishes are **silently lost** |
| `IsConnected` | Dependent | Port open **and** the board handshook (`ID EPsychTeensy`) |

### Reported by the board at connect

`FirmwareVersion`, `BoardType`, `ProtocolVersion`, and `BoxIDs` — the last being the box identifiers the firmware serves, which is how one board fronts several subject stations.

### Timing knobs

| Property | Default | Role |
|---|---|---|
| `SnapshotInterval` | `0.005` s | TTL on the batched read cache |
| `ModePollInterval` | `0.25` s | Minimum between live mode queries |
| `CoalesceWrites` | `true` | Batch writes and flush at the next trigger or read |

### Constants

`PROTOCOL_VERSION = 1` and `MAX_LINE_LENGTH = 240`. The second must stay in sync with `LINE_BUFFER_LEN` in `firmware/EPsychTeensy/Config.h` — `flushWrites` chunks `SETM` below it.

## Parameter I/O

A parameter resolves to a **wire name** through `hw.Interface.getHardwareParameterName`, so display names stay editable. Values are formatted by `formatValue_` — integers as `%d`, floats as `%.6g`, arrays comma-joined — and parsed back by `parseValue_`.

| Method | Wire command |
|---|---|
| `get_parameter` | `SNAP` (cached), falling back to `GET <wire>` for a parameter the snapshot does not carry |
| `set_parameter` | `SETM name=value ...` when coalescing, `SET <wire> <value>` otherwise |
| `trigger` | `TRG <wire>` |

`get_parameter` defaults to `includeInvisible = true`, unlike the base class — the board's own state is largely invisible parameters, and a read of one is not an unusual request here. Given several parameters it returns a cell in the order asked, served from one `SNAP`, which is exactly the shape [[hw.ReadPlan|hw.ReadPlan-Class-Reference]] batches: the trial-end sweep is one round trip however many parameters it reads.

While disconnected, reads serve each parameter's stored value and writes are no-ops (`hw.Parameter.set.Value` has already stored the value), so a protocol can be edited and previewed with no board attached. A `stimgen.StimType` value is logged at debug level and kept host-side: the `SETM` grammar has no representation for a waveform and the firmware has no waveform output.

Every failure is logged through `vprintf(0,1,...)` and the call continues; a garbled reply must not abort trial dispatch.

This backend does not override `hw.Interface.holdsValue`, so `SkipUnchangedWrites` never skips one of its writes; coalescing already collapses a dispatch's writes into one `SETM`.

## Write coalescing and the read snapshot

Both exist for the same reason — the runtime touches this interface many times per tick, and each round trip is real latency.

**Coalescing.** The runtime dispatches a trial as `reset → k writes → trigger`. With `CoalesceWrites` on, the writes queue and the flush lands exactly at the trigger, collapsing *k* round trips into one. Every tick also performs a read, so worst-case unflushed latency is one tick. `queueWrite_` replaces a pending write to the same wire rather than appending, so a value written twice in one trial goes out once.

**The snapshot.** One `SNAP` fills a `wire → value` cache with a 5 ms TTL, sized well under the runtime's 10 ms tick so a fresh tick always re-polls. If a trial-end sweep outlives the TTL, the sweep spans two `SNAP`s — which is **harmless here**, because the firmware latches trial results when it raises `TrialComplete` and holds them until the next `ResetTrig`, so both snapshots report the same values.

`flushWrites()` and `snapshotInvalidate()` are public so a paradigm can force either at a point of its own choosing.

## Events and clock sync

| Method | Role |
|---|---|
| `drainEvents()` | Flushes writes, drains `EVT?`, and returns an `N x 3` array of `[boardMicros, channelIndex, value]`. Channel indices are resolved against `channelMap_`, and an event for an unknown channel is dropped |
| `syncClock(nSamples)` | Brackets each `SYNC` with a host timestamp, `nSamples` times (default 11), and keeps the exchange with the **shortest round trip** — the same best-of rule NTP uses, because the minimum round trip is the least contaminated by USB scheduling. Sets `ClockOffset` (seconds to add to `boardMicros/1e6` to reach posix time) and `ClockUncertainty` (half the best round trip) |

`ClockUncertainty` starts at `inf`, so an un-synced interface reports honestly rather than claiming a perfect clock.

## Programs on the board

| Method | Role |
|---|---|
| `sendProgramBlock(lines)` | Upload a compiled trial-contingency program (`teensy.Compiler` output). `PROG BEGIN`/`PROG END` framing is added when absent. The firmware acknowledges **every line** with `OK` or `ERR`, which keeps the one-reply-per-command invariant and lets `[ok, msg]` name the exact record that failed rather than only that the block was rejected |
| `readProgramBlock()` | Read back the program the board holds, as the same record stream. `teensy.Compiler.decompile` turns it into a `teensy.Program`, which is how the designer answers "what is actually running on this board" rather than "what is in this file". Empty when nothing is loaded or the board is disconnected |

Both are written against the protected transport seam below rather than the private transaction helpers, so the test double exercises them unchanged.

## The transport seam

`openPort_`, `closePort_`, `writeLine_`, `bytesAvailable_`, `readLine_`, and `flushInput_` are protected wrappers around the `serialport` object, and the protected state (`linkReady_`, `snapshot_`, `pendingWrites_`, ...) is reachable for the same reason: a test subclass ([`tmp/Teensy_Mock.m`](https://github.com/dstolz/epsych2/blob/master/tmp/Teensy_Mock.m)) simulates the firmware with no board and no hardware support package. `readLine_` returns `''` on a timeout rather than throwing. `IsConnected` checks `isvalid(HW)` only when `HW` is a handle, because the mock may park a non-handle there.

## Discovery

Follows the "configure, then scan" model of [[hw.TDT_RPcox|hw.TDT_RPcox-Class-Reference]]: **the port comes from the caller, the parameter list comes from the device**. `setup_interface` opens the port, waits out `BootDelay`, flushes, handshakes with `ID?`, and then builds the module from the board's own descriptor.

`linkReady_` is set true *before* the handshake, because it gates every transaction and the handshake has to be able to issue one. A failed handshake clears it, closes the port, and throws `hw:Teensy:BadHandshake`.

`hw.Teensy.findBoardPort` probes each available port: open, set LF terminator, wait out the boot delay, send `ID?`, and compare — optionally against `DeviceSerial`, so a rig with two boards picks the right one. `hw:Teensy:NoDevice` names the three things that are usually wrong (cable, firmware, a serial terminal holding the port).

## `selfTest`

| Check | Reports |
|---|---|
| **Teensy Port** | `info` when `AutoDetect` is on with no port set, `fail` when neither a port nor `AutoDetect` is configured, `pass` when the configured port is present (or the interface is connected), `fail` when it is not — with the available ports as detail. Makes no hardware call |
| **Teensy Handshake** | `skip` without an invasive pass; otherwise connects, reports firmware and protocol version, `warn`s on a protocol mismatch, and restores the connection state it found |

## Defaults that are decisions

- **`CoalesceWrites` defaults to `true`.** The latency it removes is on the critical path of every trial, and its worst case — one tick of staleness — is bounded by a read that happens every tick anyway.
- **`SnapshotInterval` is 5 ms against a 10 ms tick.** Half the tick is what guarantees a fresh tick re-polls rather than serving the previous one's data.
- **`BootDelay = 1.5` s.** Shorter and the handshake races USB re-enumeration; it is public so tests can shorten it deliberately.
- **A protocol-version mismatch warns rather than throws.** A minor firmware revision is usually compatible, and refusing to connect would strand a rig over a version number.
- **`BaudRate` is kept as a property despite being ignored.** It is part of `serialport`'s signature and of the creation spec, and removing it would change saved protocols.

## Usage

```matlab
I = hw.Teensy('COM6');
I = hw.Teensy('', AutoDetect=true, DeviceSerial='12345678');
I = hw.Teensy('COM6', Connect=false);        % offline round trip

I.set_parameter('RewardDur', 50);            % queued
I.trigger('StartTrial');                     % flushed here, one round trip

E = I.drainEvents();                         % [boardMicros, channel, value]
[off, unc] = I.syncClock();                  % board clock -> host clock

disp(I.FirmwareVersion)
disp(I.BoxIDs)
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract this implements
- [[hw.Bpod Class Reference|hw.Bpod-Class-Reference]] — the other on-device state machine, and the opposite transport model
- [[Teensy-Program-Model]], [[Teensy-Trial-Designer]] — what runs on the board
- [[Hardware-Abstraction-Layer]], [[RunExpt-SelfTest]]
- Repo docs: [hw_Teensy.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy.md), [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md)
