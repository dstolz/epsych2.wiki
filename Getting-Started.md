# Getting Started

This page is the fastest route from a fresh MATLAB session to a running EPsych experiment. Use it when you are installing EPsych for the first time, configuring a new lab machine, or handing the toolbox to someone who needs a reliable first session instead of a deep architectural tour.

## The short path

1. Install the MATLAB and TDT components described in [Installation Guide](Installation_Guide).
2. Add the repository root to the MATLAB path and run `epsych_startup`.
3. Open [ep_ExperimentDesign](ep_ExperimentDesign) if you need to create or edit a `*.prot` file.
4. Open [RunExpt GUI overview](RunExpt_GUI_Overview) to configure subjects and run the session.
5. Return to [Home](Home) or [Reference Index](Reference-Index) when you need a deeper branch of the documentation.

## First-run commands

```matlab
addpath('C:\path\to\epsych2')
epsych_startup
ep_ExperimentDesign
epsych.RunExpt
```

## What to validate first

### MATLAB setup

- `epsych_startup` runs without path errors.
- `which epsych_startup` returns the repository copy you expect.
- `epsych.RunExpt` opens the main session window.

### Protocol workflow

- `ep_ExperimentDesign` opens and can load or save a protocol.
- The protocol preview flow works.
- The runtime can attach that protocol to a subject row.

### Hardware expectations

- If you need TDT integration, install the right TDT software for your workflow before debugging EPsych runtime behavior.
- If the GUI opens but hardware actions fail, stay focused on the TDT path first; the MATLAB-side install may already be correct.

## Choose your next document

| Situation | Read next |
| --- | --- |
| You need the installation details | [Installation Guide](Installation_Guide) |
| You need the big picture | [Toolbox Overview](Toolbox_Overview) |
| You are designing protocols | [ep_ExperimentDesign](ep_ExperimentDesign) |
| You are running sessions | [RunExpt GUI overview](RunExpt_GUI_Overview) |
| You need stand-alone stimulus or calibration tools | [Stimulus Generation](Stimulus_Generation) |
| You need camera or commutator utilities | [Recording and Peripherals](Recording_and_Peripherals) |
| You are debugging internals | [Developer Guide](Developer-Guide) |

## Common early mistakes

- Skipping `epsych_startup` after adding the repo to the MATLAB path.
- Mixing MATLAB path problems with hardware problems instead of isolating them.
- Debugging runtime callbacks before confirming the GUI and protocol designer open cleanly.
- Expecting a wiki page to replace the protocol preview step. Use the runtime tools to inspect actual compiled trials.
- Assuming the newer stimgen or camera utilities are covered by the default RunExpt walkthrough. They are related, but they are separate subsystems.

## Minimal onboarding path for new lab members

1. Read [Toolbox Overview](Toolbox_Overview).
2. Follow [Installation Guide](Installation_Guide).
3. Walk through [ep_ExperimentDesign](ep_ExperimentDesign).
4. Run a dry session with [RunExpt GUI overview](RunExpt_GUI_Overview).
5. Use [Reference Index](Reference-Index) only after the basic workflow is familiar.
