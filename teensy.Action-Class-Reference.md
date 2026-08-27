# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Action` Class Reference

🚧 One thing the board does on entering, leaving, or transitioning out of a state — **the only way a trial program changes the outside world or its own bookkeeping**: [obj/+teensy/Action.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Action.m). **Under development.**

This page is the class card. For the wire layout, read the [wire protocol reference](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md); for the model as a whole, [[Teensy-Program-Model]].

## Class diagram

Everything below is in the `teensy` package except `BitMask` (`epsych.BitMask`); the diagram drops the prefixes. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Action {
        +Kinds
        +Kind
        +Channel
        +Value
        +WidthMs
        +DelayMs
        +PeriodMs
        +Count
        +Timer
        +Counter
        +Bits
        +EventName
        +Variable
        +Notes
        +describe()
        +channelsUsed()
        +varsUsed()
        +respMask()
        +toArgs(program)
        +validate(program, options)
        +toStruct()
        +setOutput(channel, value)$
        +pulse(channel, widthMs, delayMs)$
        +pulseTrain(channel, widthMs, periodMs, count)$
        +analogOut(channel, value)$
        +startTimer(name, durationMs)$
        +cancelTimer(name)$
        +resetCounter(name)$
        +incrementCounter(name, step)$
        +addRespCode(bits)$
        +markLatency()$
        +logEvent(name, value)$
        +setVariable(name, value)$
        +sync(channel, widthMs)$
        +endTrial()$
        +kindCode(kind)$
        +kindName(code)$
        +fromStruct(S)$
    }

    class State
    class Transition
    class Channel
    class BitMask {
        <<enumeration>>
    }

    State "1" o-- "0..*" Action : EntryActions and ExitActions
    Transition "1" o-- "0..*" Action : fired as the edge is taken
    Action --> Channel : by Name
    Action ..> BitMask : Bits

    note for Action "VALUE class. Every numeric field accepts a literal double or an at-Name reference to a teensy.Variable, so reward duration or pulse width can be set per trial from the EPsych runtime."
