# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Simulator` Class Reference

🚧 Executes a [[teensy.Program|teensy.Program-Class-Reference]] in MATLAB with no board attached — the **reference implementation of the firmware's execution semantics**: [obj/+teensy/@Simulator/Simulator.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Simulator/Simulator.m). **Under development.**

This page is the class card. For the semantics as a firmware contract, read the [wire protocol reference](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md); for the test bench that drives this class, [[Teensy-Trial-Designer]].

## Table of contents

- [Class diagram](#class-diagram)
- [The semantics the firmware must reproduce](#the-semantics-the-firmware-must-reproduce)
- [Properties](#properties)
- [Methods](#methods)
- [Simulated subjects and Monte Carlo](#simulated-subjects-and-monte-carlo)
- [The trace](#the-trace)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `teensy` package; the diagram drops the prefix. `$` marks a static member, `#` a protected one.

```mermaid
classDiagram
    direction LR

    class Simulator {
        +TimeStepMs
        +Seed
        +MaxDurationMs
        +RecordTrace
        +MaxTraceSamples
        #Program
        #CurrentStateIndex
        #StateElapsedMs
        #TrialElapsedMs
        #RespCode
        #RespLatency
        #Completed
        #Running
        #Inputs
        #Outputs
        #Counters
        #Timers
        #Events
        +CurrentState
        +reset()
        +start()
        +step(nSteps)
        +runFor(durationMs)
        +setInput(channel, value)
        +getOutput(channel)
        +trace()
        +runTrial(inputScript)
        +monteCarlo(program, responder, nTrials, options)$
        +Responder(kind, options)$
        -tick_()
        -updateInputs_(dt)
        -updateTimers_(dt)
        -evaluateTransitions_()
        -enterState_(idx)
        -runAction_(A)
        -evaluate_(C)
        -recordTrace_(force)
    }

    class Program
    class Condition
    class Action
    class BitMask {
        <<enumeration>>
    }

    Simulator --> Program : executes
    Simulator ..> Condition : evaluate_
    Simulator ..> Action : runAction_
    Simulator ..> BitMask : RespCode is a uint32 mask

    note for Simulator "Where this class and firmware/EPsychTeensy disagree, this class is right. BitMask is epsych.BitMask."
```

## The semantics the firmware must reproduce

The class help enumerates them, and they are the reason it exists:

1. **Fixed time step**, default 0.1 ms — the 10 kHz firmware ISR rate.
2. **Per step, in order**: advance the clock; sample and debounce inputs; update edge, level and threshold detectors and counters; advance global timers and pulse generators; evaluate the current state's transitions **in array order**.
3. **First matching transition wins.** When a state timer expires on the same step as an input edge, whichever transition is listed first is taken — which is why transition order is editable.
4. **On a transition**: exit actions, then transition actions, then the target's entry actions.
5. **Entering a state resets its state timer.** A self-transition resets it; a `Target` of `""` stays without resetting.
6. **Digital debounce** accepts a change only once the raw level has been stable for the channel's `DebounceMs`. **Analog detection is hysteretic**: high at `ThresholdHigh`, low at `ThresholdLow`, with an optional hold.
7. **Entering a terminal state latches `RespCode` and `RespLatency` and stops.**

Inputs are set in **logical units**: `0`/`1` for a digital channel — already polarity-corrected, so `1` always means "the animal is doing the thing" — and engineering units for an analog channel.

## Properties

Settable:

| Property | Default | Role |
|---|---|---|
| `TimeStepMs` | `0.1` | Tick size, matching the firmware's sampling rate |
| `Seed` | `0` | Seeds the private `RandStream` probability branches draw from |
| `MaxDurationMs` | `60000` | Safety stop for a trial that never completes |
| `RecordTrace` | `true` | Whether to keep a timeline |
| `MaxTraceSamples` | `200000` | Trace cap; past it the trace thins rather than growing |

`SetAccess = protected` — the state of the simulated machine:

| Property | Role |
|---|---|
| `Program` | The program being executed |
| `CurrentStateIndex`, `CurrentState` | Index, and the name (dependent; `""` before `start`) |
| `StateElapsedMs`, `TrialElapsedMs` | The two clocks conditions test |
| `RespCode` | `uint32` mask, OR-ed from each entered state's `RespCodeBits` |
| `RespLatency` | Milliseconds from trial start, written by a `MarkLatency` action. `NaN` until then |
| `Completed`, `Running` | Trial reached a terminal state; machine is stepping |
| `Inputs`, `Outputs` | Structs keyed by channel name. Outputs rest at their configured `IdleState` |
| `Counters`, `Timers` | Per counter: a count. Per timer: `Running`, `RemainingMs`, `Expired` |
| `Events` | `TimeMs` / `Name` / `Value` / `Kind` log — state entries, pulses, completion |

## Methods

| Method | Role |
|---|---|
| `reset()` | Return every simulated resource to idle, and rebuild the `RandStream` from `Seed` |
| `start()` | `reset`, then enter the program's start state. Logs and returns without running when there is no valid start state |
| `step(nSteps)` | Advance by whole ticks; stops at completion |
| `runFor(durationMs)` | Run until the time elapses, the trial completes, or `MaxDurationMs` is hit |
| `setInput(channel, value)` | Drive an input. Logs and returns for an unknown channel rather than throwing |
| `getOutput(channel)` | Current output level, `NaN` when unknown |
| `trace()` | The recorded timeline (below) |
| `runTrial(inputScript)` | One trial start to finish against a scripted or closed-loop input |

`runTrial` accepts four shapes of `inputScript`:

| Shape | Meaning |
|---|---|
| `[]` | No input at all; the trial runs on its timers |
| `Nx3 double` | Rows of `[timeMs, channelIndex, value]` |
| struct array | Fields `TimeMs`, `Channel` (name or index), `Value` |
| `function_handle` | `f(sim)`, called every step — closed-loop responding |

Scripted inputs are applied **before** the step that would sample them, so an event scheduled for time *t* is visible to the machine at time *t*.

## Simulated subjects and Monte Carlo

`teensy.Simulator.Responder(kind, ...)` returns a closed-loop input script — `runTrial` calls it every step with the simulator, and it drives inputs in response to what the machine is doing. That is what makes a Monte Carlo run informative: an open-loop script cannot show that a paradigm is, say, impossible to abort out of.

| Kind | Defaults |
|---|---|
| `perfect` | `PRespond = 1.00`, `LatencyMs = 300` |
| `guessing` | `PRespond = 0.50`, `LatencyMs = 500` |
| `impulsive` | Responds far too early |
| `sluggish` | Responds late |
| `biased` | Splits responses between `Channel` and `AltChannel` by `Bias` |
| `psychometric` | Response probability follows a logistic in a named `Variable`, with `Midpoint` and `Slope` |

Shared options: `Channel` (default: the first digital input), `AltChannel`, `PRespond`, `LatencyMs`, `LatencyJitterMs` (100), `HoldMs` (60), `Bias` (0.5), `Seed` (1).

`teensy.Simulator.monteCarlo(program, responder, nTrials, ...)` runs many trials and returns:

- **`results`** — a table with one row per trial: `TrialNum`, `RespCode`, `RespLatency`, `FinalState`, `DurationMs`, `Completed`, plus one logical column per response-outcome bit (`Hit`, `Miss`, `CorrectReject`, `FalseAlarm`, `Abort`, `Reward`, `Punish`).
- **`summary`** — `NTrials`, `CompleteRate`, `HitRate`, `FARate`, `MissRate`, `CRRate`, `AbortRate`, `MedianLatencyMs`, and `DPrime` where it can be computed.

Options: `TimeStepMs` (**0.5**, coarser than the simulator default), `MaxDurationMs`, `Seed`, `Progress` (called `f(i, nTrials)`), and `ShouldStop` (queried `tf = f()` after each trial). A run stopped early returns only the trials that ran, and `summary.NTrials` says how many — so a caller can tell a stopped run from a complete one.

> 🔑 This is the check that catches a paradigm which is **logically valid but behaviorally broken** — a response window that closes before the subject can reach the port, an unreachable "miss", a contingency where every trial aborts. Validation cannot see any of that; a few hundred simulated trials can. A useful sanity check: run a `guessing` subject against a detection task and confirm d′ comes out near zero. If it scores well above zero, something in the paradigm is leaking the answer.

## The trace

`trace()` returns `t` (ms), `StateIndex`, `StateName`, `Inputs`, `Outputs`, `Events`, `RespCode`, `RespLatency`, `Completed`, `Program`, and `Seed`. `Inputs` and `Outputs` are structs of vectors keyed by channel name, and the recorded input is the **debounced** level, not the raw one — what the machine acted on.

At `MaxTraceSamples` the recorder throws away every other sample and doubles its stride, so an arbitrarily long run stays inside a fixed memory budget while keeping uniform coverage of the whole run.

## Defaults that are decisions

- **This file is normative.** Where it and `firmware/EPsychTeensy/` disagree, this file is right — it is what the firmware author reads to know what to build.
- **Probability branches draw from a seeded `RandStream`, never `rand()`.** A simulated session replays identically, which is what makes a Monte Carlo result something to compare against.
- **`monteCarlo` gives each trial its own responder seed**, derived from the base `Seed`, so the run as a whole is reproducible while individual trials still differ.
- **`monteCarlo` defaults to a 0.5 ms step** rather than the simulator's 0.1 ms: throughput matters more than sub-tick precision when summarizing hundreds of trials.
- **An undelayed pulse goes high immediately, not on the next tick.** A reward pulse fired on entry to a *terminal* state would otherwise never appear at all — entering a terminal state stops the run, so there is no next step to apply it on. The firmware behaves the same way: its pulse generator is hardware-timed and keeps running after `TrialComplete` is raised.
- **Entering a terminal state forces a final trace sample.** Without it the trace stops at the state *before* the outcome, which reads as though the trial never finished.
- **An empty `And` is vacuously true and an empty `Or` vacuously false.** The evaluator emits a filler leaf rather than refusing; `validate()` flags the authoring error, so the two concerns stay separate.
- **`setInput` on an unknown channel logs and returns.** The test bench builds its controls from the program, and a channel renamed underneath a stale script must not abort a run.
- **Outputs rest at their channel's `IdleState`**, which is how a house light that is on between trials behaves.
- **The safety stop is a property, not a constant.** A paradigm whose trials legitimately run for minutes raises `MaxDurationMs`; a run that hits it logs at level 2 and stops rather than looping.

## Usage

Step it by hand:

```matlab
sim = teensy.Simulator(program);
sim.start();
sim.runFor(500);
sim.setInput("Poke", 1);
sim.runFor(2000);
disp(epsych.BitMask.decode(sim.RespCode))
```

One trial against a script or a subject:

```matlab
sim = teensy.Simulator(program, TimeStepMs = 0.5, Seed = 42);
T = sim.runTrial([800 1 1; 900 1 0]);       % a 100 ms poke at 800 ms
T = sim.runTrial(teensy.Simulator.Responder("perfect"));

plot(T.t, T.StateIndex);
```

A Monte Carlo sweep:

```matlab
r = teensy.Simulator.Responder("guessing");
[tbl, s] = teensy.Simulator.monteCarlo(program, r, 200);
fprintf('hit %.2f  fa %.2f  d'' %.2f\n', s.HitRate, s.FARate, s.DPrime);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — what it executes
- [[teensy.Condition Class Reference|teensy.Condition-Class-Reference]] · [[teensy.Action Class Reference|teensy.Action-Class-Reference]] — the two vocabularies it interprets
- [[teensy.Compiler Class Reference|teensy.Compiler-Class-Reference]] — the same program, emitted for the board
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — how `RespCode` decodes
- [[Teensy-Trial-Designer]] · [[Teensy-Program-Model]]
- Repo docs: [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md), [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
