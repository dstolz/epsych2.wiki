# GUI Framework Internals

How the `obj/+gui/` component layer works under the hood: the `gui.BehaviorGUI` base class lifecycle, parameter-widget binding to `hw.Parameter`, and the full component inventory. This page is for backend programmers extending the framework; the step-by-step how-to for writing a paradigm GUI is [[Building-a-Behavior-GUI]], and the illustrated per-component catalogue is [[Behavior GUI Components|Behavior-GUI-Components]].

## Table of contents

- [gui.BehaviorGUI: the abstract base for behavior GUIs](#guibehaviorgui-the-abstract-base-for-behavior-guis)
  - [The BehaviorGUI contract](#the-behaviorgui-contract)
  - [Constructor sequence](#constructor-sequence)
  - [Keyboard: one processor per figure](#keyboard-one-processor-per-figure)
  - [Hooks and event dispatch](#hooks-and-event-dispatch)
  - [Component registry and teardown](#component-registry-and-teardown)
  - [Statics](#statics)
- [Reference subclass and siblings](#reference-subclass-and-siblings)
- [How parameter widgets bind to hw.Parameter](#how-parameter-widgets-bind-to-hwparameter)
- [Component inventory (obj/+gui/)](#component-inventory-objgui)

## gui.BehaviorGUI: the abstract base for behavior GUIs

[`obj/+gui/@BehaviorGUI/BehaviorGUI.m`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorGUI/BehaviorGUI.m) owns everything a paradigm GUI needs except its layout: single-instance enforcement, figure creation with position persistence, runtime event listeners, a teardown-guaranteed component registry, and automatic `gui.components.Parameter_Update` wiring. A subclass implements exactly one required method — `build(fig)` — and optionally overrides protected hooks.

### The BehaviorGUI contract

`epsych.RunExpt` launches the configured behavior GUI as `feval(FUNCS.BehaviorGUI, RUNTIME)`: one input, no outputs, opens a window. A `BehaviorGUI` subclass satisfies this as long as its constructor accepts the runtime and forwards it:

```matlab
function obj = MyTaskGUI(RUNTIME)
    obj@gui.BehaviorGUI(RUNTIME, Name='My Task');
    if nargout == 0, clear obj; end
end
```

The GUI is created *after* the runtime timer starts, so parameters already carry live values — but it must also open cleanly against a runtime with **no** interfaces, because the pre-flight self-test launches it that way. The base guarantees this: `addControl`/`addButton` silently skip parameter names that do not resolve.

> ⚠️ **Your GUI must open against a runtime with no interfaces at all.** The self-test launches it that way. The helpers cover you by skipping unresolved names, but any code touching `obj.P.Something` directly — typically in `createPsych` — needs an `isfield` guard.

### Constructor sequence

`obj@gui.BehaviorGUI(RUNTIME, ...)` accepts `Name`, `DefaultPosition`, `PreferenceTag` (defaults to the class name; keys the figure `Tag`, single-instance lookup, and `getpref`/`setpref` position group), and `Visible` (set `false` for headless tests). The sequence is:

1. **Single-instance replacement** — an existing window with the same `PreferenceTag` has its position saved, then is fully torn down (`closeExistingInstance_`).
2. **Parameter cache** — `obj.P = RUNTIME.all_parameters(asStruct=true, includeTriggers=true)`, a struct of `hw.Parameter` handles keyed by valid name. All name-based helpers resolve against it.
3. **`createPsych(RUNTIME)`** hook — may return a psychophysics object (stored as `obj.Psych`) or `[]`. Errors are logged, never fatal.
4. **Figure creation** — a `uifigure` at the saved position, and maximized when it was closed maximized (or at `DefaultPosition`).
5. **Key processor** — `obj.Keys = gui.KeyBindings(fig)`, before `build` so the subclass can bind, with `Ctrl+Shift+?` and `F1` already bound to the shortcut list.
6. **`build(fig)`** — the subclass lays out components.
7. **Key re-claim** — `obj.Keys.claimFigure()` takes the figure's key callbacks back and chains anything `build` installed over them, so a subclass that assigned `WindowKeyPressFcn` directly still works and so do the bindings.
8. **Update-button wiring** — `wireUpdateButtons_` fills each registered `gui.components.Parameter_Update`'s `watchedHandles` with every registered non-trigger, non-autoCommit control, regardless of creation order.
9. **Listener attachment** — `NewTrial`, `NewData`, and `ModeChange` listeners. When `Psych` is non-empty, **NewData is listened on `Psych.Events`** rather than `RUNTIME.EVENTS`, so the psych object has already processed the trial before `onNewData` runs (see [[Runtime-and-Events]]).

> 🔑 **When `createPsych` returns an object, `NewData` is listened on `Psych.Events`, not `RUNTIME.EVENTS`.** That one substitution is why `onNewData` can assume the analysis has already processed the trial. Return `[]` and the hook fires straight off the runtime instead. (`Psych.Helper` is a deprecated alias of `Events`.)

The constructor also asks the subclass once whether the session's displays should draw **after** the next trial is dispatched — `deferDisplayWork()`, below — and sets `RUNTIME.EVENTS.DeferralEnabled` accordingly, never in a review.

### Keyboard: one processor per figure

A figure has exactly **one** `WindowKeyPressFcn` slot. Three parties used to claim it by assignment — `gui.components.Parameter_Update` outright, `gui.components.RegenerateTrial` by chaining and re-installing on every `ModeChange`, and the subclass itself — and the last write won, silently. `gui.KeyBindings` owns both key slots for the figure and hands out bindings instead.

It **owns the slot rather than using `addlistener`**. Figure key events can be taken with a listener, and listeners compose — but that is the anarchy being removed: the `Fcn` slots would stay a live clobber surface with no defined order among listeners. Owning the slot is also what lets the class *notice* a foreign claim and chain it for keys it does not answer, calling it with the figure as `src` exactly as MATLAB would.

`gui.KeyBindings.getOrCreate(fig)` returns the figure's instance, creating one if there is none. A component built without a `KeySource` joins that dispatcher instead of installing hooks of its own — the rule that matters, because two components that each claimed *and chained* the slot could end up chained to each other and recurse to the recursion limit on every unbound keystroke.

- A chord is the **whole** modifier set, normalized to one spelling; `ctrl+shift+r` and `ctrl+r` are different commands.
- A **duplicate chord errors.** Bindings are code, so a collision is a paradigm bug rather than a preference clash.
- A bare modifier press is **state**, never looked up as a chord — it updates `CurrentModifiers` and fires `ModifiersChanged`, which is how `gui.components.Parameter_Update` and `gui.components.RegenerateTrial` see a held Ctrl+Alt+Shift without touching the figure. It is still chained to a displaced foreign handler, which may be tracking held modifiers from exactly those events.
- Dispatch is **suppressed in a review** unless a binding sets `EnableInReview` — defence in depth over each component's own gate.
- `Owner=` scopes a binding to a component, so it stops being answered once that component is deleted.
- `obj.Keys` is deleted *after* the registered components, so a component's teardown can still unbind.

Nothing here is persisted and there is no rebinding UI: `showHelp` (`Ctrl+Shift+?`, `F1`) is the only place the bound set is visible. Standing proof is [tmp/smoke_test_keybindings.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_keybindings.m), whose group 11 is the regression itself — a key bound before `addUpdateButton` still firing after it.

### Hooks and event dispatch

| Hook (protected) | When |
|---|---|
| `build(obj, fig)` | **Required, abstract.** Once, after the figure exists |
| `createPsych(obj, RUNTIME)` | Before the figure; return a psychophysics object or `[]` |
| `onNewTrial` / `onNewData` / `onModeChange` | Per event; `event.NewMode` on ModeChange is an `hw.DeviceState` |
| `onFirstTrial(obj, src, event)` | Exactly once at the first `NewTrial`, after deferred closures run |
| `tf = deferDisplayWork(obj)` | Once, in the constructor. Return `true` to have the stock displays draw after the next `NewTrial` pulse instead of before it (default `false`) |

`deferDisplayWork` takes tens of milliseconds of drawing out of the dead time the subject waits through on every trial — `cl_AppetitiveDetection_BehaviorGUI` opts in. Nothing the next trial depends on moves: analysis still recomputes inside `NewData`, and `onNewData` and `gui.AdaptiveTraining`'s step still run there. It is off by default for the one thing that does change: code in `onNewData` that **reads a display** — a table's `Data`, a line's `YData` — sees the previous trial's drawing. Read the analysis object instead. The rig preference `EPsych/DeferDisplays` turns it on for every session whatever the GUI. A component of your own takes part by drawing through `epsych.EventHub.deferFor` ([[Runtime-and-Events]]).

```matlab
methods (Access = protected)
    function tf = deferDisplayWork(~)
        tf = true;
    end
end
```

Events route through private dispatchers (`dispatchNewTrial_`, `dispatchNewData_`, `dispatchModeChange_`) that catch and log hook errors with `vprintf(0,1,ME)` — a display bug never kills the event chain. The ModeChange dispatcher also stops registered `Parameter_Monitor` polling on `hw.DeviceState.Stop` before calling the hook. `defer(fcn)` queues a closure until the first `NewTrial` (when trial data and late-bound parameters exist); it runs immediately if the first trial already happened.

### Component registry and teardown

`add` registers every component it builds, as do `addControl`, `addButton` and `addUpdateButton`; `register(comp)` adds anything built with a native constructor (`gui.components.ParameterScatter`, `gui.components.History`, `gui.components.PhaseSelector`, a secondary figure, ...). The destructor then: disables and deletes the three event listeners → deletes every registered component **in reverse order** → deletes the key processor → deletes the psych object → deletes the figure. This matters because deleting a figure alone only removes graphics — component handle objects (and their timers and listeners) would leak otherwise. A subclass normally needs no destructor; if it owns unregistered resources, it adds one and ends with `delete@gui.BehaviorGUI(obj)`. The figure close button routes through `closeGUI`, which saves the window position and its maximized state, then deletes the object.

> ⚠️ **Deleting the figure is not teardown.** The destructor deletes the listeners, then every registered component **in reverse order**, then the psych object, then the figure — because a figure delete removes graphics only, leaving component timers and listeners alive. Anything not built by `add` must be handed to `register`, and a subclass that adds its own destructor must end with `delete@gui.BehaviorGUI(obj)`.

### Statics

- `classifyParameters(params)` — splits an `hw.Parameter` array into trigger-style, writable, and read-only visible groups (`isTrigger` or a `~`/`!` name prefix marks a trigger). This is how `ep_GenericGUI` auto-builds itself.
- `getSavedFigurePosition(prefTag, default)` / `saveFigurePosition(prefTag, pos)` — position-preference helpers keyed by `PreferenceTag`.
- `saveFigureLayout(prefTag, fig)` / `getSavedFigureWindowState(prefTag)` — the maximize-aware layer over those. `saveFigureLayout` records whether the window was maximized and, **only when it is normal**, its position: a maximized figure's `Position` reports the screen-filling bounds, so writing it would destroy the size the window should return to when un-maximized. Fullscreen is remembered as maximized and minimized as normal. Any window class can use them for the same behavior.

Full reference: [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md); concepts in [Customized_GUI_Instructions.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/Customized_GUI_Instructions.md); runnable template in [examples/customgui/](https://github.com/dstolz/epsych2/tree/master/examples/customgui).

## Reference subclass and siblings

- [`ep_GenericGUI`](https://github.com/dstolz/epsych2/blob/master/runtime/guis/%40ep_GenericGUI/ep_GenericGUI.m) (`runtime/guis/`) — the default behavior GUI, a ~95-line `BehaviorGUI` subclass whose `build` auto-discovers all visible parameters via `classifyParameters` and produces a button panel (triggers/toggles), a scrollable control panel (writable), a polling monitor table (read-only), and an event log. Its own position-pref statics are thin shims onto the `BehaviorGUI` statics.
- [`gui.BasicGUI`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BasicGUI/BasicGUI.m) — a separate, *protocol-driven* prototyping GUI (not a `BehaviorGUI` subclass): one tab per `hw.Interface`, one panel per `hw.Module`, a `Parameter_Control` per visible writable parameter, a monitor table, and an update button when a `RUNTIME` is supplied. Useful for exercising a protocol before writing a real GUI.
- [`gui.BehaviorBuilder`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorBuilder/BehaviorBuilder.m) — a design-time *generator* of subclasses rather than a subclass itself. It emits only the documented DSL — `obj.add('gui.components.X', ...)` and the `addControl`/`addButton` sugar — plus guarded `register` calls, and never lifecycle code, which is what makes its output subject to everything on this page. Its spec model and code generator are headless statics; see [[Behavior GUI Builder|Behavior-GUI-Builder]].

![DetectionBehaviorGUI, a BehaviorGUI subclass in use](images/DetectionBehaviorGUI.png)

*What the sequence above produces. `createPsych` returned a `psychophysics.Detection`, so the d′ axes and the per-level table are driven by `Psych.Events` rather than `RUNTIME.EVENTS`; the "Nothing to Update" button is a `Parameter_Update` whose `watchedHandles` were filled by `wireUpdateButtons_` after `build` returned. Source: [examples/detection_task/DetectionBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/DetectionBehaviorGUI.m).*

## How parameter widgets bind to hw.Parameter

Three loose classes in `obj/+gui/` form the binding layer over the [[Hardware-Abstraction-Layer]]:

- **`gui.components.Parameter_Control`** ([Parameter_Control.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/Parameter_Control.m)) binds one `hw.Parameter` to one widget. `Type` is `auto` (inferred from parameter metadata), `editfield` (limits from `Parameter.Min`/`Max`), `dropdown`, `checkbox`, `toggle`, `momentary` (calls `Parameter.Trigger` instead of writing `Value`), `readonly` (shows `Parameter.ValueStr`, highlights on external change), or `stimtype`. `BoundProperty` retargets the binding to any parameter property (`isRandom`, `Min`, ...). With `autoCommit=false` (default) an edit only stages: `ValueUpdated` goes true and the widget recolors `colorOnUpdate`. With `autoCommit=true` user edits write through immediately (programmatic `obj.Value = ...` assignments deliberately do not). An optional `EvaluatorFcn` validates/coerces input, flashing `colorOnError` on failure. The control also listens to `parameter.Parent.mode` (PostSet) and enables its widget only when `mode > 1` — system state locks out edits.
- **`gui.components.Parameter_Update`** ([Parameter_Update.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/Parameter_Update.m)) owns the "Update Parameters" button. It watches the `ValueUpdated` flags of its `watchedHandles` and, on click, commits staged values into `RUNTIME.TRIALS.trials` via `RUNTIME.TRIALS.writeParamIdx` and `Parameter.validName` (so new values apply from the next trial). Ctrl+Shift+Alt-click additionally writes `P.Value` immediately; Ctrl-click becomes "Reset Parameters" and calls each control's `reset_value()` to discard staged edits. Single-subject only. It reads held modifiers from the figure's `gui.KeyBindings` rather than installing key callbacks of its own, and `addUpdateButton` binds `Ctrl+Enter` to its `commitPending`.
- **`gui.components.Parameter_Monitor`** ([obj/+gui/+components/@Parameter_Monitor/](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui/%2Bcomponents/%40Parameter_Monitor)) is the read side: a timer polls parameters — through an `hw.ReadPlan`, one backend call per interface per poll — and renders as a sortable `uitable`, a `graphical` lamp/label/gauge dashboard, or plain text.

**A staged edit outranks a write that merely re-asserts the old value.** `dispatchNextTrial` re-writes every per-trial parameter at every boundary, and before this rule the first boundary after an edit replaced the staged value with the old one while `ValueUpdated` stayed true — the Update button stayed green, and a click committed the **old** value. The control records the bound value at the moment of the edit (`PendingBase_`), and a later write of that same value leaves the widget alone. A write that **changes** the parameter — a phase load, a linked parameter — is newer than the edit and supersedes it: the widget follows, the flag clears, and the discarded edit is logged, since keeping it would let the next Update write it back over the phase. Three consequences:

- `Parameter_Update` clears the flag **before** writing, so its own write still shows the clamped read-back that goes into the trial table; if the write throws, the edit is re-marked through `value_changed` (`Value` is `AbortSet`, so reassigning what the widget already shows would be skipped).
- A commit made while a recompile is pending (a phase load schedules one) also brings the parameter's design `Values` up to the committed value — `Runtime.holdCommittedValues`, from both the Update button and an `autoCommit` control with a `Runtime` — or that recompile would rebuild the column from the phase's value one trial later. With nothing pending, `Values` stays the protocol's design.
- An outside write costs almost nothing when it changed nothing: the `PostSet` listener asks `hw.Parameter.hostValue` (no device call) whether the host value moved since the last sync, and reads the device back only when it did. At a trial boundary that listener fires once per on-screen control per trial; it used to read the device twice each time.

Standing proof `tmp/smoke_test_pending_edit_survives_dispatch.m`. Visible set, order, sorts, and column arrangement persist via `getpref`/`setpref` keyed by `PreferenceTag`. Hidden parameters are skipped by the poll entirely; the monitor deletes itself (stopping its timer) when its container is destroyed.

Alongside those three, **`gui.ParameterDebugger`** ([obj/+gui/@ParameterDebugger/](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui/%40ParameterDebugger)) is a window rather than an embeddable widget: it takes an `epsych.Protocol`, an `epsych.Runtime`, or a bare `hw.Interface` array and exposes every `hw.Parameter` beneath it in one table. Construct it against anything that owns interfaces —

```matlab
gui.ParameterDebugger                     % binds to the open session, if any
gui.ParameterDebugger(myProtocol)
gui.ParameterDebugger(RUNTIME.Interfaces)
```

— or open it from a session with `RX.OpenParameterDebugger` (**Help > Parameter Debugger...**, `Ctrl+E`). It is the deliberate inverse of `Parameter_Monitor`: **no timer, no auto-refresh**, so it costs the backend nothing while it sits open. Sources come from `CONFIG(i).PROTOCOL.Interfaces` rather than `RUNTIME`, which is why it works with a config merely loaded. Values typed into it are matched against a numeric-literal pattern before `str2num` sees them, and every write is followed by a read-back.

> ⚠️ **Every debugger callback works from the *data* row index, never the display one.** Sorting by a header click and dragging columns are on, and they are safe only because each callback uses the index `uitable` reports for its data (`Selection`, `evt.Indices`, `InteractionInformation.Row`) rather than the `Display*` counterpart a header click reorders — getting that wrong means writing to the wrong parameter on live hardware. Keep the rule in any change to the window.

Docs: [Parameter_Control.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Control.md), [Parameter_Update.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Update.md), [Parameter_Monitor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Monitor.md), [gui_ParameterDebugger.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDebugger.md).

## Component inventory (obj/+gui/)

Verified against the package directory. [[Behavior GUI Components|Behavior-GUI-Components]] shows most of these in use, one screenshot each.

| Component | One-liner |
|---|---|
| `@AdaptiveTraining` | The step rule driving one parameter during progressive training, in a choice of value spaces, with the history plotted ([[Training-and-Online-Analysis]]) |
| `@BasicGUI` | Auto-built protocol-driven prototyping GUI (tabs per interface, controls per parameter) |
| `@BehaviorBuilder` | Design-time builder that generates a `gui.BehaviorGUI` subclass from a protocol and a drag-and-drop canvas ([[Behavior GUI Builder|Behavior-GUI-Builder]]) |
| `@BehaviorGUI` | Abstract base for custom behavior GUIs (this page) |
| `@BufferPlot` | Contents of buffer parameters, redrawn once per completed trial, taken from the trial record rather than re-read off the device ([gui_BufferPlot.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BufferPlot.md)) |
| `@ComponentToolbar` | Optional `uitoolbar` opening each display in a window of its own; automatic entries are discovered after `build`, lazy ones built on first click ([gui_ComponentToolbar.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ComponentToolbar.md)) |
| `@ElapsedTrialTimer` | Elapsed-time display driven by trial events; usable headlessly for its `ElapsedTime` alone |
| `@FilenameValidator` | Data-filename validation UI used by session setup and behavior GUIs |
| `@Helper` | Shared GUI utilities (e.g. `timed_color_change`) |
| `@History` | Trial-by-trial `uitable`, rows colored by decoded response bit; listens to a psych object's `Events.NewData`, and sets column weights it measures itself, since a per-trial `uitable` left at `'auto'` widths re-measures every cell on every `Data` assignment ([gui_History.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_History.md)) |
| `@KeyBindings` | The figure's one keyboard-command processor; owns both key slots and hands out chords, publishing modifier state to the components that need it ([gui_KeyBindings.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_KeyBindings.md)) |
| `@MetricsExplorer` | One signal-detection metric drawn over the whole hit-rate/false-alarm plane; computes nothing of its own, every surface is `psychophysics.Metrics` ([[Metrics Explorer|Metrics-Explorer]]) |
| `@ModeIndicator` | Lamp and label reflecting the current `hw.DeviceState` |
| `@NextTrial` | Upcoming-trial table driven by `NewTrial` ([gui_NextTrial.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_NextTrial.md)) |
| `@Notes` | Operator note pad over `epsych.SessionNotes`; stores nothing itself, so any number of views stay in step ([gui_Notes.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_Notes.md)) |
| `@OnlinePlot` | Real-time multi-trace plotting of parameters or an RPvds bitmask bank, on its own timer; reads are batched one `get_parameter` per interface per tick, and traces, order and styling persist per `PreferenceTag`. TDT-oriented by convention rather than by API — it resolves everything through `Runtime.find_parameter`, but the names it looks for are the ones the standard RPvds macros publish ([gui_OnlinePlot.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_OnlinePlot.md)) |
| `@ParameterDebugger` | Standalone window over every parameter a protocol defines, read and written on demand; reads nothing on its own ([gui_ParameterDebugger.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDebugger.md)) |
| `@ParameterDefaultsEditor` | The window over one membership's `epsych.ParameterDefaults` — one per membership, nothing written until Save, Copy from Session / Copy from Last Data File ([gui_ParameterDefaultsEditor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDefaultsEditor.md)) |
| `@ParameterScatter` | Generic X/Y/color-by scatter over any per-trial parameters, online or offline ([gui_ParameterScatter.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterScatter.md)) |
| `@ParameterTracker` | The debugger's companion window: scalar parameters against time on its own operator-set timer — the polling the debugger refuses to do ([gui_ParameterTracker.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterTracker.md)) |
| `@Parameter_Monitor` | Timer-driven polling display (table/graphical/text) |
| `@Performance` | Per-stimulus-value performance table fed by a psych object |
| `@PhaseSelector` | Phase selection widget — a phase is a protocol file (`.eprot`); JSON parameter snapshots also load ([[Parameter-Files-and-Phases]]) |
| `@PopOut` | Abstract mixin adding "Open in Separate Window" to a display component ([gui_PopOut.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md)) |
| `@PsychPlot` | Psychometric plot fed by `psychophysics.Detection` |
| `@RegenerateTrial` | Button that re-dispatches the held trial, dead until Ctrl+Alt+Shift are held; it interrupts the trial in progress ([gui_RegenerateTrial.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_RegenerateTrial.md)) |
| `@ReviewTransport` | The trial scrubber for an `epsych.ReviewSession`, in a window of its own ([[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]]) |
| `@ScreenCapture` | Camera button copying the whole window — components included — to the clipboard via `exportapp` ([gui_ScreenCapture.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ScreenCapture.md)) |
| `@SelfTest` | Window for `epsych.SelfTest` pre-flight diagnostics |
| `@SessionBrowser` | One subject's saved sessions in a sortable table over `epsych.SessionFiles`, handing the selected file to `epsych.ReviewSession`. **Only between sessions** — listing reads every file on the trial loop's thread, so it refuses while a run is going ([gui_SessionBrowser.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionBrowser.md)) |
| `@SessionClock` | Four live "how long" readouts (last trial, first trial, session, wall clock); the elapsed ones hold when the session stops, and *Reset Session Duration to 0* (`resetSessionDuration`) restarts the session line and notes it |
| `@SessionGate` | The **Begin Experiment** button; its other half is `waitForSessionGate()` in the subclass constructor ([gui_SessionGate.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionGate.md)) |
| `@SessionPerformance` | Session summary — rates, counts, d′ — computed by `psychophysics.SessionMetrics` over a selectable trial window ([gui_SessionPerformance.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionPerformance.md)) |
| `@SlidingWindowPerformancePlot` | Windowed performance-over-time plot |
| `@StatusBar` | Footer status label; color chosen by matching the text against `ErrorPatterns` |
| `@SubjectManager` | The Subjects & Projects window over `epsych.SubjectRoster`, and the operator's only path to putting subjects in a session ([[Subjects-and-Projects]]) |
| `@SyringePump` | Operator panel for an `hw.NE1000` reward pump ([gui_SyringePump.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SyringePump.md)) |
| `@Triggers` | Manual TDT trigger table |
| `@VideoConverterSetup`, `@VlcRecorderSetup` | Video tooling setup dialogs ([[Video-and-Peripherals]]) |
| `Parameter_Control.m`, `Parameter_Update.m` | Loose-file binding classes described above |
| `GenericTimer.m`, `MicrophonePlot.m` | Small utility timer and mic-level plot |
| `compareProtocolVersions.m` | Modal window over `epsych.Protocol.compareVersions` — what differs between two protocol versions ([[Protocol-Internals]]) |
| `selectPhaseParameters.m` | Modal checkbox table `gui.components.PhaseSelector` opens from **Parameters...**: which of a phase's parameters to load, with editable values where `phaseValueOverridable` allows. Built hidden and blocks in `waitfor`, not `uiwait` ([[Protocol-Internals]]) |
| `selectRegistrySubjects.m`, `chooseRosterFile.m` | The subject-registry import picker and the open/new roster-file chooser used by the Subjects window |
| `selectSerialPort.m` | Modal port picker offered when a serial backend will not connect ([[Video-and-Peripherals]]) |
| `toolbarIcon.m` | The 16×16 `uitoolbar` glyphs, drawn as pixel art so the toolbox ships no image files |
| `eval_adaptive_training_mode.m`, `eval_dependent_parameter_randomization.m` | Runtime evaluation helpers used by training modes |

Plot-style components consume analyzers from the [[Psychophysics-Framework]]; the widgets bind to `hw.Parameter` objects from the [[Hardware-Abstraction-Layer]]. Headless validation pattern: `matlab -batch "run('tmp/smoke_test_behaviorgui.m')"`.
