# Getting Started

This page is the fastest route from a fresh MATLAB session to a working EPsych launch. Use it when you are installing EPsych for the first time, validating a lab machine, or handing the toolbox to someone who needs a reliable first session instead of an architectural tour.

## The short path

1. Install the MATLAB and TDT components described in [Installation Guide](Installation_Guide).
2. Add the repository root to the MATLAB path and run `epsych_startup`.
3. Verify that the default runtime callbacks are now on the MATLAB path.
4. Open [ep_ExperimentDesign](ep_ExperimentDesign) if you need to create or edit a `*.prot` file.
5. Open [RunExpt GUI overview](RunExpt_GUI_Overview) to configure subjects, load configs, preview trials, and run the session.
6. Return to [Home](Home) or [Reference Index](Reference-Index) when you need a deeper branch of the documentation.

## First-run commands

```matlab
addpath('C:\path\to\epsych2')
epsych_startup

which epsych.RunExpt
which ep_TimerFcn_Start
which ep_SaveDataFcn

ep_ExperimentDesign
epsych.RunExpt
```

If `which` does not resolve the timer and save callbacks after `epsych_startup`, the repo is not on the MATLAB path the way `RunExpt` expects.

## Pick the right workflow first

Before debugging, decide which EPsych branch you actually mean to use:

- Default behavioral session path: `epsych_startup` -> `ep_ExperimentDesign` -> `epsych.RunExpt`
- Stand-alone stimulus and calibration path: [Stimulus Generation](Stimulus_Generation)
- Stand-alone device utilities: [Recording and Peripherals](Recording_and_Peripherals)
- Legacy OpenEx/TDT ephys controller: `runtime/ephys/ep_EPhys.m` and related ephys files

## What to validate first

### MATLAB setup

- `epsych_startup` runs without path errors.
- `which epsych_startup` returns the repository copy you expect.
- `epsych.RunExpt` opens the main session window.
- `which ep_TimerFcn_Start` and `which ep_SaveDataFcn` resolve the default timer and save callbacks.

### Protocol workflow

- `ep_ExperimentDesign` opens and can load or save a protocol.
- The protocol preview flow works.
- The runtime can attach that protocol to a subject row.

### Hardware expectations

- If you need TDT integration, install the right TDT software for your workflow before debugging EPsych runtime behavior.
- `RunExpt` selects Synapse if `Synapse.exe` is running; otherwise it builds an RPco.x-based interface from the configured protocol modules.
- If the GUI opens but hardware actions fail, stay focused on the TDT path first; the MATLAB-side install may already be correct.

## First successful session checklist

1. Run `epsych_startup`.
2. Open `ep_ExperimentDesign` and create or load a `*.prot` file.
3. Open `epsych.RunExpt`.
4. Add a subject and choose that protocol when prompted.
5. Use **View Trials** to confirm the compiled protocol looks sane.
6. Use **Preview** before **Run** unless you already trust the full hardware path.
7. Save the session as a `*.config` file if you expect to reuse the setup.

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
- Assuming `epsych.RunExpt` only needs the class on path and forgetting that its default timer and save callbacks live in other directories.
- Mixing MATLAB path problems with hardware problems instead of isolating them.
- Debugging runtime callbacks before confirming the GUI and protocol designer open cleanly.
- Expecting a wiki page to replace the protocol preview step. Use the runtime tools to inspect actual compiled trials.
- Assuming the newer stimgen or camera utilities are covered by the default RunExpt walkthrough. They are related, but they are separate subsystems.
- Treating the legacy ephys controller and the newer `RunExpt` path as the same runtime.

## Minimal onboarding path for new lab members

1. Read [Toolbox Overview](Toolbox_Overview).
2. Follow [Installation Guide](Installation_Guide).
3. Walk through [ep_ExperimentDesign](ep_ExperimentDesign).
4. Run a dry session with [RunExpt GUI overview](RunExpt_GUI_Overview).
5. Use [Reference Index](Reference-Index) only after the basic workflow is familiar.
