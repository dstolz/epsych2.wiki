# 📘 Class Reference

Every class in the toolbox, grouped by topic and alphabetical within a group. A
linked class has a **class-reference page**: a class diagram, its members, its
contract, and the defaults that are decisions rather than accidents. A class not
yet written up links to its source instead.

> 🗺️ **[[Class-Map]] and this page are a pair.** The map is the *shape* of the
> toolbox — what inherits from what, and what talks to what during a running
> session, in two pictures. This is the *directory* — every class by name, and
> behind each one its own page. Reach for the map when you do not know where a
> class sits; reach for the directory when you know which class you need and
> want its members.

Three layers, in order of authority — read down when you need more, not up:

| Layer | Answers |
|---|---|
| [documentation/](https://github.com/dstolz/epsych2/tree/master/documentation) in the code repo | Why it works this way, at length. **Authoritative** |
| This index and the class pages under it | What the members are, how they relate, what the defaults mean |
| The guide pages ([[Hardware-Abstraction-Layer]], [[Runtime-and-Events]], …) | How to get a job done |

For the packages themselves and where to look when changing things, see
[[Developer-Orientation]].

> 📦 **Stimulus generation is not listed here.** `stimgen` is a
> [separately released submodule](https://github.com/dstolz/stimgen) pinned to an
> exact commit; its class inventory belongs to its own repository and its own
> documentation, and copying it here would go stale at the next pointer bump. Start
> at [[Stimgen-Integration]] for the seam, or
> [stimgen_StimTypes.md](https://github.com/dstolz/stimgen/blob/main/documentation/stimgen_StimTypes.md)
> for the stimulus classes.

<!-- BEGIN CLASS INDEX -->
### Experiment framework — `epsych`

| Class | What it is |
|---|---|
| `epsych.BitMask` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40BitMask/BitMask.m) | Enumerated bit indices used for EPsych trial and response coding. |
| `epsych.BlockSequence` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40BlockSequence/BlockSequence.m) | Pregenerated, block-randomized sequence of values, indexed by the caller. |
| `epsych.DefaultSubject` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40DefaultSubject/DefaultSubject.m) | Concrete subject implementation with a built-in uifigure data-entry dialog. |
| `epsych.DefaultTrialSelector` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40DefaultTrialSelector/DefaultTrialSelector.m) | Default balancing trial selector. |
| `epsych.EventHub` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40EventHub/EventHub.m) | Event broadcaster shared by the components of one session. |
| `epsych.eventModeChange` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/eventModeChange.m) | Event data for runtime mode transitions. |
| `epsych.Protocol` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Protocol/Protocol.m) | Create and manage a protocol for hardware parameter definitions, parameter values, |
| `epsych.ProtocolDesigner` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ProtocolDesigner/ProtocolDesigner.m) | Edit epsych.Protocol objects from a dedicated UI for interfaces, |
| `epsych.ReviewSession` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ReviewSession/ReviewSession.m) | Reopen a finished session in the paradigm's own behavior GUI. |
| `epsych.RunExpt` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40RunExpt/RunExpt.m) | Run and manage experiment sessions from the main RunExpt GUI. |
| `epsych.Runtime` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Runtime/Runtime.m) | Runtime state container for EPsych experiment execution. |
| `epsych.SelfTest` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SelfTest/SelfTest.m) | Pre-flight diagnostics for an epsych.RunExpt session. |
| `epsych.SessionSnapshot` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SessionSnapshot/SessionSnapshot.m) | The description of a session that a saved data file has to carry for the |
| `epsych.Subject` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Subject/Subject.m) | Abstract base class for experiment subject definitions. |
| `epsych.SubjectRoster` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SubjectRoster/SubjectRoster.m) | Persistent, shareable roster of subjects organized by project. |
| `epsych.TrialJournal` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40TrialJournal/TrialJournal.m) | Append-only, crash-safe on-disk journal for per-trial runtime data. |
| `epsych.TrialsData` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/TrialsData.m) | Event data wrapper for per-trial runtime updates. |
| `epsych.TrialSelector` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40TrialSelector/TrialSelector.m) | Abstract base class for pluggable trial selection. |

### Hardware abstraction — `hw`

