# Teensy Program Model

Developer view of the Teensy trial-program feature: the `obj/+teensy/` data model, compiler, simulator, and wire protocol that turn an operant paradigm into a state table a Teensy 4.x executes on-device. For the GUI that end users drive, see [[Teensy-Trial-Designer]]; for the serial backend itself, see [[Hardware-Abstraction-Layer]].

> 🚧 **Under development.** This feature is not finished. The MATLAB-side model, compiler, and simulator are the most complete parts; the `hw.Teensy` backend and the on-device interpreter it targets are still being written and validated, so the wire protocol, capacity limits, and firmware semantics described below **may not be fully implemented yet** and can change without notice. Treat this page as the design contract between MATLAB and firmware rather than a description of shipped, verified behavior — and check the simulator against real hardware before trusting either.

## Table of contents

- [Why a program model at all](#why-a-program-model-at-all)
- [Class inventory](#class-inventory)
- [`teensy.Program`, the document](#teensyprogram-the-document)
- [`"@Name"` variable references](#name-variable-references)
- [Validation](#validation)
- [`teensy.Compiler` and the firmware limits](#teensycompiler-and-the-firmware-limits)
- [The wire protocol contract](#the-wire-protocol-contract)
- [`teensy.Simulator`, the normative reference](#teensysimulator-the-normative-reference)
- [Templates](#templates)
- [Mapping onto EPsych, and the `hw.Teensy` backend](#mapping-onto-epsych-and-the-hwteensy-backend)
- [See also](#see-also)

## Why a program model at all

The base EPsychTeensy firmware runs a *fixed* trial phase sequence configured through registry parameters — good for go/no-go detection and little else; every new paradigm would otherwise mean new firmware. Uploading a state table moves the paradigm from firmware into data: the board keeps the millisecond-scale work (debounce, pulse timing, threshold detection, response latency), while *what counts as a response* becomes something a researcher edits in a GUI and saves in a portable, versionable `.etsm` file. The cost is a small on-board interpreter — state table, fixed-depth expression evaluator, per-tick scheduler — all bounded and allocation-free, which is what preserves the timing guarantees.

`obj/+teensy/` has no dependency on the GUI layer: a program can be built, validated, compiled, and simulated entirely from the command line, which is what makes the feature testable headlessly ([tmp/smoke_test_teensy_designer.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_teensy_designer.m)).

## Class inventory

| Class | Kind | Role |
|---|---|---|
| `teensy.Program` | handle | The document: channels, variables, states, timers, counters |
| `teensy.Channel` | value | One logical I/O binding and its electrical settings |
| `teensy.Variable` | value | A named quantity that becomes an `hw.Parameter` |
| `teensy.State` | value | One phase of a trial |
| `teensy.Transition` | value | Condition + target + transition actions |
| `teensy.Condition` | value | A leaf test, or an And/Or/Not node over other conditions |
| `teensy.Action` | value | Output, timer, counter, or response-code operation |
| `teensy.BoardProfile` | value | Pin capabilities of a Teensy 4.0 or 4.1 |
| `teensy.Compiler` | handle | Program → wire records, with capacity checks |
| `teensy.Simulator` | handle | Reference implementation of the firmware semantics |
| `teensy.Templates` | static | Ready-made paradigms |

The kind column is the load-bearing design decision. Everything except `Program`, `Compiler`, `Simulator`, and the GUI is a **value class**: value semantics make `toStruct`/`fromStruct` an exact round trip, which makes the designer's undo stack exact, and make a full program snapshot cheap to take. `Program` is a handle class so the document has identity — mutators like `renameState` act in place and cascade.

## `teensy.Program`, the document

[obj/+teensy/@Program/Program.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Program/Program.m). Properties: `Name`, `Description`, `Author`, `BoxID`, `Board`, plus the five collections — `Channels`, `Variables`, `States` (typed object arrays), `GlobalTimers` (`Name`/`DurationMs` structs), and `Counters` (`Name`/`Channel`/`Edge` structs; counters increment in the firmware's sampling ISR so a fast lick train is counted exactly) — and `StartState`. Mutators: `addState`/`removeState`/`renameState`/`moveState`, `addChannel`/..., `addVariable`/..., `addTimer`, `addCounter`, plus `graph()`, `autoLayout()`, `summary()`, `save()`, and a `ProgramChanged` event.

```matlab
p = teensy.Program(Name = "Detect", BoxID = 1);
p.Channels = teensy.Channel.defaultSet();
p.addVariable(teensy.Variable("RespWinDur", Value = 2000, Min = 100, Max = 9000, Units = "ms"));
p.addState(teensy.State("Wait", DurationMs = "@RespWinDur"));
p.States(end).Transitions(end+1) = teensy.Transition.to("Hit", ...
    teensy.Condition.digitalEdge("Poke", "Rising"));
```

> 🔑 **Value classes everywhere except `Program`, `Compiler`, and `Simulator`.** Value semantics make `toStruct`/`fromStruct` an exact round trip, which is what makes the designer's undo exact and a full program snapshot cheap. `Program` is a handle so the document has identity and mutators can cascade in place.

**Renames cascade.** `renameState`, `renameChannel`, and `renameVariable` rewrite every reference to the old name — transition targets, condition channels, action channels, counter sources, and `@Name` references inside every numeric field, including operands nested inside And/Or/Not condition trees. One private traversal (`Program.applyRename_`) holds all the knowledge of where names can hide; splitting that across the mutators is exactly how a cascading rename quietly misses a nested operand.

> ⚠️ **One private traversal owns rename cascading — keep it that way.** `Program.applyRename_` knows every place a name can hide, including operands nested inside And/Or/Not condition trees. Splitting that logic across the individual mutators is precisely how a cascading rename quietly misses one.

## `"@Name"` variable references

Any numeric field in a `State`, `Action`, or `Condition` may hold a literal `double` or a string `"@Name"` referring to a `teensy.Variable`:

```matlab
[tf, name] = teensy.isVarRef(value);   % "@HoldTime" -> true, "HoldTime"
ref   = teensy.varRef("HoldTime");     % -> "@HoldTime"
value = program.resolve(ref);          % variable's current value, or NaN (logs, never throws)
```

A reference compiles to `#<varIdx>` — an index into the board's constant table. That is the mechanism for per-trial variation: the protocol writes the variable by name with an ordinary `SET`/`SETM` between trials, and the running state table picks up the new duration or threshold **without recompiling or re-uploading**.

> 🔑 **`"@Name"` is what makes a paradigm tunable without re-uploading.** A reference compiles to an index into the board's constant table, so the protocol writes the variable by name between trials and the running state table picks up the new duration or threshold in place.

## Validation

`program.validate()` returns a struct array of issues (`Severity` `"error"|"warning"|"info"`, `Category`, `Message`, `Where`, `Remedy`), built with `teensy.issue`. Program-level checks (duplicate names, pin conflicts, reachability, counter/timer wiring) live in `@Program/validate.m`; anything judgeable about one object in isolation lives on that object's own `validate`, so the designer's inspector panels can validate a single item as it is edited. Test reports with `teensy.Compiler.hasError(report)` — on an empty report, `[report.Severity]` is a `double []` and comparing it to a string throws.

## `teensy.Compiler` and the firmware limits

```matlab
c = teensy.Compiler();
result = c.compile(program);   % result.Ok, .Lines, .Text, .Report, .Stats
```

Compilation always returns a report, including when it refuses to emit. `teensy.Compiler.LIMITS` mirrors the compile-time array sizes in [firmware/EPsychTeensy/Config.h](https://github.com/dstolz/epsych2/blob/master/firmware/EPsychTeensy/Config.h) — changing one means changing both:

`MAX_STATES` 64, `MAX_CHANNELS` 32, `MAX_VARIABLES` 48, `MAX_TIMERS` 8, `MAX_COUNTERS` 8, `MAX_ACTIONS_PER_STATE` 8, `MAX_TRANSITIONS_PER_STATE` 8, `MAX_COND_TOKENS` 24, `MAX_STACK_DEPTH` 8, `MAX_NAME_CHARS` 23, `MAX_LINE_CHARS` 240 (must equal `hw.Teensy.MAX_LINE_LENGTH`).

## The wire protocol contract

Full specification: [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md) — the contract the firmware must match exactly. The essentials:

- Upload rides the same ASCII, LF-terminated, one-reply-per-command line protocol as the rest of the interface: `PROG BEGIN`, one record per line, `PROG END` (ack carries the accepted state count). **Every record is acknowledged individually**, so a rejection identifies the exact offending record; the host abandons the upload on first error and the board keeps running its previous program — a half-loaded state machine is worse than a stale one. `PROGCLR` reverts to the fixed-phase FSM; `PROG?` reads the running program back as text (`hw.Teensy.readProgramBlock`; there is deliberately no parser back into a `teensy.Program`).
- Record types: `V` header, `C` channel, `K` variable (constant slot), `G` global timer, `N` counter, `S` state, `A` action, `T` transition. Wire indices are **1-based**, matching positions in the `Program` collections; names appear once in their defining record and everything downstream refers by index.
- Transition conditions are postfix token sequences evaluated on a fixed stack of depth 8 — no allocation, no recursion, bounded time, hence safe inside the sampling ISR. `teensy.Condition.toPostfix` emits the tokens and reports the max stack depth; the compiler refuses anything exceeding the caps so the firmware never checks at runtime.
- Action and condition opcodes are the **0-based positions** in `teensy.Action.Kinds` and `teensy.Condition.LeafKinds`. When adding a kind, *append, never insert* — inserting renumbers every later opcode and silently invalidates programs already on boards. The full recipe for adding a kind (model, simulator, designer, firmware) is in the [developer reference](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md).
- Response codes are `epsych.BitMask` values — **1-based bit indices**: bit `b` sets `bitshift(uint32(1), b-1)`, so `Hit` (1) sets `0x1`. `firmware/EPsychTeensy/BitMask.h` must mirror `obj/+epsych/@BitMask/BitMask.m`; an off-by-one here corrupts every response code in a session while looking plausible.

> ⚠️ **Append opcodes, never insert.** Action and condition opcodes are 0-based positions in `teensy.Action.Kinds` / `teensy.Condition.LeafKinds`; inserting a kind renumbers every later opcode and silently invalidates programs already on boards. Likewise `teensy.Compiler.LIMITS` and `firmware/EPsychTeensy/Config.h` must be changed together, and `BitMask.h` must mirror `epsych.BitMask` — an off-by-one there corrupts every response code in a session while looking entirely plausible.

## `teensy.Simulator`, the normative reference

[obj/+teensy/@Simulator/Simulator.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Simulator/Simulator.m) is the reference implementation of the firmware's execution semantics — tick ordering, first-match-wins transitions, timer reset on entry, debounce, analog hysteresis, terminal latching. When the firmware and the simulator disagree, the simulator (and the protocol doc) is right; it tells the firmware author what to build. It powers the designer's test bench and the headless smoke tests.

> 🔑 **When the firmware and the simulator disagree, the simulator is right.** It is the normative reference for the firmware's execution semantics — tick ordering, first-match-wins transitions, timer reset on entry, debounce, hysteresis, terminal latching — and it tells the firmware author what to build. Probability branches draw from a seeded `RandStream`, never `rand`, so a run replays identically.

```matlab
sim = teensy.Simulator(program, TimeStepMs = 0.5, Seed = 42);
T = sim.runTrial([800 1 1; 900 1 0]);        % [timeMs, inputIndex, value]
decoded = epsych.BitMask.decode(sim.RespCode);
```

`runTrial` also accepts a struct array or a function handle for closed-loop responding; `teensy.Simulator.Responder` builds stochastic subjects and `teensy.Simulator.monteCarlo` runs many trials, returning a decoded table plus summary rates including d′. Probability branches draw from a `RandStream` seeded by `Seed`, never `rand`, so runs replay identically.

## Templates

`teensy.Templates.list()` / `.get(name)` provide ready-made paradigms: `Blank`, `GoNoGoDetection`, `TwoAlternativeForcedChoice`, `FixedRatio`, `ProgressiveRatio`, `NosePokeShaping`, `AppetitiveDetection` (matches the `cl_AppetitiveDetection` BehaviorGUI), and `PassiveExposure`.

## Mapping onto EPsych, and the `hw.Teensy` backend

`program.parameterSpecs()` describes the resulting `hw.Parameter` set without a live `hw.Module` (previewable, headlessly testable); `program.applyToModule(module)` creates the real parameters, skipping names the module already has so applying twice is idempotent. Every channel — input *and* output — is emitted as a readable parameter, so per-trial DATA records what each sensor and output was doing; a digital output held high for a state's duration doubles as a phase flag that `gui.components.Parameter_Monitor` renders as a lamp.

> ⚠️ **The three details below look like bugs and are not.** Each one silently breaks sessions if "cleaned up" — the `Access='Any'` triggers, the post-`add_parameter` assignment of `UpdateEveryTrial`, and the inconsistent `~<BoxID>` versus `x_*_<BoxID>` suffixes that `gui.components.OnlinePlot` looks up literally.

Three details that silently break sessions if "fixed":

- Triggers use `Access='Any'`, never `'Write'` — runtime lookups filter on `'Read'` access, so a `'Write'` trigger is never found and the run aborts with `epsych:RunExpt:MissingTrigger`.
- `UpdateEveryTrial` is assigned *after* `add_parameter` returns (no such option exists, and setting `isTrigger` rewrites the flag).
- `_TrigState~<BoxID>` / `_TrialNum~<BoxID>` use a `~<BoxID>` suffix while triggers use `x_*_<BoxID>`; `gui.components.OnlinePlot` looks up both literally, so the historical inconsistency must be preserved.

At runtime, [`hw.Teensy`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Teensy/Teensy.m) ([hw_Teensy.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy.md)) carries the program to the board via `sendProgramBlock` and discovers the resulting parameters from the firmware's `DESC?` descriptor. The board — running [firmware/EPsychTeensy](https://github.com/dstolz/epsych2/tree/master/firmware/EPsychTeensy) — executes the trial itself, so response-to-reward latency is bounded by the firmware scheduler rather than MATLAB timer jitter; EPsych's 10 ms runtime tick only polls trial completion and sweeps results (batched over a single `SNAP`, with coalesced `SETM` writes).

## See also

- [[Teensy-Trial-Designer]] — the user-facing designer GUI
- [[Hardware-Abstraction-Layer]] / [[Writing-a-Hardware-Backend]] — where `hw.Teensy` fits
- [[Trial-Lifecycle]] — how per-trial parameter dispatch drives the variables
- Repo docs: [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md), [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md), [hw_Teensy.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy.md)
