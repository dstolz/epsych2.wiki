# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Condition` Class Reference

🚧 One node of the boolean expression guarding a transition — either a leaf that tests the world, or an And/Or/Not over other conditions: [obj/+teensy/Condition.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Condition.m). **Under development.**

This page is the class card. For the postfix format the firmware evaluates, read the [wire protocol reference](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md); for the condition builder in the GUI, [[Teensy-Trial-Designer]].

## Class diagram

Everything below is in the `teensy` package; the diagram drops the prefix. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Condition {
        +LeafKinds
        +OperatorKinds
        +Kind
        +Channel
        +Edge
        +Level
        +Compare
        +Threshold
        +HoldMs
        +Counter
        +CompareOp
        +Count
        +Timer
        +Probability
        +Operands
        +isLeaf()
        +describe(program)
        +channelsUsed()
        +varsUsed()
        +toPostfix(program)
        +validate(program, options)
        +toStruct()
        +always()$
        +never()$
        +timerElapsed(afterMs)$
        +globalTimer(name)$
        +digitalEdge(channel, edge)$
        +digitalLevel(channel, level, holdMs)$
        +analogThreshold(channel, compare, threshold, holdMs)$
        +counterReached(name, op, count)$
        +probability(p)$
        +all(conditions)$
        +any(conditions)$
        +negate(condition)$
        +kindCode(kind)$
        +kindName(code)$
        +fromStruct(S)$
    }

    class Transition
    class Channel
    class Variable
    class Compiler

    Transition "1" o-- "1" Condition : the guard
    Condition "1" o-- "0..*" Condition : Operands, for And Or Not
    Condition --> Channel : by Name
    Condition --> Variable : at-Name in a numeric field
    Compiler ..> Condition : toPostfix emits the token list

    note for Condition "VALUE class, so a whole tree copies, compares and undoes for free. The Operands aggregation is the tree itself."
```

## The vocabulary

`LeafKinds` is a constant, **in wire-code order — the wire code is the 0-based index**:

| Code | Leaf kind | Tests |
|---|---|---|
| 0 | `Always` | Constant true |
| 1 | `Never` | Constant false |
| 2 | `StateTimer` | The state has run for `HoldMs`; **`0` means "use the state's own `DurationMs`"** |
| 3 | `GlobalTimer` | A named timer has expired |
| 4 | `DigitalEdge` | `Rising`, `Falling`, or `Either` on a channel — a discrete event |
| 5 | `DigitalLevel` | The channel sits at `Level`, optionally for `HoldMs` |
| 6 | `AnalogThreshold` | `Above`, `Below`, `CrossUp`, or `CrossDown` a `Threshold`, optionally held |
| 7 | `Counter` | A counter compared against `Count` with `GE`, `GT`, `LE`, `LT`, or `EQ` |
| 8 | `Probability` | Take this branch with probability `p` |

`OperatorKinds` is `["And", "Or", "Not"]`, whose operands live in `Operands`.

> 🔑 **Edge versus level matters.** "Poke rises" fires once when the animal enters the port. "Poke is high" is true the entire time it stays there, so a state whose only exit is a level condition fires immediately on re-entry if the animal never left.

## Properties

| Property | Default | Used by |
|---|---|---|
| `Kind` | `"Always"` | — |
| `Channel` | `""` | the digital and analog kinds |
| `Edge` | `"Rising"` | `DigitalEdge` |
| `Level` | `1` | `DigitalLevel` |
| `Compare` | `"Above"` | `AnalogThreshold` |
| `Threshold` | `2.5` | `AnalogThreshold`; literal or `"@Var"` |
| `HoldMs` | `0` | `StateTimer`, `DigitalLevel`, `AnalogThreshold`; literal or `"@Var"` |
| `Counter`, `CompareOp`, `Count` | `""`, `"GE"`, `1` | `Counter`; `Count` may be `"@Var"` |
| `Timer` | `""` | `GlobalTimer` |
| `Probability` | `0.5` | `Probability`; literal or `"@Var"` |
| `Operands` | empty | `And`, `Or`, `Not` |

`Threshold`, `HoldMs`, `Count`, and `Probability` each have a property setter that normalizes a literal-or-reference, which is what keeps `"@Name"` valid in a field otherwise holding a double.

## Building trees

Use the static constructors, not the raw constructor:

```matlab
teensy.Condition.timerElapsed()                                  % state timer
teensy.Condition.digitalEdge("Poke", "Rising")
teensy.Condition.digitalLevel("Lick", 1, 50)
teensy.Condition.analogThreshold("Mic", "Above", 2.5, 20)
teensy.Condition.counterReached("Licks", "GE", "@Requirement")
teensy.Condition.probability("@P_Catch")