```

## The kinds

`Kinds` is a constant, **in wire-code order — the wire code is the 0-based index**:

| Code | Kind | Does |
|---|---|---|
| 0 | `SetOutput` | Drive a digital output to a level |
| 1 | `Pulse` | One pulse of `WidthMs`, after `DelayMs` |
| 2 | `PulseTrain` | `Count` pulses of `WidthMs` every `PeriodMs` |
| 3 | `AnalogOut` | Write an analog output |
| 4 | `StartTimer` | Start a global timer, optionally overriding its duration |
| 5 | `CancelTimer` | Stop one |
| 6 | `ResetCounter` | Zero a counter |
| 7 | `IncrementCounter` | Add a step to one |
| 8 | `AddRespCode` | OR bits into the trial's response code |
| 9 | `MarkLatency` | Stamp `RespLatency` with the milliseconds since trial start |
| 10 | `LogEvent` | Append a labelled entry to the event log |
| 11 | `SetVariable` | Write a variable's value |
| 12 | `Sync` | A sync pulse to the acquisition system |
| 13 | `EndTrial` | End the trial |

Actions run **in array order**, so a state's `EntryActions` read top to bottom exactly as they fire.

## Properties

| Property | Default | Used by |
|---|---|---|
| `Kind` | `"SetOutput"` | — |
| `Channel` | `""` | the I/O kinds |
| `Value` | `1` | output level, timer override, counter step, variable value |
| `WidthMs` | `50` | `Pulse`, `PulseTrain`, `Sync` |
| `DelayMs` | `0` | `Pulse` |
| `PeriodMs` | `100` | `PulseTrain` |
| `Count` | `1` | `PulseTrain` |
| `Timer`, `Counter` | `""` | the timer and counter kinds |
| `Bits` | empty | `AddRespCode`; an [[epsych.BitMask\|epsych.BitMask-Class-Reference]] array |
| `EventName` | `""` | `LogEvent` |
| `Variable` | `""` | `SetVariable` |
| `Notes` | `""` | shown in the action table |

`Value`, `WidthMs`, `DelayMs`, `PeriodMs`, and `Count` each have a property setter normalizing a literal-or-reference, which is what keeps `"@Name"` valid in a field otherwise holding a double.

## Methods

| Method | Role |
|---|---|
| `describe()` | Table cell text — `"pulse Reward 40 ms"` |
| `channelsUsed()`, `varsUsed()` | Names this action drives, reads, or writes. Accept arrays |
| `respMask()` | `Bits` folded into one `uint32` |
| `toArgs(program)` | The four wire arguments and their reference flags |
| `validate(program, Where=...)` | Target resolution, timing sanity, and unresolved references |
| `toStruct()` / `fromStruct(S)` | Exact round trip |
| `kindCode`, `kindName` (static) | Between a kind name and its 0-based wire code |

Static constructors, one per kind — `setOutput`, `pulse`, `pulseTrain`, `analogOut`, `startTimer`, `cancelTimer`, `resetCounter`, `incrementCounter`, `addRespCode`, `markLatency`, `logEvent`, `setVariable`, `sync`, `endTrial`.

## `toArgs` — the wire layout

The wire line is `A <stateIdx> <when> <kind> <a1>..<a5>`, and `a5` carries the **transition order** for a transition action — so an action gets at most **four** arguments of its own:

| Kind | `args` |
|---|---|
| `SetOutput` | `[chanIdx level 0 0]` |
| `Pulse` | `[chanIdx widthMs delayMs 0]` |
| `PulseTrain` | `[chanIdx widthMs periodMs count]` |
| `AnalogOut` | `[chanIdx value 0 0]` |
| `StartTimer` | `[timerIdx durationOverrideMs 0 0]` |
| `CancelTimer` | `[timerIdx 0 0 0]` |
| `ResetCounter` | `[counterIdx 0 0 0]` |
| `IncrementCounter` | `[counterIdx step 0 0]` |
| `AddRespCode` | `[mask 0 0 0]` |
| `MarkLatency` | `[0 0 0 0]` |
| `LogEvent` | `[eventCode 0 0 0]` |
| `SetVariable` | `[varIdx value 0 0]` |
| `Sync` | `[chanIdx widthMs 0 0]` |
| `EndTrial` | `[0 0 0 0]` |

Indices are 1-based positions in the matching program array; `0` means unresolved. `refs` is `0` for a literal, `>0` for a variable index, `-1` for an unresolved reference.

## Defaults that are decisions

- **Four operands, because `a5` is spoken for.** The transition order has to travel with a transition action, and the record is fixed-width. One consequence: **`PulseTrain` cannot also carry a start delay** — use a delayed `Pulse`, or a preceding state, when a train needs to start late.
- **The wire code is the position in `Kinds`.** Adding a kind means **appending**, never inserting: inserting renumbers every opcode after it and silently invalidates programs already on a board.
- **`MarkLatency` is placed explicitly rather than inferred.** Latency is *not* "whichever input happened to fire" — placing the action is how a paradigm defines what it considers the response when several inputs are live.
- **Every numeric field takes a variable reference.** Reward duration, pulse width, and a counter step are exactly the things a training protocol steps between trials, and a reference costs nothing at run time: the firmware reads its constant table.
- **`Bits` is an `epsych.BitMask` array, not a number.** `respMask` folds it with the 1-based-bit-index rule the rest of the toolbox uses, so a response code assembled here decodes with `epsych.BitMask.decode`.
- **An undelayed pulse is asserted immediately.** In [[teensy.Simulator|teensy.Simulator-Class-Reference]] and on the board alike, a reward pulse fired on entry to a *terminal* state must appear even though entering that state stops the trial.

## Usage

```matlab
a = teensy.Action.pulse("Reward", 40);
disp(a.describe())                     % pulse Reward 40 ms

[args, refs] = a.toArgs(program);
```

Building an outcome state's entry actions:

```matlab
p.States(3).EntryActions(end+1) = teensy.Action.markLatency();
p.States(3).EntryActions(end+1) = teensy.Action.pulse("Reward", "@RewardDur");
p.States(3).EntryActions(end+1) = teensy.Action.setOutput("HouseLight", 0);
```

A phase flag — an output held high for the duration of a state, which becomes a readable parameter and a lamp in [[gui.components.Parameter_Monitor|gui.components.Parameter_Monitor-Class-Reference]]:

```matlab
p.States(2).EntryActions(end+1) = teensy.Action.setOutput("RespWindow", 1);
p.States(2).ExitActions(end+1)  = teensy.Action.setOutput("RespWindow", 0);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.State Class Reference|teensy.State-Class-Reference]] · [[teensy.Transition Class Reference|teensy.Transition-Class-Reference]] — the two owners
- [[teensy.Channel Class Reference|teensy.Channel-Class-Reference]] · [[teensy.Variable Class Reference|teensy.Variable-Class-Reference]]
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — the `Bits` vocabulary
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]]
- Repo docs: [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md), [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
