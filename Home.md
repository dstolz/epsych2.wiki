# EPsych Wiki

EPsych is a MATLAB toolbox for designing, running, and extending behavioral experiments in TDT-centered lab environments. This wiki turns the repository documentation into a practical working map: where to start, what to read next, and which part of the codebase or runtime you need for a given task.

## Start in five minutes

1. Read [Installation_Guide.md](Installation_Guide) to get MATLAB, EPsych, and optional TDT components into a sane starting state.
2. Skim [Toolbox_Overview.md](Toolbox_Overview) for the three entry points that matter most: `epsych_startup`, `ep_ExperimentDesign`, and `epsych.RunExpt`.
3. Use [ep_ExperimentDesign.md](ep_ExperimentDesign) to create or inspect a protocol.
4. Use [RunExpt_GUI_Overview.md](RunExpt_GUI_Overview) to launch and operate a session.
5. Keep [Getting-Started.md](Getting-Started) open if you are setting up a fresh machine or onboarding a new user.

## Pick a path

| If you are trying to... | Start here | Then read |
| --- | --- | --- |
| Install EPsych on a workstation | [Installation_Guide.md](Installation_Guide) | [Toolbox_Overview.md](Toolbox_Overview) |
| Build or edit a protocol | [ep_ExperimentDesign.md](ep_ExperimentDesign) | [RunExpt_GUI_Overview.md](RunExpt_GUI_Overview) |
| Run a session with subjects and configs | [RunExpt_GUI_Overview.md](RunExpt_GUI_Overview) | [Event_Notifications.md](Event_Notifications) |
| Understand repository structure | [Architecture_Overview.md](Architecture_Overview) | [Class_Map.md](Class_Map) |
| Work on runtime internals | [Developer-Guide.md](Developer-Guide) | [epsych_Runtime.md](epsych_Runtime) |
| Adapt hardware interfaces | [hw_Interface.md](hw_Interface) | [hw_Interface_Tutorial.md](hw_Interface_Tutorial) |
| Extend psychophysics or training behavior | [psychophysics_Psych.md](psychophysics_Psych) | [psychophysics_Staircase.md](psychophysics_Staircase) |
| Navigate everything by topic | [Reference-Index.md](Reference-Index) | [Developer-Guide.md](Developer-Guide) |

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
```

## Major guide areas

### Getting up and running

- [Getting-Started.md](Getting-Started)
- [Installation_Guide.md](Installation_Guide)
- [Toolbox_Overview.md](Toolbox_Overview)
- [RunExpt_GUI_Overview.md](RunExpt_GUI_Overview)

### Protocol design and layouts

- [ep_ExperimentDesign.md](ep_ExperimentDesign)
- [Customized_GUI_Instructions.md](Customized_GUI_Instructions)
- [create_gui_layout.md](create_gui_layout)
- [RunExpt_layout.md](RunExpt_layout)
- [cl_AppetitiveDetection_GUI_B_layout.md](cl_AppetitiveDetection_GUI_B_layout)

### Runtime, architecture, and developer docs

- [Developer-Guide.md](Developer-Guide)
- [Architecture_Overview.md](Architecture_Overview)
- [Class_Map.md](Class_Map)
- [epsych_Runtime.md](epsych_Runtime)
- [Event_Notifications.md](Event_Notifications)
- [EPsychInfo.md](EPsychInfo)

### Hardware, parameters, and integration

- [hw_Interface.md](hw_Interface)
- [hw_Interface_Tutorial.md](hw_Interface_Tutorial)
- [hw_Module.md](hw_Module)
- [hw_Parameter.md](hw_Parameter)
- [Parameter_Control.md](Parameter_Control)
- [Parameter_Update.md](Parameter_Update)

### Task-specific analysis and support tools

- [psychophysics_Psych.md](psychophysics_Psych)
- [psychophysics_Staircase.md](psychophysics_Staircase)
- [StaircaseTraining.md](StaircaseTraining)
- [eval_staircase_training_mode.md](eval_staircase_training_mode)
- [cl_TrialSelection_Appetitive_StimDetect.md](cl_TrialSelection_Appetitive_StimDetect)
- [peripherals_PumpCom.md](peripherals_PumpCom)
- [peripherals_NanoMotorControl.md](peripherals_NanoMotorControl)

## Recommended reading order

1. [Getting-Started.md](Getting-Started)
2. [Installation_Guide.md](Installation_Guide)
3. [Toolbox_Overview.md](Toolbox_Overview)
4. [ep_ExperimentDesign.md](ep_ExperimentDesign)
5. [RunExpt_GUI_Overview.md](RunExpt_GUI_Overview)
6. [Architecture_Overview.md](Architecture_Overview)
7. [Reference-Index.md](Reference-Index)

## Notes on source references

Imported pages keep their original documentation content, but local source-file links have been rewritten to point at the current GitHub source remote for the code repository. That preserves code traceability from the wiki without requiring the source tree to exist inside the wiki repository.
