# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> Hardware Abstraction Layer

How EPsych talks to hardware: the `hw.Interface` / `hw.Module` / `hw.Parameter` object model that lets protocol, runtime, and GUI code run unchanged against TDT racks, microcontrollers, or a pure-software shim. This page is for developers who consume or extend the `obj/+hw/` layer; to author a new backend, continue to [[Writing-a-Hardware-Backend]].

## Table of contents

- [The three-tier model](#the-three-tier-model)
- [The `hw.Interface` contract](#the-hwinterface-contract)
  - [When a device will not connect](#when-a-device-will-not-connect)
  - [Discovery helpers (implemented once, inherited by all backends)](#discovery-helpers-implemented-once-inherited-by-all-backends)
  - [The trial-boundary hooks](#the-trial-boundary-hooks)
- [`hw.Module`](#hwmodule)
- [`hw.Parameter`](#hwparameter)
  - [Value delegation](#value-delegation)
  - [Metadata](#metadata)
  - [Per-trial dispatch](#per-trial-dispatch)
  - [Expressions](#expressions)
- [Creation specs: `hw.InterfaceSpec` / `hw.InterfaceSpecOption`](#creation-specs-hwinterfacespec--hwinterfacespecoption)
- [`hw.DeviceState`](#hwdevicestate)
- [Concrete backends](#concrete-backends)
- [Conventions worth knowing](#conventions-worth-knowing)
- [See also](#see-also)

## The three-tier model

```mermaid
graph LR
    I["hw.Interface (abstract)<br/>connection + I/O"] -->|owns Module array| M["hw.Module<br/>parameter container"]
    M -->|owns Parameters array| P["hw.Parameter<br/>value + metadata + callbacks"]
```

- **`hw.Interface`** manages the backend connection and translates parameter reads/writes into device calls.
- **`hw.Module`** groups related parameters under a label, hardware name, and index (e.g., one RPvds circuit, one Synapse gizmo, one Teensy board).
- **`hw.Parameter`** is the uniform read/write surface everything else in EPsych uses — GUIs, the trial dispatcher, expressions, save functions.

Calling code never needs to know how a backend stores or communicates values; that is delegated to the concrete subclass. The same experiment code runs against `hw.TDT_RPcox` or `hw.Software`.

> 🔑 **`hw.Parameter` is the only surface the rest of EPsych touches.** GUIs, the trial dispatcher, expressions, and save functions all go through it — which is why swapping `hw.Software` for a TDT rack changes no experiment code. A backend's job is to make that one surface behave.

## The `hw.Interface` contract

Source: [obj/+hw/@Interface/Interface.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Interface/Interface.m), reference doc [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md). Every concrete backend defines:

| Member | Kind | Role |
|---|---|---|
| `Module` | property | Array of `hw.Module` owned by the interface |
| `Type` | constant | Stable string identifier (`'TDT_RPcox'`, `'Teensy'`, ...) — also the serialization key |
| `mode` | property | Current `hw.DeviceState` |
| `IsConnected` | dependent logical | True when the backend connection is ready |
| `connect()` | method | Establish/re-establish the backend connection |
| `setup_interface()` | protected | Allocate/connect hardware resources, build modules and parameters |
| `close_interface()` | protected | Release hardware resources |
| `trigger(name)` | method | Fire a hardware event (pulse high then low) |
| `set_parameter(name, value)` / `get_parameter(name)` | methods | Write/read one or more parameters; accept names or `hw.Parameter` handles |
| `getCreationSpec()` | static | Return an `hw.InterfaceSpec` describing constructor options for the Protocol Designer |

The base class also carries a `Runtime` property, set when the interface is registered on `epsych.Runtime.Interfaces`, giving backend code access to the owning session. It inherits `matlab.mixin.Heterogeneous` (mixed-backend arrays) and `matlab.mixin.SetGet`.

Interfaces are borrowed from the protocol and stay connected from one Run to the next, because RPcoX/zBus cannot survive a delete/recreate per run. So a fourth concrete no-op hook, **`resetSession(runtime)`**, is called on every interface at the start of every Run and Preview — before `prepareRecording` and the mode write — to clear what the device accumulated last run. `hw.TDT_RPcox` reloads its circuits there (Halt → ClearCOF → LoadCOF → Run, every return checked), because Halt/Run leave DSP memory intact and a counter tag would otherwise carry its count into the same subject's next run; `hw.Software` resets its in-memory values. Both call the protected `resetParametersToDesign_`, which returns to `Values{1}` only the writable parameters that trial 1's dispatch will *not* write, so a stimulus or coefficient buffer is not uploaded twice.

> ⚠️ **Do not put once-per-run work in `set.mode`.** `mode` is `AbortSet` against the *live* getter, and a freshly loaded circuit already reports Record, so that write is skipped. `resetSession` is the hook for it.

### When a device will not connect

A failed `connect()` at session start is **not automatically fatal**. Three hooks, each with a safe default, decide what `epsych.RunExpt` may offer the operator:

| Hook | Default | Says |
|---|---|---|
| `connectionRecoveryLabel()` | `''` | The button text for a backend-specific fix (`'Choose COM Port...'`). Empty means offer nothing — it doubles as the capability query |
| `recoverConnection()` | no-op | Runs that fix; RunExpt retries the connect afterwards |
| `canRunOffline()` | `false` | Whether **Continue without it** may be offered at all |

Accepting "continue without it" sets `RunOffline`, and `epsych.Runtime.Interfaces` then skips connect and assert for that interface but **keeps it in the array** — removing it would take its parameters out of `dispatchNextTrial` and `readParameters`. The flag is cleared on every connect pass, so the choice lasts exactly one run.

> ⚠️ **Only override `canRunOffline` for a peripheral whose absence is visible.** The reward pump qualifies: its transactions no-op while disconnected, so trial dispatch is inert rather than broken, and the operator will notice unrewarded trials immediately. Never for the interface making the stimulus or taking the data — a session that silently records nothing is worse than one that refuses to start.

`hw.NE1000` is the only backend implementing these so far: a pump that is off or on a renumbered COM port gets the operator a [[port picker|Video-and-Peripherals]] instead of ending the run.

### Discovery helpers (implemented once, inherited by all backends)

```matlab
P = I.find_parameter("Reward");                       % name or 'Module.Param'; array if ambiguous
P = I.all_parameters(Access='Read', asStruct=true);   % struct keyed by validName
P = I.filter_parameters('Name', "Stim", testFcn=@contains);
P = I.add_parameter('PulseWidth', 5, Unit='ms', Min=0, Max=50);
```

`all_parameters` excludes invisible parameters by default but *includes* triggers; `filter_parameters` excludes both unless explicitly requested. `find_parameter` accepts char/string/cell input, preserves requested order, and returns empty (with a `vprintf` warning unless `silenceParameterNotFound=true`) when nothing matches.

Two optional hooks decline by default and are overridden by capable backends:

- `selfTest(Invasive=false)` — pre-flight diagnostics consumed by `epsych.SelfTest`. Overrides must never throw and must not disturb hardware state unless `Invasive=true`. Build results with the static `hw.Interface.selfTestResult(name, status, summary, ...)` (`status`: `pass|fail|warn|info|skip`).
- `canReadHardwareParameters(module)` / `readHardwareParameters(module, Mode='merge'|'replace')` — enumerate parameters from the device, circuit file, or server; backs the Protocol Designer's **Read HW Params** button. `'merge'` (default) is idempotent and preserves user edits.

### The trial-boundary hooks

Everything at runtime shares one MATLAB thread, and on an RZ6 a raw RPcoX call is 20–40 µs while `p.Value` cost 362 µs — most of it connection probes. The device is fast; MATLAB is what a call costs. These members, all concrete with defaults that change nothing, are what a backend uses to keep the trial boundary short ([[Runtime Performance|Runtime-Performance]]):

| Member | Default | Role |
|---|---|---|
| `ioReady()` | `IsConnected` | The hot-path connection check `hw.Parameter.get.Value` and the I/O methods ask. A backend whose `IsConnected` costs a round trip may answer from a short-lived cache — `hw.TDT_RPcox` holds it 0.25 s and drops it on everything that can change the answer. `IsConnected` itself stays live. |
| `InDispatch` | — | True from the ResetTrig pulse to the end of the NewTrial pulse. A backend leaves its per-write success record out while it is set; the dispatcher logs one record for the whole trial. |
| `hw.Interface.holdPulse(dt)` | — | Holds a trigger pulse with a busy wait. A `pause` or `drawnow` there renders every pending display update inside the pulse. |
| `SkipUnchangedStimulus` | **on** | A `StimType` upload is left out when the tag was last sent the same samples in single precision (278 ms per second of stimulus on the RZ6). Backends use the protected `stimulusOnDevice_` / `noteStimulusSent_` / `forgetStimulusSent_`, and forget on connect, the `resetSession` reload, a mode write, a refused write, and any other write to the tag. |
| `SkipUnchangedWrites` | off | In the trial loop's own dispatch only, a write of what the device was read back holding since the trial ended is left out. Opt-in, because it rests on nothing but the host being the only thing that changes a parameter between the trial-end read and the dispatch. |
| `holdsValue(p, deviceValue, value)` | `false` | The backend's judgement that writing `value` is a no-op given what the device reported — single precision on the TDT backends, the four digits sent on the pump. Doubles as the capability query. A backend records its evidence with `p.noteDeviceRead(v, I.DeviceEpoch)`; `ep_TimerFcn_RunTime` retires every earlier read (`invalidateDeviceValues`) before its sweep, so nothing older can excuse a write. |

Batched reads come from **`hw.ReadPlan`**: built once over a parameter list that is read repeatedly, its `read()` hands each interface's group to that backend's `get_parameter` in one call and returns exactly what `P(k).Value` would have — same value, same class. The trial-end sweep (`Runtime.trialRecord`) and `gui.components.Parameter_Monitor` use it. Write-only, `StimType`, and `hw.Software` parameters stay on `P(k).Value`, where they are correctly served; a backend that refuses an array (a signature error, never a read failure) is demoted to per-parameter reads for good. So: **accept an `hw.Parameter` array in `get_parameter`**.

Three more concrete hooks exist so that [`hw.benchmarkIO`](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_benchmarkIO.md) — the backend-agnostic I/O timer behind RunExpt's **Utilities > Hardware > I/O Benchmark** — never branches on class:

| Hook | Default | Says |
|---|---|---|
| `parameterCapacity(P)` | `NaN` | Elements the device storage behind `P` holds — an RPvds tag's size from the `PARTAG` map (no COM call), a Synapse array's count from its size cache. Must not add a round trip for a cached answer, and must never throw. |
| `isSimulated()` | `false` | True only for `hw.Software` and `hw.Replay`. `benchmarkIO` refuses a disconnected interface unless this is true, since several backends report a write as successful while disconnected. |
| `transferContext()` | empty | One record per device link (`Device`, `Link`, `SampleRate`, `CycleUsage`, the read/write calls and sample format, ...), built with `hw.Interface.transferContextRecord(Name=Value)`. At most one cheap device query per link, an answer while disconnected, never a throw. `hw.TDT_RPcox` reports `GetCycUse` live. |

```matlab
% iface: a connected backend, e.g. RUNTIME.Interfaces(1), or one taken from a
% loaded protocol and connected by hand. Run it between sessions.
R = hw.benchmarkIO(iface);                         % defaults
R = hw.benchmarkIO(iface, Repeats=200, Warmup=10, SaveTo="D:\bench\");
R = hw.benchmarkIO(iface, ScalarWrite="Freq", Trigger=[], Buffers=["StimA" "StimB"]);
```

Ready-made protocols — an RPvds circuit exposing the benchmark's contract tags and an `hw.Software` twin with the same names — are in [examples/hw_benchmark](https://github.com/dstolz/epsych2/tree/master/examples/hw_benchmark). The result also reports the `hw.Software` floor, a backend that writes, logs and probes nothing, so `AboveFloor_s` is what the real backend adds on top. A failed round trip is a `Problems` row in the results, a red heading on the figure, and the first thing on RunExpt's status line.

## `hw.Module`

Source: [obj/+hw/@Module/Module.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Module/Module.m), reference doc [hw_Module.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Module.md), member reference [[hw.Module Class Reference|hw.Module-Class-Reference]].

```matlab
M = hw.Module(HW, Label, Name, Index);   % parent interface, display label, hardware name, index
M.Fs = 48828.125;                        % sample/update rate metadata (defaults to 1)
M.Info.RPvdsFile = 'circuit.rcx';        % backend-specific metadata goes in Info
P = M.add_parameter('Reward', 0, Unit='uL', Type='Float');
```

`add_parameter` creates the `hw.Parameter`, applies metadata options (`Description`, `Unit`, `Access`, `Type`, `Format`, `Visible`, callback enable flags, `isArray`, `isTrigger`, `isRandom`, `Min`, `Max`, ...), and appends it to `M.Parameters`. String-scalar values are converted to `char` and force `Type='String'`.

Modules also own the JSON persistence entry points `writeParametersJSON(filepath)` / `readParametersJSON(filepath)`, which round-trip parameter state (with string sentinels for `Inf`/`NaN` bounds). `PostUpdateFcnArgs` is deliberately not serialized.

## `hw.Parameter`

Source: [obj/+hw/@Parameter/Parameter.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Parameter/Parameter.m), reference doc [hw_Parameter.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Parameter.md), member reference [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]].

### Value delegation

Reading `p.Value` returns the locally stored value when the parent is `hw.Software`, when the parent is not ready for I/O (`Parent.ioReady()`), or when the `Type` is `'StimType'`; otherwise it calls `Parent.get_parameter(...)` and rethrows what the backend throws.

`p.hostValue()` is the other read: what `set.Value` last stored, with **no device I/O**. Use it to ask "did the host change this?" — a control deciding whether to refresh, a trace record — and never "what does the device hold?": a float32 tag, an integer tag and a pump's four digits all hold something else. `gui.components.Parameter_Control` uses it only to skip the read-back after a write that changed nothing.

Writing `p.Value = x` runs a fixed pipeline:

1. Throw `hw:Parameter:WriteAccessViolation` if `Access` is `'Read'` (write-only parameters read back as `NaN`)
2. `PreUpdateFcn`
3. Randomization when `isRandom` (requires finite `Min`/`Max`)
4. **`Expression` evaluation** (if non-empty) — on `String` and `StimType` parameters the result is a 1-based index into `Values` rather than the value itself
5. `EvaluatorFcn`
6. Clamp numeric values into `[Min, Max]` (per-side via `BoundsInclusive`)
7. `Parent.set_parameter(p, value)` — for every type, `'StimType'` included; the backend receives the `stimgen.StimType` object
8. `lastUpdated = now`, then `PostUpdateFcn`

> ⚠️ **Assigning `Value` is never a plain store.** The write runs an eight-step pipeline — access check, `PreUpdateFcn`, randomization, `Expression`, `EvaluatorFcn`, clamping, the backend write, `PostUpdateFcn` — so the value that lands can legitimately differ from the one you assigned. That is the whole explanation for the Parameter Debugger's amber "wrote 5.4, read 5".

Each callback has a matching enable flag (`PreUpdateFcnEnabled`, `EvaluatorFcnEnabled`, `PostUpdateFcnEnabled`) and an args cell (`...FcnArgs`), so a callback can be disabled without clearing its handle.

### Metadata

- `Access`: `'Read' | 'Write' | 'Any'` (`'Read / Write'` is also accepted and normalizes to `'Any'`).
- `Type`: `'Float' | 'Integer' | 'Boolean' | 'Buffer' | 'Coefficient Buffer' | 'String' | 'File' | 'StimType' | 'Undefined'`. `'StimType'` holds a `stimgen.StimType` object and is supported on every backend — the object itself is handed to `set_parameter`, and backends recognize it via `hw.Interface.isStimulusValue` / `hw.Interface.stimulusPayload`. See [[Stimgen-Integration]].
- `FullName` (dependent) is `'ModuleName.ParamName'`; `validName` is a MATLAB-safe identifier derived from `Name`.
- `isTrigger` marks event parameters; `p.Trigger()` delegates to `Parent.trigger(p)` and defaults `UpdateEveryTrial` to false.

### Per-trial dispatch

- `Values` holds the design-time trial levels (one cell element per level), set via `epsych.Protocol.addParameter` or the Protocol Designer, and expanded into the trials matrix by `Protocol.compile()` — see [[Protocol-Internals]].
- `UpdateEveryTrial` (default true for non-triggers): when true, the runtime trial dispatcher rewrites the parameter every trial; when false it is set once and left alone — the right choice for operator-adjusted settings that must hold mid-session. See [[Trial-Lifecycle]].

### Expressions

`p.Expression` is a single MATLAB expression (no assignments, no semicolons, no self-reference) evaluated on every write; its result becomes the effective value. The incoming value is available as `Value`, siblings in the same module by their `Name`, cross-module parameters as `ModuleName.ParamName`, and properties as `Param.Prop` / `ModuleName.Param.Prop` where `Prop` is `Min`, `Max`, `Values`, or `Value`:

```matlab
periodParam.Expression = "1000 / FrequencyHz";       % sibling reference
attParam.Expression    = "SpeakerModule.Gain - 6";   % cross-module reference
gainParam.Expression   = "Value * 0.5";              % transform the incoming value
```

On `String` and `StimType` parameters the expression *selects* instead of computing: its result is a 1-based index into `Values`, which must be a whole number inside the list. `hw.Parameter.expressionSelectsIndex` is the predicate that decides which meaning applies, and `selectValueByIndex` raises `hw:Parameter:IndexExpressionNotInteger` / `…OutOfRange` when it does not.

> ⚠️ **One column, two meanings: an expression computes on numeric rows and *selects an index* on `String`/`StimType` rows.** `hw.Parameter.expressionSelectsIndex` is the single predicate that decides which applies; out-of-range or fractional index results raise `hw:Parameter:IndexExpressionNotInteger` / `…OutOfRange`.

At runtime an Expression reads only the siblings its text names (a plain identifier scan), and it reads them from the **device**, not from `hostValue` — using the host's copy would change what the expression sees wherever a value is coerced. How the text resolved is **kept** between evaluations (`ExpressionPlan_`, the resolver's fourth output): resolving gives the same answer every trial and was most of what an Expression cost, so later evaluations rebuild the context from the kept bindings and re-read only the values. The plan is dropped the moment it stops describing the expression — different text, different sibling objects, a different number of parameters in scope, a bound parameter deleted — and a failed read falls back to the resolver. Invalidation is answered by checking identity at every use rather than by being told (`tmp/smoke_test_expression_plan.m`).

A multi-level parameter's expression is treated as a level generator already expanded by `compile()` and is *not* re-evaluated at runtime. `String` and `StimType` are exempt: their `Values` is an item list rather than a set of trial levels, so their expression stays live no matter how many items it holds. Design-time checking lives in the Protocol Designer (**Check Calculations**, **Plot Parameter Dependencies**) and programmatically in `epsych.Protocol.analyzeExpressions()`, `dryRunExpressions()`, and `dependencyGraph()`; both share the runtime evaluator core (`hw.Parameter.resolveExpressionContext` / `evalExpressionInContext`), so previews cannot drift from runtime behavior.

Serialization: `toStruct` / `fromStruct` / `toJSON` round-trip everything including `Expression`; `Inf`/`NaN` bounds use string sentinels.

## Creation specs: `hw.InterfaceSpec` / `hw.InterfaceSpecOption`

The Protocol Designer never hard-codes constructor dialogs. Each backend's static `getCreationSpec()` returns an `hw.InterfaceSpec` ([obj/+hw/InterfaceSpec.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/InterfaceSpec.m)) — `type`, `label`, `description`, a `createFcn` factory, and one `hw.InterfaceSpecOption` ([obj/+hw/InterfaceSpecOption.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/InterfaceSpecOption.m)) per constructor input. Option fields include `name`, `label`, `defaultValue`, `required`, `inputType`, `choices`, `isList`, `scope` (`'interface'` or `'module'`), `controlType` (`text`, `textarea`, `numeric`, `dropdown`, `multiselect`, `checkbox` — inferred when omitted), and file-picker hints (`getFile`, `getFolder`, `fileFilter`, `fileDialogTitle`).

Member references: [[hw.InterfaceSpec Class Reference|hw.InterfaceSpec-Class-Reference]] and [[hw.InterfaceSpecOption Class Reference|hw.InterfaceSpecOption-Class-Reference]] — including how an omitted `controlType` is inferred.

## `hw.DeviceState`

[obj/+hw/DeviceState.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/DeviceState.m) — an `int8` enumeration every backend maps its native state model onto:

| Member | Value | | Member | Value |
|---|---|---|---|---|
| `Idle` | 0 | | `Stop` | 4 |
| `Standby` | 1 | | `Pause` | 5 |
| `Preview` | 2 | | `Error` | -1 |
| `Record` | 3 | | | |

`isIdle()` returns true for `Idle`, `Stop`, and `Error`. RunExpt treats `Idle` as "stop the session", so backends must never fabricate it on a transient read failure. The member reference is [[hw.DeviceState Class Reference|hw.DeviceState-Class-Reference]], which also covers why the enumeration derives from `int8` and where its numeric values go out on the wire.

> ⚠️ **Never report `Idle` on a transient read failure.** RunExpt reads it as "stop the session". A backend that cannot determine its state must say so some other way.

> ⚠️ **Publish runtime-visible triggers with `Access='Any'`, never `'Write'`.** Runtime lookups filter on `'Read'` access, so a `'Write'`-only trigger is invisible to the code that must find it.

## Concrete backends

| Backend | Talks to | Status |
|---|---|---|
| [[hw.Software|hw.Software-Class-Reference]] | In-memory storage; testing, design-time parameters, StimType hosting | Stable |
| [[hw.TDT_RPcox|hw.TDT_RPcox-Class-Reference]] | RPvds-based TDT devices via the TDTRP / RPco.x layer | Stable |
| [[hw.TDT_Synapse|hw.TDT_Synapse-Class-Reference]] | TDT Synapse via the Synapse API. A module is one Synapse object that answers `getParameterNames`: a gizmo, or a processor in **legacy mode**, where Synapse loads an RPvdsEx circuit whole and lists the processor as its own gizmo (`RZ6(1)`, category `Legacy`) with the circuit's tags as parameters ([hw_TDT_Synapse.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_TDT_Synapse.md)) | Under development |
| [[hw.Intan_RHX|hw.Intan_RHX-Class-Reference]] | Intan RHX software over its TCP command server ([hw_Intan_RHX.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Intan_RHX.md)) | Under development |
| [[hw.Teensy|hw.Teensy-Class-Reference]] | Teensy 4.x over USB serial, ASCII line protocol; trial state machine runs on-device ([hw_Teensy.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy.md), [[Teensy-Program-Model]]) | Under development |
| [[hw.Bpod|hw.Bpod-Class-Reference]] | Bpod 0.5/0.6 state machine over USB serial, speaking the firmware byte protocol directly — the Bpod MATLAB layer is never loaded ([hw_Bpod.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Bpod.md)) | Under development |
| [[hw.NE1000|hw.NE1000-Class-Reference]] | A New Era NE-1000 syringe pump over RS-232, Basic-mode ASCII — reward delivery as `Rate` + `Volume` + a `Start` trigger ([hw_NE1000.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_NE1000.md), [[Video-and-Peripherals]]) | Stable |
| [[hw.VlcRecorder|hw.VlcRecorder-Class-Reference]] | A VLC process for webcam preview/recording ([hw_VlcRecorder.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_VlcRecorder.md), [[Video-and-Peripherals]]) | Stable |
| [[hw.Replay|hw.Replay-Class-Reference]] | Nothing — it answers parameter reads out of a saved session record, for [[offline review\|Running-a-Session]]. Built from a session snapshot, never saved into an `.eprot`, and deliberately **absent from the four registry sites** so the Protocol Designer cannot offer it | Stable |

> 🚧 **"Under development" means not finished.** `hw.Teensy`, `hw.Bpod`, `hw.Intan_RHX`, and `hw.TDT_Synapse` are actively being built and have not been validated across rigs — **parts of them may not be fully functional yet**. Expect missing capabilities, incomplete parameter discovery, and API or serialization changes without notice. They are documented and shipped so they can be tried and improved; for production data collection prefer `hw.TDT_RPcox` or `hw.Software`, and validate any in-development backend end-to-end on your own hardware first (the Self-Test's Hardware group with **Connect hardware interfaces** enabled is the quickest check).

## Conventions worth knowing

- Parameter name prefixes drive behavior in the shipped backends: `!` marks a trigger; `_`, `~`, `#`, `%` variously hide parameters (exact sets differ per backend — see the [tutorial](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md)).
- Parameter lookup is name-based; duplicate names across modules return multiple handles — qualify with `Module.Param` when it matters.
- Triggers that the runtime must find are published with `Access='Any'`, never `'Write'`, because runtime lookups filter on `'Read'` access.

## See also

- [[Writing-a-Hardware-Backend]] — step-by-step authoring guide, including the registration sites
- [[Runtime-and-Events]], [[Trial-Lifecycle]] — how the runtime drives this layer per trial
- [[Protocol-Internals]] — how interfaces and parameters serialize into `.eprot` files
- Repo docs: [hw_Interface.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface.md), [hw_Module.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Module.md), [hw_Parameter.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Parameter.md)
