# EPsych Wiki

EPsych is a MATLAB toolbox for designing, running, and extending behavioral experiments, especially in TDT-centered lab workflows. The current `master` branch still centers on the familiar session path:

`epsych_startup` -> `ep_ExperimentDesign` -> `epsych.RunExpt`

The repository also includes sizeable side branches for calibrated stimulus generation, reusable GUIs, psychophysics helpers, camera recording, and stand-alone peripheral control. This wiki is organized so new users can get running quickly while developers can still trace where behavior actually lives.

## Start here first

1. Read [Installation Guide](Installation_Guide) to align MATLAB, path setup, and the right TDT or device dependencies for your workflow.
2. Follow [Getting Started](Getting-Started) for a first successful launch of `epsych_startup`, `ep_ExperimentDesign`, and `epsych.RunExpt`.
3. Skim [Toolbox Overview](Toolbox_Overview) for the three main branches of the repository: session runtime, stand-alone stimgen, and peripheral helpers.
4. Use [RunExpt GUI overview](RunExpt_GUI_Overview) once you are ready to load a config, add subjects, preview trials, and run a session.
5. If your work is outside the default session path, branch to [Stimulus Generation](Stimulus_Generation), [Recording and Peripherals](Recording_and_Peripherals), or the developer-facing pages below.

## Choose by audience

### Users getting EPsych running

- [Getting Started](Getting-Started)
- [Installation Guide](Installation_Guide)
- [Toolbox Overview](Toolbox_Overview)
- [Experiment Design](ep_ExperimentDesign)
- [RunExpt GUI overview](RunExpt_GUI_Overview)

### Users designing experiments or custom GUIs

- [Experiment Design](ep_ExperimentDesign)
- [Customized GUI Instructions](Customized_GUI_Instructions)
- [Create GUI layout](create_gui_layout)
- [RunExpt UI layout](RunExpt_layout)
- [Appetitive Detection GUI B layout](cl_AppetitiveDetection_GUI_B_layout)

### Developers tracing or extending the toolbox

- [Developer Guide](Developer-Guide)
- [Architecture Overview](Architecture_Overview)
- [Class Map](Class_Map)
- [epsych.Runtime](epsych_Runtime)
- [Event Notifications](Event_Notifications)

### Researchers evaluating capabilities and constraints

- [Toolbox Overview](Toolbox_Overview)
- [Stimulus Generation](Stimulus_Generation)
- [Recording and Peripherals](Recording_and_Peripherals)
- [Psychophysics Base Analysis Class](psychophysics_Psych)
- [Adaptive Staircase Analysis](psychophysics_Staircase)

## Pick a path

| If you are trying to... | Start here | Then read |
| --- | --- | --- |
| Install EPsych on a workstation | [Installation Guide](Installation_Guide) | [Getting Started](Getting-Started) |
| Build or edit a protocol | [Experiment Design](ep_ExperimentDesign) | [RunExpt GUI overview](RunExpt_GUI_Overview) |
| Run a session with subjects and saved configs | [RunExpt GUI overview](RunExpt_GUI_Overview) | [Event Notifications](Event_Notifications) |
| Prototype or calibrate stimuli outside the main session flow | [Stimulus Generation](Stimulus_Generation) | [Toolbox Overview](Toolbox_Overview) |
| Work with webcams, VLC capture, pumps, or a commutator | [Recording and Peripherals](Recording_and_Peripherals) | [NanoMotorControl](peripherals_NanoMotorControl) |
| Understand repository structure | [Architecture Overview](Architecture_Overview) | [Class Map](Class_Map) |
| Work on runtime internals | [Developer Guide](Developer-Guide) | [epsych.Runtime](epsych_Runtime) |
| Adapt hardware interfaces | [hw.Interface](hw_Interface) | [hw.Interface tutorial](hw_Interface_Tutorial) |
| Extend psychophysics or training behavior | [Psychophysics Base Analysis Class](psychophysics_Psych) | [Adaptive Staircase Analysis](psychophysics_Staircase) |
| Browse everything by topic | [Reference Index](Reference-Index) | [Developer Guide](Developer-Guide) |

## EPsych at a glance

