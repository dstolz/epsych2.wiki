# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Variable` Class Reference

🚧 A named, per-trial-settable quantity that becomes an `hw.Parameter` — the seam between a compiled trial program and the EPsych runtime: [obj/+teensy/Variable.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Variable.m). **Under development.**

This page is the class card. For the model as a whole, read [[Teensy-Program-Model]]; for exposing a duration as a variable in the GUI, [[Teensy-Trial-Designer]].

## Class diagram

Everything below is in the `teensy` package except `Parameter` (`hw.Parameter`) and `Module` (`hw.Module`); the diagram drops the prefixes. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Variable {
        +Name
        +Type
        +Value
        +Min
        +Max
        +Units
        +Description
        +UpdateEveryTrial
        +Access
        +describe()
        +coerce(value)
        +toParameterSpec()
        +validate(program, options)
        +toStruct()
        +fromStruct(S)$
    }

    class Program {
        +resolve(valueOrRef)
        +parameterSpecs()
        +applyToModule(module)
    }
    class Condition
    class Action
    class State
    class Parameter
    class Module

    Program "1" o-- "0..*" Variable : owns
    Condition --> Variable : at-Name in a numeric field
    Action --> Variable : at-Name in a numeric field
    State --> Variable : at-Name in DurationMs
    Variable ..> Parameter : toParameterSpec builds one
    Module "1" o-- "0..*" Parameter

    note for Variable "VALUE class. A reference compiles to a constant-table index, which is how a protocol varies a duration or a threshold per trial without re-uploading the state table."
```

## What a Variable is for

Any numeric field of a [[teensy.Condition|teensy.Condition-Class-Reference]], a [[teensy.Action|teensy.Action-Class-Reference]], or a [[teensy.State|teensy.State-Class-Reference]]'s duration may hold `"@Name"` instead of a literal. On the wire that becomes `#<varIdx>`, and the firmware reads the current value out of its constant table — so the host changes it between trials with an ordinary `SET`, and **the state table is never re-uploaded**.

`teensy.Program.parameterSpecs` turns each Variable into an `hw.Parameter` definition, so the existing trial dispatcher, Protocol Designer, and runtime GUIs pick it up with no extra wiring.

Two package functions decide and build a reference; use them rather than testing for `"@"` by hand:

```matlab
[tf, name] = teensy.isVarRef("@HoldTime");   % true, "HoldTime"
ref = teensy.varRef("HoldTime");             % "@HoldTime"
value = program.resolve(ref);                % the current value, or NaN
```

## Properties

| Property | Default | Role |
|---|---|---|
| `Name` | `""` | MATLAB identifier, at most 23 characters |
| `Type` | `"Float"` | `"Float"`, `"Integer"`, or `"Boolean"` |
| `Value` | `0` | Default used when a trial does not set one |
| `Min`, `Max` | `-Inf`, `Inf` | Inclusive bounds, passed through to `hw.Parameter` |
| `Units` | `""` | Unit label, e.g. `"ms"` or `"dB"` |
| `Description` | `""` | One line shown in the variables table and in GUIs |
| `UpdateEveryTrial` | `true` | The runtime pushes it on every trial |
| `Access` | `"Any"` | `"Any"` (settable) or `"Read"` (reported by the board) |

## Methods

| Method | Role |
|---|---|
| `describe()` | One line — `"HoldTime = 500 ms [100..2000]"`, with `(read-only)` for `Access = "Read"` |
| `coerce(value)` | Clamp into `[Min, Max]`, then round for `Integer` or reduce to 0/1 for `Boolean` |
| `toParameterSpec()` | `Name`, `Value`, `Options` (Description, Unit, Access, Type, Min, Max), and `UpdateEveryTrial` |
| `validate(program, Where=...)` | Self-consistency — name, bounds, and value |
| `toStruct()` / `fromStruct(S)` | Exact round trip |

## Defaults that are decisions

- **`UpdateEveryTrial` defaults to `true`.** A variable exists because something varies; the exception — a value the operator sets once — is worth spelling out, and the default matches what the Variables tab's Per Trial checkbox shows ticked.
- **`UpdateEveryTrial` is returned *separately* by `toParameterSpec`.** `hw.Module.add_parameter` has no such option, and setting `isTrigger` rewrites the flag, so it must be assigned **after** `add_parameter` returns. `teensy.Program.applyToModule` does exactly that.
- **`coerce` is shared by the simulator and the compiler**, so a value typed in the GUI behaves exactly as the firmware would treat it — clamped and rounded the same way, in both places, once.
- **`Min`/`Max` default to `±Inf`.** An unbounded variable is legal; the bounds exist to reach `hw.Parameter`, where a control clamps the operator's edit field.
- **`Access = "Read"` makes a Variable a *report*, not an input.** That is how a quantity the board computes reaches the trial record through the same mechanism as one the host sets.
- **`Type` is `Float` by default**, so a duration or a threshold needs no declaration; `Integer` and `Boolean` exist because the firmware's constant table stores `F`, `I`, and `B` distinctly and `coerce` must agree with it.

## Usage

```matlab
v = teensy.Variable("HoldTime", Type = "Integer", Value = 500, ...
    Min = 100, Max = 2000, Units = "ms");
disp(v.describe())

c = teensy.Condition.digitalLevel("Poke", 1, teensy.varRef(v.Name));
p.addVariable(v);
```

Materializing it as a parameter, the way `applyToModule` does:

```matlab
spec = v.toParameterSpec();
nv = namedargs2cell(spec.Options);
P = module.add_parameter(spec.Name, spec.Value, nv{:});
P.UpdateEveryTrial = spec.UpdateEveryTrial;
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — the owner, and `resolve` / `parameterSpecs` / `applyToModule`
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] · [[hw.Module Class Reference|hw.Module-Class-Reference]] — what a Variable becomes
- [[teensy.Condition Class Reference|teensy.Condition-Class-Reference]] · [[teensy.Action Class Reference|teensy.Action-Class-Reference]] · [[teensy.State Class Reference|teensy.State-Class-Reference]] — the three places a reference can appear
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]] · [[Parameter-Files-and-Phases]]
- Repo doc: [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
