# Developer Guide

This page is the developer-facing entry point for EPsych. Use it when you need to trace a runtime behavior, change protocol compilation, adapt hardware interfaces, or understand how GUIDE-era components fit together with the newer object-oriented runtime.

## Mental model

EPsych is an evolved toolbox, not a single clean-slate framework. The important architectural fact is that it combines:

- protocol design GUIs and compiler helpers
- object-oriented runtime state and session controllers
- timer-driven runtime callbacks
- hardware abstraction layers for multiple TDT paths
- task-specific GUIs, psychophysics classes, and utilities layered around that runtime

If you keep those layers separate while debugging, the codebase becomes much easier to reason about.

## Start here by task

| If you are changing... | Start with |
| --- | --- |
| Session startup or runtime state | [epsych.Runtime](epsych_Runtime) |
| Overall structure and code location | [Architecture Overview](Architecture_Overview) |
| Class relationships and dependencies | [Class Map](Class_Map) |
| Runtime event flow | [Event Notifications](Event_Notifications) |
| Hardware abstraction | [hw.Interface](hw_Interface) |
| Hardware implementation details | [hw.Interface tutorial](hw_Interface_Tutorial) |
| Reusable GUI controls or plots | [Customized GUI Instructions](Customized_GUI_Instructions) and [gui.Parameter_Control](Parameter_Control) |
| Stand-alone stimulus or calibration tooling | [Stimulus Generation](Stimulus_Generation) |
| Camera or peripheral integrations | [Recording and Peripherals](Recording_and_Peripherals) |
| Legacy OpenEx-oriented ephys path | [runtime/ephys/ep_EPhys.m](https://github.com/dstolz/epsych2/blob/master/runtime/ephys/ep_EPhys.m) |
| Parameter binding GUIs | [gui.Parameter_Control](Parameter_Control) and [gui.Parameter_Update](Parameter_Update) |
| Protocol authoring behavior | [ep_ExperimentDesign](ep_ExperimentDesign) |
| Closed-loop task logic | [cl_TrialSelection_Appetitive_StimDetect](cl_TrialSelection_Appetitive_StimDetect) |

## Runtime map

```mermaid
flowchart TD
    A[ep_ExperimentDesign] --> B[epsych.RunExpt]
    B --> C[epsych.Runtime]
    C --> D[hw.Interface]
    C --> E[Runtime timer callbacks]
    C --> F[Task GUIs and psychophysics classes]
    D --> D1[hw.TDT_Synapse]
    D --> D2[hw.TDT_RPcox]
    F --> F1[psychophysics.Psych]
    F --> F2[gui.Parameter_*]
    F --> F3[cl.* GUIs]
```

## Practical reading sequences

### Tracing a live experiment session

1. [RunExpt GUI overview](RunExpt_GUI_Overview)
2. [epsych.Runtime](epsych_Runtime)
3. [Event Notifications](Event_Notifications)
4. [hw.Interface](hw_Interface)
5. [Class Map](Class_Map)

### Changing protocol behavior

1. [ep_ExperimentDesign](ep_ExperimentDesign)
2. [Toolbox Overview](Toolbox_Overview)
3. [Architecture Overview](Architecture_Overview)

### Changing live parameter control

1. [gui.Parameter_Control](Parameter_Control)
2. [gui.Parameter_Update](Parameter_Update)
3. [hw.Parameter](hw_Parameter)
4. [epsych.Runtime](epsych_Runtime)

### Changing psychophysics or training logic

1. [Psychophysics Base Analysis Class](psychophysics_Psych)
2. [Adaptive Staircase Analysis](psychophysics_Staircase)
3. [StaircaseTraining](StaircaseTraining)
4. [eval_staircase_training_mode](eval_staircase_training_mode)

### Changing stand-alone stimulus or calibration tooling

1. [Stimulus Generation](Stimulus_Generation)
2. [Architecture Overview](Architecture_Overview)
3. [Class Map](Class_Map)

### Changing cameras or peripheral utilities

1. [Recording and Peripherals](Recording_and_Peripherals)
2. [Architecture Overview](Architecture_Overview)
3. [NanoMotorControl](peripherals_NanoMotorControl)

## High-value reference pages

- [Architecture Overview](Architecture_Overview)
- [Class Map](Class_Map)
- [epsych.Runtime](epsych_Runtime)
- [Event Notifications](Event_Notifications)
- [hw.Interface](hw_Interface)
- [Stimulus Generation](Stimulus_Generation)
- [Recording and Peripherals](Recording_and_Peripherals)
- [Reference Index](Reference-Index)

## Debugging stance that works well in EPsych

- Separate GUI state issues from runtime state issues.
- Separate runtime state issues from hardware transport issues.
- Separate protocol compilation issues from live timer callback issues.
- Separate the default session runtime from the stand-alone stimgen and peripheral subsystems before you start debugging.
- Use the docs to narrow the layer before reading code; otherwise the repository feels broader than it really is.
