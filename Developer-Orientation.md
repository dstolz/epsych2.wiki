# Developer Orientation

This page is the entry point for programmers who want to extend or modify EPsych — where functionality lives, how the major pieces relate, and what to read next. If you only want to *run* experiments, start with [[Quick-Start]] and [[Running-a-Session]] instead.

![The GUI layer sits on the EPsych core, stimgen, and psychophysics packages, which all reach hardware through the single hw.Interface contract](images/architecture-diagram.svg)

*The layer map. Most extension work lands in exactly one band: a new backend in `hw.Interface` ([[Writing-a-Hardware-Backend]]), a new analysis class in `psychophysics` ([[Psychophysics-Framework]]), a new stimulus in the stimgen submodule ([[Stimgen-Integration]]), or a new GUI on top ([[GUI-Framework-Internals]]).*

## Table of contents

- [The key architectural fact](#the-key-architectural-fact)
- [Repository map](#repository-map)
- [Core runtime flow](#core-runtime-flow)
- [Where to look when changing X](#where-to-look-when-changing-x)
- [Conventions in five lines](#conventions-in-five-lines)
- [Guided reading order](#guided-reading-order)

## The key architectural fact

EPsych is **not a greenfield framework** with one centralized abstraction. It is an actively used laboratory toolbox that combines:

- object-oriented runtime, hardware, and GUI components (packages under `obj/`)
- procedural MATLAB code and figure-based GUIs
- TDT ActiveX integration utilities
- experiment-specific helper functions

Understand that mix before making changes. The OOP layer (`epsych.Runtime`, `hw.Interface`, `epsych.Protocol`, the event system) is the intended extension surface; the procedural layers (`runtime/timerfcns/`, `helpers/`, `paradigms/`) are stable, load-bearing code that the OOP layer calls into.

> 🔑 **Extend at the OOP layer; leave the procedural layer alone.** `hw.Interface`, `epsych.TrialSelector`, `psychophysics.Psych`, and `gui.BehaviorGUI` are the four intended extension points, and a new paradigm should reach the runtime through events rather than by editing `runtime/timerfcns/`. Most extension work lands in exactly one band of the layer map above.

## Repository map

| Path | Contents |
|---|---|
| [`obj/+epsych/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych) | Experiment framework: `RunExpt` (session GUI), `Runtime` (state container), `Protocol` / `ProtocolDesigner`, `EventHub` (event broadcaster), `TrialSelector`, `BitMask`, `Subject`, `SubjectRoster`, `ParameterDefaults`, `SessionFiles`, `SubjectRegistry` (the optional registry seam) |
| [`obj/PRGMSTATE.m`](https://github.com/dstolz/epsych2/blob/master/obj/PRGMSTATE.m) | Top-level session state enumeration (not in the `epsych` package) |
| [`obj/+hw/`](https://github.com/dstolz/epsych2/tree/master/obj/+hw) | Hardware abstraction: abstract `hw.Interface`, `hw.Module`, `hw.Parameter`, `hw.ReadPlan` (batched reads), `hw.benchmarkIO` (backend-agnostic I/O timing), and concrete backends (`TDT_Synapse` 🚧, `TDT_RPcox`, `Intan_RHX` 🚧, `Teensy` 🚧, `Bpod` 🚧, `NE1000`, `Software`, `VlcRecorder`, `Replay`) |
| [`obj/+gui/`](https://github.com/dstolz/epsych2/tree/master/obj/+gui) | Reusable GUI components: online plots, performance/history tables, parameter widgets, `BehaviorGUI` base for custom experiment GUIs |
| [`obj/stimgen/`](https://github.com/dstolz/epsych2/tree/master/obj/stimgen) | Stimulus generation — a **git submodule** ([dstolz/stimgen](https://github.com/dstolz/stimgen)) with no dependency on EPsych; commit changes there, not here |
| [`obj/+stimbridge/`](https://github.com/dstolz/epsych2/tree/master/obj/+stimbridge) | The only seam between EPsych and stimgen: `RuntimeHost`, `InterfaceAdapter`, `LogBridge` |
| [`obj/granary/`](https://github.com/dstolz/epsych2/tree/master/obj/granary) | Logging: the `isEnabled` verbosity gate, the `Logger` record dispatcher, and the console / text-file / JSON-lines sinks behind `vprintf` — a **git submodule** ([dstolz/granary](https://github.com/dstolz/granary)); commit changes there, not here. A hard dependency: `epsych_startup` stops if it cannot find it (`getpref('EPsych','GranaryPath')` points at a copy kept elsewhere) |
| [`obj/+psychophysics/`](https://github.com/dstolz/epsych2/tree/master/obj/+psychophysics) | Online/offline analysis: `Psych` (abstract), `Detection`, `Staircase`, `NAFC`, `SessionMetrics`, `BestPEST`, `MLP`, and the stateless `Metrics` |
| [`obj/+teensy/`](https://github.com/dstolz/epsych2/tree/master/obj/+teensy) 🚧 | Teensy trial programs: state-machine model, compiler, simulator, `TrialDesigner` GUI |
| [`obj/+peripherals/`](https://github.com/dstolz/epsych2/tree/master/obj/+peripherals) | Standalone device control outside the `hw` hierarchy: a direct syringe-pump controller (`PumpCom`; use `hw.NE1000` for protocol-managed sessions). The motorized-commutator utility was removed on 2026-11-20 |
| [`obj/+labdb/`](https://github.com/dstolz/epsych2/tree/master/obj/%2Blabdb) | **Optional.** `labdb.Registry`, the one `epsych.SubjectRegistry` adapter shipped — the Caras lab's CarasLabDB. Needs that checkout on the path; core names it only as a string, so nothing else depends on it ([[Subject-Roster-Internals]]) |
| [`runtime/`](https://github.com/dstolz/epsych2/tree/master/runtime) | Timer lifecycle callbacks (`timerfcns/`), save functions (`savefcns/`), base behavior GUIs (`guis/`) |
| [`TDTfun/`](https://github.com/dstolz/epsych2/tree/master/TDTfun) | Low-level TDT utilities: `TDTRP` (RPco.x), `ReadRPvdsTags`, the Synapse SDK |
| [`helpers/`](https://github.com/dstolz/epsych2/tree/master/helpers) | Shared utilities: `vprintf` (a façade over `granary.printf`), `visenabled` (the gate alone, for guarding expensive log arguments), `EPsychInfo`, trial-sequence generators, figure helpers |
| [`paradigms/`](https://github.com/dstolz/epsych2/tree/master/paradigms) | The reference paradigm-specific implementation (appetitive detection): custom GUI, trial selector, save function |
| [`examples/`](https://github.com/dstolz/epsych2/tree/master/examples) | Runnable worked examples, most needing no hardware: `detection_task`, `first_experiment`, `two_afc`, `oddball` (respond to the deviant among standards, with its own selector and GUI), `customgui`, `syringepump`, `stimgen` (circuits and demo protocols for the submodule), and `hw_benchmark` (protocols for `hw.benchmarkIO`). Indexed in [examples/README.md](https://github.com/dstolz/epsych2/blob/master/examples/README.md) |
| [`documentation/`](https://github.com/dstolz/epsych2/tree/master/documentation) | The exhaustive per-subsystem reference this wiki curates and links into |

> 🔑 **Offline behavioral analysis lives in its own repository.** [behavior_analysis](https://github.com/dstolz/behavior_analysis) (`behavior.App`) is an add-on cloned beside this checkout. It calls about 35 EPsych APIs, and **nothing here may reference it** — so changing an API it calls means a follow-up commit there, never an import here.

> ⚠️ **`obj/stimgen/` belongs to another repository.** It is a git submodule with no dependency on EPsych: commit changes in [dstolz/stimgen](https://github.com/dstolz/stimgen) and bump the pointer here as a separate, deliberate commit. Never put an `epsych.*` or `hw.*` reference inside it — that is what `obj/+stimbridge/` exists for.

Class inheritance and runtime dependency diagrams live in [Class_Map.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Class_Map.md).

> 🚧 marks areas that are **under development and may not be fully functional yet**: the `hw.Teensy`, `hw.Bpod`, `hw.Intan_RHX`, and `hw.TDT_Synapse` backends and the `obj/+teensy/` trial-program tooling. They are shipped so they can be exercised and improved, and their APIs, serialization formats, and wire protocols may change without notice — if you build on them, expect churn and keep a smoke test alongside your code. See [[Hardware-Abstraction-Layer]] for per-backend status.

## Core runtime flow

1. A protocol is built in `epsych.ProtocolDesigner` and saved as an `.eprot` file ([[Designing-Protocols]], [[Protocol-Internals]]).
2. `epsych.RunExpt` loads the session configuration (subjects + protocols) ([[Running-a-Session]]).
3. On Run/Preview, protocols are validated and compiled and a fresh `epsych.Runtime` is created.
4. The protocol's hardware interfaces are connected via the `Runtime.Interfaces` setter and stay connected across reruns within the session.
5. A MATLAB timer starts. `ep_TimerFcn_Start` fires once — builds `RUNTIME.TRIALS`, resolves the required trigger parameters into `TRIGGERS`, and dispatches the first trial — then `ep_TimerFcn_RunTime` fires on every tick: poll `TrialComplete`, collect and append data, select the next trial, `Runtime.dispatchNextTrial`. Everything shares one MATLAB thread, so the time from one trial ending to the next `NewTrial` pulse — the **trial boundary** — is what code here costs the subject ([[Runtime Performance|Runtime-Performance]]).
6. GUIs and analysis objects react to `NewTrial` / `NewData` / `ModeChange` events on `RUNTIME.EVENTS` rather than polling.
7. On Stop, `ep_TimerFcn_Stop` returns hardware to Idle and the configured save function persists the session data.

> 🔑 **Everything downstream of the runtime is event-driven, not polled.** GUIs and analysis objects subscribe to `NewTrial` / `NewData` / `ModeChange` on `RUNTIME.EVENTS`. The only real polling loop is the timer callback itself, which is core code you should not need to touch.

Details: [[Runtime-and-Events]] and [[Trial-Lifecycle]].

```mermaid
flowchart LR
    A[epsych.Protocol<br/>.eprot file] --> B[epsych.RunExpt<br/>session controller]
    B --> C[epsych.Runtime<br/>state container]
    C --> D[runtime/timerfcns<br/>trial loop]
    C --> E[hw.Interface backends]
    C --> F[epsych.EventHub events]
    F --> G[GUIs and<br/>psychophysics analysis]
```

## Where to look when changing X

| Change | Look first at |
|---|---|
| Experiment startup / runtime behavior | [`obj/+epsych/@RunExpt/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych/@RunExpt) (esp. `ExptDispatch.m`), [`obj/+epsych/@Runtime/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych/@Runtime), [`runtime/timerfcns/`](https://github.com/dstolz/epsych2/tree/master/runtime/timerfcns) |
| Protocol loading / compilation | [`obj/+epsych/@Protocol/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych/@Protocol) (`compile_internal.m`, `validate_internal.m`, `toStruct.m` / `fromStruct.m`), [`obj/+epsych/@ProtocolDesigner/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych/@ProtocolDesigner) |
| Hardware integration | [`obj/+hw/@Interface/`](https://github.com/dstolz/epsych2/tree/master/obj/+hw/@Interface), the concrete backend class, [`TDTfun/`](https://github.com/dstolz/epsych2/tree/master/TDTfun) — see [[Hardware-Abstraction-Layer]] |
| Stimulus generation | The stimgen submodule (commit there, bump the pointer here); EPsych side: [`obj/+stimbridge/`](https://github.com/dstolz/epsych2/tree/master/obj/+stimbridge) — see [[Stimgen-Integration]] |
| Online analysis / psychophysics | [`obj/+psychophysics/Psych.m`](https://github.com/dstolz/epsych2/blob/master/obj/+psychophysics/Psych.m), [`obj/+gui/+components/@OnlinePlot/`](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui/%2Bcomponents/%40OnlinePlot) — see [[Psychophysics-Framework]] |
| Session GUI behavior | `RunExpt` (`buildUI.m`, `UpdateGUIstate.m`), [`obj/+gui/`](https://github.com/dstolz/epsych2/tree/master/obj/+gui) — see [[GUI-Framework-Internals]] |
| A new paradigm | Use [`paradigms/`](https://github.com/dstolz/epsych2/tree/master/paradigms) as the pattern: custom GUI + trial selector + save function that hook into events without touching core files — see [[Building-a-Behavior-GUI]], [[Trial-Selectors]], [[Data-and-Save-Functions]] |
| Teensy state machines 🚧 | [`obj/+teensy/`](https://github.com/dstolz/epsych2/tree/master/obj/+teensy) — see [[Teensy-Program-Model]] and [[Teensy-Trial-Designer]] |

## Conventions in five lines

- Use `vprintf(level, msg, ...)` instead of `fprintf`; never end a message with `\n` (each record is its own line, and a trailing newline is stripped). It logs to `.error_logs/` through the `granary` package. Call `vprintf`, not `granary.printf` — the façade is what keeps a record attributed to your code.
- PascalCase classes, camelCase functions/variables, trailing underscore on private class members (`compile_internal` predates this; new code follows it, e.g. `resolveCompiledParameters_`).
- One class per `@ClassName/` folder; methods may live in separate files.
- Don't guard property access with `isprop`/`isfield`; use `try/catch` sparingly and log with `vprintf(0,1,ME)`.
- Full list: [[Contributing-and-Conventions]] and [CLAUDE.md](https://github.com/dstolz/epsych2/blob/master/CLAUDE.md) at the repository root.

## Guided reading order

Before writing anything, skim the [[Programmer's Toolkit|Programmers-Toolkit]] — the classes and functions that already exist, indexed by what you are trying to do. Most of them live one folder deep inside a package and are easy to reimplement by accident. To look one of them up member by member, [[Class-Reference]] indexes every class in the toolbox: a class diagram, the properties and methods, and what each default means.

Work through the developer pages in this order — each builds on the previous:

1. [[Runtime-and-Events]] — the `epsych.Runtime` container, `PRGMSTATE`, the timer chain, and the event broadcaster. Everything else plugs into this.
2. [[Trial-Lifecycle]] — one trial from dispatch to data save; where paradigm code hooks in. Then [[Runtime Performance|Runtime-Performance]] for what that loop costs and how to measure it.
3. [[Protocol-Internals]] — the data model that feeds the runtime: parameters, compilation, serialization.
4. [[Hardware-Abstraction-Layer]] then [[Writing-a-Hardware-Backend]] — the `hw.Interface` contract and how to add a backend.
5. [[Stimgen-Integration]] — the submodule boundary and the `stimbridge` seam.
6. [[Trial-Selectors]] and [[Psychophysics-Framework]] — pluggable selection and online analysis.
7. [[GUI-Framework-Internals]] and [[Building-a-Behavior-GUI]] — the GUI layer and custom experiment GUIs.
8. [[Teensy-Program-Model]] 🚧 — if your rig runs the Teensy state-machine path (still under development).
9. [[Contributing-and-Conventions]] — before you open a PR.

Primary source documents: [Architecture_Overview.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Architecture_Overview.md), [Class_Map.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Class_Map.md), and the full [documentation index](https://github.com/dstolz/epsych2/blob/master/documentation/README.md).
