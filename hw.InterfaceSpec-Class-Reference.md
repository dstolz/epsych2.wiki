# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.InterfaceSpec` Class Reference

The value object a backend returns from `getCreationSpec()` to describe how it can be constructed — what the Protocol Designer's **Add Interface** dialog is built from: [obj/+hw/InterfaceSpec.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/InterfaceSpec.m).

This page is the class card. To author a backend that returns one, follow [[Writing-a-Hardware-Backend]].

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class Interface {
        <<abstract>>
        +getCreationSpec()$
    }

    class InterfaceSpec {
        +type
        +label
        +description
        +options
        +createFcn
        +fromStruct(specStruct)$
        +normalize(specData)$
        +normalized()
    }

    class InterfaceSpecOption {
        +name
        +label
        +defaultValue
        +required
        +inputType
        +controlType
        +scope
    }

    Interface ..> InterfaceSpec : getCreationSpec returns
    InterfaceSpec "1" o-- "0..*" InterfaceSpecOption : one per constructor option
    InterfaceSpec ..> Interface : createFcn(opts) builds

    note for InterfaceSpec "Value class, not a handle. Every mutator returns a new object, which is why the constructor and both statics end in obj = obj.normalized()."
```

## Why it exists

Nothing outside `obj/+hw/` knows what arguments a given backend's constructor takes. `epsych.ProtocolDesigner` builds its dialog entirely from the spec — a field per option, of the control type the option names — and then calls `createFcn` with a struct of what the operator typed. Adding an option to a backend therefore changes its dialog with no GUI edit at all.

`createFcn` closes the loop: it is a function handle taking one options struct and returning a constructed interface.

```matlab
@(opts) hw.TDT_Synapse(char(opts.server))
```

> ⚠️ **`getCreationSpec` is not the whole registration.** A new backend also has to appear in `getAvailableInterfaceSpecs`, `getInterfaceEditState`, `epsych.Protocol.toStruct`, and `epsych.Protocol.createInterfaceFromStruct_`. Missing the last one fails *silently* — saved protocols reload as `hw.Software` stubs. See [[Writing-a-Hardware-Backend]].

## Properties

| Property | Type | Role |
|---|---|---|
| `type` | `char` | Stable identifier, matching the backend's constant `Type`. **This is the serialization key** written into an `.eprot`, so renaming it orphans saved protocols |
| `label` | `char` | The name a person sees — `'TDT RPcoX'`, `'Syringe Pump'`. `hw.Interface.displayLabel()` falls back to it, and then to the class name |
| `description` | `char` | One line of help text shown in the designer |
| `options` | `hw.InterfaceSpecOption` array | One entry per constructor option. Empty array when the backend takes none |
| `createFcn` | function handle | `iface = createFcn(optionsStruct)` |

## Construction and normalization

```matlab
spec = hw.InterfaceSpec(type, label, description, options, createFcn);
```

All five arguments are positional and all are optional — `nargin` guards let a partial spec be built and filled in. Every path ends by calling `normalized()`, which coerces the three text properties through `char(string(...))` and runs `options` through `hw.InterfaceSpecOption.normalizeArray`. That is what lets a backend hand the constructor strings, chars, or a plain struct array and get a consistent object back.

| Static | Role |
|---|---|
| `fromStruct(specStruct)` | Build from a decoded struct, field by field, skipping fields that are absent. Returns its input unchanged if already an `hw.InterfaceSpec` |
| `normalize(specData)` | Accept either form and always return a normalized spec. The tolerant entry point callers use |

Both are idempotent on an existing spec, which is the point: a caller holding "something spec-shaped" never has to test what it has.

## Defaults that are decisions

- **`options` defaults to an empty `1x0` `hw.InterfaceSpecOption`, not `[]`.** A typed empty means `numel(spec.options)` and `for o = spec.options` work without a guard in the designer's dialog builder.
- **`createFcn` defaults to `[]`**, untyped. A spec used only for display — reading a saved protocol's interface list — needs no factory.
- **Nothing is validated.** A missing `type` or an unset `createFcn` is not an error here; the failure surfaces where the spec is used. The class is a description, and the four registry sites are where a backend is actually admitted.

## Usage

```matlab
% What a simple backend returns:
spec = hw.InterfaceSpec( ...
    char(hw.Software.Type), ...
    'Software', ...
    'In-memory interface for design-time parameters and testing.', ...
    hw.InterfaceSpecOption.empty(1, 0), ...
    @(~) hw.Software());

% With one option:
spec = hw.InterfaceSpec( ...
    char(hw.TDT_Synapse.Type), 'TDT Synapse', ...
    'Connect to a Synapse server and discover its modules.', ...
    hw.InterfaceSpecOption('name','server', 'label','Server', ...
        'defaultValue','localhost', 'inputType','text'), ...
    @(opts) hw.TDT_Synapse(char(opts.server)));

% What the designer does with it:
iface = spec.createFcn(struct('server', 'rig-pc'));
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.InterfaceSpecOption Class Reference|hw.InterfaceSpecOption-Class-Reference]] — one field of the dialog
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — where `getCreationSpec` is declared abstract
- [[Writing-a-Hardware-Backend]] — the four registration sites
- [[Designing-Protocols]], [[Protocol-Internals]]
- Repo doc: [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md)
