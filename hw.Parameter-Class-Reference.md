# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.Parameter` Class Reference

One named, typed, bounded value that EPsych reads from or writes to a backend — the leaf of the hardware abstraction and the unit that every GUI control, trial column, and `DATA` field is built on: [obj/+hw/@Parameter/Parameter.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Parameter/Parameter.m).

This page is the class card. For the three-tier model it completes, read [[Hardware-Abstraction-Layer]]; for how parameters become trial columns, [[Protocol-Internals]] and [[Trial-Lifecycle]].

## Table of contents

- [Class diagram](#class-diagram)
- [Reading a value](#reading-a-value)
- [Writing a value: the pipeline](#writing-a-value-the-pipeline)
- [Identity and display](#identity-and-display)
- [Access and Type](#access-and-type)
- [Dispatch flags](#dispatch-flags)
- [Bounds and randomization](#bounds-and-randomization)
- [Expressions](#expressions)
- [Callbacks](#callbacks)
- [Serialization](#serialization)
- [Static helpers](#static-helpers)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Parameter {
        +Parent
        +HW
        +Name
        +Description
        +Unit
        +Module
        +Access
        +Type
        +Format
        +Visible
        +UpdateEveryTrial
        +SetOnce
        +PersistWithPhase
        +Values
        +Expression
        +Value
        +lastUpdated
        +isArray
        +isTrigger
        +isRandom
        +Min
        +Max
        +BoundsInclusive
        +ValueStr
        +validName
        +FullName
        +Trigger()
        +formatValue(v)
        +clampValue(v)
        +toStruct()
        +fromStruct(S, restoreValue)
        +toJSON()
        #randomize_value(v)
        #set_value(v)
        #clamp_value_(v)
        +normalizeValues(value)$
        +expressionSelectsIndex(type)$
        +isTransientControl(P)$
        +orderByDependencies(dispatch, all)$
        +selectValueByIndex(result, values, name)$
        +resolveExpressionContext(text, value, target)$
        +evalExpressionInContext(text, context, name)$
    }

    class Module {
        +Label
        +Name
        +Index
        +Fs
        +Parameters
        +add_parameter(name, value)
    }

    class Interface {
        <<abstract>>
        +get_parameter(name)
        +set_parameter(name, value)
        +trigger(name)
    }

    Module "1" o-- "0..*" Parameter : owns
    Parameter --> Module : back-reference
    Interface "1" o-- "1..*" Module : owns
    Parameter --> Interface : Parent / HW — reads and writes route here

    note for Parameter "Inherits matlab.mixin.SetGet. Value and lastUpdated are SetObservable, which is what lets gui.components.Parameter_Control seat itself on a PostSet instead of polling."
```

## Reading a value

`Value` is a `SetObservable`/`GetObservable` property with a `get` method, so **every read is a decision about where the truth lives**:

| Condition | Read comes from |
|---|---|
| `Access == 'Write'` | Nothing. Logs a critical record through `vprintf` and returns `NaN` |
| `Type == 'StimType'` | The locally stored object — always, on every backend |
| `Parent` is an `hw.Software` | The locally stored value (asking the backend would recurse) |
| `Parent.IsConnected` is false | The locally stored value — the design-time or last-written one |
| otherwise | `Parent.get_parameter(obj, includeInvisible=true)` — a real device round trip |

`'StimType'` reads locally *on purpose*: the write sends a stimulus down and the device keeps whatever it took from it — samples in a buffer, at best — so a hardware read would return derived data, not the stimulus. The object is host-side state, and this parameter is where it lives.

The disconnected fallback is what makes [[protocol|Protocol-Internals]] editing and `gui.ParameterDebugger`'s `(offline)` state work: an interface that was never connected still answers every read with the value the protocol carries.

## Writing a value: the pipeline

`set.Value` is not an assignment; it is a fixed sequence, and every stage can change the value:

```text
Access check ('Read' throws hw:Parameter:WriteAccessViolation)
  → validateStimTypeValue_        (skipped when an index-selecting Expression is in play)
  → PreUpdateFcn                  (observer only; cannot change the value)
  → randomize_value               (no-op unless isRandom)
  → Expression                    (evaluated on EVERY dispatch — see below)
  → validateStimTypeValue_        (only for an index-selecting Expression)
  → EvaluatorFcn                  (returns the value it wants stored)
  → clamp_value_                  (numeric types only, into [Min Max])
  → store; isArray = numel(value) > 1
  → Parent.set_parameter(obj, value)
  → lastUpdated = now
  → PostUpdateFcn
```

Two consequences worth stating outright:

- **A non-empty `Expression` overrides whatever was assigned**, every time. Constants therefore belong in `Values`, never as an Expression — see [[Designing-Protocols]].
- **`Value` is clamped on write and not on read.** A stored value outside `[Min Max]` is routine (a backend read-back, a protocol saved while a device reported 0, a `Min` edited after the fact), which is why `gui.components.Parameter_Control` clamps its *widget* seed rather than trusting the stored number.

## Identity and display

| Member | Kind | Role |
|---|---|---|
| `Name` | `char = 'Param'` | Display name. Editable without losing the wire name, which lives in `UserData.HardwareName` |
| `validName` | Dependent | `matlab.lang.makeValidName(Name)`. **This is the `DATA` field name** and what `gui.BehaviorGUI.resolveParameter_` matches on |
| `FullName` | Dependent | `Module.Name.Name`, or just `Name` when no module resolved |
| `Module` | property with a `get` method | The owning `hw.Module`. Resolves lazily — from `Parent` if that *is* a module, from the parent interface's single module, or by searching which module's `Parameters` contains this handle. Throws `hw:Parameter:ModuleUnresolved` if it cannot |
| `Description`, `Unit` | | Operator-facing text. `Unit` is appended to `ValueStr` |
| `Format` | `char = '%g'` | `sprintf` format. **Set automatically by `set.Type`** — `%s` for `String`/`File`/`StimType`, `%g` otherwise — so assigning `Type` after `Format` silently replaces it |
| `Visible` | `logical = true` | Invisible parameters are excluded from the trial table, from the `DATA` sweep, and from `all_parameters` by default |
| `handle` | | A GUI object associated with this parameter |
| `UserData` | | General-purpose. `UserData.HardwareName` is the reserved key the interface layer writes |

`ValueStr` and `formatValue(v)` differ in one way that matters on a live rig: `ValueStr` *reads* the parameter (a hardware round trip per call, and nothing at all on a write-only parameter, where it falls back to `Values{1}`), while `formatValue` formats a value the caller already holds. Backends log what they just wrote with `formatValue`.

## Access and Type

```matlab
Access ∈ {'Read', 'Write', 'Any', 'Read / Write'}     % 'Read / Write' normalizes to 'Any' in the constructor
Type   ∈ {'Float','Integer','Boolean','Buffer','Coefficient Buffer',
          'String','File','Undefined','StimType'}
```

`Access` is what separates the two consumers of a module's parameter table, and neither one errors when a flag moves:

| Consumer | Filter |
|---|---|
| Trial table (`epsych.Protocol.compile`) | `Visible && Access ~= 'Read'` |
| `DATA` sweep (`ep_TimerFcn_RunTime`) | `Visible && ~isTrigger && Access ~= 'Write'` |

So `Visible=true, Access='Any'` is trial **config** (a column *and* a `DATA` field), `Visible=true, Access='Read'` is a trial **result** (a `DATA` field only), and `Visible=false` is operator-facing only. [`hw.Bpod.populateModule_`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Bpod/populateModule_.m) carries the full derivation.

`Buffer` and `Coefficient Buffer` are the two types `gui.ParameterDebugger` and `epsych.SessionSnapshot` refuse to touch by default — megabytes off a device, and 16 MB into every saved `.mat` respectively.

## Dispatch flags

These three decide what `epsych.Runtime.dispatchNextTrial` does with the parameter, and they default off each other:

| Flag | Default | Meaning |
|---|---|---|
| `UpdateEveryTrial` | `true`, but `false` whenever `isTrigger` or `SetOnce` becomes true | The dispatcher writes this parameter on every trial |
| `SetOnce` | `false`, but `true` for `Type == 'Coefficient Buffer'` | Written on the **first** dispatch only. Only meaningful when `UpdateEveryTrial` is false |
| `PersistWithPhase` | `false` | The value travels with a saved phase file even though the dispatcher never refreshes it |

`set.isTrigger` **assigns `UpdateEveryTrial = ~isTrigger`** as a side effect: a trigger fires rather than carrying a per-trial value. An explicit `UpdateEveryTrial=` passed to the constructor always wins over both defaults, which is why it has no `arguments`-block default — "not stated" has to stay distinguishable from "stated as true".

`PersistWithPhase` exists for one distinction `hw.Parameter.isTransientControl` cannot otherwise make: a Boolean the operator sets and leaves set (*Present Catch Trials*) versus a momentary button. Without it, a phase load would restore a self-clearing toggle and re-fire it.

## Bounds and randomization

| Member | Default | Note |
|---|---|---|
| `Min`, `Max` | `-inf`, `inf` | Clamp targets. `SetObservable` and `AbortSet` |
| `BoundsInclusive` | `[true true]` | Which end is enforced by `clamp_value_` |
| `isRandom` | `false` | Each dispatch redraws `randi([Min Max])` |
| `clampValue(v)` | — | Public preview: returns the clamped value **and** whether it changed, without assigning. Used by the designer's calculation check |

`isRandom` and finite bounds are mutually enforcing: `set.isRandom` throws `hw:Parameter:RandomBoundsRequired` on an infinite bound, and `set.Min`/`set.Max` throw `hw:Parameter:RandomMinFinite`/`RandomMaxFinite` if you later widen one on a random parameter. There is no state in which a random parameter has nothing to draw from.

Clamping is skipped entirely for non-numeric values and for `StimType`, `String`, `File`, `Buffer`, and `Coefficient Buffer`.

> ⚠️ For a **balanced** sequence — an ITI, a hold duration — use `epsych.BlockSequence` and set `isRandom = false`. A parameter driven from a sequence while `isRandom` is true has its drawn value overwritten by `set.Value` on every dispatch.

## Expressions

`Expression` is a single MATLAB expression string, no assignments and no `;`, whose result becomes the new value. It is re-evaluated on every dispatch.

Inside it:

| Reference | Resolves to |
|---|---|
| `Value` | The incoming value |
| `ParamName` | A same-module parameter's value |
| `ModuleName.ParamName` | A cross-module parameter's value |
| `Param.Prop`, `ModuleName.Param.Prop` | `Min`, `Max`, `Values`, or `Value` of that parameter |

Two rules change what the result *means*:

- **Skipped at runtime when `numel(Values) > 1`** — a parameter with several design-time levels is driven by the trial table, not by an expression.
- **For `String` and `StimType`, the result is a 1-based index into `Values`**, not the value itself. `hw.Parameter.expressionSelectsIndex(type)` is the single predicate that decides which meaning applies, and it is what lets those types stay expression-driven with many items.

`hw.Parameter.orderByDependencies` returns the permutation that places expression parameters *after* the dispatched parameters whose values they read, so a chain resolves in one pass.

## Callbacks

Three hooks, each with an enable flag and an optional extra-argument cell:

| Hook | Signature | Position in the pipeline |
|---|---|---|
| `PreUpdateFcn` | `f(param, newValue, args{:})` | Before randomization and the expression. Observer only |
| `EvaluatorFcn` | `v = f(param, newValue, args{:})` | After the expression. **Returns** the value to store |
| `PostUpdateFcn` | `f(param, storedValue, args{:})` | After the backend write |

`PreUpdateFcnEnabled` / `EvaluatorFcnEnabled` / `PostUpdateFcnEnabled` (all `true`) turn a hook off without discarding the handle — which is how a GUI suspends a callback for the duration of one operation.

> `PostUpdateFcnArgs` is **not** serialized by `hw.Module.writeParametersJSON`; heterogeneous cell arrays do not round-trip reliably through JSON.

## Serialization

| Method | Role |
|---|---|
| `toStruct()` | Every metadata property plus `Values` **and** `Value`, with `Inf`/`-Inf`/`NaN` written as string sentinels and function handles as `func2str` text. This is what an `.eprot` stores and what `epsych.SessionSnapshot` and `hw.Replay` read back |
| `fromStruct(S, restoreValue)` | Apply a decoded struct. `restoreValue` defaults true; a phase load passes false for a transient control |
| `toJSON()` | Pretty-printed JSON of the same struct |

`Runtime.phaseParameterData` reads these structs straight out of a phase MAT file without reconstructing the object graph, which is why the fast parse costs nothing.

## Static helpers

```matlab
values = hw.Parameter.normalizeValues(value);              % any value -> 1xN cell of trial levels
tf     = hw.Parameter.expressionSelectsIndex(type);        % 'String'/'StimType' -> true
tf     = hw.Parameter.isTransientControl(P);               % trigger or momentary operator toggle
order  = hw.Parameter.orderByDependencies(dispatchP, allP);
[item, idx] = hw.Parameter.selectValueByIndex(result, values, paramName);
[text, ctx, info] = hw.Parameter.resolveExpressionContext(exprText, curVal, target, ...);
result = hw.Parameter.evalExpressionInContext(text, ctx, targetName);
```

`resolveExpressionContext` and `evalExpressionInContext` are the shared expression core: the runtime (`set.Value`) and the Protocol Designer's calculation checker use the same two calls, so what the designer previews is what the session evaluates.

## Defaults that are decisions

- **`Access` defaults to `'Any'`**, so a newly discovered parameter is both a trial column and a `DATA` field until someone narrows it.
- **`Type` defaults to `'Float'`**, but `hw.Module.add_parameter` overrides it: a char or string value forces `'String'` (unless `Type='File'` was asked for), and a `stimgen.StimType` forces `'StimType'`.
- **`Visible` defaults to `true`.** Hiding is the deliberate act; discovery should surface what it found.
- **`isArray` is not something you set** — `set.Value` recomputes it as `numel(value) > 1` on every write. The constructor option exists only to seed it before the first write.
- **A write-only read is a logged critical record, not an exception.** It returns `NaN` because the caller is usually a trial-end `DATA` sweep that must not abort a session over an unreadable tag.

## Usage

```matlab
% Parameters are normally created through the module, not the constructor:
P = module.add_parameter('PulseWidth', 5, ...
        Unit = 'ms', Type = 'Float', Min = 0, Max = 50, ...
        Description = "Reward valve open time");

P.Value = 12;              % runs the whole pipeline, then writes to the backend
disp(P.ValueStr)           % '12 ms'  (a device round trip if connected)
disp(P.validName)          % 'PulseWidth' — the DATA field name

% A derived parameter
P2 = module.add_parameter('PeriodMs', 0, Unit = 'ms');
P2.Expression = "1000 / FreqHz";     % re-evaluated on every dispatch

% A trigger
T = module.add_parameter('!StartTrial', 0, isTrigger = true);   % UpdateEveryTrial is now false
T.Trigger();

% Preview a clamp without assigning
[v, wasClamped] = P.clampValue(999);   % v = 50, wasClamped = true
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.Module Class Reference|hw.Module-Class-Reference]] — the container that creates parameters
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — the backend that reads and writes them
- [[Hardware-Abstraction-Layer]], [[Parameter-Files-and-Phases]], [[Designing-Protocols]]
- [[Trial-Lifecycle]] — where `UpdateEveryTrial`, `SetOnce`, and `Expression` are acted on
- Repo doc: [hw_Parameter.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Parameter.md)
