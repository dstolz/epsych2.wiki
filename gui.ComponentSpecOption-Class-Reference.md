# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.ComponentSpecOption` Class Reference

Value object describing a single option of a [[gui.ComponentSpec|gui.ComponentSpec-Class-Reference]]: [obj/+gui/ComponentSpecOption.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/ComponentSpecOption.m).

It mirrors [[hw.InterfaceSpecOption|hw.InterfaceSpecOption-Class-Reference]], and two things differ — both deliberate, and both explained below.

Where this page sits: the class card. For what a spec is for, see [[gui.ComponentSpec|gui.ComponentSpec-Class-Reference]].

## Class diagram

```mermaid
classDiagram
    direction LR
    class ComponentSpecOption {
        <<value>>
        +name
        +label
        +defaultValue
        +hasDefault
        +inputType
        +choices
        +isList
        +description
        +toPromptField()
        +fromStruct(s)$
        +normalizeArray(data)$
        +displayLabel(obj)$
    }
    class ComponentSpec {
        <<value>>
        +optionDefault(name)
        +declaresOption(name)
    }
    class BehaviorBuilder {
        +configureRegion()
        +generateCode()
    }
    ComponentSpec "1" o-- "0..*" ComponentSpecOption : options
    BehaviorBuilder --> ComponentSpecOption : toPromptField feeds the Configure form
    note for ComponentSpecOption "Value class. Naming defaultValue in the constructor is what sets hasDefault."
```

Everything above is in the `gui` package; the diagram drops the prefix.

## Properties

| Property | Default | Role |
|---|---|---|
| `name` | `''` | The option name, as the component's `arguments` block spells it. |
| `label` | `''` | Display label. Empty falls back to `name` split at camelCase, underscores to spaces. |
| `defaultValue` | `[]` | The declared default — meaningful only when `hasDefault` is true. |
| `hasDefault` | `false` | Whether the component **has** a default for this option. |
| `inputType` | `'text'` | `text` \| `numeric` \| `logical` \| `choice` \| `param` \| `paramlist`. |
| `choices` | `{}` | Items for `inputType = 'choice'`. |
| `isList` | `false` | The option takes several values. |
| `description` | `''` | Prose for the builder's form. |

## Methods

| Method | Purpose |
|---|---|
| `toPromptField()` | One row for `gui.BehaviorBuilder.promptFields`, which already speaks `Name`/`Label`/`Kind`/`Items`/`Value`. |
| `fromStruct(s)` **static** | Rebuild from a struct. A struct carrying `defaultValue` but no `hasDefault` is read as declaring one. |
| `normalizeArray(data)` **static** | Coerce objects or structs into a normalized array; anything else errors. |
| `displayLabel(obj)` **static** | The label-or-derived-name rule. |

## Defaults that are decisions

**`hasDefault = false` means "the component has none".** This is the difference
from `hw.InterfaceSpecOption`, and the whole point: when it is false,
`gui.BehaviorGUI.add` must not pass the option at all, which is what lets the
component fall back to the operator's own saved preference instead of being
handed a value nobody chose. `defaultValue = []` with `hasDefault = true` is a
real default of `[]` — a different thing.

Naming `defaultValue` in the constructor is what sets the flag, so the common
case needs no thought:

```matlab
gui.ComponentSpecOption('name','FontSize','defaultValue',12)   % hasDefault = true
gui.ComponentSpecOption('name','PreferenceTag')                % hasDefault = false
```

**`inputType` adds `param` and `paramlist`** over the hardware version. The
builder renders those as a parameter picker over the protocol snapshot rather
than as a free-text field.

**`toPromptField`'s `Kind` vocabulary is exactly the four
`promptFieldsImpl_` renders** — `text`, `numeric`, `logical`, `choice`. Anything
else silently becomes a text field, which is what a wider vocabulary did before
this method had a caller: `param` and `paramlist` map to `text`, shown as
comma-separated names.

## See also

- [[gui.ComponentSpec|gui.ComponentSpec-Class-Reference]] — the spec that owns these
- [[gui.BehaviorBuilder|gui.BehaviorBuilder-Class-Reference]] — the Configure... form
- [[hw.InterfaceSpecOption|hw.InterfaceSpecOption-Class-Reference]] — the hardware counterpart
- [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md)
