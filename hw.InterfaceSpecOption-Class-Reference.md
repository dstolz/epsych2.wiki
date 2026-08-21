# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `hw.InterfaceSpecOption` Class Reference

One constructor option of a backend, described well enough for the Protocol Designer to render a control for it and collect a value: [obj/+hw/InterfaceSpecOption.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/InterfaceSpecOption.m).

This page is the class card. It is only ever used inside an [[hw.InterfaceSpec|hw.InterfaceSpec-Class-Reference]]; start there.

## Class diagram

Everything below is in the `hw` package; the diagram drops the prefix.

```mermaid
classDiagram
    direction LR

    class InterfaceSpec {
        +type
        +label
        +options
        +createFcn
    }

    class InterfaceSpecOption {
        +name
        +label
        +defaultValue
        +required
        +inputType
        +choices
        +isList
        +scope
        +allowScalarExpansion
        +controlType
        +getFile
        +getFolder
        +fileFilter
        +fileDialogTitle
        +description
        +fromStruct(optionStruct)$
        +normalizeArray(optionData)$
        +normalized()
        -inferControlType(option)$
    }

    InterfaceSpec "1" o-- "0..*" InterfaceSpecOption : one per constructor option

    note for InterfaceSpecOption "Value class. normalized() is called at the end of every construction path, which is what makes controlType optional."
```

## Properties

### What the option is

| Property | Default | Role |
|---|---|---|
| `name` | `''` | The field name in the struct handed to `createFcn` |
| `label` | `''` | The control's label in the dialog |
| `description` | `''` | Help text / tooltip |
| `defaultValue` | `[]` | What the field is seeded with |
| `required` | `false` | Whether the dialog refuses an empty value |

### How it is entered

| Property | Default | Role |
|---|---|---|
| `inputType` | `'text'` | The value's kind: `'text'`, `'numeric'`, `'choice'`, `'logical'` |
| `choices` | `{}` | The allowed values when `inputType` is `'choice'` |
| `isList` | `false` | The option takes several values, one per module |
| `controlType` | `''` → inferred | The widget: `'text'`, `'numeric'`, `'checkbox'`, `'dropdown'`, `'textarea'`, `'multiselect'` |
| `getFile` / `getFolder` | `false` | Add a browse button of that kind |
| `fileFilter` | `{'*.*', 'All Files (*.*)'}` | The browse dialog's filter |
| `fileDialogTitle` | `''` → the `label` | The browse dialog's title |

### How it maps onto the backend

| Property | Default | Role |
|---|---|---|
| `scope` | `'interface'` | `'interface'` = one value for the whole backend; `'module'` = one value **per module** |
| `allowScalarExpansion` | `false` | A single value entered for a `'module'`-scoped option is repeated across every module |

`scope` and `allowScalarExpansion` together are what let `hw.TDT_RPcox` take a list of circuit files (one per device, `scope='module'`, no expansion) alongside a device number that may be given once for all of them (`scope='module'`, `allowScalarExpansion=true`).

## Construction

Two forms, and the odd-argument case is an error rather than a silent truncation:

```matlab
o = hw.InterfaceSpecOption('name','port', 'label','Serial Port', 'inputType','text');
o = hw.InterfaceSpecOption(someStruct);       % or another InterfaceSpecOption
```

Name/value pairs are assigned straight onto the properties, so a misspelled option name fails at the assignment — `hw:InterfaceSpecOption:InvalidArguments` covers only an odd argument count.

| Static | Role |
|---|---|
| `fromStruct(s)` | Copy every property the struct has a field for; ignore the rest. Returns its input unchanged if already an option |
| `normalizeArray(data)` | Coerce an option array, a struct array, or empty into a `1xN` option array. Throws `hw:InterfaceSpecOption:UnsupportedOptionData` on anything else |

## `normalized()` — the reason nothing has to be fully specified

Every construction path ends here, and it does four kinds of work:

1. **Text coercion.** `name`, `label`, `inputType`, `scope`, `controlType`, `fileDialogTitle`, and `description` all go through `char(string(...))`, so strings and chars are interchangeable at every call site.
2. **Cell unwrapping.** A `choices` cell that was itself wrapped in a cell (the shape MATLAB produces when a cell is passed through a name/value pair) is unwrapped; a string array becomes a cellstr.
3. **Empty defaults.** Empty `scope` becomes `'interface'`, empty `fileFilter` becomes the all-files filter, empty `fileDialogTitle` becomes the `label`.
4. **Control inference.** An empty `controlType` is derived by `inferControlType`:

| Condition | `controlType` |
|---|---|
| `isList` and `choices` non-empty | `'multiselect'` |
| `isList` and no `choices` | `'textarea'` |
| `inputType == 'choice'` | `'dropdown'` |
| `inputType == 'numeric'` | `'numeric'` |
| `inputType ∈ {'logical','boolean','bool'}` | `'checkbox'` |
| otherwise | `'text'` |

So a backend states *what kind of value* it wants and gets a sensible widget; stating `controlType` explicitly is the override, and the shipped specs do state it, which is why a change to the inference rules cannot silently move an existing dialog.

## Defaults that are decisions

- **`scope` defaults to `'interface'`.** Most options configure the backend as a whole; per-module options are the exception and must say so.
- **`required` defaults to `false`.** An option a backend can do without should not block the dialog, and the constructor is where a genuinely missing argument is caught.
- **`fileFilter` is never empty.** `normalized()` restores the all-files filter, so a browse button always opens something.
- **`inputType` is `'text'`, the most permissive.** An option that forgot to declare its kind renders as a free-text field rather than as nothing.

## Usage

```matlab
% A per-module file list with a browse button (hw.TDT_RPcox)
hw.InterfaceSpecOption( ...
    'name', 'RPvdsFile', 'label', 'RPvds File', 'defaultValue', '', ...
    'required', true, 'inputType', 'text', 'isList', true, ...
    'scope', 'module', 'controlType', 'textarea', 'getFile', true, ...
    'fileFilter', {{'*.rcx;*.rco', 'TDT Circuit Files'; '*.*', 'All Files (*.*)'}}, ...
    'fileDialogTitle', 'Select RPvds Circuit Files', ...
    'description', 'One or more RPvds circuit files.');

% A dropdown for the whole interface
hw.InterfaceSpecOption( ...
    'name', 'connectionType', 'label', 'Connection Type', ...
    'defaultValue', 'GB', 'required', true, ...
    'inputType', 'choice', 'choices', {'GB', 'USB'});     % controlType inferred as 'dropdown'
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.InterfaceSpec Class Reference|hw.InterfaceSpec-Class-Reference]] — what holds these
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] — where the spec comes from
- [[Writing-a-Hardware-Backend]], [[Designing-Protocols]]
- Repo doc: [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md)
