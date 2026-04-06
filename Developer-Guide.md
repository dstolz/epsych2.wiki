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
| Session startup or runtime state | [epsych_Runtime](epsych_Runtime) |
| Overall structure and code location | [Architecture_Overview](Architecture_Overview) |
| Class relationships and dependencies | [Class_Map](Class_Map) |
| Runtime event flow | [Event_Notifications](Event_Notifications) |
| Hardware abstraction | [hw_Interface](hw_Interface) |
| Hardware implementation details | [hw_Interface_Tutorial](hw_Interface_Tutorial) |
| Parameter binding GUIs | [Parameter_Control](Parameter_Control) and [Parameter_Update](Parameter_Update) |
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

1. [RunExpt_GUI_Overview](RunExpt_GUI_Overview)
2. [epsych_Runtime](epsych_Runtime)
3. [Event_Notifications](Event_Notifications)
4. [hw_Interface](hw_Interface)
5. [Class_Map](Class_Map)

### Changing protocol behavior

1. [ep_ExperimentDesign](ep_ExperimentDesign)
2. [Toolbox_Overview](Toolbox_Overview)
3. [Architecture_Overview](Architecture_Overview)

### Changing live parameter control

1. [Parameter_Control](Parameter_Control)
2. [Parameter_Update](Parameter_Update)
3. [hw_Parameter](hw_Parameter)
4. [epsych_Runtime](epsych_Runtime)

### Changing psychophysics or training logic

1. [psychophysics_Psych](psychophysics_Psych)
2. [psychophysics_Staircase](psychophysics_Staircase)
3. [StaircaseTraining](StaircaseTraining)
4. [eval_staircase_training_mode](eval_staircase_training_mode)

## High-value reference pages

- [Architecture_Overview](Architecture_Overview)
- [Class_Map](Class_Map)
- [epsych_Runtime](epsych_Runtime)
- [Event_Notifications](Event_Notifications)
- [hw_Interface](hw_Interface)
- [Reference-Index](Reference-Index)

## Debugging stance that works well in EPsych

- Separate GUI state issues from runtime state issues.
- Separate runtime state issues from hardware transport issues.
- Separate protocol compilation issues from live timer callback issues.
- Use the docs to narrow the layer before reading code; otherwise the repository feels broader than it really is.
