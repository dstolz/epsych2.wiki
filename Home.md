# EPsych Wiki

EPsych is a MATLAB toolbox for designing, running, and extending behavioral experiments in TDT-centered lab environments. This wiki is organized for two audiences: users who need a reliable route from install to session runtime, and developers who need a current map of the codebase's runtime, GUI, hardware, stimulus, and peripheral layers.

## Start in five minutes

1. Read [Installation Guide](Installation_Guide) to get MATLAB, EPsych, and the right TDT components aligned for your workflow.
2. Skim [Toolbox Overview](Toolbox_Overview) for the primary entry points: `epsych_startup`, `ep_ExperimentDesign`, and `epsych.RunExpt`.
3. Use [ep_ExperimentDesign](ep_ExperimentDesign) to create or inspect a protocol.
4. Use [RunExpt GUI overview](RunExpt_GUI_Overview) to launch a session, attach subjects, and save data.
5. If your setup depends on stand-alone stimulus tooling or extra devices, branch to [Stimulus Generation](Stimulus_Generation) or [Recording and Peripherals](Recording_and_Peripherals).

## Choose by audience

### Users getting EPsych running

- [Getting Started](Getting-Started)
- [Installation Guide](Installation_Guide)
- [Toolbox Overview](Toolbox_Overview)
- [ep_ExperimentDesign](ep_ExperimentDesign)
- [RunExpt GUI overview](RunExpt_GUI_Overview)

### Developers tracing or extending the toolbox

- [Developer Guide](Developer-Guide)
- [Architecture Overview](Architecture_Overview)
- [Class Map](Class_Map)
- [epsych.Runtime](epsych_Runtime)
- [Customized GUI Instructions](Customized_GUI_Instructions)

## Pick a path

| If you are trying to... | Start here | Then read |
| --- | --- | --- |
| Install EPsych on a workstation | [Installation Guide](Installation_Guide) | [Getting Started](Getting-Started) |
| Build or edit a protocol | [ep_ExperimentDesign](ep_ExperimentDesign) | [RunExpt GUI overview](RunExpt_GUI_Overview) |
| Run a session with subjects and configs | [RunExpt GUI overview](RunExpt_GUI_Overview) | [Event Notifications](Event_Notifications) |
| Prototype or calibrate stimuli outside the default session flow | [Stimulus Generation](Stimulus_Generation) | [Toolbox Overview](Toolbox_Overview) |
| Work with webcams, VLC capture, or commutator hardware | [Recording and Peripherals](Recording_and_Peripherals) | [NanoMotorControl](peripherals_NanoMotorControl) |
| Understand repository structure | [Architecture Overview](Architecture_Overview) | [Class Map](Class_Map) |
| Work on runtime internals | [Developer Guide](Developer-Guide) | [epsych.Runtime](epsych_Runtime) |
| Adapt hardware interfaces | [hw.Interface](hw_Interface) | [hw.Interface tutorial](hw_Interface_Tutorial) |
| Extend psychophysics or training behavior | [Psychophysics Base Analysis Class](psychophysics_Psych) | [Adaptive Staircase Analysis](psychophysics_Staircase) |
| Navigate everything by topic | [Reference Index](Reference-Index) | [Developer Guide](Developer-Guide) |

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
```

## Current codebase highlights

- The default user workflow is still `epsych_startup` -> `ep_ExperimentDesign` -> `epsych.RunExpt`.
- The current repository also includes a sizable `obj/+stimgen/` subsystem for calibrated tone, noise, click, and FM stimulus generation.
- Reusable `obj/+gui/` classes now carry more of the parameter-control, plot, history, and phase-selection UI behavior.
- `obj/+peripherals/` and `helpers/@VlcRecorder*` provide stand-alone device control and camera capture paths that sit beside the core experiment runtime.
- The older OpenEx-oriented electrophysiology GUI remains under `runtime/ephys/ep_EPhys.m` for labs that still maintain that path.

## Major guide areas

### Getting up and running

- [Getting Started](Getting-Started)
- [Installation Guide](Installation_Guide)
- [Toolbox Overview](Toolbox_Overview)
- [RunExpt GUI overview](RunExpt_GUI_Overview)

### Protocol design and layouts

- [ep_ExperimentDesign](ep_ExperimentDesign)
- [Customized GUI Instructions](Customized_GUI_Instructions)
- [create_gui layout](create_gui_layout)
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
- [gui.Parameter_Control](Parameter_Control)
- [gui.Parameter_Update](Parameter_Update)
- [PumpCom](peripherals_PumpCom)
- [NanoMotorControl](peripherals_NanoMotorControl)

### Task-specific analysis and support tools

- [Psychophysics Base Analysis Class](psychophysics_Psych)
- [Adaptive Staircase Analysis](psychophysics_Staircase)
- [StaircaseTraining](StaircaseTraining)
- [eval_staircase_training_mode](eval_staircase_training_mode)
- [cl_TrialSelection_Appetitive_StimDetect](cl_TrialSelection_Appetitive_StimDetect)
- [vprintf](helpers_vprintf)

## Recommended reading order

1. [Getting Started](Getting-Started)
2. [Installation Guide](Installation_Guide)
3. [Toolbox Overview](Toolbox_Overview)
4. [ep_ExperimentDesign](ep_ExperimentDesign)
5. [RunExpt GUI overview](RunExpt_GUI_Overview)
6. [Stimulus Generation](Stimulus_Generation) if you need stand-alone signal or calibration tooling
7. [Recording and Peripherals](Recording_and_Peripherals) if you need camera or device utilities
8. [Architecture Overview](Architecture_Overview)
9. [Reference Index](Reference-Index)

## Notes on source references

Imported pages keep their original documentation content, but local source-file links have been rewritten to point at the current GitHub source remote for the code repository. That preserves code traceability from the wiki without requiring the source tree to exist inside the wiki repository.
