# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Transition` Class Reference

🚧 One guarded edge out of a state: [obj/+teensy/Transition.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Transition.m). **Under development.**

This page is the class card. For the model as a whole, read [[Teensy-Program-Model]]; for why transition order is the first thing to check when a paradigm scores oddly, [[Teensy-Trial-Designer]].

## Class diagram

Everything below is in the `teensy` package; the diagram drops the prefix. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Transition {
        +Condition
        +Target
        +Actions
        +Notes
        +describe(program)
        +channelsUsed()
        +varsUsed()
        +validate(program, options)
        +toStruct()
        +to(target, condition, actions)$
        +fromStruct(S)$
    }

    class State
    class Condition
    class Action

    State "1" o-- "0..*" Transition : evaluated in array order
    Transition "1" o-- "1" Condition : the guard
    Transition "1" o-- "0..*" Action : fired as the edge is taken
    Transition --> State : Target, by name

    note for Transition "VALUE class. The FIRST transition whose condition is true wins, and the rest are not even evaluated - so array order is priority."
```

## Properties

| Property | Default | Role |
|---|---|---|
| `Condition` | `teensy.Condition()` (Always) | The [[teensy.Condition\|teensy.Condition-Class-Reference]] guarding the edge |
| `Target` | `""` | Destination state name, or `""` to **stay in the current state** |
| `Actions` | empty | [[teensy.Action\|teensy.Action-Class-Reference]] array fired as the edge is taken, between the source's exit actions and the target's entry actions |
| `Notes` | `""` | Free text shown in the transition table |

## Methods

| Method | Role |
|---|---|
| `describe(program)` | Diagram arrow label — `"Poke rises -> Reward [pulse Reward 40 ms]"`. Passing the program lets the condition render analog units correctly; an empty `Target` renders as `"stay"` |
| `channelsUsed()`, `varsUsed()` | Names referenced by the condition and the actions together, unique in first-use order. Accept arrays |
| `validate(program, Where=...)` | Target resolution, plus the condition's and every action's own `validate` |
| `to(target, condition, actions)` (static) | The ordinary constructor. `condition` defaults to `Always`, which makes an unconditional edge |
| `toStruct()` / `fromStruct(S)` | Exact round trip, including the whole condition tree |

## Defaults that are decisions

- **Array order is priority, and the first match wins.** The rest are not evaluated. This is why the designer numbers the rows and offers `^` / `v` to reorder them: in a response window with "poke rises → Hit" and "state timer → Miss", the order alone decides how a poke on the last tick is scored.
- **An empty `Target` means "stay", not "error".** That is how a transition fires actions — count a lick, log an event, bump a counter — without leaving the state. On the wire it is a `targetIdx` of `-1`, which stays **without resetting the state timer**; a self-transition naming the state explicitly *does* reset it.
- **An empty `Target` with no `Actions` is a warning.** Such an edge stays in the state and does nothing, which is always an authoring slip.
- **A dangling `Target` is an error, not a silent repair.** `Program.removeState` deliberately leaves transitions pointing at the missing name so `validate` can report them; rewriting them would change the paradigm without telling anyone.
- **`to` defaults its condition to `Always`.** An unconditional edge is a real and common thing — the exit from a terminal-adjacent state, or a fall-through last row — and spelling `teensy.Condition.always()` at every such site adds nothing.
- **`fromStruct` falls back to the current defaults field by field**, so a program written before `Notes` existed still loads, and a missing or empty condition becomes `Always` rather than an empty object the evaluator could not run.

## Usage

```matlab
t = teensy.Transition.to("Reward", ...
    teensy.Condition.digitalEdge("Poke", "Rising"), ...
    teensy.Action.pulse("Reward", 40));
disp(t.describe())      % Poke rises -> Reward [pulse Reward 40 ms]
```

Wiring a response window, where the order is the paradigm:

```matlab
p.States(4).Transitions(end+1) = teensy.Transition.to("Hit", ...
    teensy.Condition.digitalEdge("Poke", "Rising"));       % checked first
p.States(4).Transitions(end+1) = teensy.Transition.to("Miss", ...
    teensy.Condition.timerElapsed());                      % only if no poke
```

An action-only edge that stays put:

```matlab
p.States(2).Transitions(end+1) = teensy.Transition.to("", ...
    teensy.Condition.digitalEdge("Lick", "Rising"), ...
    teensy.Action.incrementCounter("Licks"));
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.State Class Reference|teensy.State-Class-Reference]] — the owner
- [[teensy.Condition Class Reference|teensy.Condition-Class-Reference]] — the guard
- [[teensy.Action Class Reference|teensy.Action-Class-Reference]] — what the edge does on the way
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]]
- Repo doc: [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
