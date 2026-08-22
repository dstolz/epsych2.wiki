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
        +EVENTS
        +TIMER
        +NOTES
        +Journal
        +TRIGGERS
        +P
        +StartTime
        +ReviewMode
        +isTest
        +TempDataDir
        +DataFile
        +DefaultDataPath
        +SessionDataFilename
        +HWinUse
        +TrialComplete
        +REQUIRED_TRIGGERS$
        +dispatchNextTrial(subjectIdx)
        +resolveTriggerParameters(subjectIdx)
        +all_parameters(options)
        +find_parameter(name, options)
        +filter_parameters(prop, value)
        +updateTrialsFromParameters(P)
        +readParameters(filepath)
        +writeParametersProtocol(filepath, desc)
        +compiledTrialColumns(compiled)$
        +phaseParameterData(filepath, options)$
        +phaseCache(action, filepath, entry)$
    }

    class Protocol {
        +Interfaces
        +compile()
    }

    class Interface {
        <<abstract>>
        +RunOffline
        +connect()
    }

    class EventHub {
        +NewData
        +NewTrial
        +ModeChange
    }

    class SessionNotes {
        +add(text)
    }

    class TrialJournal {
        +append(name, data)
    }

    Runtime "1" o-- "1" EventHub : EVENTS
    Runtime "1" o-- "1" SessionNotes : NOTES
    Runtime "1" o-- "0..*" TrialJournal : Journal, one per subject
    Runtime --> Protocol : borrows its Interfaces
    Runtime "1" o-- "0..*" Interface : Interfaces
    Protocol "1" o-- "0..*" Interface

    note for Runtime "handle & dynamicprops: a paradigm may hang its own state on the runtime without subclassing. One per session, created by RunExpt and deleted by ep_TimerFcn_Stop."
