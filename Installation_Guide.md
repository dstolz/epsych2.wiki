# EPsych Installation Guide

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This document covers practical setup for running EPsych on the kind of Windows MATLAB workstation the current `master` branch assumes: a local repo checkout, MATLAB path setup through `epsych_startup`, and optional TDT or device integrations.

## Overview

An EPsych installation has four layers:

1. MATLAB itself
2. The EPsych repository on the MATLAB path
3. TDT software components appropriate for your experiment path
4. Optional toolbox or hardware dependencies such as camera capture

## What the current codebase assumes

- Windows is the primary environment for the published runtime workflow. The repository uses Windows-specific pieces such as ActiveX/TDT integrations, `tasklist`, DirectShow-based VLC capture, and COM-port peripheral control.
- `epsych_startup` is the supported path setup entry point. It removes old EPsych subpaths under the same root, rebuilds the path from the repo root, and skips dot-prefixed directories.
- The default session path is `epsych.RunExpt`, which depends on additional path-visible callbacks such as `runtime/timerfcns/ep_TimerFcn_Start.m` and `runtime/savefcns/ep_SaveDataFcn.m`.
- `ep_ExperimentDesign` still writes struct-based `*.prot` files. `epsych.RunExpt` consumes those protocols and stores session state in `*.config` MAT-files.

## MATLAB release expectations

The repository mixes older GUIDE-era GUIs with newer package-based classes, `arguments` blocks, string scalars, `uifigure`, and `uigridlayout` code. The source tree does not declare one canonical MATLAB release in-repo, so treat release compatibility as something to validate on your lab machine rather than a promise from this page.

In practice, if you are standardizing a lab workstation, test at least these entry points before considering the install complete:

- `epsych_startup`
- `ep_ExperimentDesign`
- `epsych.RunExpt`
- any TDT, camera, or peripheral branch you actually intend to use

## Choose your experiment mode

Before installing TDT components, decide which runtime path you actually need.

### Default session runtime with Synapse

The current `RunExpt` dispatch path checks whether `Synapse.exe` is running. If it is, the runtime constructs `hw.TDT_Synapse` and talks to Synapse through that interface.

Typical use case:

- behavioral sessions launched from `epsych.RunExpt` on a machine already running Synapse

### Default session runtime with RPvds / RPco.x

If Synapse is not running, `RunExpt` constructs `hw.TDT_RPcox` from the configured protocol modules and their RPvds files.

Typical use case:

- behavioral sessions launched from `epsych.RunExpt` against RPvds-backed modules without a Synapse process in front of them

### Legacy electrophysiology path with OpenEx / tanks

Install:

- whatever OpenEx / TTank / OpenDeveloper components your existing ephys workflow expects

Typical use case:

- labs still using the legacy controller under `runtime/ephys/ep_EPhys.m`

## Optional camera and device extras

These are not required for the default EPsych session flow, but they are part of the current repository:

- `peripherals.WebcamRecorder`: MATLAB-native camera preview and recording through Image Acquisition Toolbox-compatible devices.
- `VlcRecorder` and `VlcRecorderGroup`: VLC-backed Windows webcam capture, recording, and HTTP streaming.
- `peripherals.NanoMotorControlGUI`: stand-alone commutator control over a serial port.
- `peripherals.PumpCom`: syringe-pump control utilities for task-specific setups.

## Install EPsych

1. Clone or copy the repository to a stable local folder.
2. Open MATLAB.
3. Add the repository root to the MATLAB path.
4. Run the EPsych startup helper.

Example:

```matlab
addpath('C:\path\to\epsych2')
epsych_startup
```

What `epsych_startup` does:

- finds the repository root
- removes old path entries under that root and rebuilds the EPsych path entries
- adds visible subdirectories to the MATLAB path
- skips dot-prefixed directories
- optionally prints the EPsych banner

If you want this behavior every time MATLAB starts, add the repo root to your `startup.m` file and call `epsych_startup` from there.

## First-run validation

After installation, validate the MATLAB-side setup in this order.

