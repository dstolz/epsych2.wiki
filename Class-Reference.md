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

> 📦 **Logging is not listed here either.** The `granary` package — `Logger`,
> the sinks, the verbosity gate — lives in its own repository,
> [dstolz/granary](https://github.com/dstolz/granary), attached here as the
> `obj/granary` submodule and left out for the same reason:
> its classes are released on their own schedule. EPsych reaches them through
> `vprintf`, and the seam is described under *Reading the logs* in
> [[Troubleshooting]]. The one class on this side of it,
> `stimbridge.LogBridge`, is listed below.

<!-- BEGIN CLASS INDEX -->
### Experiment framework — `epsych`

| Class | What it is |
|---|---|
| [[epsych.BitMask\|epsych.BitMask-Class-Reference]] | Enumerated bit indices used for EPsych trial and response coding. |
| [[epsych.BlockSequence\|epsych.BlockSequence-Class-Reference]] | Pregenerated, block-randomized sequence of values, indexed by the caller. |
| [[epsych.DefaultSubject\|epsych.DefaultSubject-Class-Reference]] | Concrete subject implementation with a built-in uifigure data-entry dialog. |
| [[epsych.DefaultTrialSelector\|epsych.DefaultTrialSelector-Class-Reference]] | Default balancing trial selector. |
| [[epsych.EventHub\|epsych.EventHub-Class-Reference]] | Event broadcaster shared by the components of one session. |
| [[epsych.eventModeChange\|epsych.eventModeChange-Class-Reference]] | Event data for runtime mode transitions. |
| [[epsych.ParameterDefaults\|epsych.ParameterDefaults-Class-Reference]] | Per-subject parameter values, applied to the subject's protocol on Run. |
| [[epsych.Protocol\|epsych.Protocol-Class-Reference]] | Create and manage a protocol for hardware parameter definitions, parameter values, |
| [[epsych.ProtocolDesigner\|epsych.ProtocolDesigner-Class-Reference]] | Edit epsych.Protocol objects from a dedicated UI for interfaces, |
| [[epsych.ReviewSession\|epsych.ReviewSession-Class-Reference]] | Reopen a finished session in the paradigm's own behavior GUI. |
| [[epsych.RunExpt\|epsych.RunExpt-Class-Reference]] | Run and manage experiment sessions from the main RunExpt GUI. |
| [[epsych.Runtime\|epsych.Runtime-Class-Reference]] | Runtime state container for EPsych experiment execution. |
| [[epsych.SelfTest\|epsych.SelfTest-Class-Reference]] | Pre-flight diagnostics for an epsych.RunExpt session. |
| [[epsych.SessionFiles\|epsych.SessionFiles-Class-Reference]] | Find a subject's saved sessions on disk and describe each in one row. |
| [[epsych.SessionNotes\|epsych.SessionNotes-Class-Reference]] | The operator's typed notes for one session, and the one place they live. |
| [[epsych.SessionRecord\|epsych.SessionRecord-Class-Reference]] | What one subject's finished session was, as plain data, for whoever |
| [[epsych.SessionSnapshot\|epsych.SessionSnapshot-Class-Reference]] | The description of a session that a saved data file has to carry for the |
| [[epsych.Subject\|epsych.Subject-Class-Reference]] | Abstract base class for experiment subject definitions. |
| [[epsych.SubjectRegistry\|epsych.SubjectRegistry-Class-Reference]] | The seam between EPsych and a lab's subject registry -- the database |
| [[epsych.SubjectRoster\|epsych.SubjectRoster-Class-Reference]] | Persistent, shareable roster of subjects organized by project. |
| [[epsych.TickStats\|epsych.TickStats-Class-Reference]] | Timing of the trial loop, recorded only when a session asks for it. |
| [[epsych.TrialJournal\|epsych.TrialJournal-Class-Reference]] | Append-only, crash-safe on-disk journal for per-trial runtime data. |
| [[epsych.TrialsData\|epsych.TrialsData-Class-Reference]] | Event data wrapper for per-trial runtime updates. |
| [[epsych.TrialSelector\|epsych.TrialSelector-Class-Reference]] | Abstract base class for pluggable trial selection. |

### Hardware abstraction — `hw`

| Class | What it is |
|---|---|
| [[hw.Bpod\|hw.Bpod-Class-Reference]] | Hardware interface for a Bpod 0.5/0.6 behavioral state machine. |
| [[hw.DeviceState\|hw.DeviceState-Class-Reference]] | Enumerated device-state values used by hw.Interface implementations. |
| [[hw.Intan_RHX\|hw.Intan_RHX-Class-Reference]] | Hardware interface for Intan RHX software via TCP command interface. |
| [[hw.Interface\|hw.Interface-Class-Reference]] | Abstract base class for EPsych hardware interfaces. |
| [[hw.InterfaceSpec\|hw.InterfaceSpec-Class-Reference]] | Value object describing how a hw.Interface can be created in tools. |
| [[hw.InterfaceSpecOption\|hw.InterfaceSpecOption-Class-Reference]] | Value object describing a single creation option for a hw.InterfaceSpec. |
| [[hw.Module\|hw.Module-Class-Reference]] | Hardware module container for parameters and metadata. |
| [[hw.NE1000\|hw.NE1000-Class-Reference]] | Hardware interface for a New Era NE-1000 syringe pump over RS-232. |
| [[hw.Parameter\|hw.Parameter-Class-Reference]] | Represent a hardware or software parameter exposed to EPsych. |
| [[hw.ReadPlan\|hw.ReadPlan-Class-Reference]] | Read a fixed set of hw.Parameter values with one backend call per |
| [[hw.Replay\|hw.Replay-Class-Reference]] | Backend that answers parameter reads from a saved session record. |
| [[hw.Software\|hw.Software-Class-Reference]] | Software-backed hw.Interface implementation for local parameter storage. |
| [[hw.TDT_RPcox\|hw.TDT_RPcox-Class-Reference]] | Hardware interface for TDT RPvds devices via the TDTRP wrapper. |
| [[hw.TDT_Synapse\|hw.TDT_Synapse-Class-Reference]] | Hardware interface for TDT Synapse through the SynapseAPI HTTP client. |
| [[hw.Teensy\|hw.Teensy-Class-Reference]] | Hardware interface for a Teensy 4.x microcontroller running EPsychTeensy firmware. |
| [[hw.VlcRecorder\|hw.VlcRecorder-Class-Reference]] | hw.Interface implementation for webcam preview and recording using VLC. |

### stimgen seam — `stimbridge`

| Class | What it is |
|---|---|
| [[stimbridge.InterfaceAdapter\|stimbridge.InterfaceAdapter-Class-Reference]] | Concrete calibration adapter wrapping an hw.Interface instance. |
| [[stimbridge.LogBridge\|stimbridge.LogBridge-Class-Reference]] | Routes stimgen's log messages into the EPsych session log. |
| [[stimbridge.RuntimeHost\|stimbridge.RuntimeHost-Class-Reference]] | EPsych implementation of the stimgen.HardwareHost contract. |

### GUI components — `gui`

| Class | What it is |
|---|---|
| [[gui.AdaptiveTraining\|gui.AdaptiveTraining-Class-Reference]] | Configure adaptive training step rules (immediate commit). |
| [[gui.BasicGUI\|gui.BasicGUI-Class-Reference]] | Minimal protocol-driven GUI for development and prototyping. |
| [[gui.BehaviorBuilder\|gui.BehaviorBuilder-Class-Reference]] | Design-time builder for gui.BehaviorGUI subclasses. |
| [[gui.BehaviorGUI\|gui.BehaviorGUI-Class-Reference]] | Base class for a paradigm's own experiment GUI. |
| [[gui.components.BufferPlot\|gui.components.BufferPlot-Class-Reference]] | The contents of buffer parameters, redrawn once per completed trial. |
| [[gui.components.ComponentToolbar\|gui.components.ComponentToolbar-Class-Reference]] | Icon toolbar that opens a GUI's displays in their own windows. |
| [[gui.components.ElapsedTrialTimer\|gui.components.ElapsedTrialTimer-Class-Reference]] | Counter tracking elapsed time since the last completed trial, with optional GUI label. |
| [[gui.components.FilenameValidator\|gui.components.FilenameValidator-Class-Reference]] | Edit-field helper that validates and updates the runtime data filename. |
| [[gui.components.History\|gui.components.History-Class-Reference]] | Trial-by-trial history table for behavioral sessions. |
| [[gui.components.MicrophonePlot\|gui.components.MicrophonePlot-Class-Reference]] | Simple live plot of a microphone/level parameter. |
| [[gui.components.ModeIndicator\|gui.components.ModeIndicator-Class-Reference]] | Lamp-and-label component that reflects the current hw.DeviceState. |
| [[gui.components.NextTrial\|gui.components.NextTrial-Class-Reference]] | Generic "upcoming trial" display for custom behavior GUIs. |
| [[gui.components.Notes\|gui.components.Notes-Class-Reference]] | A line of notes, stamped with the trial it was typed on, saved with the data. |
| [[gui.components.OnlinePlot\|gui.components.OnlinePlot-Class-Reference]] | Real-time multi-trace plotting for behavioral hardware. |
| [[gui.components.ParameterScatter\|gui.components.ParameterScatter-Class-Reference]] | Generic trial-parameter scatter plot for custom behavior GUIs. |
| [[gui.components.Parameter_Control\|gui.components.Parameter_Control-Class-Reference]] | Bind a hw.Parameter to a small UI control. |
| [[gui.components.Parameter_Monitor\|gui.components.Parameter_Monitor-Class-Reference]] | Poll hw.Parameter objects and display their current values. |
| [[gui.components.Parameter_Update\|gui.components.Parameter_Update-Class-Reference]] | Update button controller for committing pending parameter edits. |
| [[gui.components.Performance\|gui.components.Performance-Class-Reference]] | Performance displays and updates a table summarizing behavioral performance metrics. |
| [[gui.components.PhaseSelector\|gui.components.PhaseSelector-Class-Reference]] | GUI component for selecting and saving experimental phases. |
| [[gui.components.PsychPlot\|gui.components.PsychPlot-Class-Reference]] | Psychometric summary of a psychophysics.Detection: one metric (d', |
| [[gui.components.RegenerateTrial\|gui.components.RegenerateTrial-Class-Reference]] | A button that re-arms the trial the rig is holding. |
| [[gui.components.ScreenCapture\|gui.components.ScreenCapture-Class-Reference]] | Camera button that puts a picture of the whole window on the clipboard. |
| [[gui.components.SessionClock\|gui.components.SessionClock-Class-Reference]] | Compact status widget showing up to four live-updating readouts: |
| [[gui.components.SessionGate\|gui.components.SessionGate-Class-Reference]] | Hold a session at a "Begin Experiment" button. |
| [[gui.components.SessionPerformance\|gui.components.SessionPerformance-Class-Reference]] | Generic session performance summary for custom behavior GUIs. |
| [[gui.components.SlidingWindowPerformancePlot\|gui.components.SlidingWindowPerformancePlot-Class-Reference]] | A detection metric over trials, one line |
| [[gui.components.StatusBar\|gui.components.StatusBar-Class-Reference]] | Footer status-label component for uifigure-based GUIs. |
| [[gui.components.SyringePump\|gui.components.SyringePump-Class-Reference]] | Operator panel for a New Era NE-1000 syringe pump (hw.NE1000). |
| [[gui.components.Triggers\|gui.components.Triggers-Class-Reference]] | Simple GUI helper that displays available TDT trigger tags and allows |
| [[gui.ComponentSpec\|gui.ComponentSpec-Class-Reference]] | Value object describing how a component is built into a |
| [[gui.ComponentSpecOption\|gui.ComponentSpecOption-Class-Reference]] | Value object describing a single option of a gui.ComponentSpec. |
| [[gui.GenericTimer\|gui.GenericTimer-Class-Reference]] | Small wrapper around MATLAB timers for GUI refresh loops. |
| [[gui.Helper\|gui.Helper-Class-Reference]] | Small static GUI utilities (highlighting, timed color changes, metrics). |
| [[gui.KeyBindings\|gui.KeyBindings-Class-Reference]] | Central keyboard-command processor for one figure. |
| [[gui.MetricsExplorer\|gui.MetricsExplorer-Class-Reference]] | Map one signal-detection metric over the whole hit-rate/false-alarm plane. |
| [[gui.ParameterDebugger\|gui.ParameterDebugger-Class-Reference]] | Read and write every parameter a protocol defines, from one window. |
| [[gui.ParameterDefaultsEditor\|gui.ParameterDefaultsEditor-Class-Reference]] | Edit the parameter values one subject runs with in one project. |
| [[gui.ParameterTracker\|gui.ParameterTracker-Class-Reference]] | Plot the value of one or more hw.Parameter objects against time, live. |
| [[gui.PopOut\|gui.PopOut-Class-Reference]] | Mixin giving a display component an independent pop-out window. |
| [[gui.ReviewTransport\|gui.ReviewTransport-Class-Reference]] | Trial scrubber for an epsych.ReviewSession. |
| [[gui.SelfTest\|gui.SelfTest-Class-Reference]] | Window for running epsych.SelfTest against a live RunExpt session. |
| [[gui.SessionBrowser\|gui.SessionBrowser-Class-Reference]] | One subject's saved sessions in a sortable table, and a button that |
| [[gui.SubjectManager\|gui.SubjectManager-Class-Reference]] | Browse subjects by project and put several of them into a session at once. |
| [[gui.VideoConverterSetup\|gui.VideoConverterSetup-Class-Reference]] | Simple GUI for util.VideoConverter: pick a root folder and a filename |
| [[gui.VlcRecorderSetup\|gui.VlcRecorderSetup-Class-Reference]] | Configure hw.VlcRecorder capture parameters (device, frame rate, |

### Psychophysics and analysis — `psychophysics`

| Class | What it is |
|---|---|
| [[psychophysics.BestPEST\|psychophysics.BestPEST-Class-Reference]] | Maximum likelihood threshold estimation using the Best PEST procedure. |
| [[psychophysics.Detection\|psychophysics.Detection-Class-Reference]] | Yes/no (Go/No-Go) detection analysis, by stimulus value. |
| [[psychophysics.Metrics\|psychophysics.Metrics-Class-Reference]] | Stateless signal-detection arithmetic, shared by every analysis class. |
| [[psychophysics.MLP\|psychophysics.MLP-Class-Reference]] | Three-parameter Bayesian maximum-likelihood procedure for estimating |
| [[psychophysics.NAFC\|psychophysics.NAFC-Class-Reference]] | N-alternative forced choice analysis with customizable plotting. |
| [[psychophysics.Psych\|psychophysics.Psych-Class-Reference]] | Abstract base class for psychophysics analyses in online and offline modes. |
| [[psychophysics.SessionMetrics\|psychophysics.SessionMetrics-Class-Reference]] | Session-level behavioral summary over a configurable window of trials. |
| [[psychophysics.Staircase\|psychophysics.Staircase-Class-Reference]] | Track adaptive reversals and compute staircase thresholds. |
| [[psychophysics.TrialWindow\|psychophysics.TrialWindow-Class-Reference]] | Immutable description of which trials an analysis should use. |

### Teensy trial programs — `teensy`

| Class | What it is |
|---|---|
| [[teensy.Action\|teensy.Action-Class-Reference]] | One thing the board does on entering, leaving or transitioning out of a state. |
| [[teensy.BoardProfile\|teensy.BoardProfile-Class-Reference]] | Pin capability table for a Teensy board. |
| [[teensy.Channel\|teensy.Channel-Class-Reference]] | Logical binding between a name used in a trial program and a board pin. |
| [[teensy.Compiler\|teensy.Compiler-Class-Reference]] | Turn a teensy.Program into the wire program the firmware executes. |
| [[teensy.Condition\|teensy.Condition-Class-Reference]] | One node of the boolean expression that guards a transition. |
| [[teensy.Program\|teensy.Program-Class-Reference]] | A trial contingency expressed as an explicit state machine. |
| [[teensy.Simulator\|teensy.Simulator-Class-Reference]] | Execute a teensy.Program in MATLAB, with no board attached. |
| [[teensy.State\|teensy.State-Class-Reference]] | One node of a trial contingency: what happens, and what leads away from it. |
| [[teensy.Templates\|teensy.Templates-Class-Reference]] | Ready-made operant paradigms for the Teensy Trial Designer. |
| [[teensy.Transition\|teensy.Transition-Class-Reference]] | One guarded edge out of a state. |
| [[teensy.TrialDesigner\|teensy.TrialDesigner-Class-Reference]] | Design, simulate and upload Teensy trial contingencies. |
| [[teensy.Variable\|teensy.Variable-Class-Reference]] | Named, per-trial-settable quantity that becomes an hw.Parameter. |

### Peripherals and media — `peripherals, util`

| Class | What it is |
|---|---|
| [[peripherals.PumpCom\|peripherals.PumpCom-Class-Reference]] | Serial interface for a syringe pump used during reward delivery. |
| [[util.ProgressEventData\|util.ProgressEventData-Class-Reference]] | Event data for util.VideoConverter's Progress event (and the |
| [[util.VideoConverter\|util.VideoConverter-Class-Reference]] | Batch video format conversion using ffmpeg as tracked child processes. |

### Paradigms and runtime shells — `paradigms/, runtime/`

| Class | What it is |
|---|---|
| [[cl_AppetitiveDetection_BehaviorGUI\|cl_AppetitiveDetection_BehaviorGUI-Class-Reference]] | Appetitive detection task control GUI. |
| [[cl_AppetitiveStimDetect\|cl_AppetitiveStimDetect-Class-Reference]] | Trial selector for the appetitive stimulus-detection task. |
| [[ep_GenericGUI\|ep_GenericGUI-Class-Reference]] | Generic Behavior Behavior GUI for EPsych experiments. |

### Toolbox level — `top level`

| Class | What it is |
|---|---|
| [[EPsychInfo\|EPsychInfo-Class-Reference]] | EPsych repository and release metadata helper. |
| [[labdb.Registry\|labdb.Registry-Class-Reference]] | The Caras lab's CarasLabDB as EPsych's subject registry |
| [[labdb.SessionBundle\|labdb.SessionBundle-Class-Reference]] | The lab database's records of what EPsych did, built from EPsych's own |
| [[PRGMSTATE\|PRGMSTATE-Class-Reference]] | Program state enumeration for epsych.RunExpt |
<!-- END CLASS INDEX -->

## See also

- [[Class-Map]] — inheritance and runtime relationships of the major classes
- [[Developer-Orientation]] — repository map and architecture
- [[Programmers-Toolkit]] — what already exists, indexed by what you are trying to do
- [[Contributing-and-Conventions]] — the conventions these classes are written to
