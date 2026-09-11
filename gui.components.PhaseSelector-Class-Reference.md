# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.PhaseSelector` Class Reference

The dropdown and buttons for selecting, loading, and saving training phases: [obj/+gui/+components/@PhaseSelector/PhaseSelector.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40PhaseSelector/PhaseSelector.m).

This page is the class card. For the operator's workflow, read [[Parameter-Files-and-Phases]]; for the long-form reference, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Phases and protocols are one format](#phases-and-protocols-are-one-format)
- [Version labels](#version-labels)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class PhaseSelector {
        +PhasePath
        +CurrentPhase
        +RUNTIME
        +Names
        +DisplayNames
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
        +getComponentSpec()$
        +buildIntoContainer(h, guiObj, ctx)$
    }

    class Runtime {
        +readParameters(filepath)
        +writeParametersProtocol(filepath, desc)
        +updateTrialsFromParameters(P)
        +phaseParameterData(filepath)$
        +NOTES
    }

    class SessionNotes {
        +log(RUNTIME, fmt, ...)$
    }

    class Protocol {
        +versionOnDisk(file)$
    }

    PhaseSelector --> Runtime : load and save go through it
    PhaseSelector ..> SessionNotes : records every load and save
    PhaseSelector ..> Protocol : versionOnDisk labels each phase
    Runtime ..> Protocol : a phase file IS a protocol file

    note for PhaseSelector "Handle class. A missing, unset, or empty phase directory is a NORMAL state — the component builds with an empty list, so a host GUI creates it unconditionally rather than gating on isfolder."
