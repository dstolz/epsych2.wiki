# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.FilenameValidator` Class Reference

An edit field that validates and commits the runtime's data filename: [obj/+gui/+components/@FilenameValidator/FilenameValidator.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40FilenameValidator/FilenameValidator.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class FilenameValidator {
        +EditField
        +PreviousValue
        +Parent
        +RUNTIME
        +FilenameValidator(RUNTIME, parent, defaultFilename)
        -onValueChanged()
        -revertValue()
        -isValidFilename(name)
    }

    class Runtime {
        +DataFile
    }

    FilenameValidator --> Runtime : commits the validated name

    note for FilenameValidator "Handle class. PreviousValue is what makes rejection non-destructive: a bad edit reverts to the last good name rather than leaving the field empty or the runtime pointing nowhere."
```

`FilenameValidator` is in the `gui` package, `Runtime` in `epsych`.

## What it enforces

| Rule | Behaviour |
|---|---|
| A `.mat` extension | Appended when missing |
| No invalid characters | Rejected, and the field reverts |
| The file does not already exist | **Warns** rather than refusing — overwriting may be what the operator meant |

## Properties

| Property | Role |
|---|---|
| `EditField` | The `uieditfield` |
| `PreviousValue` | The last accepted name, for reverting |
| `Parent` | The container it was built into |
| `RUNTIME` | `SetAccess = private`. Where an accepted name is committed |

## Defaults that are decisions

- **A rejected edit reverts to `PreviousValue`** rather than clearing the field. The runtime keeps a valid filename at all times, so a mistyped name cannot leave a session with nowhere to save.
- **An existing file warns instead of refusing.** Re-running a subject and overwriting a scratch file is legitimate; the component's job is to make sure the operator knows, not to decide for them.
- **Validation happens on commit, not per keystroke.** A half-typed name is not yet a wrong one.

## Usage

```matlab
v = gui.components.FilenameValidator(RUNTIME, parent, defaultFilename);
obj.register(v);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — where the name lands
- [[Data-and-Save-Functions]] — how the final filename is chosen
- [[Behavior-GUI-Components]]
