# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.PhaseSelector` Class Reference

The dropdown, buttons and right-click menu for selecting, loading, saving and updating training phases: [obj/+gui/+components/@PhaseSelector/PhaseSelector.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40PhaseSelector/PhaseSelector.m).

This page is the class card. For the operator's workflow, read [[Parameter-Files-and-Phases]]; for the long-form reference, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Phases and protocols are one format](#phases-and-protocols-are-one-format)
- [The layout and the right-click menu](#the-layout-and-the-right-click-menu)
- [Loading only some parameters](#loading-only-some-parameters)
- [Regenerating the held trial](#regenerating-the-held-trial)
- [Bringing phases up to a protocol version](#bringing-phases-up-to-a-protocol-version)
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
        +FullFilenames
        +LastLoadedFile
        +RegenerateOnLoad
        +SelectParametersOnLoad
        +ParameterSelection
        +h_ContextMenu
        +createGUI(parent) struct
        +addSelectParametersButton(parent)
        +loadPhaseParameters(src, options)
        +chooseParameters()
        +clearParameterSelection()
        +writePhaseParameters(src)
        +updateSelectedPhase(options)
        +updateAllPhases(options)
        +rescanPhaseDirectory()
        +showPhaseInfo()
        +getComponentSpec()$
    }

    class Runtime {
        +ProtocolFile
        +readParameters(file, Exclude, Override)
        +writeParametersProtocol(file)
        +updatePhase(file, options)
        +phaseValueOverridable(S, P)$
    }

    class Protocol {
        +updatePhase(phase, protocolFile, version)$
        +versionOnDisk(file)$
    }

    class selectPhaseParameters
    class RegenerateTrial {
        +redispatch(RUNTIME, i, options)$
    }
    class SessionNotes {
        +log(RUNTIME, fmt, varargin)$
    }

    PhaseSelector --> Runtime : load, save and update go through it
    PhaseSelector ..> selectPhaseParameters : Parameters... chooser
    PhaseSelector ..> RegenerateTrial : redispatch after a changing load
    PhaseSelector ..> SessionNotes : records every load, save and update
    PhaseSelector ..> Protocol : versionOnDisk labels each phase
    Runtime ..> Protocol : updatePhase does the merge

    note for PhaseSelector "Handle class. A missing, unset, or empty phase directory is a NORMAL state: the component builds with an empty list, so a host GUI creates it unconditionally rather than gating on isfolder."
```

`PhaseSelector` and `RegenerateTrial` are in `gui.components`; `selectPhaseParameters` is the function `gui.selectPhaseParameters`; `Runtime`, `Protocol` and `SessionNotes` are in `epsych`. The diagram drops the prefixes. `$` marks the statics. Several members are elided here; the tables carry them.

## Phases and protocols are one format

A phase file **is** a protocol file (`.eprot`). Saving a phase serializes the session's protocol with the current parameter values (`Runtime.writeParametersProtocol`); loading one reads a protocol and applies its parameters to the live session (`Runtime.readParameters`), which also schedules a recompile at the next safe trial boundary so the phase's trial structure takes effect, not just its values. Legacy JSON parameter snapshots remain loadable. The scan lists `*.eprot` and `*.json` files as one alphabetical list regardless of extension, so a phase keeps its place when it is resaved in the protocol format.

Selecting a phase in the dropdown **prints its parameter changes to the command window** before anything is loaded — so an operator can see what a phase would do.

## The layout and the right-click menu

`createGUI` builds a 3-row grid: the dropdown on row 1, **Load** and **Parameters...** side by side on row 2, the description label on row 3. Everything else is on **one right-click menu shared by every part of the component** — dropdown, both buttons, description, and the empty space between them — so it is found wherever the operator tries, and its Enable and check states have one place to be kept right:

| Item | Calls |
|---|---|
| Load Selected Phase | what the Load button does |
| Select Parameters to Load... | `chooseParameters` (the Parameters... button) |
| Clear Parameter Selection | `clearParameterSelection` |
| Always Choose Before Loading | toggles `SelectParametersOnLoad`, and remembers it |
| Print Phase Changes to Command Window | `showPhaseInfo` |
| Update Selected Phase to Session Protocol... | `updateSelectedPhase` |
| Update All Phases to Session Protocol... | `updateAllPhases` |
| Save Current Parameters as Phase... | `writePhaseParameters` (formerly the Save button) |
| Change Phase Directory... | `changePhaseDirectory` (formerly the Dir... button) |
| Rescan Phase Directory | `rescanPhaseDirectory` |

Enable states are refreshed as the menu opens (`ContextMenuOpeningFcn`), since selecting a phase is not the only thing that moves them. `addSavePhaseButton` and `addChangeDirectoryButton` remain for a host that lays the component out itself and wants those as buttons; every `add*` builder attaches the same menu, rebuilding it only if a control lands in a different figure.

## Loading only some parameters

**Parameters...** opens `gui.selectPhaseParameters` — a checkbox table of the phase's parameters with Current, New and Other Changes columns — and **keeps the answer until Load**. An unchecked parameter is left exactly as the session has it (`readParameters`' `Exclude`); a New value edited in a shaded cell is loaded in place of the phase's for that one load (`readParameters`' `Override`), and the phase file is never changed. Which cells are editable is the one shared rule `epsych.Runtime.phaseValueOverridable`: no expression, randomization, roving, non-value type, read-only, or session control.

The kept answer is `ParameterSelection` — `File`, `Exclude` (handles), `Override` (`Parameter`/`Value` structs), `NumListed` — tied to the file's path **and** its modification date:

- choosing another phase discards it; `rescanPhaseDirectory` keeps it;
- a phase re-saved since the selection makes **Load refuse**, discard the selection and raise an alert, because loading everything would silently undo what the operator unchecked;
- any successful load consumes it.

While a selection is kept the button reads **Parameters... \*** in bold, and its tooltip and the description summarize it (`Load will apply 10 of 12 parameter(s), 2 edited value(s)`).

With `SelectParametersOnLoad` on, **Load** opens the same table first and the button reads **Load...**. **Only the button consults that property or the kept selection**: `loadPhaseParameters`' own `SelectParameters` and `UseSelection` default to `false`, so a scripted load never blocks on a modal dialog or inherits an operator's pending choice.

The session note records what was kept and what was edited: `Loaded phase "Phase_4C"; updated: Depth, RespWinDur; kept as they were: StimDelay; values edited for this load: StimDelay = 300 (phase: 250)`.

## Regenerating the held trial

After a load that changed something **during a run** (Record or Preview), the component re-dispatches each affected box's pending trial through [[gui.components.RegenerateTrial|gui.components.RegenerateTrial-Class-Reference]]`.redispatch` — the button's own dispatch, log line and session note, without its arming. Without it the trial the rig is holding was dispatched with the previous phase's values, and the new phase reached the hardware only at the next boundary. **It interrupts a trial in progress** exactly as the button does, and the note says so: `Regenerated trial 12 (row 3): phase "..." loaded`.

The run mode is **followed** from `ModeChange` (a listener made in the constructor) rather than read: a behavior GUI is built before `RunExpt` broadcasts the mode, and asking the interfaces would be a device round trip. A runtime with no `EventHub` therefore never regenerates. Boxes on a different protocol object are skipped, matching the recompile `readParameters` schedules. `RegenerateOnLoad = false` turns it off.

## Bringing phases up to a protocol version

A phase is a whole protocol snapshot, so loading one saved under an older protocol version puts back whatever the protocol changed since — a unit, a visibility, an expression. The two Update items rewrite phase files to the version **this session runs**, via `RUNTIME.updatePhase` → `epsych.Protocol.updatePhase`:

- **the phase keeps its values** — `hw.Parameter.PHASE_OWNED_FIELDS` (`Value`, `Values`, `Min`, `Max`, `isRandom`);
- **the protocol wins on structure** — every other field, the interfaces and the trial options; added and removed parameters follow the protocol;
- a parameter whose type, unit or array-ness changed takes the protocol's value, and the confirmation names it.

The target is read from the **file** — `RUNTIME.ProtocolFile` at the version the session's protocol was loaded at (an archived one for a held membership) — never from the live object, which carries session edits. The file is overwritten in place with its old content archived inside it as `<ver>+pre-update.<stamp>`, so Protocol Designer's Version History can restore it. Nothing is loaded into the session.

| | `updateSelectedPhase` | `updateAllPhases` |
|---|---|---|
| Dry run | First, then a confirmation listing what changes | Every `.eprot` first, then one confirmation listing those that would change |
| Foreign-looking phase (`LooksForeign`: fewer than half its parameters exist in the protocol) | Asked about with a warning (`Update Anyway`) | Left alone and listed, to be updated one at a time |
| `Confirm=false` | Writes without asking, but **refuses** a foreign-looking phase — a script cannot see the warning | Writes without asking |
| Menu item | Dry-run **as the menu opens**, so it can read `(v3.260814 → v7.261120)` or *Selected Phase Matches Session Protocol* | Not dry-run on open (that would read every phase per right-click); enabled whenever the directory holds an `.eprot` |

A phase newer than the target, and a legacy `.json`, are never updated. Both are refused in `ReviewMode` and in a session whose protocol was not loaded from a file. After a write the kept Parameters... selection for that file is dropped (Load would otherwise refuse it as stale, about a change the operator just made), every change is logged one line each, the session note reads `Updated phase "X" to protocol v7.261120`, and the directory is rescanned so the version label moves.

## Version labels

The dropdown shows each phase followed by the protocol version stored in its file — `Phase_5_Psychometric_Testing (v103.260820)`. That is the version of the **protocol the phase was captured from**: `writeParametersProtocol` never mints one, so a phase's version moves only when it is recaptured from a re-saved protocol or brought up by an Update. A phase saved before versions were stamped, a legacy `.json` snapshot, and an unreadable file read as no version and are listed undecorated — an absent version is not "version 0", and every file found is still named.

The dropdown's **label and value are different arrays**: `Items` carries the decorated `DisplayNames`, `ItemsData` the bare `Names`. So `h_PhaseSelect.Value` is always the undecorated phase name, and everything that resolves a selection is untouched by how the list is labelled. The two are always assigned in one `set(...)` call, because leaving them at different lengths, as two dot assignments briefly would, makes the dropdown throw. The labels come from `epsych.Protocol.versionOnDisk`, which reads one metadata variable rather than rebuilding the protocol and never throws.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `PhasePath` | `SetObservable`, `string` | The directory containing phase files. Setting it re-scans, and **remembers** a real directory under `epsych2_gui_PhaseSelector/LastPhasePath` |
| `CurrentPhase` | `SetObservable`, `uint8` | Index into `Names` of the phase last loaded; `0` for none |
| `h_PhaseSelect`, `h_LoadPhase`, `h_SelectParameters`, `h_Description` | `SetObservable` | The controls `createGUI` builds |
| `h_WritePhase`, `h_ChangeDirectory` | `SetObservable` | Set only by `addSavePhaseButton` / `addChangeDirectoryButton` |
| `h_ContextMenu` | `SetObservable` | The shared right-click menu |
| `RegenerateOnLoad` | public, default `true` | Re-dispatch the pending trial after a load that changed something during a run |
| `SelectParametersOnLoad` | `Dependent`, default `false` | Load opens the chooser first. Its setter repaints the button and the menu check; only the menu toggle writes the `SelectParametersOnLoad` preference, so a paradigm setting it from code is not remembered |
| `ParameterSelection` | `Dependent`, read-only | The kept Parameters... answer: `File` (`""` when none), `Exclude`, `Override`, `NumListed` |
| `RUNTIME` | `SetAccess = private` | The runtime whose parameters are read and written |
| `Names` | `SetAccess = private` | Phase names without extension, led by the `< Select Phase >` null entry. The dropdown's `ItemsData` |
| `DisplayNames` | `SetAccess = private` | `Names` decorated with each phase's protocol version. The dropdown's `Items` |
| `Filenames` / `FullFilenames` | `SetAccess = private` | File names without path; full paths (`mustBeFile`). Neither carries the null entry, so `FullFilenames(k-1)` is the file behind `Names(k)` |
| `LastLoadedFile` / `LastLoadedTime` | `SetAccess = private` | Which phase was loaded last, and when — what the description label reports after the selection moves on |

A directory chosen with **Change Phase Directory...** (or adopted by a save) outranks the one the caller passed to the constructor, so the component reopens wherever the operator last left it.

## Methods

| Method | Role |
|---|---|
| `ps = gui.components.PhaseSelector(RUNTIME, PhasePath)` | `PhasePath` is optional and may be missing or empty. Restores the operator's `SelectParametersOnLoad` and last directory, and listens to `ModeChange` |
| `h = createGUI(parent)` | Build the whole component into `parent` (default: a new `uifigure`), start on the null entry, and return a struct of handles (`PhaseSelect`, `LoadPhase`, `SelectParameters`, `Description`, `ContextMenu`). **This is the entry point** |
| `addPhaseSelectDropdown`, `addLoadPhaseButton`, `addSelectParametersButton`, `addSavePhaseButton`, `addChangeDirectoryButton`, `addDescriptionLabel` | The individual controls, for a host that lays them out itself; each takes a `parent`, attaches the shared menu, and returns the handle |
| `findPhaseFiles()` | Re-scan `PhasePath` into `Names`, `DisplayNames`, `Filenames`, `FullFilenames` |
| `rescanPhaseDirectory()` | Re-scan and repopulate the dropdown, keeping the selected phase — and its kept selection — when it is still there |
| `onPhaseSelectionChanged(src)` | The dropdown callback: discard a selection made for another phase, stage the Load button, update the description, and call `showPhaseInfo` for a real phase. Applies nothing |
| `showPhaseInfo()` | Print a table (`Interface`, `Parameter`, `Current`, `New`) of the parameters the selected phase would change. Read-only, `StimType` and session-control parameters are left out |
| `loadPhaseParameters(src, SelectParameters=, Exclude=, Override=, UseSelection=)` | Apply the selected phase. `Exclude` takes names (every interface that has one) or handles; `Override` a cell of name/value pairs or a `Parameter`/`Value` struct array. Stated options are appended after the kept selection, so they win. A modal progress dialog announces the load and is dismissed on return or error |
| `chooseParameters()` | The Parameters... button: open the chooser and keep the answer. Accepting a full, unedited selection clears it. Returns whether the operator accepted |
| `clearParameterSelection()` | Discard the kept answer |
| `writePhaseParameters(src)` | Prompt for a file and save the session's current parameters as a phase |
| `changePhaseDirectory()` | Choose a directory with `uigetdir`, re-scan, reset the dropdown |
| `updateSelectedPhase(Confirm=)` / `updateAllPhases(Confirm=)` | Bring phase files up to the session's protocol version; return `epsych.Protocol.updatePhase`'s report(s) |
| `getComponentSpec()` | **Static.** How `gui.BehaviorGUI.add` builds it: label *Phase Selector*, category *Add-ons*, constructed from the runtime and a `PhasePath` argument. It declares no `PreferenceTag` option: the remembered folder is machine-wide, and the constructor takes no name-value options |
| `buildIntoContainer(h, guiObj, ctx)` | **Static.** The spec's post-construction step: calls `h.createGUI(ctx.parent)` |

`loadPhaseParameters` parses the file once (`epsych.Runtime.phaseParameterData`) and `readParameters` gets the same parse back from the phase cache. It then drops `TrialType` and transient control toggles from the change set, keeps only what actually changed against a snapshot taken just before the load, pushes that into the trial table with `RUNTIME.updateTrialsFromParameters`, records the session note, and regenerates the held trial.

## Defaults that are decisions

- **A missing, unset, or empty phase directory is a normal state, not an error.** The component builds with an empty phase list and a description naming where it looked. Host GUIs should therefore **create it unconditionally** rather than gating on `isfolder`.
- **Save still works with no directory**, and **adopts the directory it saved into** when the configured one does not exist — so the first save on a new rig configures the component as a side effect of doing the obvious thing. A valid `PhasePath` is left alone, so saving a copy elsewhere does not move the list.
- **Selecting prints; loading applies.** Two steps, because a phase load rewrites the live session's parameters and an operator should be able to look before committing. Selecting also stages the Load button — amber, relabelled `Load *` — so a selected-but-unloaded phase is not mistaken for a loaded one; the load puts it back.
- **The change set is what the phase actually changed**, snapshotted *before* the load rather than reused from the dropdown preview or the chooser: live values can move while the operator decides, and a stale snapshot would credit the phase with someone else's edit. `TrialType` and transient control toggles are dropped from it, so the operator's current toggle state is never pushed into the trial table as though the phase had set it. `StimType` values are always kept, since they are not reliably comparable.
- **A load never moves the session-control buttons** (Deliver Trials, Reminder, …). A phase saved mid-session with Deliver Trials active would otherwise start delivering trials the moment Load was pressed. The rule is `hw.Parameter.isTransientControl`, not a list of names, and the chooser never lists them.
- **An unchecked parameter is left completely alone** — including through the recompile the load schedules, which would otherwise rebuild its column from design `Values`: its design value is first brought up to what it is running now.
- **Scripted calls are never steered by the operator.** `SelectParameters` and `UseSelection` default to `false` on the method; only the button passes the operator's settings.
- **Every load, save and update is recorded as a session note**, through `epsych.SessionNotes.log`, reaching `Info.Notes` in **every** subject's data file whether or not the GUI shows a `gui.components.Notes` component. A load names the parameters only — the per-parameter values are the trial record's job — except an edited value, which is not what the file says and so is recorded beside the file's value.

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

From a script — load part of a phase with one value changed, then bring every phase up to the session's protocol:

```matlab
ps.loadPhaseParameters([], Exclude="StimDelay", Override={'Depth', 12});
reports = ps.updateAllPhases(Confirm=false);
```

Standing proofs: `tmp/smoke_test_phaseselector_select_parameters.m` (drives the chooser from a timer; `matlab -batch` only), `tmp/smoke_test_phaseselector_regenerate.m`, `tmp/smoke_test_phase_update.m`, `tmp/smoke_test_phaseselector_version_label.m`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — `readParameters`, `writeParametersProtocol`, `updatePhase`
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — the shared file format, its version stamp, and `updatePhase`
- [[gui.components.RegenerateTrial Class Reference|gui.components.RegenerateTrial-Class-Reference]] — `redispatch`, the regeneration after a load
- [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]] — where every load, save and update is recorded
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the host that registers it
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]]
- Repo doc: [PhaseSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/PhaseSelector.md)