| Class | What it is |
|---|---|
| `hw.Bpod` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Bpod/Bpod.m) | Hardware interface for a Bpod 0.5/0.6 behavioral state machine. |
| `hw.DeviceState` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/DeviceState.m) | Enumerated device-state values used by hw.Interface implementations. |
| `hw.Intan_RHX` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Intan_RHX/Intan_RHX.m) | Hardware interface for Intan RHX software via TCP command interface. |
| [[hw.Interface\|hw.Interface-Class-Reference]] | Abstract base class for EPsych hardware interfaces. |
| `hw.InterfaceSpec` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/InterfaceSpec.m) | Value object describing how a hw.Interface can be created in tools. |
| `hw.InterfaceSpecOption` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/InterfaceSpecOption.m) | Value object describing a single creation option for a hw.InterfaceSpec. |
| `hw.Module` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Module/Module.m) | Hardware module container for parameters and metadata. |
| `hw.NE1000` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40NE1000/NE1000.m) | Hardware interface for a New Era NE-1000 Multi-Phaser programmable |
| `hw.Parameter` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Parameter/Parameter.m) | Represent a hardware or software parameter exposed to EPsych. |
| `hw.Replay` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Replay/Replay.m) | Backend that answers parameter reads from a saved session record. |
| `hw.Software` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Software/Software.m) | Software-backed hw.Interface implementation for local parameter storage. |
| `hw.TDT_RPcox` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40TDT_RPcox/TDT_RPcox.m) | Hardware interface for TDT RPvds devices via the TDTRP wrapper. |
| `hw.TDT_Synapse` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40TDT_Synapse/TDT_Synapse.m) | Hardware interface for TDT Synapse via the Synapse API wrapper. |
| `hw.Teensy` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Teensy/Teensy.m) | Hardware interface for a Teensy 4.x microcontroller running EPsychTeensy firmware. |
| `hw.VlcRecorder` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40VlcRecorder/VlcRecorder.m) | hw.Interface implementation for webcam preview and recording using VLC. |

### stimgen seam — `stimbridge`

| Class | What it is |
|---|---|
| `stimbridge.InterfaceAdapter` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/InterfaceAdapter.m) | Concrete calibration adapter wrapping an hw.Interface instance. |
| `stimbridge.LogBridge` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/LogBridge.m) | Routes stimgen's log messages into the EPsych session log. |
| `stimbridge.RuntimeHost` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/RuntimeHost.m) | EPsych implementation of the stimgen.HardwareHost contract. |

### GUI components — `gui`

