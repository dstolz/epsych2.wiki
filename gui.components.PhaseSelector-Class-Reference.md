# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.PhaseSelector` Class Reference

The dropdown and buttons for selecting, loading, and saving training phases: [obj/+gui/+components/@PhaseSelector/PhaseSelector.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40PhaseSelector/PhaseSelector.m).

This page is the class card. For the operator's workflow, read [[Parameter-Files-and-Phases]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class PhaseSelector {
        +PhasePath
        +CurrentPhase
        +RUNTIME
        +Names
        +Filenames
        +FullFilenames
        +LastLoadedFile
        +LastLoadedTime
        +h_PhaseSelect
        +h_LoadPhase
        +h_WritePhase
        +h_ChangeDirectory
        +h_Description
        +createGUI(parent) struct
        +addPhaseSelectDropdown(parent)
        +addLoadPhaseButton(parent)
        +addSavePhaseButton(parent)
        +addChangeDirectoryButton(parent)
        +addDescriptionLabel(parent)
        +findPhaseFiles()
        +loadPhaseParameters()
        +writePhaseParameters(src)
        +changePhaseDirectory()
        +showPhaseInfo()
        +onPhaseSelectionChanged(src)
    }

    class Runtime {
        +readParameters(filepath)
        +writeParametersProtocol(filepath, desc)
        +updateTrialsFromParameters(P)
        +NOTES
    }

    class SessionNotes {
        +log(RUNTIME, fmt, ...)$
    }

    class Protocol {
        +the .eprot format
    }

    PhaseSelector --> Runtime : load and save go through it
    PhaseSelector ..> SessionNotes : records every load and save
    Runtime ..> Protocol : a phase file IS a protocol file

    note for PhaseSelector "Handle class. A missing, unset, or empty phase directory is a NORMAL state — the component builds with an empty list, so a host GUI creates it unconditionally rather than gating on isfolder."
```

`PhaseSelector` is in the `gui` package, `Runtime`, `SessionNotes` and `Protocol` in `epsych`. `$` marks a static.

## Phases and protocols are one format

A phase file **is** a protocol file (`.eprot`/`.prot`). Saving a phase serializes the session's protocol with the current parameter values (`Runtime.writeParametersProtocol`); loading one reads a protocol and applies its parameters to the live session (`Runtime.readParameters`). Legacy JSON parameter snapshots remain loadable.

Selecting a phase in the dropdown **prints its parameter changes to the command window** before anything is loaded — so an operator can see what a phase would do.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `PhasePath` | `SetObservable` | The directory containing phase files. Setting it re-scans, and **remembers** a real directory under `epsych2_gui_PhaseSelector/LastPhasePath` |
| `CurrentPhase` | `SetObservable` | Index of the currently loaded phase; `0` for none |
| `h_PhaseSelect`, `h_LoadPhase`, `h_WritePhase`, `h_ChangeDirectory`, `h_Description` | `SetObservable` | The controls |
| `RUNTIME` | `SetAccess = private` | The runtime whose parameters are read and written |
| `Names` / `Filenames` / `FullFilenames` | `SetAccess = private` | Phase names without extension; file names without path; full paths |
| `LastLoadedFile` / `LastLoadedTime` | `SetAccess = private` | Which phase was loaded last, and when — what the description label reports |

A directory chosen with **Dir...** (or adopted by a save) outranks the one the caller passed to the constructor, so the component reopens wherever the operator last left it.

## Methods

| Method | Role |
|---|---|
| `h = createGUI(parent)` | Build the whole component — dropdown, Load / Save / Dir... buttons, description — into `parent` and return the handle struct. **This is the entry point** |
| `addPhaseSelectDropdown`, `addLoadPhaseButton`, `addSavePhaseButton`, `addChangeDirectoryButton`, `addDescriptionLabel` | The individual controls, for a host that lays them out itself |
| `findPhaseFiles()` | Re-scan `PhasePath` and refresh the dropdown |
| `loadPhaseParameters()` | Apply the selected phase to the live session, behind a confirmation dialog listing what would change |
| `writePhaseParameters(src)` | Write the session's current parameters to a phase file |
| `changePhaseDirectory()` · `showPhaseInfo()` | The **Dir...** picker and the phase-details readout |

> ⚠️ The class's own header comment still shows `ps.addPhaseSelect(parentUI, [10 10 150 30])`. **There is no such method** — it is a stale usage line in the source; `createGUI(parent)` is what `cl_AppetitiveDetection_BehaviorGUI` and the generated builder code actually call.

## Defaults that are decisions

- **A missing, unset, or empty phase directory is a normal state, not an error.** The component builds with an empty phase list and a description explaining where it looked. Host GUIs should therefore **create it unconditionally** rather than gating on `isfolder`.
- **Save still works with no directory**, and **adopts the directory it saved into** when the configured one does not exist — so the first save on a new rig configures the component as a side effect of doing the obvious thing.
- **Selecting prints; loading applies.** Two steps, because a phase load rewrites the live session's parameters and an operator should be able to look before committing. Selecting also stages the Load button — amber, relabelled `Load *` — so a selected-but-unloaded phase is not mistaken for a loaded one.
- **Every load and save is recorded as a session note.** `epsych.SessionNotes.log` puts `Saved phase "X"`, `Loaded phase "X"; updated: A, B, C`, or `Loaded phase "X" (no parameter changes)` into `RUNTIME.NOTES`, which reaches `Info.Notes` in **every** subject's data file whether or not the GUI shows a `gui.components.Notes` component. **Names only** — the per-parameter values are the trial record's job. This is one of the three stock commit paths that make session-record notes standard for a behavior GUI, alongside a `gui.components.Parameter_Update` commit and an `autoCommit` `addControl` edit.
- **The change set is what the phase actually changed**, snapshotted *before* the load rather than reused from the dropdown preview: live values can move while the operator decides, and a stale snapshot would credit the phase with someone else's edit. `TrialType` and transient control toggles are dropped from it, so the operator's current toggle state is never pushed into the trial table as though the phase had set it.

## Usage

Inside a `gui.BehaviorGUI` subclass's `build`, as `cl_AppetitiveDetection_BehaviorGUI` does — built unconditionally, since a missing phase directory is a normal state:

```matlab
obj.PhaseSelector   = obj.register(gui.components.PhaseSelector(obj.RUNTIME, PhasePath));
obj.h_PhaseSelector = obj.PhaseSelector.createGUI(panel);
```

Standalone:

```matlab
ps = gui.components.PhaseSelector(RUNTIME, 'C:\path\to\phase_files');
h  = ps.createGUI(uipanel(uifigure));
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — `readParameters` / `writeParametersProtocol`
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — the shared file format
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — where every load and save is recorded
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the host that registers it
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]]