```

`PhaseSelector` is in the `gui` package (`gui.components.PhaseSelector`), `Runtime`, `SessionNotes` and `Protocol` in `epsych`; the diagram drops the prefixes. `$` marks a static.

## Phases and protocols are one format

A phase file **is** a protocol file (`.eprot`). Saving a phase serializes the session's protocol with the current parameter values (`Runtime.writeParametersProtocol`); loading one reads a protocol and applies its parameters to the live session (`Runtime.readParameters`). Legacy JSON parameter snapshots remain loadable. The scan lists `*.eprot` and `*.json` files as one alphabetical list regardless of extension, so a phase keeps its place when it is resaved in the protocol format.

Selecting a phase in the dropdown **prints its parameter changes to the command window** before anything is loaded — so an operator can see what a phase would do.

## Version labels

The dropdown shows each phase followed by the protocol version stored in its file — `Phase_5_Psychometric_Testing (v103.260820)`. That is the version of the **protocol the phase was captured from**: `writeParametersProtocol` never mints one, so a phase's version moves only when it is recaptured from a re-saved protocol, and a directory reading `v103, v103, v101, v103` shows at a glance which stage was captured from an older protocol. A phase saved before versions were stamped, a legacy `.json` snapshot, and an unreadable file read as no version and are listed undecorated — an absent version is not "version 0", and every file found is still named.

The dropdown's **label and value are different arrays**: `Items` carries the decorated `DisplayNames`, `ItemsData` the bare `Names`. So `h_PhaseSelect.Value` is always the undecorated phase name, and everything that resolves a selection — the lookup of `Value` in `Names`, or a caller setting `Value` by name — is untouched by how the list is labelled. The two are always assigned in one `set(...)` call, because leaving them at different lengths, as two dot assignments briefly would, makes the dropdown throw. The labels come from `epsych.Protocol.versionOnDisk`, which reads one metadata variable rather than rebuilding the protocol and never throws, so a directory of phases costs one small MAT read each.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `PhasePath` | `SetObservable`, `string` | The directory containing phase files. Setting it re-scans, and **remembers** a real directory under `epsych2_gui_PhaseSelector/LastPhasePath` |
| `CurrentPhase` | `SetObservable`, `uint8` | Index into `Names` of the phase last loaded; `0` for none |
| `h_PhaseSelect`, `h_LoadPhase`, `h_WritePhase`, `h_ChangeDirectory`, `h_Description` | `SetObservable` | The controls, set by the `add*` builders |
| `RUNTIME` | `SetAccess = private` | The runtime whose parameters are read and written |
| `Names` | `SetAccess = private` | Phase names without extension, led by the `< Select Phase >` null entry. The dropdown's `ItemsData` |
| `DisplayNames` | `SetAccess = private` | `Names` decorated with each phase's protocol version. The dropdown's `Items` |
| `Filenames` / `FullFilenames` | `SetAccess = private` | File names without path; full paths (`mustBeFile`). Neither carries the null entry, so `FullFilenames(k-1)` is the file behind `Names(k)` |
| `LastLoadedFile` / `LastLoadedTime` | `SetAccess = private` | Which phase was loaded last, and when — what the description label reports after the selection moves on |

A directory chosen with **Dir...** (or adopted by a save) outranks the one the caller passed to the constructor, so the component reopens wherever the operator last left it.

## Methods

| Method | Role |
|---|---|
| `ps = gui.components.PhaseSelector(RUNTIME, PhasePath)` | `PhasePath` is optional and may be missing or empty |
| `h = createGUI(parent)` | Build the whole component into `parent` (default: a new `uifigure`) — dropdown on the first row, **Load** / **Save** / **Dir...** on the second, the description below — start on the null entry, and return a struct of the handles (`PhaseSelect`, `LoadPhase`, `SavePhase`, `ChangeDirectory`, `Description`). **This is the entry point** |
| `addPhaseSelectDropdown`, `addLoadPhaseButton`, `addSavePhaseButton`, `addChangeDirectoryButton`, `addDescriptionLabel` | The individual controls, for a host that lays them out itself; each takes a `parent` and returns the handle |
| `findPhaseFiles()` | Re-scan `PhasePath` into `Names`, `DisplayNames`, `Filenames`, `FullFilenames` |
| `onPhaseSelectionChanged(src)` | The dropdown callback: stage the Load button and update the description, and call `showPhaseInfo` for a real phase. Applies nothing |
| `showPhaseInfo()` | Print a table (`Interface`, `Parameter`, `Current`, `New`) of the parameters the selected phase would change. Non-destructive; read-only and `StimType` parameters are left out |
| `loadPhaseParameters()` | Apply the selected phase to the live session. A modal progress dialog announces the load and then lists the parameters being applied; it is dismissed on return or error |
| `writePhaseParameters(src)` | Prompt for a file and save the session's current parameters as a phase |
| `changePhaseDirectory()` | The **Dir...** picker: choose a directory, re-scan, reset the dropdown |
| `getComponentSpec()` | Static. How `gui.BehaviorGUI.add` builds it: label *Phase Selector*, category *Add-ons*, constructed from the runtime and a `PhasePath` argument. It declares no `PreferenceTag` option: the remembered folder is machine-wide, and the constructor takes no name-value options |
| `buildIntoContainer(h, guiObj, ctx)` | Static. The spec's post-construction step: calls `h.createGUI(ctx.parent)`, since this component is created first and draws into a container second |

`loadPhaseParameters` delegates to `RUNTIME.readParameters`, which resolves each named parameter against the live interfaces, assigns its value, and schedules a protocol recompile at the next safe trial boundary; `RUNTIME.updateTrialsFromParameters` then pushes the changed values into the trial table for trials dispatched before that boundary. The file is parsed once (`epsych.Runtime.phaseParameterData`) and `readParameters` gets the same parse back from the phase cache.

## Defaults that are decisions

- **A missing, unset, or empty phase directory is a normal state, not an error.** The component builds with an empty phase list and a description naming where it looked. Host GUIs should therefore **create it unconditionally** rather than gating on `isfolder`.
- **Save still works with no directory**, and **adopts the directory it saved into** when the configured one does not exist — so the first save on a new rig configures the component as a side effect of doing the obvious thing. A valid `PhasePath` is left alone, so saving a copy elsewhere does not move the list.
- **Selecting prints; loading applies.** Two steps, because a phase load rewrites the live session's parameters and an operator should be able to look before committing. Selecting also stages the Load button — amber, relabelled `Load *` — so a selected-but-unloaded phase is not mistaken for a loaded one; the load puts it back.
- **The change set is what the phase actually changed**, snapshotted *before* the load rather than reused from the dropdown preview: live values can move while the operator decides, and a stale snapshot would credit the phase with someone else's edit. `TrialType` and transient control toggles are dropped from it, so the operator's current toggle state is never pushed into the trial table as though the phase had set it. `StimType` values are always kept, since they are not reliably comparable.
- **Every load and save is recorded as a session note.** `epsych.SessionNotes.log` puts `Saved phase "X"`, `Loaded phase "X"; updated: A, B, C`, or `Loaded phase "X" (no parameter changes)` into `RUNTIME.NOTES`, which reaches `Info.Notes` in **every** subject's data file whether or not the GUI shows a `gui.components.Notes` component. **Names only** — the per-parameter values are the trial record's job.

## Usage

Inside a `gui.BehaviorGUI` subclass's `build`, as `cl_AppetitiveDetection_BehaviorGUI` does — built unconditionally, since a missing phase directory is a normal state:

```matlab
obj.PhaseSelector   = obj.register(gui.components.PhaseSelector(obj.RUNTIME, PhasePath));
obj.h_PhaseSelector = obj.PhaseSelector.createGUI(panel);
```

Or through the component spec, which does both steps:

```matlab
obj.add('gui.components.PhaseSelector', panel, PhasePath=PhasePath);
```

Standalone:

```matlab
ps = gui.components.PhaseSelector(RUNTIME, 'C:\path\to\phase_files');
h  = ps.createGUI(uipanel(uifigure));
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — `readParameters` / `writeParametersProtocol`
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — the shared file format and its version stamp
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — where every load and save is recorded
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the host that registers it
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]]
- Repo doc: [PhaseSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/PhaseSelector.md)
