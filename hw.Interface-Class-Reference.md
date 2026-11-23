# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Interface` Class Reference

Member-by-member reference for the abstract base class every EPsych hardware backend inherits: [obj/+hw/@Interface/Interface.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Interface/Interface.m).

This page is the class card — what is abstract, what is inherited, what the defaults mean. For how the layer fits together conceptually, read [[Hardware-Abstraction-Layer]] first; to author a backend step by step, follow [[Writing-a-Hardware-Backend]].

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [What a subclass must define](#what-a-subclass-must-define)
- [Properties the base class carries](#properties-the-base-class-carries)
- [Trial-loop I/O settings](#trial-loop-io-settings)
- [Discovery and parameter helpers](#discovery-and-parameter-helpers)
- [Optional hooks and their defaults](#optional-hooks-and-their-defaults)
- [Protected helpers](#protected-helpers)
- [Static helpers](#static-helpers)
- [Concrete subclasses](#concrete-subclasses)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix for legibility. `*` marks an abstract member, `$` a static one, `#` a protected one.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +Module
        +Type
        +mode
        +IsConnected
        +Runtime
        +RunOffline
        +SkipUnchangedStimulus
        +SkipUnchangedWrites
        +DeviceEpoch
        +InDispatch
        +connect()*
        +get_parameter(name)*
        +set_parameter(name, value)*
        +trigger(name)*
        #setup_interface()*
        #close_interface()*
        +getCreationSpec()$
        +add_parameter(name, value)
        +all_parameters(options)
        +filter_parameters(property, value)
        +find_parameter(name)
        +displayLabel()
        +resetSession(runtime)
        +prepareRecording(runtime)
        +ioReady()
        +holdsValue(p, deviceValue, value)
        +invalidateDeviceValues()
        +selfTest(Invasive)
        +connectionRecoveryLabel()
        +recoverConnection(fig)
        +canRunOffline()
        +parameterCapacity(P)
        +isSimulated()
        +transferContext()
        +canReadHardwareParameters(module)
        +readHardwareParameters(module, Mode)
        #resetParametersToDesign_()
        #stimulusOnDevice_(key, samples)
        +selfTestResult(name, status, summary)$
        +transferContextRecord()$
        +stimulusPayload(stim, Fs)$
        +holdPulse(seconds)$
    }

    class Module
    class Parameter
    class InterfaceSpec
    class InterfaceSpecOption
    class DeviceState {
        <<enumeration>>
    }
    class ReadPlan

    Interface "1" o-- "1..*" Module : owns
    Module "1" o-- "0..*" Parameter : owns
    Parameter --> Module : back-reference
    Interface ..> InterfaceSpec : getCreationSpec returns
    InterfaceSpec "1" o-- "0..*" InterfaceSpecOption : one per constructor option
    Interface ..> DeviceState : mode
    ReadPlan ..> Interface : one get_parameter(array) per interface

    note for Interface "Also inherits matlab.mixin.Heterogeneous and matlab.mixin.SetGet. InDispatch is Hidden; DeviceEpoch is SetAccess protected"
```

The supporting classes are drawn empty to keep the diagram legible; their members are on their own pages — [[hw.Module|hw.Module-Class-Reference]], [[hw.Parameter|hw.Parameter-Class-Reference]], [[hw.InterfaceSpec|hw.InterfaceSpec-Class-Reference]], [[hw.InterfaceSpecOption|hw.InterfaceSpecOption-Class-Reference]], [[hw.DeviceState|hw.DeviceState-Class-Reference]], [[hw.ReadPlan|hw.ReadPlan-Class-Reference]].

The shipped backends all sit directly under the base class — the hierarchy is one level deep by design, because the abstract API is small enough that no intermediate class has yet earned its place:

```mermaid
classDiagram
    direction TB
    class Interface {
        <<abstract>>
    }
    Interface <|-- Software
    Interface <|-- TDT_RPcox
    Interface <|-- TDT_Synapse
    Interface <|-- Intan_RHX
    Interface <|-- Teensy
    Interface <|-- Bpod
    Interface <|-- NE1000
    Interface <|-- VlcRecorder
    Interface <|-- Replay
```

## Inheritance

```matlab
classdef Interface < matlab.mixin.Heterogeneous & matlab.mixin.SetGet
```

- **`matlab.mixin.Heterogeneous`** is what lets `epsych.Protocol.Interfaces` and `epsych.Runtime.Interfaces` hold a TDT rack, a pump, and a camera in one array and loop over them. It is also why `set` and `get` are declared `Sealed` in this class: MATLAB requires a common sealed implementation to dispatch a method over a heterogeneous array, so a subclass that overrode either one would make mixed arrays unusable.
- **`matlab.mixin.SetGet`** supplies the `set(obj, 'Prop', val)` / `get(obj, 'Prop')` API that GUI code uses generically.

## What a subclass must define

These are the abstract members. Omitting any one of them makes the subclass unconstructable, which is the intended failure — it happens at load time, not mid-session.

| Member | Kind | Contract |
|---|---|---|
| `Module` | property, `SetAccess = protected` | Array of `hw.Module` owned by this interface |
| `Type` | property, `Constant` | Stable identifier (`"TDT_RPcox"`, `"Teensy"`, `"NE1000"`, ...). Also the serialization key written into `.eprot` files, so renaming it orphans saved protocols |
| `mode` | property, `SetObservable`, `AbortSet` | Current [`hw.DeviceState`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/DeviceState.m). `SetObservable` is what lets GUIs listen instead of poll; `AbortSet` suppresses a notification when the state did not actually change |
| `IsConnected` | property, `Dependent`, `(1,1) logical` | True when the backend connection is ready. Dependent because the truth lives in the device handle, not in a cached flag that can go stale |
| `connect()` | method | Establish the connection; `IsConnected` reads true afterward |
| `get_parameter(name)` | method | Read one or more parameters |
| `set_parameter(name, value)` | method | Write one or more parameters; return true on success |
| `trigger(name)` | method | Fire a named hardware event |
| `setup_interface()` | method, `protected` | Allocate backend resources, build modules and parameters |
| `close_interface()` | method, `protected` | Release backend resources |
| `getCreationSpec()` | method, `Static` | Return an `hw.InterfaceSpec` describing the constructor options, so `epsych.ProtocolDesigner` can build the "Add Interface" dialog without knowing anything about this backend |

> ⚠️ **`getCreationSpec` is not the only registration site.** A new backend also has to be added to `getAvailableInterfaceSpecs`, `getInterfaceEditState`, `epsych.Protocol.toStruct`, and `epsych.Protocol.createInterfaceFromStruct_`. Missing the last one fails *silently*: saved protocols reload as `hw.Software` stubs. See [[Writing-a-Hardware-Backend]].

## Properties the base class carries

| Property | Type | Role |
|---|---|---|
| `Runtime` | handle | The owning `epsych.Runtime`, set when the interface is registered on `Runtime.Interfaces`. Backend code reaches the session through it |
| `RunOffline` | `(1,1) logical = false` | The operator chose to run this session with the backend deliberately disconnected. Set only from RunExpt's connect-failure prompt, and only for backends whose `canRunOffline` says a session without them is coherent |
| `h_listeners` | — | Storage for listener handles a backend creates, so teardown can delete them |

`RunOffline` is the one property with a non-obvious consequence: `epsych.Runtime.Interfaces` then neither connects nor asserts on that interface, but **keeps it in the array**. Removing it would take its parameters out of `dispatchNextTrial` and out of `readParameters`' type lookup, which would break trial dispatch rather than degrade it. The flag is cleared at the start of every connect pass, so the choice lasts exactly one run.

## Trial-loop I/O settings

Everything at runtime shares one MATLAB thread, and these members exist to make the trial boundary — the time from one trial ending to the next one's `NewTrial` pulse — cheaper without changing what reaches the device. None is saved with a protocol; they are set from code or, for `SkipUnchangedWrites`, from a preference at Run. The measurements behind them are in [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md).

| Member | Attributes | Default | Role |
|---|---|---|---|
| `SkipUnchangedStimulus` | public | `true` | Leave a `StimType` waveform on the device when it is, sample for sample in the device's own precision, what this interface last uploaded to the same tag. The stimulus is still regenerated on every write — a noise token that draws new samples is uploaded every time — only the transfer is left out (278 ms per second of stimulus on an RZ6). Honoured by the waveform-uploading backends (`hw.TDT_RPcox`, `hw.TDT_Synapse`). Set false for a circuit that writes into its own stimulus buffer, or a tag another program writes |
| `SkipUnchangedWrites` | public | **`false`** | During the trial loop's own dispatch, leave out the write of a parameter the device was read back holding since the trial ended. Off by default because it rests on one assumption nothing can check: that between the trial-end read and the dispatch only the host changes a parameter. RunExpt switches it on at Run when preference `EPsych/SkipUnchangedWrites` is true |
| `WritesSkipped` | `Transient`, `SetAccess = protected` | `0` | Writes left out by `SkipUnchangedWrites` |
| `DeviceEpoch` | `Transient`, `SetAccess = protected` | `0` | Counts up whenever the device may have stopped holding what was read from it. A parameter's read-back is evidence only while the epoch it was taken under still stands |
| `StimulusUploads`, `StimulusUploadsSkipped` | `Transient`, `SetAccess = protected` | `0` | Waveform uploads sent, and those left out by `SkipUnchangedStimulus` |
| `InDispatch` | `Transient`, `Hidden` | `false` | True from the ResetTrig pulse to the end of the NewTrial pulse while `epsych.Runtime.dispatchNextTrial` writes to this interface. Backends read it to leave their per-write success record to the dispatcher's one summary record — otherwise a log taking every level wrote two records per parameter per trial. Nothing but the dispatcher sets it |
| `DispatchMaySkip` | `Transient`, `Hidden` | `false` | True only inside a dispatch the trial loop asked for (`dispatchNextTrial(i, AllowSkip=true)`) on an interface with `SkipUnchangedWrites` on. `hw.Parameter.set.Value` reads it, so the first dispatch of a run, a regenerated trial, and every operator write are always sent |

A skipped write needs three things from the backend, which is why `SkipUnchangedWrites` does nothing on a backend that has not opted in:

1. **`holdsValue(p, deviceValue, value)`** answers true when writing `value` would tell the device what it was just read back holding. The default is `false`, so it doubles as the capability query. Only the backend knows what the device keeps of a value — a float32, an integer, a pump's four digits — and an override answers true only when certain, never for a trigger or an array. The protected `sameInSingle_(p, deviceValue, value)` is the ready-made answer for a device that keeps scalars in single precision (`NaN` never agrees, so it is written).
2. **`get_parameter` calls `p.noteDeviceRead(v, obj.DeviceEpoch)`** for a value the device itself returned — never a host-side fallback — while the setting is on.
3. **`invalidateDeviceValues()`** bumps `DeviceEpoch` whenever the device may no longer hold what was read: connect, close, a session reset, a mode change, a refused write. The trial loop also calls it before each trial-end sweep, so only what *that* sweep finds can excuse a write in the dispatch after it.

The waveform side has its own protected trio, for a backend that uploads a `StimType`: ask **`stimulusOnDevice_(key, samples)`** before the transfer (true, and counted, when the tag last received exactly these samples), call **`noteStimulusSent_(key, samples)`** after a successful upload (recorded even when skipping is off, so switching it on mid-session starts from what is known), and **`forgetStimulusSent_(key)`** — or with no key, every tag — whenever the device may no longer hold it. `samples` must be exactly what goes on the wire, in the device's precision; the comparison is `isequal`.

## Discovery and parameter helpers

Implemented once here, inherited by every backend — a subclass never reimplements parameter lookup.

```matlab
P = I.find_parameter("Reward");                        % name or 'Module.Param'
P = I.all_parameters(Access='Read', asStruct=true);    % struct keyed by validName
P = I.filter_parameters('Name', "Stim", testFcn=@contains);
P = I.add_parameter('PulseWidth', 5, Unit='ms', Min=0, Max=50);
```

| Method | Defaults worth knowing |
|---|---|
| `all_parameters(...)` | `includeInvisible=false`, `includeTriggers=true`, `includeArray=true`, `Access='All'`, `asStruct=false`. Triggers are *in* by default; invisible parameters are not |
| `filter_parameters(prop, value, testFcn=@isequal)` | Excludes triggers **and** invisible parameters unless asked for — the opposite trigger default from `all_parameters` |
| `find_parameter(name, ...)` | Accepts char, string, or cellstr; preserves the requested order; returns `[]` on no match and logs through `vprintf` unless `silenceParameterNotFound=true`. Short names are tried first and the qualified `Module.Param` list is built only on a miss, so resolving a whole phase file one name at a time does not rebuild that list per entry |
| `add_parameter(name, value, ...)` | Forwards to `Module.add_parameter`, so it is a convenience for single-module backends; a multi-module backend calls `add_parameter` on the module it means. `UpdateEveryTrial` and `SetOnce` carry **no** default and are forwarded only when passed, so `hw.Parameter`'s own defaulting (false for a trigger, `SetOnce` for a `Coefficient Buffer`) still applies otherwise |

## Optional hooks and their defaults

Every hook below is **concrete on the base class with a safe default**. That is the rule for this hierarchy: a new hook added as abstract would make every existing backend unconstructable overnight, so a hook a backend has not overridden must mean "this backend declines", never "assume all is well".

| Hook | Default | What overriding it buys |
|---|---|---|
| `resetSession(runtime)` | no-op | Called on every interface at the start of **every** Run and Preview, before `prepareRecording` and the mode write, while the hardware is halted. Interfaces are borrowed from the protocol and stay connected across Stop→Run (RPcoX/zBus cannot survive a delete and recreate per run), so whatever the device accumulated last run — an RPvds counter, a pump's dispensed volume — is still there. `hw.TDT_RPcox` reloads its circuits here (issue #19) and `hw.Software` resets its in-memory values; both use `resetParametersToDesign_`. Do not put once-per-run work in `set.mode` instead: `mode` is `AbortSet` against the live getter, and a freshly loaded circuit already reports Record |
| `prepareRecording(runtime)` | no-op | Called on every interface immediately before the run enters its mode, while hardware is still stopped. `hw.Intan_RHX` uses it to configure recording from the reserved session filename |
| `ioReady()` | `IsConnected` | The hot-path connection check: `hw.Parameter.get.Value` asks it before every read, and a backend asks it at the top of `get_parameter`, `set_parameter` and `trigger`. `IsConnected` stays the live truth (connect, recovery, the self-test and the benchmark ask it); this may answer from a short-lived cache — `hw.TDT_RPcox` holds it 0.25 s, because its probe is a `GetStatus` COM call per module. An override must be invalidated by everything that can change the answer: connect, disconnect, a session reset, a failed read or write |
| `holdsValue(p, deviceValue, value)` | `false` | Whether a write would be a no-op — see [Trial-loop I/O settings](#trial-loop-io-settings). The default is the capability query: no write is ever skipped |
| `selfTest(Invasive=false)` | empty result array — "provides no self-test" | Pre-flight diagnostics for [[RunExpt-SelfTest]]. The non-invasive form must not touch hardware state; the invasive form may connect and must restore what it found. Must never throw — a failed probe is a `fail` result |
| `connectionRecoveryLabel()` | `''` | The button label RunExpt offers when `connect()` throws (`hw.NE1000`: `'Select Serial Port...'`). `''` means nothing is offered, so this doubles as the capability query — there is no separate `canRecover` |
| `recoverConnection(fig)` | `false` | Let the operator fix the cause (a serial port, a host address) with `fig` as the modal parent; return true to retry. Must never throw |
| `canRunOffline()` | `false` | Whether the session is coherent with this backend disconnected. Reserve it for peripherals whose absence is visible — a reward pump on a rig being shaped by hand — never for the interface making the stimulus or taking the data |
| `parameterCapacity(P)` | `NaN` (unknown) | How many elements the device storage behind `P` holds — an RPvds tag's size (RPcox, from `PARTAG`), a Synapse array's count (from its size cache). `hw.benchmarkIO` sizes buffer writes from it so it never asks which backend it is talking to. Answer from what is already held; never add a round trip for a cached answer, never throw |
| `isSimulated()` | `false` | True only for a backend with no device behind it (`hw.Software`, `hw.Replay`). `hw.benchmarkIO` refuses a disconnected interface unless this is true, because several backends report success and serve the cached value while disconnected — timing them would report I/O that never happened |
| `transferContext()` | empty record array | One record per device link describing what an I/O time depends on and the interface does not otherwise expose — device model, link, the driver calls a buffer transfer uses and their sample format, sample rate, cycle usage. `hw.benchmarkIO` stores it so a timing can be held against a vendor figure quoted for stated conditions. Build records with `transferContextRecord`; at most one cheap device query per link; answer offline with what is known; never throw. `hw.TDT_RPcox` reports `GetCycUse` live |
| `canReadHardwareParameters(module)` | `false` | Whether parameter discovery could run right now, without side effects. GUIs use it to choose messaging before attempting a read |
| `readHardwareParameters(module, Mode)` | `[false, msg]` | Enumerate parameters from the device, circuit file, or server; backs the Protocol Designer's **Read HW Params** button. `Mode='merge'` (default) is idempotent and preserves user edits; `'replace'` rebuilds from the hardware definition |
| `displayLabel()` | `getCreationSpec().label`, falling back to the class name | The name a dialog shows a person, for whom `hw.NE1000` means nothing |

> 🔑 **A backend that sets `canRunOffline` true owes the session degraded I/O, not exceptions.** `hw.NE1000`'s transactions return a not-ok result without touching the port while disconnected, and reads serve the last value the device reported — which is what makes trial dispatch inert rather than broken.

## Protected helpers

| Method | Role |
|---|---|
| `ensureUniqueParameterNames()` | After discovery, renames any parameter whose hardware name collides with another to `Module[Index].HardwareName`. Call it before returning from `readHardwareParameters`, or name-based lookup becomes ambiguous |
| `setHardwareParameterName(parameter, hardwareName)` | Records the device's own name in `parameter.UserData.HardwareName`, so the display name can be edited without losing the wire name |
| `resetParametersToDesign_()` | Returns to `Values{1}` every writable parameter the trial dispatcher will **not** write on trial 1 — so not a Visible parameter with `UpdateEveryTrial` or `SetOnce`, which would only put a stimulus or a coefficient buffer on the wire twice. What is left is operator toggles, invisible setup values, and anything else the dispatcher never touches: exactly what otherwise carries over from run to run. Read-only parameters, triggers, and parameters with no `Values` are skipped. Assignment goes through `set.Value` (an `isRandom` parameter resets to a fresh draw), ordered by `hw.Parameter.orderByDependencies` across every interface of the owning runtime; one failure is logged, not fatal. Returns the count reset. Shared by the `resetSession` overrides |
| `sameInSingle_(p, deviceValue, value)` | A ready-made `holdsValue` for a device that keeps scalars in single precision |
| `stimulusOnDevice_`, `noteStimulusSent_`, `forgetStimulusSent_` | The `SkipUnchangedStimulus` bookkeeping — see [Trial-loop I/O settings](#trial-loop-io-settings) |

`countSkippedWrite()` is `Hidden`: `hw.Parameter.set.Value` calls it to count a write it left out.

## Static helpers

```matlab
r       = hw.Interface.selfTestResult(name, status, summary, Detail=..., Remedy=...);
r       = hw.Interface.selfTestResult();          % empty prototype
ctx     = hw.Interface.transferContextRecord(Device='RZ6', Link='GB', SampleFormat='F32');
hw.Interface.holdPulse(0.001);                    % busy-wait a trigger pulse
tf      = hw.Interface.isStimulusValue(value);
payload = hw.Interface.stimulusPayload(stim, Fs);
name    = hw.Interface.getHardwareParameterName(parameter);
tf      = hw.Interface.local_test(fcn, value, pattern);
```

- **`selfTestResult`** builds one result struct — `name`, `status` (`pass|fail|warn|info|skip`), `summary`, `detail`, `remedy` — so every backend's results concatenate and every consumer sees the same fields. Supply a `Remedy` whenever the status is `fail` or `warn`: the operator needs to know what to do, not only that something is wrong.
- **`transferContextRecord`** builds one `transferContext` record — `Module`, `Device`, `Link`, `DeviceNumber`, `SampleRate`, `CycleUsage`, `CycleUsageSource`, `WriteCall`, `ReadCall`, `SampleFormat`, `Notes` — every field defaulting to "unknown" (`''` or `NaN`), so a backend fills in only what it knows. With no arguments it returns the 1x0 prototype. `nargin` is counted in the public wrapper rather than the validated helper, because inside a function with an `arguments` block it reads 0 for a name-value-only call.
- **`holdPulse(seconds)`** holds a trigger pulse high without giving up the MATLAB thread — a busy wait on `tic`/`toc`. The hold used to be `pause`, and `pause` processes the event queue: everything a `NewData` listener had just queued was *rendered* inside the ResetTrig pulse, before a single trial parameter had been written (24 ms measured for one `uitable` change, against 1 ms for the spin), and a queued button press could run in the middle of a dispatch. The spin costs one core for the length of the pulse; graphics are drawn after the timer callback returns.
- **`isStimulusValue`** is the check every `set_parameter` needs before coercing a value to a number or a string, because a `'StimType'` parameter passes the `stimgen.StimType` object itself down to the backend. It unwraps the scalar cell that array-valued parameters arrive in.
- **`stimulusPayload`** reduces a stimulus to `Signal`, `Fs`, `N`, `Duration`, `SoundLevel`, `Class`, `DisplayName` — one struct element per stimulus. Pass the owning module's `Fs` and the waveform is regenerated at the device rate; stimgen builds `Signal` against `stim.Fs`, so a stimulus authored at one rate is the wrong duration and pitch on a device running at another. `update_signal` is then called explicitly, because the rebuild triggered by the `Fs` assignment runs inside a `PostSet` listener where MATLAB downgrades an error to a warning and leaves the stale signal in place. Calling it here is what turns that into a reportable `hw:Interface:StimulusGenerationFailed` instead of a silently wrong waveform.
- **`local_test`** normalizes a comparator's output to a logical scalar, which is what defines "a match" for `filter_parameters`: a logical scalar passes through, a numeric result (regexp indices) matches when non-empty, a cell matches when any element is non-empty.

A backend with a waveform sink handles stimuli in two lines:

```matlab
if hw.Interface.isStimulusValue(v)
    payload = hw.Interface.stimulusPayload(v, p.Module.Fs);
    e = hwHandle.write(tagName, payload.Signal);
    continue
end
```

## Concrete subclasses

| Subclass | `Type` | Talks to | Status |
|---|---|---|---|
| [[hw.Software|hw.Software-Class-Reference]] | `Software` | In-memory storage; testing, design-time parameters, StimType hosting | Stable |
| [[hw.TDT_RPcox|hw.TDT_RPcox-Class-Reference]] | `TDT_RPcox` | RPvds-based TDT devices via TDTRP / RPco.x | Stable |
| [[hw.VlcRecorder|hw.VlcRecorder-Class-Reference]] | `VlcRecorder` | A VLC process for webcam preview and recording | Stable |
| [[hw.NE1000|hw.NE1000-Class-Reference]] | `NE1000` | New Era NE-1000 syringe pump over RS-232 | Stable |
| [[hw.TDT_Synapse|hw.TDT_Synapse-Class-Reference]] | `TDT_Synapse` | TDT Synapse via the Synapse API | 🚧 Under development |
| [[hw.Intan_RHX|hw.Intan_RHX-Class-Reference]] | `Intan_RHX` | Intan RHX over its TCP command server | 🚧 Under development |
| [[hw.Teensy|hw.Teensy-Class-Reference]] | `Teensy` | Teensy 4.x over USB serial; the trial state machine runs on-device | 🚧 Under development |
| [[hw.Bpod|hw.Bpod-Class-Reference]] | `Bpod` | Bpod 0.5/0.6 over USB serial, speaking the firmware byte protocol directly | 🚧 Under development |

[[hw.Replay|hw.Replay-Class-Reference]] is a ninth subclass, deliberately absent from the four registry sites: it is built from a session snapshot for offline review and must never be offerable in the Protocol Designer.

Per-backend detail, including what each one's `selfTest` checks, is in [[Hardware-Abstraction-Layer]].

## Usage

Nothing outside `obj/+hw/` constructs an `hw.Interface` directly — the Protocol Designer builds them from `getCreationSpec`, and the runtime hands them out. Working against one looks the same whichever backend it is:

```matlab
I = hw.Software();                       % or a real backend from a loaded protocol
I.connect();

reward = I.find_parameter("Reward");
I.set_parameter("Reward", 1);
I.trigger("!StartTrial");

results = I.selfTest();                  % empty when the backend declines
if ~isempty(results)
    disp({results.name; results.status}');
end
```

Mixed-backend arrays work because of `matlab.mixin.Heterogeneous`:

```matlab
for I = RUNTIME.Interfaces          % TDT rack, pump, and camera in one array
    vprintf(1, '%s: connected=%d', I.displayLabel(), I.IsConnected)
end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[Hardware-Abstraction-Layer]] — the three-tier model, `hw.Module`, `hw.Parameter`, and the backend roster
- [[Writing-a-Hardware-Backend]] — authoring guide and the four registration sites
- [[Runtime-and-Events]], [[Trial-Lifecycle]] — how the runtime drives this layer per trial
- [[hw.ReadPlan|hw.ReadPlan-Class-Reference]] — batched reads: one `get_parameter(array)` per interface
- [[Protocol-Internals]] — how interfaces serialize into `.eprot` files
- [[RunExpt-SelfTest]] — where the `selfTest` hook surfaces
- Repo docs: [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md), [hw_benchmarkIO.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_benchmarkIO.md), [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md), [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md), [hw_Module.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Module.md), [hw_Parameter.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Parameter.md)
