# Reference Index

This is the full topic index for the wiki. Use it when you already know the topic you care about, or when the sidebar and overview pages are not specific enough.

## Start here

- [Home](Home)
- [Getting Started](Getting-Started)
- [Installation Guide](Installation_Guide)
- [Toolbox Overview](Toolbox_Overview)
- [RunExpt GUI overview](RunExpt_GUI_Overview)

## Workflow overviews and maps

- [Architecture Overview](Architecture_Overview)
- [Class Map](Class_Map)
- [Developer Guide](Developer-Guide)
- [CommitHistoryOverview](CommitHistoryOverview)

## Protocols and session operation

- [ep_ExperimentDesign](ep_ExperimentDesign)
- [RunExpt GUI overview](RunExpt_GUI_Overview)
- [RunExpt UI layout](RunExpt_layout)
- [create_gui layout](create_gui_layout)
- [Appetitive Detection GUI B layout](cl_AppetitiveDetection_GUI_B_layout)

## Stimulus generation and calibration

- [Stimulus Generation](Stimulus_Generation)
- [Toolbox Overview](Toolbox_Overview)
- [ep_ExperimentDesign](ep_ExperimentDesign)

## Reusable GUI, runtime, and developer surfaces

- [Customized GUI Instructions](Customized_GUI_Instructions)
- [epsych.Runtime](epsych_Runtime)
- [Event Notifications](Event_Notifications)
- [gui.Parameter_Control](Parameter_Control)
- [gui.Parameter_Update](Parameter_Update)
- [gui.History](gui_History)

## Runtime, events, and GUI state

- [epsych.Runtime](epsych_Runtime)
- [Event Notifications](Event_Notifications)
- [EPsychInfo](EPsychInfo)
- [epsych.BitMask](epsych_BitMask)
- [gui.History](gui_History)

## Hardware and parameters

- [hw.Interface](hw_Interface)
- [hw.Interface tutorial](hw_Interface_Tutorial)
- [hw.Module](hw_Module)
- [hw.Parameter](hw_Parameter)
- [gui.Parameter_Control](Parameter_Control)
- [gui.Parameter_Update](Parameter_Update)

## Psychophysics and task logic

- [Psychophysics Base Analysis Class](psychophysics_Psych)
- [Adaptive Staircase Analysis](psychophysics_Staircase)
- [StaircaseTraining](StaircaseTraining)
- [eval_staircase_training_mode](eval_staircase_training_mode)
- [cl_TrialSelection_Appetitive_StimDetect](cl_TrialSelection_Appetitive_StimDetect)
- [cl_SaveDataFcn](cl_SaveDataFcn)

## Recording, peripherals, and device utilities

- [Recording and Peripherals](Recording_and_Peripherals)
- [PumpCom](peripherals_PumpCom)
- [NanoMotorControl](peripherals_NanoMotorControl)
- [vprintf](helpers_vprintf)

## Notable source-only entry points

- Legacy OpenEx/TDT electrophysiology GUI: [runtime/ephys/ep_EPhys.m](https://github.com/dstolz/epsych2/blob/master/runtime/ephys/ep_EPhys.m)
- Default runtime start callback: [runtime/timerfcns/ep_TimerFcn_Start.m](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Start.m)
- Default runtime loop callback: [runtime/timerfcns/ep_TimerFcn_RunTime.m](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_RunTime.m)
- Default runtime stop callback: [runtime/timerfcns/ep_TimerFcn_Stop.m](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Stop.m)
- Default save callback: [runtime/savefcns/ep_SaveDataFcn.m](https://github.com/dstolz/epsych2/blob/master/runtime/savefcns/ep_SaveDataFcn.m)
- Reusable GUI package root: [obj/+gui/](https://github.com/dstolz/epsych2/tree/master/obj/+gui)
- VLC single-camera example: [obj/exampleVlcWebcamRecorder.m](https://github.com/dstolz/epsych2/blob/master/obj/exampleVlcWebcamRecorder.m)
- VLC multi-camera example: [obj/exampleVlcMultiWebcamRecorder.m](https://github.com/dstolz/epsych2/blob/master/obj/exampleVlcMultiWebcamRecorder.m)

## Suggested entry points

| Need | Best first page |
| --- | --- |
| New user orientation | [Home](Home) |
| Fresh install | [Getting Started](Getting-Started) |
| First successful RunExpt session | [RunExpt GUI overview](RunExpt_GUI_Overview) |
| Stand-alone stimulus and calibration work | [Stimulus Generation](Stimulus_Generation) |
| Camera, VLC, or commutator setup | [Recording and Peripherals](Recording_and_Peripherals) |
| Runtime internals | [Developer Guide](Developer-Guide) |
| Full system map | [Architecture Overview](Architecture_Overview) |
