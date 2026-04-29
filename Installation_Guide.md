# EPsych Installation Guide

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This document covers practical setup for running EPsych on a Windows MATLAB workstation with optional TDT hardware and webcam support.

## Overview

An EPsych installation has four layers:

1. MATLAB itself
2. The EPsych repository on the MATLAB path
3. TDT software components appropriate for your experiment
4. Optional toolbox or hardware dependencies such as camera capture

## Supported baseline

- MATLAB R2014b or newer
- Recommended for current repository workflows: MATLAB R2021a or newer
- Recent development and documentation updates have been maintained against MATLAB 2024b

## Choose your experiment mode

Before installing TDT components, decide which path you actually need.

### Behavioral experiments without electrophysiology

Install:

- `TDT ActiveX Controls`

Typical use case:

- behavioral control with TDT-connected hardware but without an OpenEx electrophysiology pipeline

### Electrophysiology experiments with OpenEx

Install:

- `TDT OpenEx`
- `TDT OpenDeveloper Controls`

Typical use case:

- EPsych coordinates with an OpenEx experiment and interacts through the OpenDeveloper ActiveX interface

### RPvds-based workflows without OpenEx

You still need a working MATLAB-to-TDT ActiveX path so EPsych can talk to RPco.x devices and load RPvds circuits.

Typical use case:

- direct control of RPvds-based modules without a Synapse or OpenEx runtime in front of them

## Optional camera and device extras

These are not required for the default EPsych session flow, but they are part of the current repository:

- `peripherals.WebcamRecorder`: MATLAB-native camera preview and recording through Image Acquisition Toolbox-compatible devices.
- `VlcRecorder` and `VlcRecorderGroup`: VLC-backed Windows webcam capture, recording, and HTTP streaming.
- `peripherals.NanoMotorControlGUI`: stand-alone commutator control over a serial port.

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
- rebuilds the EPsych path entries
- adds visible subdirectories to the MATLAB path
- optionally prints the EPsych banner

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

### Step 2: open the main runtime GUI

Run:

```matlab
epsych.RunExpt
```

Expected result:

- the main session window opens
- menus and buttons render correctly

If this works, EPsych itself is available in MATLAB even if hardware is not connected yet.

### Step 3: open the protocol designer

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
5. Open `epsych.RunExpt`.
6. Open the protocol designer.
7. Only after the MATLAB-side flow is stable, connect and test TDT hardware.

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
3. Verify `which epsych_startup` and `which epsych.RunExpt`

### The GUI opens, but hardware control does not work

Likely causes:

- missing TDT software components
- ActiveX registration or connectivity issues
- mismatch between experiment mode and installed TDT software

What to do:

1. Confirm whether your protocol expects OpenEx or a direct RPvds workflow
2. Confirm the required TDT software is installed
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