c = teensy.Condition.all([a, b]);      % And
c = teensy.Condition.any([a, b]);      % Or
c = teensy.Condition.negate(a);        % Not
```

## `toPostfix` — what the firmware runs

`[tokens, maxDepth] = c.toPostfix(program)` flattens the tree into the postfix list a fixed-depth stack evaluator walks left to right. Each token carries `Op` (`leaf`/`and`/`or`/`not`), `Kind`, `Args` (`1x4`), `ArgRefs` (`1x4`), and `Text` — the wire token, `L<code>,<a1>,<a2>,<a3>,<a4>` for a leaf and `&`, `|`, `!` for an operator, with a slot holding a variable written `#<varIdx>`.

Per-kind operand layout:

| Kind | `Args` |
|---|---|
| `StateTimer` | `[afterMs 0 0 0]` |
| `GlobalTimer` | `[timerIdx 0 0 0]` |
| `DigitalEdge` | `[chanIdx edgeCode 0 0]` |
| `DigitalLevel` | `[chanIdx level holdMs 0]` |
| `AnalogThreshold` | `[chanIdx cmpCode threshold holdMs]` |
| `Counter` | `[counterIdx opCode count 0]` |
| `Probability` | `[p 0 0 0]` |

`ArgRefs` is `0` for a literal, `>0` for a variable index, and **`-1` for an unresolved reference** — which [[teensy.Compiler|teensy.Compiler-Class-Reference]] turns into a refusal to emit.

## Defaults that are decisions

- **A leaf carries four operands, not three.** An analog threshold needs all of channel, comparison, threshold, and hold time, and the wire format is fixed-width — so every leaf gets four.
- **`And` and `Or` fold left in pairs.** A flat chain of *N* operands evaluates at stack depth **2** instead of depth *N*, which is what keeps a readable "all of these five things" inside an 8-deep firmware stack.
- **The wire code is the position in `LeafKinds`.** Adding a kind means **appending**, never inserting: inserting renumbers every opcode after it and silently invalidates programs already on a board.
- **An empty `And` is vacuously true and an empty `Or` vacuously false.** The emitter substitutes an `Always` or `Never` filler rather than producing nothing; `validate` flags the authoring error, so a half-built condition still previews and simulates.
- **`toPostfix` without a program resolves every index to 0.** That is useful for previewing shape — the designer draws a condition before it is attached to anything — but not for uploading, which is why the compiler checks the indices separately.
- **`all` and `any` return a single condition unchanged.** Callers fold a list without special-casing the one-element case, and no pointless And node reaches the wire.
- **`HoldMs = 0` on a `StateTimer` means the state's own duration**, so the common case — "this state timed out" — needs no number typed anywhere but the state.
- **The condition language has no variable-to-variable comparison.** That is the reason `teensy.Templates.twoAFC_` cannot decide whether a choice was correct on-device: there is no way to test the chosen side against `@TrialType`, so the board records only which alternative was chosen and [[psychophysics.NAFC|psychophysics.NAFC-Class-Reference]] scores it.

## Usage

```matlab
c = teensy.Condition.all([ ...
        teensy.Condition.digitalEdge("Poke", "Rising"), ...
        teensy.Condition.analogThreshold("Mic", "Above", 2.5, 20)]);
disp(c.describe())                 % Poke rises AND Mic above 2.5 V for 20 ms

[tok, depth] = c.toPostfix(program);
disp([tok.Text])
fprintf('stack depth %d of %d\n', depth, teensy.Compiler.LIMITS.MAX_STACK_DEPTH);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Transition Class Reference|teensy.Transition-Class-Reference]] — what a condition guards
- [[teensy.Channel Class Reference|teensy.Channel-Class-Reference]] · [[teensy.Variable Class Reference|teensy.Variable-Class-Reference]] — what a leaf names
- [[teensy.Compiler Class Reference|teensy.Compiler-Class-Reference]] · [[teensy.Simulator Class Reference|teensy.Simulator-Class-Reference]] — the two consumers of `toPostfix`
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]]
- Repo docs: [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md), [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
