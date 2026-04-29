# EPsych Toolbox Overview

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This document is a concise orientation guide for users who are new to EPsych and want to know which tools matter first on the current `master` branch.

## What EPsych provides

EPsych is a MATLAB toolbox for designing and running behavioral experiments, especially in TDT-based lab environments. In practice, the repository combines:

- protocol design tools
- a session runtime GUI
- hardware integration layers
- calibration utilities
- stand-alone stimulus-generation tools
- reusable GUI components
- recording and peripheral-control utilities
- closed-loop task support
- general helper functions and support classes

The toolbox is broad, so the most useful way to approach it is by workflow rather than by folder.

## The default workflow is still the center

For most labs, the primary EPsych path is still:

1. `epsych_startup`
2. `ep_ExperimentDesign`
3. `epsych.RunExpt`

That path still uses struct-based `*.prot` protocol files and `*.config` RunExpt session files. The newer object-oriented code under `obj/+epsych/`, `obj/+gui/`, `obj/+stimgen/`, and `obj/+peripherals/` extends that workflow, but it does not replace it wholesale.

## Start here

For most new users, the first three tools to learn are:

1. `epsych_startup`
   - Adds the repository and its visible subfolders to the MATLAB path.
   - Run this once after opening MATLAB.
2. `ep_ExperimentDesign`
   - Main protocol authoring GUI.
   - Use this to create or edit a `*.prot` experiment definition.
3. `epsych.RunExpt`
   - Main session GUI for loading subjects, selecting protocols, previewing trials, and running a session.

Typical first-run sequence:

```matlab
addpath('C:\path\to\epsych2')
epsych_startup
ep_ExperimentDesign
epsych.RunExpt
```

## Major tools by task

| Task | Main tool(s) | What they are for |
| --- | --- | --- |
| Set up MATLAB path | `epsych_startup`, `epsych_path` | Locate the toolbox and add EPsych folders to the MATLAB path. |
| Design a protocol | `ep_ExperimentDesign`, `ep_AddTrial`, `ep_struct2protocol` | Build or edit experiment structure and save it as a protocol file. |
| Compile or inspect protocols | `ep_CompileProtocol`, `ep_CompiledProtocolTrials` | Turn protocol definitions into runtime-ready trial structures and preview them. |
| Run an experiment | `epsych.RunExpt` | Configure subjects, associate protocol files, preview sessions, and run or record experiments. |
| Save or reuse a session setup | `*.config` files, `Browse Configs`, `Recent configs ...` | Persist subject-to-protocol assignments plus callback names and version metadata. |
| Add subject/session metadata | `ep_AddSubject` | Collect subject information for a RunExpt session. Usually launched from the runtime GUI. |
| Calibrate outputs | `Calibrate`, `ep_CalibrationUtil`, `ep_PostCalibrationUtil` | Support hardware or stimulus calibration workflows before experiments are run. |
| Generate or schedule stand-alone stimuli | `obj/+stimgen/`, `stimgen.StimGenInterface`, `stimgen.StimGenInterface_Simple` | Build calibration-aware stimuli and schedule playback outside the default subject-session workflow. |
| Build reusable GUIs | `obj/+gui/` | Supply parameter editors, plots, history tables, phase selectors, and other shared UI classes used across EPsych. |
| Record cameras or control extra devices | `peripherals.WebcamRecorder`, `VlcRecorder`, `VlcRecorderGroup`, `peripherals.NanoMotorControlGUI` | Provide stand-alone capture and device-control utilities that sit beside the main runtime. |
| Work with hardware backends | `obj/+hw/`, `TDTfun/` | Provide TDT-facing interfaces and lower-level hardware utilities used by runtime code. |
| Run closed-loop paradigms | `cl/` tools and GUIs | Task-specific closed-loop trial selection, GUIs, and saving behavior for specialized workflows. |
| Maintain legacy ephys workflows | `runtime/ephys/ep_EPhys.m` | Older OpenEx and tank-oriented control path that sits beside the newer RunExpt runtime. |
| Use common utilities | `helpers/` | Shared functions for logging, GUI support, timing, randomization, analysis helpers, and small utilities used across the toolbox. |

## Important current boundaries

- `epsych.RunExpt` depends on path-visible callback functions such as `ep_TimerFcn_Start`, `ep_TimerFcn_RunTime`, `ep_TimerFcn_Stop`, and `ep_SaveDataFcn`. If those do not resolve, the class alone is not enough to run a session.
- `RunExpt` selects `hw.TDT_Synapse` when `Synapse.exe` is running and otherwise constructs `hw.TDT_RPcox` from the configured protocol modules.
- `design/` is still where protocols are authored, compiled, previewed, and saved. The object-oriented runtime layers consume those outputs rather than replacing them.
- `obj/+gui/` and `obj/+psychophysics/` are support layers. Many task GUIs and training behaviors depend on them even when the user never opens those classes directly.
- `obj/+stimgen/` and `obj/+peripherals/` are real secondary workflows with their own config files, GUIs, and hardware assumptions.

