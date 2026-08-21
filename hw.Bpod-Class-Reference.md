# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Bpod` Class Reference

🚧 The backend for a Bpod 0.5/0.6 behavioral state machine, speaking the Arduino Due firmware's byte protocol directly: [obj/+hw/@Bpod/Bpod.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Bpod/Bpod.m). **Under development.**

This page is the class card. For the long-form rationale — including the animal-welfare note — read the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Why the Bpod MATLAB layer is never loaded](#why-the-bpod-matlab-layer-is-never-loaded)
- [The byte pump](#the-byte-pump)
- [Properties](#properties)
- [The parameter table](#the-parameter-table)
- [State matrix authoring](#state-matrix-authoring)
- [Immediate mode and the output shadow](#immediate-mode-and-the-output-shadow)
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
        +prepareRecording(runtime)
    }

    class Bpod {
        +Port
        +Timeout
        +HW
        +AutoDetect
        +BoxID
        +StateMatrixFcn
        +BootDelay
        +SnapshotInterval
        +MaxMessagesPerPump
        +EpilogueTimeout
        +MaxTrialSeconds
        +IsConnected
        +Module
        +mode
        +FirmwareBuild
        +StateNames
        +Type
        #linkReady_
        #valves_
        #rxBuf_
        #matrixRunning_
        +connect()
        +disconnect()
        +get_parameter(name, options)
        +set_parameter(name, value)
        +trigger(name)
        +pump()
        +newStateMatrix()
        +addState(varargin)
        +setGlobalTimer(sma, n, dur)
        +setGlobalCounter(sma, n, event, thr)
        +sendStateMatrix(sma)
        +abortMatrix()
        +sendSoftCode(code)
        +flushOutputs(options)
        +prepareRecording(runtime)
        +usesStateMatrix()
        +selfTest(Invasive)
        +getCreationSpec()$
        +findBoardPort(options)$
        #setup_interface()
        #populateModule_(module, options)
        #pump_()
        #finalizeTrial_(timestamps, hdr)
        #compileMatrix_()
        #readInput_(kind, index)
    }

    class Module {
        +Parameters
    }

    Interface <|-- Bpod
    Bpod "1" o-- "1" Module : one, fixed parameter table

    note for Bpod "RESULT_PARAMETERS is a FROZEN field set — populateModule_ creates exactly these, pump_ publishes exactly these, get_parameter serves exactly these. A name that drifts between the three reads NaN forever and still lands in DATA."
```

## Why the Bpod MATLAB layer is never loaded

`c:\src\Bpod` is not on the path and is never called. Its MATLAB layer requires a `global BpodSystem`, opens a splash screen and an 800×400 console figure, and its `RunStateMatrix` **blocks in a `while` loop until the trial ends**. None of that survives inside a 10 ms timer callback.

The firmware, however, does not require any of it. After `'R'` the device is a **push stream**: it emits framed messages `[1 nEvents ev...]` unsolicited from its 100 µs timer ISR. MATLAB is never required to block — `RunStateMatrix`'s busy-wait is a consumer convention, not a hardware requirement. `pump()` replaces it.

## The byte pump

`pump_` is the parser, called from `get.mode` (so every runtime tick drains the stream) and exposed publicly as `pump()`. It is **resumable**: it parses greedily from the front of `rxBuf_` and returns the instant a partial message sits at the head, so a message split across ticks decodes identically to one that arrived whole.

The end of a matrix is the framed sentinel `[1 1 255]`, followed by a fixed 10-byte epilogue header (`uint32 trialStartMs`, `uint32 matrixStartUs`, `uint16 nEvents`) and then `uint32 × nEvents` timestamps.

Four guards keep a stream problem from becoming a frozen session:

| Guard | Default | Protects against |
|---|---|---|
| `MaxMessagesPerPump` | `64` | A trial that floods events letting one tick run long enough to starve the session |
| `EpilogueTimeout` | `2` s | The epilogue is length-prefixed but **unframed**, so one lost byte would leave the parser waiting forever with `x_TrialComplete_` stuck at 0 and no error. On expiry the trial force-completes with `Aborted = true` |
| `MaxTrialSeconds` | `3600` | A matrix that never reaches an exit state |
| `pumping_` | — | Re-entrancy, released by `onCleanup` |

### The `'I'` interlock

`'I'` (read input line) answers with a **bare, unframed byte** from the same ISR that streams framed messages. Issuing it mid-trial desynchronizes the entire event stream, and the protocol has **no CRC, sequence number, or resync marker** — there is no recovery. `readInput_` is interlocked against a live matrix.

> ⚠️ Do not remove that interlock. There is no way to detect the desync afterwards, so the damage is silent.

### Outputs are forced low on teardown

The firmware resets valves, PWM, BNC, and wire **only** on a clean matrix end or on `'X'`. A MATLAB error mid-trial leaves outputs energized, so both `close_interface` and `delete` force them low. This is an animal-welfare requirement, not tidiness — see the repo doc.

### Event and timestamp counts can legitimately disagree

The device silently stops recording timestamps past 10 000 events (`MAX_TIMESTAMPS`) while the state machine keeps running. `EventCountMismatch` is a reported result rather than an error.

## Properties

| Property | Default | Role |
|---|---|---|
| `Type` | `"Bpod"`, Constant | The `.eprot` serialization key |
| `Port`, `Timeout`, `AutoDetect` | `''`, `1` s, `false` | Connection. `AutoDetect` probes with the `'6'` handshake |
| `BoxID` | `1` | The subject box served; names the `x_*_N` triggers |
| `StateMatrixFcn` | `''` | Builder `sma = f(iface, P)`. **Blank runs in immediate I/O mode** — `usesStateMatrix()` is that test |
| `BootDelay` | `1.5` s | The Due re-enumerates when the port opens |
| `SnapshotInterval` | `0.005` s | TTL on cached input reads, under the runtime's 10 ms tick |
| `IsConnected` | Dependent | Port open and firmware handshook |
| `FirmwareBuild` | `0` | Build number reported by `'F'` at connect |
| `StateNames` | `{}` | Manifest-ordered names of the live matrix |

> `StateNames` is **add order after `sendStateMatrix` permutes it**, not declaration order — and event-stream state indices refer to *that* ordering. Reading a state code against declaration order gives the wrong state name.

Constants: `BAUD_RATE = 115200` (fixed by the firmware's SerialUSB), `TICK_HZ = 10000` (Timer3's 100 µs tick), `MAX_STATES = 128`, `MAX_TIMESTAMPS = 10000`.

## The parameter table

Bpod 0.5/0.6 has **no descriptor opcode** — unlike [[hw.Teensy|hw.Teensy-Class-Reference]], the firmware cannot be asked what it exposes. `populateModule_` is therefore a literal transcription of the board (8 behavior ports with an IR beam and an LED each, 2 BNC in / 2 out, 4 wire in / 4 out, 8 valves, 2 hardware serial channels) plus the fixed per-trial record. Nothing in it touches the serial port, so the whole table is built offline by the Protocol Designer and by a protocol restored from disk with no board attached.

### The Visible/Access matrix

This file carries the canonical derivation of the two filters that every backend's parameter table is laid out against:

```text
trial table = Visible && Access ~= 'Read'                         (Protocol.compile_internal)
DATA sweep  = Visible && ~isTrigger && Access ~= 'Write'          (ep_TimerFcn_RunTime)
```

| Setting | Meaning here |
|---|---|
| `Visible = false` | Operator-facing only — never compiled into a trial, never in `DATA`. Every immediate I/O line, both serial channels, all 14 inputs, the three `x_*_<Box>` trial triggers |
| `Visible = true, Access = 'Any'` | Trial **config**: a trial-table column *and* a `DATA` field |
| `Visible = true, Access = 'Read'` | Trial **result**: a `DATA` field only; `'Read'` is what keeps it out of the trial table |

Flipping a `Visible` flag silently moves a parameter between consumers rather than producing an error.

### `RESULT_PARAMETERS` is frozen

```matlab
{'RespCode','RespLatency','nStatesVisited','LastStateCode','LastStateName', ...
 'TrialStartTimestamp','TrialDuration_Actual','Aborted','LastSoftCode', ...
 'EventCountMismatch','StateCodes','StateTimestamps','EventCodes','EventTimestamps'}
```

The runtime stores each trial with `RUNTIME.TRIALS(i).DATA(k) = data`, which throws *"Subscripted assignment between dissimilar structures"* the moment one trial reports a different field set than another. So every result must exist on **every** trial and report `NaN`/`0` when the matrix never visited the state that would have produced it — and **no `Min` is placed on a result**, so a `NaN` sentinel cannot be clamped to `0`.

The list is repeated in three places (creation, publication, service) on purpose: a name that drifts between them reads `NaN` forever and still lands in `DATA`, so the session records a full-looking result set of nothing.

### Merge is the default

`populateModule_(module, Mode='merge')` adds only parameters whose hardware name is not already present, leaving every existing `hw.Parameter` handle — and the trial levels an operator authored into it — untouched. That is what makes `setup_interface` safe on every reconnect and what lets a restored protocol keep its authored levels. `'replace'` discards and rebuilds.

## State matrix authoring

Ported from Bpod's own API so existing paradigm code reads the same, minus the global:

```matlab
sma = I.newStateMatrix();
sma = I.addState(sma, 'Name','WaitForPoke', ...
                 'Timer', 0, ...
                 'StateChangeConditions', {'Port1In','Reward','Tup','ITI'}, ...
                 'OutputActions', {'PWM1', 255});
sma = I.setGlobalTimer(sma, 1, 2.5);
sma = I.setGlobalCounter(sma, 1, 'Port1In', 10);
I.sendStateMatrix(sma);
```

`EVENT_NAMES` and `OUTPUT_ACTION_NAMES` are mirrored verbatim from `BpodObject.m` so `addState` validates without the global. `compileMatrix_` memoizes: skipping an unchanged re-upload reduces trial start to a single `'R'` byte.

## Immediate mode and the output shadow

With `StateMatrixFcn` blank the interface runs in **immediate I/O mode** — outputs are written and inputs read directly, with no matrix.

Bpod's own `ManualOverride` is never used: it is toggle-only, mutates `HardwareState`, disables sibling GUI buttons, and reads three of its data bytes out of console edit boxes. Instead this class keeps an **absolute local shadow** (`valves_`, `pwm_`, `bncOut_`, `wireOut_`) and always emits a full mask through `writeOutputs_`. `flushOutputs` forces the shadow out; `resetShadow_` zeroes it.

`abortMatrix()` sends `'X'` (which also resets outputs), and `sendSoftCode(code)` injects a soft-code event.

## Defaults that are decisions

- **`StateMatrixFcn` blank means immediate mode**, not "no configuration yet". A rig doing simple gated I/O never needs a matrix, and requiring an empty one would be ceremony.
- **`EpilogueTimeout = 2` s force-completes with `Aborted = true`** rather than erroring. A frozen session at a trial boundary with no message is the worse failure; a marked abort is recoverable and visible in `DATA`.
- **`MaxMessagesPerPump = 64`.** Bounded work per tick keeps a noisy trial from starving everything else in the session.
- **`BoxID` defaults to `1`** and names the `x_*_N` triggers, so a single-box rig needs no configuration.
- **No `Min` on any result parameter.** Clamping is `hw.Parameter`'s normal behavior, and here it would turn a "did not happen" sentinel into a plausible zero.
- **The parameter table is transcribed, not discovered.** The firmware cannot be asked, so the table has to be authored — and the cost is that a firmware change is a code change here.

## Usage

```matlab
I = hw.Bpod('COM3');
I = hw.Bpod('', AutoDetect=true, BoxID=1);
I = hw.Bpod('COM3', Connect=false);          % offline round trip

% Immediate mode
I.set_parameter('Valve1', 1);
I.flushOutputs();
poked = I.get_parameter('Port1In');

% State-machine mode
I.StateMatrixFcn = 'myParadigmMatrix';
sma = feval(I.StateMatrixFcn, I, P);
I.sendStateMatrix(sma);
I.trigger('x_NewTrial_1');
% ... the runtime's ticks drain the stream through get.mode -> pump_ ...
disp(I.get_parameter('RespLatency'))
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the contract this implements
- [[hw.Teensy Class Reference|hw.Teensy-Class-Reference]] — the other on-device state machine, with a request/response transport instead of a push stream
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — the Visible/Access matrix derived in this class
- [[Hardware-Abstraction-Layer]], [[Trial-Lifecycle]], [[Data-and-Save-Functions]]
- Repo doc: [hw_Bpod.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Bpod.md)
