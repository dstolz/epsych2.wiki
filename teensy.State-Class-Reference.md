# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.State` Class Reference

🚧 One node of a trial contingency — what happens, and what leads away from it: [obj/+teensy/State.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/State.m). **Under development.**

This page is the class card. For the model as a whole, read [[Teensy-Program-Model]]; for building a paradigm out of states, [[Teensy-Trial-Designer]].

## Class diagram

Everything below is in the `teensy` package except `BitMask` (`epsych.BitMask`); the diagram drops the prefixes. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class State {
        +Name
        +Notes
        +DurationMs
        +EntryActions
        +ExitActions
        +Transitions
        +IsTerminal
        +RespCodeBits
        +Color
        +Position
        +describe()
        +targets()
        +respMask()
        +channelsUsed()
        +varsUsed()
        +validate(program, options)
        +toStruct()
        +defaultColor(role)$
        +fromStruct(S)$
    }

    class Program
    class Transition
    class Action
    class BitMask {
        <<enumeration>>
    }

    Program "1" o-- "0..*" State : owns
    State "1" o-- "0..*" Transition : first match wins
    State "1" o-- "0..*" Action : EntryActions and ExitActions
    State ..> BitMask : RespCodeBits

    note for State "VALUE class. DurationMs is untyped on purpose: a literal double or an at-Name reference to a teensy.Variable."
```

## What happens in a state

On entry the board runs `EntryActions` and ORs `RespCodeBits` into the trial's response code. It then evaluates `Transitions` **in array order** every tick and takes the first whose condition is true, running `ExitActions` and then that transition's own actions. A state with a finite `DurationMs` also has an implicit **state timer** that `teensy.Condition.timerElapsed` tests.

A terminal state ends the trial. Every program needs at least one that is reachable, or a trial can never complete.

## Properties

| Property | Default | Role |
|---|---|---|
| `Name` | `""` | MATLAB identifier, at most 23 characters, unique in a program |
| `Notes` | `""` | Free text shown in the inspector |
| `DurationMs` | `Inf` | State timeout; a literal or `"@Var"`. **`Inf` and `0` both mean no timer** |
| `EntryActions` | empty | [[teensy.Action\|teensy.Action-Class-Reference]] array run on entry, in order |
| `ExitActions` | empty | Run on leaving, in order |
| `Transitions` | empty | [[teensy.Transition\|teensy.Transition-Class-Reference]] array; **first match wins** |
| `IsTerminal` | `false` | Entering this state ends the trial |
| `RespCodeBits` | empty | [[epsych.BitMask\|epsych.BitMask-Class-Reference]] array OR-ed into the response code on entry |
| `Color` | `defaultColor("normal")` | RGB fill for the diagram node |
| `Position` | `[0 0]` | Diagram position in axis units; `Program.autoLayout` writes it |

The constructor also accepts `Role=` — `"start"`, `"normal"`, `"terminal"`, `"reward"`, `"punish"`, `"iti"` — which is a convenience that sets `Color` from the palette. It is applied first, so an explicit `Color` wins.

## Methods

| Method | Role |
|---|---|
| `describe()` | Short text for the state list — `"Cue (2000 ms, 2 ways out)"` |
| `targets()` | Names of the states this one can reach |
| `respMask()` | `RespCodeBits` folded into one `uint32`. Accepts a state **array** and folds all of them |
| `channelsUsed()`, `varsUsed()` | Every channel and variable named anywhere in the state, unique in first-use order |
| `validate(program, Where=...)` | Name, flow (no way out, unreachable outcome), and probability checks |
| `toStruct()` / `fromStruct(S)` | Exact round trip, including nested actions and transitions |
| `defaultColor(role)` (static) | The diagram fill for a role |

## Defaults that are decisions

- **`DurationMs` is untyped.** It holds a literal double or an `"@Var"` reference string, and the property setter normalizes either. Typing it `double` would forbid the reference that makes a duration a per-trial variable.
- **`Inf` and `0` both mean "no state timer".** `Inf` is the natural authoring default (a state you leave only on an input), and `0` is the firmware's sentinel; `teensy.Compiler.wireValue` collapses both onto `0` rather than overflowing the wire field.
- **`respMask` sets bit *n* as `2^(n-1)`.** `epsych.BitMask` values are **1-based bit indices**, so `Hit` (1) sets `0x1`. Getting this off by one silently corrupts every response code in a session while leaving everything looking plausible — `firmware/EPsychTeensy/BitMask.h` must mirror it.
- **Transition order is priority.** In a response window holding "poke rises → Hit" and "state timer → Miss", the order decides what happens when the animal pokes on the last tick. This is the single most common source of a paradigm that scores oddly.
- **A terminal state with no `RespCodeBits` reports `Undefined`**, which is almost never intended — `validate` warns about it, because every analysis downstream keys off `RespCode`.
- **The default palette is colour-blind safe.** `defaultColor` draws its hues from Okabe and Ito and tints each 55% toward white so black label text stays legible on a filled node. No pair in the set relies on a red/green distinction.
- **`Position` is data, not layout state.** It is saved with the program, so a diagram a user arranged by hand survives the file.

## Usage

```matlab
s = teensy.State("Cue", DurationMs = 2000, Role = "normal");
s.EntryActions = teensy.Action.pulse("Sync", 5);
s.Transitions = teensy.Transition.to("Reward", ...
    teensy.Condition.digitalEdge("Poke", "Rising"));

hit = teensy.State("Hit", IsTerminal = true, Role = "reward", ...
    RespCodeBits = [epsych.BitMask.Hit, epsych.BitMask.Reward]);
dec2bin(hit.respMask())
```

Adding one to a program — note that `Transitions` is edited **through** the program, because `States` is a value array:

```matlab
p.addState(hit);
p.States(end).EntryActions(end+1) = teensy.Action.markLatency();
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — the owner
- [[teensy.Transition Class Reference|teensy.Transition-Class-Reference]] · [[teensy.Action Class Reference|teensy.Action-Class-Reference]] · [[teensy.Condition Class Reference|teensy.Condition-Class-Reference]]
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — the response-code vocabulary
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]]
- Repo doc: [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
