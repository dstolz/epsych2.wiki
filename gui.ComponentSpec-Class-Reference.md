# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.ComponentSpec` Class Reference

Value object describing how a reusable component is built into a behavior GUI and offered on the builder palette: [obj/+gui/ComponentSpec.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/ComponentSpec.m).

A component declares one static `getComponentSpec`, and three consumers read that single declaration — [[gui.BehaviorGUI|gui.BehaviorGUI-Class-Reference]]'s `add`, the [[Behavior-GUI-Builder]] palette, and its code generator. This is the same pattern [[hw.InterfaceSpec|hw.InterfaceSpec-Class-Reference]] provides for hardware backends, and it exists for the same reason: adding a component used to mean editing five hand-maintained places, one of them the base class itself.

Where this page sits: the class card. For placing components, see [[Building-a-Behavior-GUI]]; for the palette, [[Behavior-GUI-Builder]]; for the long-form rationale, [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md).

## Class diagram

```mermaid
classDiagram
    direction LR
    class ComponentSpec {
        <<value>>
        +className
        +type
        +label
        +category
        +shape
        +canvas
        +inject
        +fixedOptions
        +hostOptions
        +resolve
        +requires
        +requiredOptions
        +attachRuntime
        +preFcn
        +postFcn
        +keyBinding
        +placeable
        +poppable
        +isAbstract
        +needsPsych
        +hasOptions
        +optionDefault(name)
        +declaresOption(name)
        +toCatalogEntry()
        +forClass(cls, variant)$
        +packageSpecs(pkgName)$
        +flushCache()$
    }
    class ComponentSpecOption {
        <<value>>
        +name
        +defaultValue
        +hasDefault
        +inputType
        +toPromptField()
    }
    class BehaviorGUI {
        +add(cls, parent, ...)
    }
    class BehaviorBuilder {
        +componentCatalog()
        +generateCode()
    }
    ComponentSpec "1" o-- "0..*" ComponentSpecOption : options
    BehaviorGUI --> ComponentSpec : forClass, then builds to it
    BehaviorBuilder --> ComponentSpec : palette + emitter
    note for ComponentSpec "Value class. Specs are memoized by forClass, so editing one mid-session needs flushCache."
```

Everything above is in the `gui` package; the diagram drops the prefix.

## Shape: the positional argument list

`shape` is what `add` passes positionally, as tokens. Everything else the caller
names is forwarded as name-value options.

| Token | Resolves to |
|---|---|
| `parent` | The container passed to `add` |
| `figure` | The GUI's figure |
| `host` | The `gui.BehaviorGUI` itself |
| `runtime` | `obj.RUNTIME` |
| `psych` | `obj.Psych` |
| `psychOrRuntime` | `obj.Psych` when valid, else `obj.RUNTIME` |
| `keys` | `obj.Keys`, the [[gui.KeyBindings|gui.KeyBindings-Class-Reference]] |
| `canvas` | The axes made per `canvas` (`'axes'` or `'uiaxes'`) |
| `arg:Name` | The named option `Name`, **consumed** from the forwarded set |

`psychOrRuntime` is the rule only `gui.components.SessionPerformance` uses.
`gui.components.NextTrial`, `Notes`, `SyringePump` and `ParameterScatter` take
the runtime — four specs were initially written the other way, and the level-1
log line added when a constructor throws is what caught them.

## Properties

