# `epsych.SelfTest` Class Reference

Headless pre-flight diagnostics for a `RunExpt` session: [obj/+epsych/@SelfTest/SelfTest.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SelfTest/SelfTest.m).

This page is the class card. For running it and reading the report, see [[RunExpt-SelfTest]]; the window over it is [[gui.SelfTest|gui.SelfTest-Class-Reference]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class SelfTest {
        +RunExpt
        +Verbosity
        +IncludeHardwareConnect
        +IncludeBehaviorGUI
        +IncludeGuiStateCycle
        +STATUSES$
        +run(groups)
        +formatReport(results)
        +saveReport(results, path)
        +catalog()$
        +result(id, group, name, status, summary, opts)$
        +withTime(r, seconds)$
        +findActiveRunExpt()$
        +rollup(results)$
        -checkEnvironment()
        -checkFunctions()
        -checkTimer()
        -checkConfig()
        -checkProtocol()
        -checkTrialSelection()
        -checkHardware()
        -checkDataSaving()
        -checkGui()
    }

    class RunExpt {
        +CONFIG
        +FUNCS
        +STATE
    }

    class Interface {
        <<abstract>>
        +selfTest(Invasive)
    }

    class SelfTestGui {
        +the window over it
    }

    class SubjectRegistry {
        +current()$
        +status()
    }

    SelfTest --> RunExpt : the session under test
    SelfTest ..> Interface : checkHardware calls selfTest
    SelfTest ..> SubjectRegistry : check A7 reads status
    SelfTestGui --> SelfTest : runs and renders

    note for SelfTest "Handle class. Checks are REAL — protocols are compiled, the selector is exercised, files are written and read back. That is what converts a mid-session failure into a pre-flight one."
```

`SelfTest`, `RunExpt` and `SubjectRegistry` are in the `epsych` package, `Interface` is `hw.Interface`, and `SelfTestGui` is `gui.SelfTest`.

## The nine groups

A group is a method returning a struct array of results. `catalog()` is the registry, and **its order is execution order** — cheap and safe groups first, so an early failure is visible before anything slow or invasive runs.

| # | id | Label | Mutating |
|---|---|---|---|
| 1 | `Environment` | Environment & installation | no |
| 2 | `Functions` | Callback functions | no |
| 3 | `Timer` | Timer | no |
| 4 | `Config` | Config & subjects | no |
| 5 | `Protocol` | Protocol | no |
| 6 | `TrialSelection` | Trial selection | no |
| 7 | `Hardware` | Hardware & connections | **yes** |
| 8 | `DataSaving` | Data saving | no |
| 9 | `Gui` | GUI wiring & state | **yes** |

A **mutating** group touches live state — hardware connections, the behavior GUI, the main window's control states — and is opt-in through the three `Include*` properties.

Two checks read the session rather than the machine:

- **A7 (Environment) — the lab's subject registry.** Optional by design: with no registry configured it **passes**. With one configured it can only ever **warn** — the adapter could not start, records need a person, or the registry is `offline`/`attention` — because a registry that is down costs a record waiting to be sent, never a session. See [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]].
- **H6 (Data saving) — video recording paths** — runs when the session's `RunExpt.RecordVideo` is on, not when the `ep_RunExpt_Video/EnableRecording` preference is: roster subjects may have set it for this session.

## Properties

| Property | Default | Role |
|---|---|---|
| `RunExpt` | — | `SetAccess = private`. The session under test |
| `Verbosity` | `3` | The `GVerbosity` level forced for the duration of a run |
| `IncludeHardwareConnect` | `false` | Connect each `hw.Interface` and run its **invasive** `selfTest` |
| `IncludeBehaviorGUI` | `false` | Launch `FUNCS.BehaviorGUI` against a synthetic runtime |
| `IncludeGuiStateCycle` | `false` | Drive `STATE` through each `PRGMSTATE` and assert the control states |
| `STATUSES` | `["fail","warn","pass","info","skip"]` | `Constant`. **Ordered most to least severe**, which is what drives group rollup and the report summary |

## Methods

| Method | Role |
|---|---|
| `run(groups)` | Execute the selected groups and return the results |
| `formatReport(results)` | Render as plain text |
| `saveReport(results, path)` | Write that text to disk |
| `catalog()` | **Static.** The group registry: `id`, `label`, `method`, `mutating` |
| `result(id, group, name, status, summary, Detail=, Remedy=, Mutating=)` | **Static.** Build one result. With no arguments returns the empty prototype, so a check can seed an accumulator |
| `withTime(r, seconds)` | **Static.** Stamp a result with how long it took |
| `findActiveRunExpt()` | **Static.** Locate the open session, so the GUI and the command line find the same one. It is also the constructor's default target, so `epsych.SelfTest()` tests the open window |
| `rollup(results)` | **Static.** Count results by status: one field per `STATUSES` entry, plus `total` and `seconds` |

The constructor takes the four public properties as name-value options (`epsych.SelfTest(rx, IncludeHardwareConnect=true)`) and errors `epsych:SelfTest:InvalidTarget` on anything that is not an `epsych.RunExpt`.

## Defaults that are decisions

- **Every check is real.** Protocols are actually compiled, the trial selector is actually exercised, data files are actually written and read back. A check that only inspected configuration would pass on exactly the sessions that fail at trial one.
- **Every result carries an actionable remedy**, not just a status. The point is not to report that something is wrong but to say what to do about it.
- **Mutating groups are opt-in**, and marked as such in the catalog rather than by convention, so the GUI can show which of them will touch the rig before anything runs.
- **Statuses are ordered by severity in a `Constant`**, so rollup is a lookup rather than a `switch` repeated per caller — and a new status slots into one list.
- **`Verbosity` is forced for the duration of a run** and restored afterwards: a diagnostic that produced no log lines would be hard to follow up, and one that permanently changed the operator's verbosity would be rude.
- **Check A3 verifies the pinned stimgen commit still satisfies the stimbridge contract.** It is the tripwire for the rule that a new method on a `stimgen.*` abstract class must be concrete with a safe default, or the `stimbridge` subclass becomes unconstructable.

## Usage

```matlab
st  = epsych.SelfTest(RunExptInstance);
res = st.run();
disp(st.formatReport(res))
```

Including the invasive groups:

```matlab
st = epsych.SelfTest(epsych.SelfTest.findActiveRunExpt());
st.IncludeHardwareConnect = true;
st.IncludeBehaviorGUI     = true;
res = st.run(["Hardware","Gui"]);
st.saveReport(res, 'preflight.txt');
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.SelfTest Class Reference|gui.SelfTest-Class-Reference]] — the window over it
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — the session under test
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the per-backend `selfTest`
- [[RunExpt-SelfTest]] · [[Troubleshooting]]
- Repo doc: [RunExpt_SelfTest.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_SelfTest.md)
