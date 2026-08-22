# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.PhaseSelector` Class Reference

The dropdown and buttons for selecting, loading, and saving training phases: [obj/+gui/@PhaseSelector/PhaseSelector.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40PhaseSelector/PhaseSelector.m).

This page is the class card. For the operator's workflow, read [[Parameter-Files-and-Phases]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class PhaseSelector {
        +PhasePath
        +CurrentPhase
        +Names
        +Filenames
        +RUNTIME
        +h_PhaseSelect
        +h_LoadPhase
        +h_WritePhase
        +h_ChangeDirectory
        +h_Description
        +addPhaseSelect(parent, position)
    }

    class Runtime {
        +readParameters(filepath)
        +writeParametersProtocol(filepath, desc)
    }

    class Protocol {
        +the .eprot format
    }

    PhaseSelector --> Runtime : load and save go through it
    Runtime ..> Protocol : a phase file IS a protocol file

    note for PhaseSelector "Handle class. A missing, unset, or empty phase directory is a NORMAL state — the component builds with an empty list, so a host GUI creates it unconditionally rather than gating on isfolder."
```

`PhaseSelector` is in the `gui` package, `Runtime` and `Protocol` in `epsych`.

## Phases and protocols are one format

A phase file **is** a protocol file (`.eprot`/`.prot`). Saving a phase serializes the session's protocol with the current parameter values (`Runtime.writeParametersProtocol`); loading one reads a protocol and applies its parameters to the live session (`Runtime.readParameters`). Legacy JSON parameter snapshots remain loadable.

Selecting a phase in the dropdown **prints its parameter changes to the command window** before anything is loaded — so an operator can see what a phase would do.

## Properties

| Property | Role |
|---|---|
| `PhasePath` | The directory containing phase files |
| `CurrentPhase` | Index of the currently loaded phase |
| `Names` / `Filenames` | Phase names without extension; file names without path |
| `RUNTIME` | The runtime whose parameters are read and written |
| `h_PhaseSelect`, `h_LoadPhase`, `h_WritePhase`, `h_ChangeDirectory`, `h_Description` | The controls |

## Defaults that are decisions

- **A missing, unset, or empty phase directory is a normal state, not an error.** The component builds with an empty phase list and a description explaining where it looked. Host GUIs should therefore **create it unconditionally** rather than gating on `isfolder`.
- **Save still works with no directory**, and **adopts the directory it saved into** when the configured one does not exist — so the first save on a new rig configures the component as a side effect of doing the obvious thing.
- **Selecting prints; loading applies.** Two steps, because a phase load rewrites the live session's parameters and an operator should be able to look before committing.

## Usage

```matlab
ps = gui.PhaseSelector(RUNTIME, 'C:\path\to\phase_files');
parentUI = uipanel(...);
ps.addPhaseSelect(parentUI, [10 10 150 30]);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — `readParameters` / `writeParametersProtocol`
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — the shared file format
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]]