| Class | What it is |
|---|---|
| `gui.BasicGUI` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BasicGUI/BasicGUI.m) | Minimal protocol-driven GUI for development and prototyping. |
| `gui.BehaviorBuilder` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorBuilder/BehaviorBuilder.m) | Design-time builder for gui.BehaviorGUI subclasses. |
| `gui.BehaviorGUI` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorGUI/BehaviorGUI.m) | Base class for a paradigm's own experiment GUI. |
| `gui.ComponentToolbar` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ComponentToolbar/ComponentToolbar.m) | Icon toolbar that opens a GUI's displays in their own windows. |
| `gui.ElapsedTrialTimer` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ElapsedTrialTimer/ElapsedTrialTimer.m) | Counter tracking elapsed time since the last completed trial, with optional GUI label. |
| `gui.FilenameValidator` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40FilenameValidator/FilenameValidator.m) | Edit-field helper that validates and updates the runtime data filename. |
| `gui.GenericTimer` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/GenericTimer.m) | Small wrapper around MATLAB timers for GUI refresh loops. |
| `gui.Helper` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40Helper/Helper.m) | Small static GUI utilities (highlighting, timed color changes, metrics). |
| `gui.History` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40History/History.m) | Trial-by-trial history table for behavioral sessions. |
| `gui.MicrophonePlot` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/MicrophonePlot.m) | Simple live plot of a microphone/level parameter. |
| `gui.ModeIndicator` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ModeIndicator/ModeIndicator.m) | Lamp-and-label component that reflects the current hw.DeviceState. |
| `gui.NextTrial` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40NextTrial/NextTrial.m) | Generic "upcoming trial" display for custom behavior GUIs. |
| `gui.OnlinePlot` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40OnlinePlot/OnlinePlot.m) | Real-time multi-trace plotting for behavioral hardware. |
| `gui.ParameterDebugger` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ParameterDebugger/ParameterDebugger.m) | Read and write every parameter a protocol defines, from one window. |
| `gui.ParameterScatter` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ParameterScatter/ParameterScatter.m) | Generic trial-parameter scatter plot for custom behavior GUIs. |
| `gui.ParameterTracker` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ParameterTracker/ParameterTracker.m) | Plot the value of one or more hw.Parameter objects against time, live. |
| `gui.Parameter_Control` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/Parameter_Control.m) | Bind a hw.Parameter to a small UI control. |
| `gui.Parameter_Monitor` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40Parameter_Monitor/Parameter_Monitor.m) | Poll hw.Parameter objects and display their current values. |
| `gui.Parameter_Update` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/Parameter_Update.m) | Update button controller for committing pending parameter edits. |
| `gui.Performance` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40Performance/Performance.m) | Performance displays and updates a table summarizing behavioral performance metrics. |
| `gui.PhaseSelector` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40PhaseSelector/PhaseSelector.m) | GUI component for selecting and saving experimental phases. |
| `gui.PopOut` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40PopOut/PopOut.m) | Mixin giving a display component an independent pop-out window. |
| `gui.PsychPlot` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40PsychPlot/PsychPlot.m) | Online psychometric summary plot (d', A', hit rate, FA rate, bias). |
| `gui.ReviewTransport` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ReviewTransport/ReviewTransport.m) | Trial scrubber for an epsych.ReviewSession. |
| `gui.ScreenCapture` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ScreenCapture/ScreenCapture.m) | Camera button that puts a picture of the whole window on the clipboard. |
| `gui.SelfTest` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SelfTest/SelfTest.m) | Window for running epsych.SelfTest against a live RunExpt session. |
| `gui.SessionClock` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SessionClock/SessionClock.m) | Compact status widget showing up to four live-updating readouts: |
| `gui.SessionPerformance` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SessionPerformance/SessionPerformance.m) | Generic session performance summary for custom behavior GUIs. |
| `gui.SlidingWindowPerformancePlot` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SlidingWindowPerformancePlot/SlidingWindowPerformancePlot.m) | Live-updating performance plot for psychophysics data |
| `gui.StaircaseTraining` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40StaircaseTraining/StaircaseTraining.m) | Configure staircase training parameters (immediate commit). |
| `gui.StatusBar` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40StatusBar/StatusBar.m) | Footer status-label component for uifigure-based GUIs. |
| `gui.SubjectManager` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SubjectManager/SubjectManager.m) | Browse subjects by project and put several of them into a session at once. |
| `gui.SyringePump` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SyringePump/SyringePump.m) | Operator panel for a New Era NE-1000 syringe pump (hw.NE1000). |
| `gui.Triggers` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40Triggers/Triggers.m) | Simple GUI helper that displays available TDT trigger tags and allows |
| `gui.VideoConverterSetup` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40VideoConverterSetup/VideoConverterSetup.m) | Simple GUI for util.VideoConverter: pick a root folder and a filename |
| `gui.VlcRecorderSetup` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40VlcRecorderSetup/VlcRecorderSetup.m) | Configure hw.VlcRecorder capture parameters (device, frame rate, |

### Psychophysics and analysis — `psychophysics`

| Class | What it is |
|---|---|
| `psychophysics.BestPEST` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40BestPEST/BestPEST.m) | Maximum likelihood threshold estimation using the Best PEST procedure. |
| `psychophysics.Detection` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Detection/Detection.m) | Class for analyzing psychophysical detection task data |
| `psychophysics.Metrics` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/Metrics.m) | Stateless signal-detection arithmetic, shared by every analysis class. |
| `psychophysics.MLP` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40MLP/MLP.m) | Three-parameter Bayesian maximum-likelihood procedure for estimating |
| `psychophysics.NAFC` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40NAFC/NAFC.m) | N-alternative forced choice analysis with customizable plotting. |
| `psychophysics.Psych` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/Psych.m) | Abstract base class for psychophysics analyses in online and offline modes. |
| `psychophysics.SessionMetrics` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40SessionMetrics/SessionMetrics.m) | Session-level behavioral summary over a configurable window of trials. |
| `psychophysics.Staircase` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/%40Staircase/Staircase.m) | Track adaptive reversals and compute staircase thresholds. |
| `psychophysics.TrialWindow` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/TrialWindow.m) | Immutable description of which trials an analysis should use. |

### Teensy trial programs — `teensy`