```

`Runtime`, `Protocol`, `EventHub`, `SessionNotes` and `TrialJournal` are in the `epsych` package and `Interface` is `hw.Interface`; the diagram drops the prefixes.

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
| `Protocol` | `epsych.Protocol` | The protocol whose `Interfaces` this runtime borrows; phases are saved by serializing it |
| `EVENTS` | `epsych.EventHub` | The broadcaster every component listens to |
| `TIMER` | `timer` | The MATLAB timer driving the trial loop |
| `StartTime` | `datetime` | Session start, `NaT` until the first `TRIALS` assignment (a review keeps the time its snapshot recorded) |

### Parameters and triggers

| Property | Role |
|---|---|
| `TRIGGERS` | Per-subject cached handles to the `REQUIRED_TRIGGERS` parameters, resolved once by `resolveTriggerParameters` |
| `P` | Cached `hw.Parameter` array for every parameter in use. Handles, not values — building it reads no hardware |
| `REQUIRED_TRIGGERS` | `Constant` = `["NewTrial", "ResetTrig", "TrialComplete"]`. The trigger suffixes a protocol must expose |
| `TrialComplete` | Manual trial-completion flag, for a paradigm that completes trials in RPvds rather than on a timer |

### Data and files

| Property | Role |
|---|---|
| `NOTES` | The operator's [[session notes|epsych.SessionNotes-Class-Reference]]. **Always present**, so no caller has to test for it |
| `Journal` | `epsych.TrialJournal` array, one per subject — the crash-safe per-trial append target |
| `TempDataDir`, `DataFile` | Where the crash-recovery artifacts live |
| `SessionDataFilename` | Per-subject paths reserved *before* the run starts, so the saving function and the video recorder agree on one name |
| `DefaultDataPath` | Where the saving function proposes to write |

### Mode

| Property | Role |
|---|---|
| `ReviewMode` | True when this runtime is replaying a finished session. Suppresses the dispatch in `set.TRIALS`, and is the flag a behavior GUI consults before doing anything that drives the rig |
| `isTest` | True when data is being generated for a test run |
| `HWinUse` | String array naming the hardware in use |

### Deprecated aliases

`HELPER` → `EVENTS`, `CORE` → `TRIGGERS`, `dfltDataPath` → `DefaultDataPath`. All `Dependent, Hidden`, kept because they are public API that older paradigm code still uses.

## The two setters that do work

Most of this class is a container. Two properties are not, and both surprise people.

**`set.Interfaces` connects the backends.** Assigning the protocol's interfaces is what brings the rig up: each one is connected and asserted, and the runtime back-reference is set. Two cases skip the connect and **keep the interface in the array anyway**, because removing it would take its parameters out of `dispatchNextTrial` and `readParameters`:

- `RunOffline` — the operator answered RunExpt's connect-failure prompt by choosing to run without this backend. Its I/O no-ops while disconnected.
- `ReviewMode` — a review attaches `hw.Replay` backends, which are never connected to anything. Announcing a connection here would put a line in the log that reads exactly like a rig coming up, so the message drops to debug level.

**`set.TRIALS` dispatches the first trial — once.** On the *first* assignment (by `ep_TimerFcn_Start`) it resolves the required triggers, dispatches trial one for every subject, and stamps `StartTime`. `TRIALSInitialized_` guards it, because later writes — `updateTrialsFromParameters` syncing an operator's mid-run parameter edit — must not re-trigger hardware or re-dispatch. A review skips the dispatch outright: it would write every writable parameter through `set.Value`, clamping, re-evaluating expressions and re-randomising the very values being reviewed, and would fire the `ResetTrig`/`NewTrial` hardware triggers. The parameter map is still built either way, since it is handles rather than values.

## Methods

| Method | Role |
|---|---|
| `dispatchNextTrial(subjectIdx)` | Write the next trial's parameters to the hardware and fire the trial triggers. Uses a cached dependency-ordered permutation, revalidated against the dispatched parameter handles each trial so an operator recompile recomputes it |
| `resolveTriggerParameters(subjectIdx)` | Cache the `REQUIRED_TRIGGERS` handles onto `TRIGGERS` |
| `all_parameters(options)` | Every hardware and software parameter |
| `find_parameter(name, options)` / `filter_parameters(prop, value, ...)` | Lookup by name, and by property value |
| `updateTrialsFromParameters(P)` | Sync writable `TRIALS` fields from parameters — the mid-run edit path |
| `compiledTrialColumns(compiled)` | The parameter, trial, and write-parameter columns of a compiled trial table |

## Phase files

Reading and writing a training phase is on this class:

| Method | Role |
|---|---|
| `writeParametersProtocol(filepath, description)` | Save the current session as an `.eprot` phase file |
| `readParameters(filepath)` | Load a phase file (`.eprot`/`.prot`, or legacy `.json`) |
| `writeParametersJSON` / `readParametersJSON` | The legacy JSON phase format, and a back-compat wrapper |
| `createTemplateJSON(filepath)` | A template parameter file |
| `phaseParameterData(filepath, options)` | **Static.** The single chokepoint for reading a phase file. Reads the saved `hw.Parameter.toStruct` entries straight out of the MAT file — the file already holds exactly what it returns — and falls back to the full `epsych.Protocol.load` reconstruction whenever the shape is not recognised in full |
| `phaseCache(action, filepath, entry)` | **Static.** Memoizes those results on path + mtime + size |

Both fast paths are transparent: `FastParse=false`, `UseCache=false`, and `phaseCache('clear'|'disable')` restore the original behaviour, and `tmp/smoke_test_phase_fastparse.m` is the standing equivalence proof.

## Defaults that are decisions

- **`NOTES` is always present**, never empty-until-needed, so notes typed before a run are stamped trial 0 and saved just the same and no caller has to test for the property.
- **An offline or replay interface stays in `Interfaces`.** Its parameters must remain visible to trial dispatch and to parameter reads; only its I/O stands down.
- **`ReviewMode` must be checked by paradigm GUIs that drive the rig.** The base class can stand down its own components, but it cannot tell a paradigm's contingency code from its displays — a GUI running its own timer and handing trials back has to check the flag itself.
- **The dispatch-order cache is revalidated against the parameter handles every trial**, not computed once, because an operator recompile replaces `TRIALS.parameters` wholesale.
- **`dynamicprops` rather than a subclass hook.** A paradigm's session state is the paradigm's business; making it add a property is cheaper than making every paradigm subclass the runtime.

## Usage

```matlab
r = epsych.Runtime;
r.NSubjects = 2;
r.writeParametersProtocol('phase_A.eprot');
```

Reading a phase without the object graph:

```matlab
paramData = epsych.Runtime.phaseParameterData('phase_A.eprot');
epsych.Runtime.phaseCache('clear');
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — what creates it
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] · [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] · [[epsych.TrialJournal Class Reference|epsych.TrialJournal-Class-Reference]]
- [[Runtime-and-Events]] · [[Trial-Lifecycle]] · [[Parameter-Files-and-Phases]]
- Repo doc: [epsych_Runtime.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Runtime.md)
