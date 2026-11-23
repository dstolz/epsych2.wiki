# `epsych.TickStats` Class Reference

Timing of the trial loop — every timer tick, and every trial boundary split by phase — recorded only when a session asks for it: [obj/+epsych/TickStats.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/TickStats.m).

This page is the class card. For where the trial boundary sits in a session, see [[Trial-Lifecycle]] and [[Runtime-and-Events]]; the long-form account of what the numbers have shown on a real rig is the repo's [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md).

## Class diagram

Everything below is in the `epsych` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class TickStats {
        +PHASES
        +LAST_WAITED_PHASE
        +Period
        +NumTicks
        +NumTrials
        +Overruns
        +tickBegin()
        +tickEnd()
        +boundaryBegin()
        +mark(phase)
        +boundaryEnd()
        +tickDurations()
        +phaseTable()
        +summary()
        +report()
        +enabledByPref()$
    }

    class Runtime {
        +TickStats
    }

    class RunExpt {
    }

    Runtime "1" o-- "0..1" TickStats : empty unless asked for
    RunExpt ..> TickStats : creates at Run, reports at Stop

    note for TickStats "handle class - never throws into the trial loop"
```

## Why it exists

Everything at runtime shares one MATLAB thread — the trial-loop timer, every GUI timer, every listener and redraw — and nothing recorded how long a tick or a trial boundary took, so an overrun was invisible. `TickStats` keeps two things:

- **Every tick's duration**, in a ring buffer, so a long session costs fixed memory.
- **Every trial boundary**, from the moment a trial is found complete to the end of the `NewTrial` listeners, split into the phases in `PHASES`. The part of that up to the `NewTrial` pulse is dead time the subject waits through.

It is **off by default**. `epsych.Runtime.TickStats` is `[]`, and every call site (`ep_TimerFcn_RunTime`, `Runtime.dispatchNextTrial`, `RunExpt.PsychTimerRunTime`) tests `isempty` first, so a session that does not want timing pays one `isempty` per tick.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `PHASES` | `Constant` string row | Boundary phases in the order the loop reaches them: `sweep journal onComplete newData recompile select reset writes trigger render newTrial` |
| `LAST_WAITED_PHASE` | `Constant`, `"trigger"` | Phases up to and including this one are time the subject waits; the sum is `summary().Waited` |
| `Period` | `(1,1) double = NaN` | Nominal timer period in seconds. A tick longer than this counts as an overrun. RunExpt sets it from `RUNTIME.TIMER.Period` |
| `NumTicks` | `SetAccess = private` | Ticks recorded |
| `NumTrials` | `SetAccess = private` | Trial boundaries recorded |
| `Overruns` | `SetAccess = private` | Ticks that took longer than `Period` |

The phases:

| Phase | Covers |
|---|---|
| `sweep` | Reading every readable parameter into the trial record |
| `journal` | Appending the record to the trial journal |
| `onComplete` | `selector.onComplete` |
| `newData` | Every `NewData` listener — analysis and displays |
| `recompile` | A pending operator recompile, when there is one |
| `select` | `selector.selectNext` |
| `reset` | The ResetTrig pulse |
| `writes` | The per-trial parameter writes |
| `trigger` | The NewTrial pulse; the next trial starts when it ends |
| `render` | Deferred display work flushed after the trigger (`epsych.EventHub.defer`) |
| `newTrial` | Every `NewTrial` listener |

## Methods

### Constructor

```matlab
S = epsych.TickStats(Period=0.01, TickCapacity=200000, TrialCapacity=2000);
```

| Option | Default | Meaning |
|---|---|---|
| `Period` | `NaN` | Overrun threshold (s) |
| `TickCapacity` | `200000` | Size of the tick ring — about half an hour at 10 ms. Older ticks are overwritten |
| `TrialCapacity` | `2000` | Initial rows of the phase table. It **doubles** when a session outruns it, so the amortized cost stays flat |

### Recording

| Method | Called by | Behavior |
|---|---|---|
| `tickBegin()` / `tickEnd()` | `RunExpt.PsychTimerRunTime` | Bracket one timer tick. `tickEnd` with no open tick does nothing |
| `boundaryBegin()` | `ep_TimerFcn_RunTime` | A trial was found complete; opens a new row |
| `mark(phase)` | the loop, after each phase | Charges the named phase the time since the previous mark. A phase reached twice in one boundary **adds up** |
| `boundaryEnd()` | after the `NewTrial` listeners | Closes the boundary |

A `mark` for a name not in `PHASES`, or with no boundary open, is ignored. That is deliberate: `dispatchNextTrial` marks its phases on every call, and the first dispatch of a session and a regenerated trial happen outside any boundary, so they cost nothing and record nothing.

### Reading

| Method | Returns |
|---|---|
| `tickDurations()` | Recorded tick durations in seconds, oldest first — the newest `TickCapacity` of them once the ring has wrapped |
| `phaseTable()` | Table, one row per boundary, one variable per phase, seconds; `NaN` where a boundary never reached a phase (no recompile pending, say) |
| `summary()` | Struct, milliseconds: `NumTicks`, `NumTrials`, `Overruns`, `Period_ms`; `Tick` (`Median`/`P95`/`Max`); `Phase` (table `Phase`, `N`, `Median`, `P95`, `Max`); `Waited` (sum of phases through `trigger`); `Boundary` (sum of all phases) |
| `report()` | Logs the summary at `vprintf` level 1, one record per line, skipping phases never reached |

### Static

| Method | Behavior |
|---|---|
| `enabledByPref()` | True when preference `EPsych/TickStats` exists and is a true scalar. Read behind `ispref`, because `getpref` with a default **creates** a missing preference |

## Defaults that are decisions

- **Off unless asked for.** The cost of the instrument is paid only by the session that wants the numbers.
- **The tick record is a ring, the boundary record grows.** Ticks arrive every timer period and would grow without bound over a long session; boundaries arrive once a trial, and a session that runs past `TrialCapacity` is exactly the one whose late trials you want to see.
- **`P95` is `prctile`**, the Statistics Toolbox function, per the toolbox-over-hand-rolled convention.

## Usage

On a rig, set the preference once; RunExpt creates the recorder at Run (`ExptDispatch`) and logs a summary at Stop (`PsychTimerStop`). The object stays on `RUNTIME.TickStats` afterwards.

```matlab
setpref('EPsych', 'TickStats', true)    % record and report every session
setpref('EPsych', 'TickStats', false)   % stop
```

From a script:

```matlab
RUNTIME.TickStats = epsych.TickStats(Period = 0.01);
% ... run ...
S = RUNTIME.TickStats.summary();
RUNTIME.TickStats.report()
T = RUNTIME.TickStats.phaseTable();     % per-boundary detail, seconds
```

`tmp/bench_trial_boundary.m` drives the real trial loop from a timer callback against a call-counting stand-in for the device and brackets each tick with this class; `tmp/bench_rig_report.m` reports a real rig Preview with one field per `PHASES` entry.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime|epsych.Runtime-Class-Reference]] — holds the recorder on `TickStats`
- [[epsych.RunExpt|epsych.RunExpt-Class-Reference]] — creates and reports it
- [[epsych.EventHub|epsych.EventHub-Class-Reference]] — the deferred display work the `render` phase times
- [[Runtime-Performance]] — what the numbers have shown, and the settings that came of them
- [[Trial-Lifecycle]], [[Runtime-and-Events]] — the trial boundary in context
- Repo docs: [epsych_TickStats.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TickStats.md), [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md)