| Class | What it is |
|---|---|
| `teensy.Action` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Action.m) | One thing the board does on entering, leaving or transitioning out of a state. |
| `teensy.BoardProfile` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/BoardProfile.m) | Pin capability table for a Teensy board. |
| `teensy.Channel` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Channel.m) | Logical binding between a name used in a trial program and a board pin. |
| `teensy.Compiler` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Compiler/Compiler.m) | Turn a teensy.Program into the wire program the firmware executes. |
| `teensy.Condition` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Condition.m) | One node of the boolean expression that guards a transition. |
| `teensy.Program` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Program/Program.m) | A trial contingency expressed as an explicit state machine. |
| `teensy.Simulator` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Simulator/Simulator.m) | Execute a teensy.Program in MATLAB, with no board attached. |
| `teensy.State` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/State.m) | One node of a trial contingency: what happens, and what leads away from it. |
| `teensy.Templates` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Templates.m) | Ready-made operant paradigms for the Teensy Trial Designer. |
| `teensy.Transition` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Transition.m) | One guarded edge out of a state. |
| `teensy.TrialDesigner` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40TrialDesigner/TrialDesigner.m) | Design, simulate and upload Teensy trial contingencies. |
| `teensy.Variable` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Variable.m) | Named, per-trial-settable quantity that becomes an hw.Parameter. |

### Logging — `eplog`

| Class | What it is |
|---|---|
| `eplog.Level` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/Level.m) | Named verbosity levels for the EPsych logger. |
| `eplog.Logger` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%40Logger/Logger.m) | Session-wide log dispatcher. |
| `eplog.sink.Console` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/Console.m) | Writes log records to the MATLAB command window. |
| `eplog.sink.FileSink` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/FileSink.m) | Shared lifecycle for sinks that write a daily file. |
| `eplog.sink.JsonLines` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/JsonLines.m) | Structured daily log, one JSON object per line. |
| `eplog.sink.Sink` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/Sink.m) | Destination for log records. |
| `eplog.sink.TextFile` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/TextFile.m) | Daily human-readable log file. |

### Peripherals and media — `peripherals, util`

| Class | What it is |
|---|---|
| `peripherals.NanoMotorControl` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40NanoMotorControl/NanoMotorControl.m) | Serial interface for the Arduino Nano DM320T stepper controller sketch. |
| `peripherals.NanoMotorControlGUI` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40NanoMotorControlGUI/NanoMotorControlGUI.m) | NANAMOTORCONTROLGUI GUI front-end for NanoMotorControl. |
| `peripherals.PumpCom` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Bperipherals/%40PumpCom/PumpCom.m) | Serial interface for a syringe pump used during reward delivery. |
| `util.ProgressEventData` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Butil/ProgressEventData.m) | Event data for util.VideoConverter's Progress event (and the |
| `util.VideoConverter` — [source](https://github.com/dstolz/epsych2/blob/master/obj/%2Butil/%40VideoConverter/VideoConverter.m) | Batch video format conversion using ffmpeg as tracked child processes. |

### Paradigms and runtime shells — `paradigms/, runtime/`

| Class | What it is |
|---|---|
| `cl_AppetitiveDetection_BehaviorGUI` — [source](https://github.com/dstolz/epsych2/blob/master/paradigms/BehaviorGUIs/%40cl_AppetitiveDetection_BehaviorGUI/cl_AppetitiveDetection_BehaviorGUI.m) | Appetitive detection task control GUI. |
| `cl_AppetitiveStimDetect` — [source](https://github.com/dstolz/epsych2/blob/master/paradigms/TrialSelectors/%40cl_AppetitiveStimDetect/cl_AppetitiveStimDetect.m) | Trial selector for the appetitive stimulus-detection task. |
| `ep_GenericGUI` — [source](https://github.com/dstolz/epsych2/blob/master/runtime/guis/%40ep_GenericGUI/ep_GenericGUI.m) | Generic Behavior Behavior GUI for EPsych experiments. |

### Toolbox level — `top level`

| Class | What it is |
|---|---|
| `EPsychInfo` — [source](https://github.com/dstolz/epsych2/blob/master/helpers/%40EPsychInfo/EPsychInfo.m) | EPsych repository and release metadata helper. |
| `PRGMSTATE` — [source](https://github.com/dstolz/epsych2/blob/master/obj/PRGMSTATE.m) | Program state enumeration for epsych.RunExpt |
<!-- END CLASS INDEX -->

## See also

- [[Class-Map]] — inheritance and runtime relationships of the major classes
- [[Developer-Orientation]] — repository map and architecture
- [[Programmers-Toolkit]] — what already exists, indexed by what you are trying to do
- [[Contributing-and-Conventions]] — the conventions these classes are written to
