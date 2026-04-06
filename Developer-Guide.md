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
| Session startup or runtime state | [epsych_Runtime.md](epsych_Runtime.md) |
| Overall structure and code location | [Architecture_Overview.md](Architecture_Overview.md) |
| Class relationships and dependencies | [Class_Map.md](Class_Map.md) |
| Runtime event flow | [Event_Notifications.md](Event_Notifications.md) |
| Hardware abstraction | [hw_Interface.md](hw_Interface.md) |
| Hardware implementation details | [hw_Interface_Tutorial.md](hw_Interface_Tutorial.md) |
| Parameter binding GUIs | [Parameter_Control.md](Parameter_Control.md) and [Parameter_Update.md](Parameter_Update.md) |
| Protocol authoring behavior | [ep_ExperimentDesign.md](ep_ExperimentDesign.md) |
| Closed-loop task logic | [cl_TrialSelection_Appetitive_StimDetect.md](cl_TrialSelection_Appetitive_StimDetect.md) |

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

1. [RunExpt_GUI_Overview.md](RunExpt_GUI_Overview.md)
2. [epsych_Runtime.md](epsych_Runtime.md)
3. [Event_Notifications.md](Event_Notifications.md)
4. [hw_Interface.md](hw_Interface.md)
5. [Class_Map.md](Class_Map.md)

### Changing protocol behavior

1. [ep_ExperimentDesign.md](ep_ExperimentDesign.md)
2. [Toolbox_Overview.md](Toolbox_Overview.md)
3. [Architecture_Overview.md](Architecture_Overview.md)

### Changing live parameter control

1. [Parameter_Control.md](Parameter_Control.md)
2. [Parameter_Update.md](Parameter_Update.md)
3. [hw_Parameter.md](hw_Parameter.md)
4. [epsych_Runtime.md](epsych_Runtime.md)

### Changing psychophysics or training logic

1. [psychophysics_Psych.md](psychophysics_Psych.md)
2. [psychophysics_Staircase.md](psychophysics_Staircase.md)
3. [StaircaseTraining.md](StaircaseTraining.md)
4. [eval_staircase_training_mode.md](eval_staircase_training_mode.md)

## High-value reference pages

- [Architecture_Overview.md](Architecture_Overview.md)
- [Class_Map.md](Class_Map.md)
- [epsych_Runtime.md](epsych_Runtime.md)
- [Event_Notifications.md](Event_Notifications.md)
- [hw_Interface.md](hw_Interface.md)
- [Reference-Index.md](Reference-Index.md)

## Debugging stance that works well in EPsych

- Separate GUI state issues from runtime state issues.
- Separate runtime state issues from hardware transport issues.
- Separate protocol compilation issues from live timer callback issues.
- Use the docs to narrow the layer before reading code; otherwise the repository feels broader than it really is.