```mermaid
flowchart LR
    A[Install and path setup] --> B[Design protocol]
    B --> C[Compile and inspect trials]
    C --> D[Run session in RunExpt]
    D --> E[Update parameters and GUIs]
    E --> F[Save data and review performance]

    A --> A1[Installation_Guide]
    B --> B1[ep_ExperimentDesign]
    C --> C1[Toolbox_Overview]
    D --> D1[RunExpt_GUI_Overview]
    E --> E1[Event_Notifications]
    F --> F1[cl_SaveDataFcn]

    A --> G[Stimulus_Generation]
    D --> H[Recording_and_Peripherals]
    D --> I[Architecture_Overview]
```

## Current codebase highlights

- `epsych_startup` is still the normal MATLAB entry point and rebuilds the EPsych path from the repository root while skipping dot-prefixed directories.
- Protocol authoring on `master` is still struct-based and saved as `*.prot` files through `ep_ExperimentDesign`.
- `epsych.RunExpt` is the current session controller, with `*.config` files storing subject assignments, callback names, and reproducibility metadata.
- The runtime selects `hw.TDT_Synapse` when `Synapse.exe` is detected and otherwise builds an `hw.TDT_RPcox` interface from the configured protocol modules.
- `obj/+stimgen/` is a real secondary workflow for calibration-aware stimulus objects, alternating trigger buffers, and playlist playback.
- `obj/+gui/`, `obj/+psychophysics/`, and `cl/` carry much of the live parameter, analysis, and task-GUI behavior that advanced users and developers eventually need.
- Stand-alone device tooling lives beside the core runtime in `obj/+peripherals/` and `helpers/@VlcRecorder*`.
- The older OpenEx-oriented electrophysiology controller remains available under `runtime/ephys/ep_EPhys.m` for labs that still maintain that path.

## Major guide areas

### Getting up and running

- [Getting Started](Getting-Started)
- [Installation Guide](Installation_Guide)
- [Toolbox Overview](Toolbox_Overview)
- [RunExpt GUI overview](RunExpt_GUI_Overview)

### Protocol design and layouts

- [Experiment Design](ep_ExperimentDesign)
- [Customized GUI Instructions](Customized_GUI_Instructions)
- [Create GUI layout](create_gui_layout)
- [RunExpt UI layout](RunExpt_layout)
- [Appetitive Detection GUI B layout](cl_AppetitiveDetection_GUI_B_layout)

### Runtime, architecture, and developer docs

- [Developer Guide](Developer-Guide)
- [Architecture Overview](Architecture_Overview)
- [Class Map](Class_Map)
- [epsych.Runtime](epsych_Runtime)
- [Event Notifications](Event_Notifications)
- [EPsychInfo](EPsychInfo)

### Stimulus, hardware, and device workflows

- [Stimulus Generation](Stimulus_Generation)
- [Recording and Peripherals](Recording_and_Peripherals)
- [hw.Interface](hw_Interface)
- [hw.Interface tutorial](hw_Interface_Tutorial)
- [hw.Module](hw_Module)
- [hw.Parameter](hw_Parameter)
- [Parameter Control](Parameter_Control)
- [Parameter Update](Parameter_Update)
- [PumpCom](peripherals_PumpCom)
- [NanoMotorControl](peripherals_NanoMotorControl)

### Task-specific analysis and support tools

- [Psychophysics Base Analysis Class](psychophysics_Psych)
- [Adaptive Staircase Analysis](psychophysics_Staircase)
- [Staircase Training](StaircaseTraining)
- [eval_staircase_training_mode](eval_staircase_training_mode)
- [Appetitive trial selection](cl_TrialSelection_Appetitive_StimDetect)
- [Save data function](cl_SaveDataFcn)
- [vprintf helper](helpers_vprintf)

## Recommended reading order

1. [Getting Started](Getting-Started)
2. [Installation Guide](Installation_Guide)
3. [Toolbox Overview](Toolbox_Overview)
4. [Experiment Design](ep_ExperimentDesign)
5. [RunExpt GUI overview](RunExpt_GUI_Overview)
6. [Stimulus Generation](Stimulus_Generation) if you need stand-alone stimulus or calibration tooling
7. [Recording and Peripherals](Recording_and_Peripherals) if you need camera or device utilities
8. [Architecture Overview](Architecture_Overview)
9. [Reference Index](Reference-Index)

## Notes on source references

Where the wiki points directly to source files, links target the published GitHub repository on `master`. That keeps code references aligned with the branch this wiki is documenting.
