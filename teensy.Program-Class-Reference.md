# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Program` Class Reference

🚧 The document a Teensy trial contingency is written as — channels, variables, states, and the transitions between them: [obj/+teensy/@Program/Program.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Program/Program.m). **Under development.**

This page is the class card. For the model as a whole, read [[Teensy-Program-Model]]; for the GUI that edits one, [[Teensy-Trial-Designer]].

## Table of contents

- [Class diagram](#class-diagram)
- [What a Program is](#what-a-program-is)
- [Properties](#properties)
- [Lookup and resolution](#lookup-and-resolution)
- [Mutators, and how renames cascade](#mutators-and-how-renames-cascade)
- [Analysis](#analysis)
- [Validation](#validation)
- [Mapping onto EPsych parameters](#mapping-onto-epsych-parameters)
- [Serialization](#serialization)
- [Events](#events)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `teensy` package; the diagram drops the prefix. `$` marks a static member.

```mermaid
classDiagram
    direction TB

    class Program {
        +Name
        +Description
        +Author
        +BoxID
        +Board
        +Channels
        +Variables
        +States
        +GlobalTimers
        +Counters
        +StartState
        +Created
        +Modified
        +Dirty
        +FORMAT_VERSION
        +CORE_TRIGGERS
        +stateIndex(name)
        +channelIndex(name)
        +variableIndex(name)
        +timerIndex(name)
        +counterIndex(name)
        +state(name)
        +channel(name)
        +variable(name)
        +resolve(valueOrRef)
        +addState(stateOrName)
        +removeState(name)
        +renameState(oldName, newName)
        +moveState(name, offset)
        +addChannel(channelOrName)
        +removeChannel(name)
        +renameChannel(oldName, newName)
        +addVariable(variableOrName)
        +removeVariable(name)
        +renameVariable(oldName, newName)
        +addTimer(name, durationMs)
        +removeTimer(name)
        +addCounter(name, channel, edge)
        +removeCounter(name)
        +touch()
        +clearDirty()
        +graph()
        +autoLayout()
        +summary()
        +validate()
        +parameterSpecs()
        +applyToModule(module, options)
        +toStruct()
        +save(filename)
        +fromStruct(S)$
        +load(filename)$
        -applyRename_(kind, oldName, newName)
    }

    class BoardProfile
    class Channel
    class Variable
    class State
    class Transition
    class Condition
    class Action

    Program "1" o-- "1" BoardProfile : pin authority
    Program "1" o-- "0..*" Channel : owns
    Program "1" o-- "0..*" Variable : owns
    Program "1" o-- "0..*" State : owns
    State "1" o-- "0..*" Transition : first match wins
    Transition "1" o-- "1" Condition : guard
    State "1" o-- "0..*" Action : entry and exit

    note for Program "The only HANDLE class in the model. Everything it contains is a VALUE class, which is what makes toStruct/fromStruct an exact round trip and undo correct by construction."
```

## What a Program is

A Program is a **trial contingency expressed as an explicit state machine**, held as data rather than as firmware. [[teensy.Compiler|teensy.Compiler-Class-Reference]] turns it into the record stream the board executes; [[teensy.Simulator|teensy.Simulator-Class-Reference]] runs it in MATLAB; [[teensy.TrialDesigner|teensy.TrialDesigner-Class-Reference]] edits it.

It is a **handle** class because the designer mutates it in place and several panels observe the same instance. Everything it contains is a **value** class — that pairing is the design decision the rest of the package follows from.

Nothing in `obj/+teensy/` depends on the GUI layer, so a program can be built, validated, compiled, and simulated from the command line. That is what makes the whole feature testable headlessly ([tmp/smoke_test_teensy_designer.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_teensy_designer.m)).

## Properties

| Property | Default | Role |
|---|---|---|
| `Name` | `"Untitled"` | Program name; saved with the file and shown in the designer title |
| `Description`, `Author` | `""` | Identification, edited from the designer's Edit Info dialog |
| `BoxID` | `1` | Subject box this program serves. **Drives the trigger names** the runtime and the shipped GUIs look up |
| `Board` | `teensy.BoardProfile()` (Teensy 4.1) | The [[teensy.BoardProfile\|teensy.BoardProfile-Class-Reference]] pin assignments are checked against |
| `Channels` | empty | [[teensy.Channel\|teensy.Channel-Class-Reference]] array — the only place a pin number appears |
| `Variables` | empty | [[teensy.Variable\|teensy.Variable-Class-Reference]] array — the quantities a protocol varies per trial |
| `States` | empty | [[teensy.State\|teensy.State-Class-Reference]] array. Order is presentation only |
| `GlobalTimers` | empty struct array | `Name` / `DurationMs`. The duration may be an `"@Var"` reference |
| `Counters` | empty struct array | `Name` / `Channel` / `Edge`. Counters increment in the firmware's sampling ISR, so a fast lick train is counted exactly |
| `StartState` | `""` | Name of the state a trial begins in |

`SetAccess = protected`:

| Property | Role |
|---|---|
| `Created`, `Modified` | `datetime` stamps. `Modified` is rewritten by `touch()` |
| `Dirty` | True once the program has changed since it was last saved; cleared by `save` and `clearDirty` |

Constants:

| Constant | Value | Meaning |
|---|---|---|
| `FORMAT_VERSION` | `1` | Bumped only when the serialized layout changes incompatibly |
| `CORE_TRIGGERS` | `["NewTrial", "ResetTrig"]` | The trigger names `parameterSpecs` emits as `x_<name>_<BoxID>` |

## Lookup and resolution

Every index method returns **0** when the name is absent, and every object accessor returns the empty object of its class — neither throws, because a half-built program has to keep rendering.

```matlab
i = p.stateIndex("Cue");        % 0 when absent
s = p.state("Cue");             % teensy.State.empty(1,0) when absent
v = p.variable("HoldTime");
```

`resolve(valueOrRef)` turns a literal-or-reference into a double, returning **`NaN`** for an unresolved reference and logging rather than throwing — again so a half-built program still renders and simulates.

```matlab
p.resolve(1500)          % 1500
p.resolve("@HoldTime")   % the variable's current value, or NaN
```

## Mutators, and how renames cascade

| Method | Behavior worth knowing |
|---|---|
| `addState`, `addChannel`, `addVariable` | Accept an object or a name; **uniquify the name** and return what was added. `addState` also adopts the state as `StartState` when there is none |
| `removeState(name)` | Deletes the state and leaves transitions pointing at the missing name — `validate()` then reports them. Silently rewriting them would hide the paradigm change from the user. When the start state goes, the first remaining state takes over |
| `renameState`, `renameChannel`, `renameVariable` | Rename **and rewrite every reference**, then `touch()` |
| `moveState(name, offset)` | Reorders the list. Order is presentation only — it is not evaluation priority (that is transition order, within a state) |
| `addTimer`, `removeTimer`, `addCounter`, `removeCounter` | The auxiliary resources conditions and actions address by name |
| `touch()` | Stamp `Modified`, set `Dirty`, and notify `ProgramChanged` — every mutator ends here |

A rename rewrites transition targets, condition channels, action channels, counter sources, and every `"@Name"` reference inside every numeric field — **including operands nested inside And/Or/Not trees**. One private traversal, `applyRename_`, is the single place that knows where names can hide. Splitting that knowledge across the individual mutators is how a cascading rename quietly misses a nested operand.

## Analysis

`graph()` returns the connectivity of the state machine as a **plain struct**, not a MATLAB `digraph`:

| Field | Contents |
|---|---|
| `Names` | `1xN` state names |
| `IsTerminal` | `1xN` logical |
| `Reachable` | `1xN` logical, BFS from `StartState` |
| `Successors` | `1xN` cell of successor indices |
| `Edges` | `1xM` struct array — `Source`, `Target`, `Order`, `Label` |

A `digraph` reorders edges internally, which would decouple an edge from its transition index — and the transition index is exactly what the designer needs to jump from an arrow back to the row that drew it.

`autoLayout()` assigns `State.Position` by BFS depth: depth gives the column, order within a depth gives the row, and **terminal states are pinned to the last column** so an outcome never appears upstream of the state that produced it. Deterministic, so re-laying out a diagram twice gives the same picture.

`summary()` returns multi-line text — name, board and box, counts, the outcome states with their response codes, and the channel map.

## Validation

`validate()` returns a `1xN` issue struct array (`Severity`, `Category`, `Message`, `Where`, `Remedy`), empty when the program is clean. Build issues with [teensy.issue](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/issue.m).

Two kinds of check live in `@Program/validate.m`: the ones that **span objects** — duplicate names, pin conflicts, reachability, terminal reachability, counter and timer wiring — and the aggregation of every contained object's own `validate`. Per-object checks stay with their object so the designer's inspector panels can validate a single item as it is edited.

> ⚠️ Test a report with `teensy.Compiler.hasError(report)`, never by indexing `[report.Severity]`: on an empty report that expression is a `double []`, and comparing it to a string throws.

`Where` is written as `State 'Cue' transition 2` or `Channel 'Poke'`, which is what lets the Compile tab's **Go To Issue** route back to the offending object.

## Mapping onto EPsych parameters

`parameterSpecs()` describes the `hw.Parameter` set this program needs **without a live [[hw.Module|hw.Module-Class-Reference]]**, so the designer can preview the parameter table with no hardware and the mapping can be tested headlessly. Each spec carries `Name`, `Value`, `Options`, `UpdateEveryTrial`, `Origin` (`core | variable | channel | counter`) and `Description`.

The names are not arbitrary:

| Name | Read literally by |
|---|---|
| `x_NewTrial_<BoxID>`, `x_ResetTrig_<BoxID>`, `x_TrialComplete_<BoxID>` | `epsych.Runtime.resolveTriggerParameters` — a missing one aborts the run |
| `_TrigState~<BoxID>`, `_TrialNum~<BoxID>` | [[gui.components.OnlinePlot\|gui.components.OnlinePlot-Class-Reference]] |
| `RespCode` | [[gui.components.History\|gui.components.History-Class-Reference]], [[psychophysics.Detection\|psychophysics.Detection-Class-Reference]] |
| `RespLatency` | Milliseconds from trial start to the `MarkLatency` action |
| `TrialType` | `psychophysics.Detection`, separately from `RespCode` |

Emitting all of them is what makes a Teensy protocol light up the shipped GUIs with no extra wiring. **Every channel — input *and* output — is emitted as a readable parameter**, so the per-trial DATA record carries what each sensor and each output was doing; a digital output held high for the duration of a state therefore becomes a lamp in [[gui.components.Parameter_Monitor|gui.components.Parameter_Monitor-Class-Reference]].

`applyToModule(module, Mode="merge")` turns the specs into real parameters. `"merge"` (the default) **skips names the module already has**, so applying twice is idempotent and hand-edited parameters survive; `"replace"` clears the module's parameters first.

## Serialization

| Method | Notes |
|---|---|
| `toStruct()` | No objects, no handles, no enumerations — so it survives both a MAT-file and a `jsonencode`/`jsondecode` round trip. Timestamps are ISO-8601 text because `jsondecode` turns a `datetime` into an opaque struct |
| `fromStruct(S)` (static) | Every field falls back to the constructor default when absent, and both the cell-wrapped shape `toStruct` writes and the bare shape `jsondecode` produces are accepted. Clears `Dirty` |
| `save(filename)` | `.etsm` MAT-file holding `Program`, `Format`, `FormatVersion`, `Saved`; writes JSON instead when the name ends `.json` |
| `load(filename)` (static) | Reads either. Throws `teensy:Program:FileNotFound` or `teensy:Program:InvalidFile` |

The exact round trip is what the designer's undo stack is built on: a snapshot taken through `toStruct` and restored through `fromStruct` reproduces the program exactly, so undo cannot drift from what was on screen.

## Events

| Event | Fired when |
|---|---|
| `ProgramChanged` | Every mutator, through `touch()` |

## Defaults that are decisions

- **Handle class holding value classes.** The GUI mutates one instance that several panels observe, so the document must be a handle; but a value-class content model is what makes `toStruct`/`fromStruct` an exact round trip and a snapshot cheap to take. Undo is therefore *restore a snapshot*, not *replay an inverse operation*.
- **`resolve` returns `NaN` rather than throwing.** A program under construction routinely references a variable that does not exist yet; throwing would make the designer unable to draw the very state being edited.
- **`removeState` leaves dangling transition targets.** `validate()` reports them. Rewriting them silently would change the paradigm without telling anyone.
- **`graph()` returns a struct, not a `digraph`.** `digraph` reorders edges, which would break the edge → transition-index mapping the designer navigates by.
- **`autoLayout` pins terminal states to the last column.** An outcome drawn upstream of the state that produced it misreads at a glance.
- **State list order is presentation only.** Priority lives on `State.Transitions`, where first match wins — see [[teensy.Transition|teensy.Transition-Class-Reference]].
- **`applyToModule` defaults to `merge`.** Applying a program twice must not destroy parameters someone edited by hand on the interface.
- **`FORMAT_VERSION` stays 1 while fields are additive**, because `fromStruct` defaults every absent field; `load` refuses a file written by a *newer* format rather than guessing.

## Usage

Building one from scratch:

```matlab
p = teensy.Program(Name = "Detect", BoxID = 1);
p.Channels = teensy.Channel.defaultSet();

p.addVariable(teensy.Variable("RespWinDur", Value = 2000, Min = 100, Max = 9000, Units = "ms"));

p.addState(teensy.State("ITI", DurationMs = 3000));
p.addState(teensy.State("Wait", DurationMs = "@RespWinDur"));
p.addState(teensy.State("Hit", IsTerminal = true, ...
    RespCodeBits = [epsych.BitMask.Hit, epsych.BitMask.Reward]));
p.StartState = "ITI";

p.States(1).Transitions(end+1) = teensy.Transition.to("Wait", teensy.Condition.timerElapsed());
p.States(2).Transitions(end+1) = teensy.Transition.to("Hit", ...
    teensy.Condition.digitalEdge("Poke", "Rising"));
p.States(3).EntryActions(end+1) = teensy.Action.markLatency();
p.States(3).EntryActions(end+1) = teensy.Action.pulse("Reward", 40);

p.autoLayout();
disp(p.summary())
```

Checking, compiling, and creating its parameters:

```matlab
iss = p.validate();
if ~teensy.Compiler.hasError(iss)
    r = teensy.Compiler().compile(p);
end

specs = p.parameterSpecs();
P = p.applyToModule(iface.Module(1));
p.save('detect.etsm');
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Compiler Class Reference|teensy.Compiler-Class-Reference]] · [[teensy.Simulator Class Reference|teensy.Simulator-Class-Reference]] · [[teensy.TrialDesigner Class Reference|teensy.TrialDesigner-Class-Reference]] · [[teensy.Templates Class Reference|teensy.Templates-Class-Reference]]
- [[teensy.Channel Class Reference|teensy.Channel-Class-Reference]] · [[teensy.Variable Class Reference|teensy.Variable-Class-Reference]] · [[teensy.State Class Reference|teensy.State-Class-Reference]] · [[teensy.Transition Class Reference|teensy.Transition-Class-Reference]] · [[teensy.Condition Class Reference|teensy.Condition-Class-Reference]] · [[teensy.Action Class Reference|teensy.Action-Class-Reference]] · [[teensy.BoardProfile Class Reference|teensy.BoardProfile-Class-Reference]]
- [[hw.Teensy Class Reference|hw.Teensy-Class-Reference]] — the transport this compiles for
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]] · [[Hardware-Abstraction-Layer]]
- Repo docs: [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md), [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md)