### Step 1: confirm startup runs

Run:

```matlab
epsych_startup
```

Expected result:

- the path is configured without errors
- EPsych functions become discoverable in MATLAB

### Step 2: confirm the default runtime callbacks are on path

Run:

```matlab
which epsych.RunExpt
which ep_TimerFcn_Start
which ep_TimerFcn_RunTime
which ep_TimerFcn_Stop
which ep_SaveDataFcn
```

Expected result:

- MATLAB resolves all of these to files inside the EPsych repository
- the `RunExpt` class and its default callbacks are reachable before you try to launch a session

### Step 3: open the main runtime GUI

Run:

```matlab
epsych.RunExpt
```

Expected result:

- the main session window opens
- menus and buttons render correctly
- Config, Customize, View, and Help menus are present

If this works, EPsych itself is available in MATLAB even if hardware is not connected yet.

### Step 4: open the protocol designer

Open one of the design tools from MATLAB, for example:

```matlab
ep_ExperimentDesign
```

Expected result:

- the experiment design GUI opens
- you can create or inspect a protocol file

## Recommended setup sequence for a new lab machine

1. Install MATLAB and confirm it launches cleanly.
2. Install the TDT software required by your workflow.
3. Clone the EPsych repository.
4. Run `epsych_startup`.
5. Verify `which epsych.RunExpt`, `which ep_TimerFcn_Start`, and `which ep_SaveDataFcn`.
6. Open `epsych.RunExpt`.
7. Open the protocol designer.
8. Only after the MATLAB-side flow is stable, connect and test TDT hardware.

This order matters because it separates MATLAB path problems from hardware or driver problems.

## Legacy installation notes

Legacy setup notes previously distributed with older EPsych copies focused on rebuilding MEX components, configuring Microsoft SDK 7.1, and maintaining older Windows MATLAB environments. Those notes are not part of the current repository.

If you are maintaining an older lab machine and hit a build or binary-compatibility problem, configure `mex -setup` and rebuild only the specific missing component instead of treating that legacy guidance as part of the normal EPsych install.

## Common setup issues

### MATLAB cannot find EPsych functions

Likely causes:

- the repository root was not added to the MATLAB path
- `epsych_startup` was not run
- the repository was moved after path setup

What to do:

1. Add the repository root again with `addpath(...)`
2. Re-run `epsych_startup`
3. Verify `which epsych_startup`, `which epsych.RunExpt`, `which ep_TimerFcn_Start`, and `which ep_SaveDataFcn`

### `epsych.RunExpt` opens, but Preview or Run fails immediately

Likely causes:

- one of the default timer callbacks is missing from the MATLAB path
- the configured save or add-subject callback name points to a function that is not available on this machine
- the protocol references modules or hardware tags that do not exist on the current setup

What to do:

1. Re-run `epsych_startup`
2. Confirm the `which` results above
3. Check the configured callback names in `RunExpt`
4. Open the protocol in [ep_ExperimentDesign](ep_ExperimentDesign) and inspect the module and RPvds assumptions

### The GUI opens, but hardware control does not work

Likely causes:

- missing TDT software components
- ActiveX registration or connectivity issues
- mismatch between the chosen experiment mode and the installed TDT software

What to do:

1. Confirm whether you mean the Synapse path, the RPvds / RPco.x path, or the legacy ephys / OpenEx path
2. Confirm the required TDT software is installed for that path
3. Test the TDT side independently before debugging EPsych runtime behavior

### Older MATLAB setup requires extra build tools

Likely cause:

- a legacy MEX dependency was never built for the local machine

What to do:

1. Configure `mex -setup`
2. Build only the specific missing component rather than changing unrelated parts of the environment

## Next documents to read

- Runtime walkthrough: [RunExpt GUI overview](RunExpt_GUI_Overview)
- Architecture overview: [Architecture Overview](Architecture_Overview)
- Stimulus and calibration overview: [Stimulus Generation](Stimulus_Generation)
- Camera and device utilities: [Recording and Peripherals](Recording_and_Peripherals)
