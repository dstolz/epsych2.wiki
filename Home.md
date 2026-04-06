# EPsych Wiki

EPsych is a MATLAB toolbox for designing, running, and extending behavioral experiments in TDT-centered lab environments. This wiki turns the repository documentation into a practical working map: where to start, what to read next, and which part of the codebase or runtime you need for a given task.

## Start in five minutes

1. Read [Installation_Guide](Installation_Guide) to get MATLAB, EPsych, and optional TDT components into a sane starting state.
2. Skim [Toolbox_Overview](Toolbox_Overview) for the three entry points that matter most: `epsych_startup`, `ep_ExperimentDesign`, and `epsych.RunExpt`.
3. Use [ep_ExperimentDesign](ep_ExperimentDesign) to create or inspect a protocol.
4. Use [RunExpt_GUI_Overview](RunExpt_GUI_Overview) to launch and operate a session.
5. Keep [Getting-Started](Getting-Started) open if you are setting up a fresh machine or onboarding a new user.

## Pick a path

| If you are trying to... | Start here | Then read |
| --- | --- | --- |
| Install EPsych on a workstation | [Installation_Guide](Installation_Guide) | [Toolbox_Overview](Toolbox_Overview) |
| Build or edit a protocol | [ep_ExperimentDesign](ep_ExperimentDesign) | [RunExpt_GUI_Overview](RunExpt_GUI_Overview) |
| Run a session with subjects and configs | [RunExpt_GUI_Overview](RunExpt_GUI_Overview) | [Event_Notifications](Event_Notifications) |
| Understand repository structure | [Architecture_Overview](Architecture_Overview) | [Class_Map](Class_Map) |
| Work on runtime internals | [Developer-Guide](Developer-Guide) | [epsych_Runtime](epsych_Runtime) |
| Adapt hardware interfaces | [hw_Interface](hw_Interface) | [hw_Interface_Tutorial](hw_Interface_Tutorial) |
| Extend psychophysics or training behavior | [psychophysics_Psych](psychophysics_Psych) | [psychophysics_Staircase](psychophysics_Staircase) |
| Navigate everything by topic | [Reference-Index](Reference-Index) | [Developer-Guide](Developer-Guide) |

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

- [Getting-Started](Getting-Started)
- [Installation_Guide](Installation_Guide)
- [Toolbox_Overview](Toolbox_Overview)
- [RunExpt_GUI_Overview](RunExpt_GUI_Overview)

### Protocol design and layouts

- [ep_ExperimentDesign](ep_ExperimentDesign)
- [Customized_GUI_Instructions](Customized_GUI_Instructions)
- [create_gui_layout](create_gui_layout)
- [RunExpt_layout](RunExpt_layout)
- [cl_AppetitiveDetection_GUI_B_layout](cl_AppetitiveDetection_GUI_B_layout)

### Runtime, architecture, and developer docs

- [Developer-Guide](Developer-Guide)
- [Architecture_Overview](Architecture_Overview)
- [Class_Map](Class_Map)
- [epsych_Runtime](epsych_Runtime)
- [Event_Notifications](Event_Notifications)
- [EPsychInfo](EPsychInfo)

### Hardware, parameters, and integration

- [hw_Interface](hw_Interface)
- [hw_Interface_Tutorial](hw_Interface_Tutorial)
- [hw_Module](hw_Module)
- [hw_Parameter](hw_Parameter)
- [Parameter_Control](Parameter_Control)
- [Parameter_Update](Parameter_Update)

### Task-specific analysis and support tools

- [psychophysics_Psych](psychophysics_Psych)
- [psychophysics_Staircase](psychophysics_Staircase)
- [StaircaseTraining](StaircaseTraining)
- [eval_staircase_training_mode](eval_staircase_training_mode)
- [cl_TrialSelection_Appetitive_StimDetect](cl_TrialSelection_Appetitive_StimDetect)
- [peripherals_PumpCom](peripherals_PumpCom)
- [peripherals_NanoMotorControl](peripherals_NanoMotorControl)

## Recommended reading order

1. [Getting-Started](Getting-Started)
2. [Installation_Guide](Installation_Guide)
3. [Toolbox_Overview](Toolbox_Overview)
4. [ep_ExperimentDesign](ep_ExperimentDesign)
5. [RunExpt_GUI_Overview](RunExpt_GUI_Overview)
6. [Architecture_Overview](Architecture_Overview)
7. [Reference-Index](Reference-Index)

## Notes on source references

Imported pages keep their original documentation content, but local source-file links have been rewritten to point at the current GitHub source remote for the code repository. That preserves code traceability from the wiki without requiring the source tree to exist inside the wiki repository.