| Property | Default | Role |
|---|---|---|
| `className` | `''` | Fully-qualified class. Empty means `forClass` could not resolve it — `add` reports that at level 1 and skips the component. |
| `type` | `''` | Stable id used by `.eblt` layout specs. Falls back to the short class name. |
| `label` / `category` / `description` | `''` / `'Displays'` / `''` | Palette presentation. `label` falls back to the class name split at camelCase. |
| `shape` | `"parent"` | Positional argument tokens (above). |
| `canvas` | `'none'` | `none` \| `axes` \| `uiaxes`. `axes` is what the classic-axes components (OnlinePlot, PsychPlot) need. |
| `inject` | `struct()` | Option name → token, applied **only if the caller left it unstated**. |
| `fixedOptions` | `struct()` | Variant defaults. The caller still wins — matched case-insensitively, so `autocommit=false` beats a fixed `autoCommit=true`. |
| `hostOptions` | empty | Options the GUI acts on and never forwards (OnlinePlot's `TimeWindow`). |
| `resolve` / `resolveRequired` | empty / `false` | Options holding parameter names to resolve against `obj.P`. With `resolveRequired`, an unresolved name means the component is skipped. |
| `singleton` | `false` | At most one per GUI. |
| `requires` | empty | `psych` \| `psychPlot`. A precondition, not an error: unmet means `[]`. |
| `psychTypes` | empty | Which analysis classes satisfy `requires`. |
| `requiredOptions` | empty | Options that must be named or the component is skipped. |
| `attachRuntime` / `start` | `false` / `false` | Post-construction wiring the component asks for. |
| `preFcn` | `[]` | `opts = f(opts, guiObj, ctx)`, run **before** construction — for a decision that cannot be changed afterwards, like `Parameter_Control`'s widget type. |
| `postFcn` | `[]` | `f(h, guiObj, ctx)` after construction. |
| `registerName` | `''` | Name for the component toolbar and pop-out memory. |
| `keyBinding` / `keyAction` / `keyDescription` | `''` | Default chord, and the zero-argument method name (or `f(h, guiObj)`) it fires. |
| `options` | empty | `gui.ComponentSpecOption` array. |
| `placeable` | `true` | On the builder palette. `false` for the legacy `Performance` (it would collide with `SessionPerformance` over the `Performance` type) and `MicrophonePlot` (needs a specific parameter to mean anything). |
| `poppable` | `false` | OR-ed with `isa(cls,'gui.PopOut')`, so an adopter never has to declare it. |
| `emitClass` | `''` | Class the generator writes; defaults to `className`. |
| `isAbstract` | `false` | Recorded so `add` can refuse it as a **condition** rather than letting the constructor throw and logging a defect. |

`needsPsych` and `hasOptions` are dependent and read-only.

## Methods

| Method | Purpose |
|---|---|
| `optionDefault(name)` → `[v, has]` | The declared default. **`has = false` means the component has none**, so `add` must omit the argument rather than invent one. |
| `declaresOption(name)` | Whether the spec knows this option. Gates `PreferenceTag` minting in the builder. |
| `toCatalogEntry()` | The struct `gui.BehaviorBuilder.componentCatalog` has always returned, so every existing consumer keeps working unchanged. |
| `forClass(cls, variant)` **static** | Build a spec for a fully-qualified class name. **Never throws.** |
| `packageSpecs(pkgName)` **static** | Every placeable component in a package, sorted by category then label. |
| `flushCache()` **static** | Forget every memoized spec. |

## Inference: a class that declares nothing

`forClass` falls back to reading the constructor's argument **names**, matched
case-insensitively: `runtime`/`rt` → runtime, `pObj`/`psychObj` → psych,
`source`/`src` (leading only) → psychOrRuntime, `parent`/`container`/`hParent` →
parent, `fig`/`hFig`/`figure` → figure, `parentGUI`/`guiObj` → host,
`ax`/`hax`/`axes`/`haxes` → canvas, and `options`/`opts`/`varargin` → end of the
positional list. Anything else becomes `arg:Name`.

This is what makes a component from outside the toolbox work with no
registration anywhere:

```matlab
obj.add('mylab.RasterPlot', pnl, Channel=3);
```

Two limits follow from it. A constructor whose container is called something
unlisted (`hostPanel`) will **not** receive the container — declare a spec, or
rename the argument. And inference cannot see the `arguments` block, so an
inferred spec carries no option metadata; `add` still forwards every option
verbatim.

The names are read from the **source `function` line**, not from
`meta.method.InputNames`, which collapses every arguments-block signature with
name-value options to `{'varargin'}` — that is every component here. The regex
is anchored to a line starting with `function`, because an unanchored one
reached across a header comment containing a usage example and returned *those*
arguments.

## Defaults that are decisions

- **`hasDefault = false` is not "no value"** — it means the component has no
  default for that option, so `add` omits the argument entirely and the
  operator's saved preference survives. `defaultValue = []` with
  `hasDefault = true` is a real default of `[]`, a different thing.
- **A miss is not memoized.** An unresolvable class name is returned without
  being cached, so a GUI built before a lab's folder reached the path can find
  the component the moment it appears. Successful lookups *are* cached — a
  `feval` of a static `getComponentSpec` costs ~0.5 ms against ~0.008 ms for a
  hit, and a 30-component build would otherwise pay 14 ms.
- **`packageSpecs` is deliberately off `add`'s path.** Its first `.ClassList`
  touch parses every classdef in the package and costs ~1.1 s. It is for the
  builder palette, which opens once.
- **`isAbstract` exists so `add` can decline politely.** Before it,
  `gui.PopOut` reported as a defective constructor.
- Option names are matched **case-insensitively** against what the spec
  declares, mirroring the `arguments` blocks they land in. An option the spec
  does not know is forwarded exactly as written.

## Conventions for a new component

- Declare a `PreferenceTag` option (with **no** default) if the component
  remembers anything by tag. The builder unique-tags a component placed twice
  only when its spec declares that option — one that cannot take it would fail
  to construct on the second placement.
- Give an option a `defaultValue` only when the component has a real one.

## Usage

```matlab
methods (Static)
    function s = getComponentSpec()
        s = gui.ComponentSpec();
        s.shape    = ["runtime","parent"];
        s.category = 'Displays';
        s.options  = gui.ComponentSpecOption('name','PreferenceTag');
    end
end
```

```matlab
spec = gui.ComponentSpec.forClass('gui.components.NextTrial');
spec.shape                              % "runtime"    "parent"
[v, has] = spec.optionDefault('FontSize');
gui.ComponentSpec.flushCache();         % after editing a getComponentSpec
```

## See also

- [[gui.ComponentSpecOption|gui.ComponentSpecOption-Class-Reference]] — one option of a spec
- [[gui.BehaviorGUI|gui.BehaviorGUI-Class-Reference]] — `add`, the one consumer at runtime
- [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]] — palette and code generator
- [[hw.InterfaceSpec|hw.InterfaceSpec-Class-Reference]] — the same pattern for hardware backends
- [[Building-a-Behavior-GUI]], [[Behavior-GUI-Components]], [[Behavior-GUI-Builder]]
- [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md)