## What each major area means

### `design/`

This is the protocol-building side of EPsych. If you are deciding trial structure, parameter values, or protocol options, this is usually where you start.

Most important files for new users:

- `ep_ExperimentDesign.m`
- `ep_CompileProtocol.m`
- `ep_CompiledProtocolTrials.m`

### `obj/+epsych/`

This is the newer object-oriented EPsych runtime layer. The most important entry point here is `epsych.RunExpt`, which is the main GUI most users interact with during an experiment.

The key point for contributors is that `RunExpt` itself mainly manages session state, GUI state, and callback dispatch. The experiment loop is delegated into timer callbacks stored in `FUNCS.TIMERfcn.*`.

### `runtime/`

This folder contains the machinery used after a session starts, such as timer callbacks, save functions, helper routines, and runtime state updates. Most users do not start here, but this area matters when customizing behavior.

### `obj/+stimgen/`

This is the newer stand-alone stimulus layer. It includes calibrated stimulus classes, playback scheduling objects, and the `StimGenInterface` GUIs used to build and trigger playback lists against a live runtime.

### `obj/+gui/`

This area contains reusable GUI classes rather than full experiments. If you are building or maintaining a UI, this is where parameter editors, plots, history tables, performance summaries, and phase selectors now live.

### `obj/+hw/` and `TDTfun/`

These folders handle hardware communication. If you need to understand how EPsych talks to TDT systems, or you are adapting EPsych to a specific hardware path, this is the relevant layer.

### `calibration/`

Use these tools when stimulus levels, speakers, or other outputs need to be calibrated before running experiments. In the current repository, these legacy GUIDE utilities coexist with the newer object-oriented `stimgen.StimCalibration` path.

### `obj/+peripherals/`

This folder contains stand-alone device helpers such as `peripherals.WebcamRecorder`, `peripherals.NanoMotorControl`, and `peripherals.NanoMotorControlGUI`. These tools are useful when a lab setup needs more than the default protocol and session-runtime path.

### `runtime/ephys/`

This is a legacy OpenEx-oriented electrophysiology path centered on `ep_EPhys.m`. It is still part of the repository, but it is not the main entry point for the newer object-oriented session workflow.

## Choose the right branch before debugging

| If the problem is in... | Start with |
| --- | --- |
| Path setup or first launch | [Installation Guide](Installation_Guide) |
| Protocol structure or trial compilation | [ep_ExperimentDesign](ep_ExperimentDesign) |
| Session startup, subject configs, or Run/Preview behavior | [RunExpt GUI overview](RunExpt_GUI_Overview) |
| Runtime callbacks or live session state | [epsych.Runtime](epsych_Runtime) |
| Parameter editing GUIs | [Parameter Control](Parameter_Control) and [Parameter Update](Parameter_Update) |
| Calibrated signal generation or stimulus playlists | [Stimulus Generation](Stimulus_Generation) |
| Cameras, VLC capture, pumps, or the commutator GUI | [Recording and Peripherals](Recording_and_Peripherals) |
| OpenEx-style electrophysiology control | [runtime/ephys/ep_EPhys.m](https://github.com/dstolz/epsych2/blob/master/runtime/ephys/ep_EPhys.m) |

### `cl/`

This area contains specialized closed-loop experiment components. New users can ignore it initially unless they are working with an existing closed-loop paradigm.

### `helpers/`

This is a shared utility layer. It includes small functions and support classes used throughout the toolbox. It is useful once you begin extending or debugging EPsych internals.

## Recommended path for a new user

If you are trying to get productive quickly, use this order:

1. Read [Installation Guide](Installation_Guide).
2. Run `epsych_startup` in MATLAB.
3. Open `ep_ExperimentDesign` and inspect or create a protocol.
4. Launch `epsych.RunExpt`.
5. Add a subject, attach a protocol, and use trial preview before running hardware.
6. Read [RunExpt GUI overview](RunExpt_GUI_Overview) once the GUI is open.
7. Branch to [Stimulus Generation](Stimulus_Generation) or [Recording and Peripherals](Recording_and_Peripherals) only if your workflow actually needs those specialized subsystems.

## Which document to read next

- For setup and prerequisites: [Installation Guide](Installation_Guide)
- For running sessions: [RunExpt GUI overview](RunExpt_GUI_Overview)
- For stimulus and calibration tooling: [Stimulus Generation](Stimulus_Generation)
- For cameras and extra devices: [Recording and Peripherals](Recording_and_Peripherals)
- For runtime and analysis events: [Event Notifications](Event_Notifications)
- For internals and code structure: [Architecture Overview](Architecture_Overview)

## Short version

If you only remember one workflow, remember this:

- `epsych_startup` prepares MATLAB
- `ep_ExperimentDesign` prepares the protocol
- `epsych.RunExpt` runs the session

Everything else in the repository mainly supports one of those three stages or one of the newer specialized branches for stimulus generation, calibration, and device utilities.
