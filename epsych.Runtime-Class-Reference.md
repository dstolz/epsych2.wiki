# `epsych.Runtime` Class Reference

The runtime state container for one executing session — hardware, trials, events, timer, notes: [obj/+epsych/@Runtime/Runtime.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Runtime/Runtime.m).

This page is the class card. For the session in workflow terms, read [[Runtime-and-Events]] and [[Trial-Lifecycle]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [The two setters that do work](#the-two-setters-that-do-work)
- [Methods](#methods)
- [Phase files](#phase-files)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Runtime {
        +NSubjects
        +TRIALS
        +Interfaces
        +Protocol
        +ProtocolFile
        +EVENTS
        +TIMER
        +NOTES
        +Journal
        +TRIGGERS
        +P
        +SessionDataFilename
        +SessionUID
        +RecordBuffers
        +RecordStimulusSettings
        +TickStats
        +ReviewMode
        +ERROR
        +REQUIRED_TRIGGERS$
        +INTERCHANGEABLE_PARENT_TYPES$
        +dispatchNextTrial(subjectIdx, AllowSkip)
        +trialRecord()
        +resolveTriggerParameters(subjectIdx)
        +all_parameters(options)
        +find_parameter(name, options)
        +filter_parameters(prop, value)
        +updateTrialsFromParameters(P)
        +holdCommittedValues(P)
        +readParameters(filepath, Exclude, Override)
        +writeParametersProtocol(filepath, desc)
        +updatePhase(phaseFile, DryRun)
        +compiledTrialColumns(compiled)$
        +phaseParameterData(filepath, options)$
        +phaseCache(action, filepath, entry)$
        +phaseValueOverridable(S, P)$
    }

    class Protocol {
        +Interfaces
        +compile()
        +updatePhase()$
    }

    class Interface {
        <<abstract>>
        +RunOffline
        +InDispatch
        +connect()
    }

    class EventHub {
        +flushDeferred()
    }

    class SessionNotes
    class TrialJournal
    class ReadPlan {
        +readStruct()
    }
    class TickStats

    Runtime "1" o-- "1" EventHub : EVENTS
    Runtime "1" o-- "1" SessionNotes : NOTES
    Runtime "1" o-- "0..*" TrialJournal : Journal, one per subject
    Runtime --> Protocol : borrows its Interfaces
    Runtime "1" o-- "0..*" Interface : Interfaces
    Protocol "1" o-- "0..*" Interface
    Runtime ..> ReadPlan : trial-end sweep, cached
    Runtime "1" o-- "0..1" TickStats : when asked for

    note for Runtime "handle and dynamicprops: a paradigm may hang its own state on the runtime without subclassing. One per session, created by RunExpt."
```

`Runtime`, `Protocol`, `EventHub`, `SessionNotes`, `TrialJournal` and `TickStats` are in the `epsych` package; `Interface` and `ReadPlan` are in `hw`. The diagram drops the prefixes.

## Inheritance

| Superclass | Buys |
|---|---|
| `handle` | Reference semantics — every component holds the same runtime |
| `dynamicprops` | A paradigm can `addprop` its own session state onto the runtime rather than subclassing it. This is why paradigm code can stash a counter or a handle on `RUNTIME` and find it next trial |

## Properties

### The session

| Property | Type | Role |
|---|---|---|
| `TRIALS` | struct array | Per-subject trial information: the compiled trial table, the trial selector, the parameters, and the `DATA` array of completed trials. **Its setter does work** — see below |
| `NSubjects` | `SetAccess = private` | Number of subjects, derived from `numel(TRIALS)` |
| `Interfaces` | array | The hardware and software backends in use. **Its setter connects them** — see below |
| `Protocol` | `epsych.Protocol`, scalar or empty | The protocol whose `Interfaces` this runtime borrows; phases are saved by serializing it |
| `ProtocolFile` | `string = ""` | The file `Protocol` was loaded from, set by RunExpt at dispatch. `updatePhase` reads the session's protocol version from the **file**, because the live object carries session edits and parameter defaults. `""` for a runtime built by a script or a review |
| `EVENTS` | `epsych.EventHub` | The broadcaster every component listens to |
| `TIMER` | `timer`, scalar or empty = `timer.empty` | The PsychTimer driving the trial loop; empty until a run creates one, so test `isempty` before `isvalid` |
| `StartTime` | `datetime = NaT` | Session start, stamped by the first `TRIALS` assignment (a review keeps the time its snapshot recorded) |
| `ERROR` | `[]` | The error that ended the run. `RunExpt.PsychTimerError` stores the timer's `lasterror` here and `ep_TimerFcn_Error` logs and rethrows it |

### Parameters and triggers

| Property | Role |
|---|---|
| `TRIGGERS` | Per-subject cached handles to the `REQUIRED_TRIGGERS` parameters, resolved once by `resolveTriggerParameters` |
| `P` | Cached `hw.Parameter` map (struct keyed by valid name) for every parameter in use. Handles, not values — building it reads no hardware |
| `REQUIRED_TRIGGERS` | `Constant` = `["NewTrial", "ResetTrig", "TrialComplete"]`. The trigger suffixes a protocol must expose |
| `INTERCHANGEABLE_PARENT_TYPES` | `Constant` = `{["TDT_RPcox", "TDT_Synapse"]}`. Interface types a phase entry may be applied across: the two TDT backends drive the **same** RPvdsEx circuit, so a phase library saved under one loads under the other. Used only when the session holds no interface of the recorded type |
| `TrialComplete` | Manual trial-completion flag, for a paradigm that completes trials in RPvds rather than on a timer |

### Data and files

| Property | Role |
|---|---|
| `NOTES` | The operator's [[session notes|epsych.SessionNotes-Class-Reference]]. **Always present** (built in the constructor with a back-reference to this runtime), so no caller has to test for it |
| `Journal` | `epsych.TrialJournal` array, one per subject — the crash-safe per-trial append target |
| `TempDataDir`, `DataFile` | Where the crash-recovery artifacts live |
| `SessionDataFilename` | Per-subject paths reserved *before* the run starts, so the saving function and the video recorder agree on one name |
| `SessionUID` | Per-subject session identity (`epsych.newUUID`), minted at Run and carried into each file's `Info`, so every copy of a session — and the lab's [[subject registry|epsych.SubjectRegistry-Class-Reference]] — names the same session |
| `DefaultDataPath` | Where the saving function proposes to write |
| `RecordBuffers` | `logical = true`. `false` leaves `Buffer` and `Coefficient Buffer` parameters out of the trial-end read and out of the record |
| `RecordStimulusSettings` | `logical = false`. `true` records a `StimType` value as `stimgen.StimType.toStruct` instead of the live handle object |

`RecordBuffers` and `RecordStimulusSettings` default to what a record has always held, because both change what a saved file contains. Set them before the run starts — every record of one session must have the same fields. In a RunExpt session the **study** decides: each roster membership carries them (`epsych.SubjectRoster.SESSION_FLAG_FIELDS`) and RunExpt hands the agreed values over at Run; `Info.RecordBuffers`/`Info.RecordStimulusSettings` record which was in effect.

### Mode and instrumentation

| Property | Role |
|---|---|
| `ReviewMode` | True when this runtime is replaying a finished session. Suppresses the dispatch in `set.TRIALS`, and is the flag a behavior GUI consults before doing anything that drives the rig |
| `TickStats` | `[]` or an [[epsych.TickStats|epsych.TickStats-Class-Reference]]. Trial-loop phase timing; RunExpt creates one at Run when preference `EPsych/TickStats` is true and reports it at Stop. Every call site tests `isempty` first, so a session that does not ask pays nothing |
| `isTest` | True when data is being generated for a test run |
| `HWinUse` | String array naming the hardware in use |

### Deprecated aliases

`HELPER` → `EVENTS`, `CORE` → `TRIGGERS`, `dfltDataPath` → `DefaultDataPath`. All `Dependent, Hidden`, forwarding silently (a timer function reads them every tick), kept because paradigm code outside this repository still uses them.

## The two setters that do work

Most of this class is a container. Two properties are not, and both surprise people.

**`set.Interfaces` connects the backends.** Assigning the protocol's interfaces is what brings the rig up: each one is connected, asserted (`epsych:RunExpt:HardwareConnectionFailed`), and given its runtime back-reference. Two cases skip the connect and **keep the interface in the array anyway**, because removing it would take its parameters out of `dispatchNextTrial` and `readParameters`:

- `RunOffline` — the operator answered RunExpt's connect-failure prompt by choosing to run without this backend. Its I/O no-ops while disconnected.
- `ReviewMode` — a review attaches `hw.Replay` backends, which are never connected to anything. Announcing a connection here would put a line in the log that reads exactly like a rig coming up, so the message drops to debug level.

**`set.TRIALS` dispatches the first trial — once.** On the *first* assignment (by `ep_TimerFcn_Start`) it resolves the required triggers, dispatches trial one for every subject, and stamps `StartTime`. `TRIALSInitialized_` guards it, because later writes — `updateTrialsFromParameters` syncing an operator's mid-run parameter edit — must not re-trigger hardware or re-dispatch. A review skips the dispatch outright: it would write every writable parameter through `set.Value`, clamping, re-evaluating expressions and re-randomising the very values being reviewed, and would fire the `ResetTrig`/`NewTrial` hardware triggers. The parameter map `P` is still built either way, since it is handles rather than values.

## Methods

| Method | Role |
|---|---|
| `dispatchNextTrial(subjectIdx, AllowSkip=false)` | Pulse `ResetTrig`, write the selected trial's parameters in dependency order, pulse `NewTrial`, run deferred display work (`EVENTS.flushDeferred`), then notify `NewTrial`. Every interface's `InDispatch` is true from the reset pulse to the end of the NewTrial pulse, and one trace record covers the whole dispatch. `AllowSkip` lets an interface with `SkipUnchangedWrites` leave out a write the device was just read back holding — only the trial loop passes `true`, and never on trial 1 |
| `trialRecord()` | The trial-end sweep: every readable parameter's value as a struct keyed by valid name, through one cached [[hw.ReadPlan|hw.ReadPlan-Class-Reference]] (one backend call per interface). Honours `RecordBuffers` and `RecordStimulusSettings` |
| `resolveTriggerParameters(subjectIdx)` | Cache the `REQUIRED_TRIGGERS` handles onto `TRIGGERS` |
| `all_parameters(...)` | Every parameter across the interfaces. Options: `Access='Read'` (default; `'Write'`, `'Any'`, `'All'`, `'Read / Write'`), `includeTriggers=false`, `includeInvisible=false`, `includeArray=true`, `asStruct=false`, `valueOnly=false` (values through the cached read plan, rebuilt only when the parameter list changes), `Interface={}` (class-name filter) |
| `find_parameter(name, ...)` / `filter_parameters(prop, value, ...)` | Lookup by name, and by property value |
| `updateTrialsFromParameters(P)` | Sync writable `TRIALS` fields from parameters — the mid-run edit path |
| `holdCommittedValues(P)` | Called by both commit paths (`gui.components.Parameter_Update`, an autoCommit `Parameter_Control`) after the trial table holds the new value. **Only while `TRIALS.RECOMPILE_REQUESTED` is set**, it brings each committed single-level parameter's `Values` up to the committed value, so a pending recompile reproduces the edit instead of reverting it. With nothing pending it does nothing, keeping one session's edits out of the next Run's compile. Returns the parameters it changed |
| `compiledTrialColumns(compiled)` | **Static.** The parameter, trial, and write-parameter columns of a compiled trial table |

## Phase files

Reading and writing a training phase is on this class:

| Method | Role |
|---|---|
| `writeParametersProtocol(filepath, description)` | Save the current session as an `.eprot` phase file. The snapshot is reconciled with what the session is actually running — committed trial-table value for a dispatched parameter, live `Value` otherwise, written into both `Value` and (single-level) `Values` — and serialized without touching the live protocol's version metadata |
| `readParameters(filepath, Exclude=, Override=)` | Load a phase file (`.eprot`/`.prot`, or legacy `.json`) and return `[P, Excluded, Overridden]`. Entries match an interface by `ParentType` (falling back to `INTERCHANGEABLE_PARENT_TYPES`, logged once) and a parameter by name; transient session controls keep their current value. During a run it schedules a recompile at the next trial boundary |
| `updatePhase(phaseFile, DryRun=true, AllowForeign=false)` | Bring a phase file up to the protocol version this session runs, via `epsych.Protocol.updatePhase`. The target is `ProtocolFile` at `Protocol.meta.protocolVersion` (an archived version for a pinned membership). Dry run by default, never throws, loads nothing |
| `writeParametersJSON` / `readParametersJSON` | The legacy JSON phase format, and a back-compat wrapper over `readParameters` |
| `createTemplateJSON(filepath)` | **Static.** A template parameter file |
| `phaseParameterData(filepath, options)` | **Static.** The single chokepoint for reading a phase file. Reads the saved `hw.Parameter.toStruct` entries straight out of the MAT file and falls back to the full `epsych.Protocol.load` reconstruction whenever the shape is not recognised in full |
| `phaseCache(action, filepath, entry)` | **Static.** Memoizes those results on path + mtime + size |
| `phaseValueOverridable(S, P)` | **Static.** `[ok, reason]`: whether a phase entry's value can be replaced for one load. Refused for read-only, session-control, non-value types, expression-driven (including a live expression kept when the file's is empty), randomized, and roved parameters. `gui.components.PhaseSelector` greys a cell by this rule and `readParameters` refuses an override by it, so the two cannot disagree |

**`Exclude`** leaves the named parameters exactly as the session has them — no metadata, no `Values`, no `Value`. The recompile the load schedules still rebuilds every column from design-time `Values`, so each excluded single-level parameter first has `Values` set to what it is running now; without that, "leave it alone" would revert an operator's edit at the next boundary. **`Override`** (a struct array of `Parameter`/`Value`) writes a chosen value into this load's own copy of the parsed entry — `Value` and `Values` — so neither the file nor `phaseCache` changes. Both rules share one private implementation (`effectiveDesignValue`, `committedTrialValues`) with `writeParametersProtocol`, so a save and a load cannot drift.

The fast parse and the cache are transparent: `FastParse=false`, `UseCache=false`, and `phaseCache('clear'|'disable')` restore the original behaviour, and `tmp/smoke_test_phase_fastparse.m` is the standing equivalence proof.

## Defaults that are decisions

- **`NOTES` is always present**, never empty-until-needed, so notes typed before a run are stamped trial 0 and saved just the same and no caller has to test for the property.
- **`TIMER` defaults to `timer.empty`, not a scalar timer.** A `(1,1) timer` property makes MATLAB construct one when the class loads — an idle timer every runtime shares and nothing deletes.
- **`delete` stops the timer and nothing else.** The interfaces are borrowed from the protocol and stay connected across Stop→Run, because RPcoX/zBus cannot survive a delete and recreate per run; what a reused device must forget is cleared by `hw.Interface.resetSession` at the next Run.
- **An offline or replay interface stays in `Interfaces`.** Its parameters must remain visible to trial dispatch and to parameter reads; only its I/O stands down.
- **`ReviewMode` must be checked by paradigm GUIs that drive the rig.** The base class can stand down its own components, but it cannot tell a paradigm's contingency code from its displays — a GUI running its own timer and handing trials back has to check the flag itself.
- **The dispatch-order cache is keyed on the parameter handles and their `Expression` text**, revalidated every trial, because an operator recompile replaces `TRIALS.parameters` wholesale and an expression edited mid-session leaves the same handles in the same order.
- **`AllowSkip` defaults to `false`.** Only the trial loop has just read the device, so the first dispatch, a regenerated trial and every other caller write everything.
- **`ERROR` is declared.** An undeclared property made the error handler itself throw "Unrecognized property 'ERROR'" and hide whatever had actually failed.
- **`dynamicprops` rather than a subclass hook.** A paradigm's session state is the paradigm's business; making it add a property is cheaper than making every paradigm subclass the runtime.

## Usage

Saving the running session as a phase, and loading one with a parameter left alone:

```matlab
RUNTIME.writeParametersProtocol('phase_A.eprot', "Shaping, 1 s delay");

keep = RUNTIME.find_parameter("RewardVolume");
[P, excluded] = RUNTIME.readParameters('phase_B.eprot', Exclude=keep);
RUNTIME.updateTrialsFromParameters(P);
```

Reading a phase without the object graph:

```matlab
paramData = epsych.Runtime.phaseParameterData('phase_A.eprot');
epsych.Runtime.phaseCache('clear');
```

Checking what a phase update would change, before writing it:

```matlab
report = RUNTIME.updatePhase('phase_A.eprot');           % DryRun=true
report = RUNTIME.updatePhase('phase_A.eprot', DryRun=false);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — what creates it
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] · [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] · [[epsych.TrialJournal Class Reference|epsych.TrialJournal-Class-Reference]] · [[epsych.TickStats|epsych.TickStats-Class-Reference]] · [[hw.ReadPlan|hw.ReadPlan-Class-Reference]]
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — `updatePhase` and the version archive
- [[Runtime-and-Events]] · [[Trial-Lifecycle]] · [[Parameter-Files-and-Phases]]
- Repo docs: [epsych_Runtime.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Runtime.md), [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md)
