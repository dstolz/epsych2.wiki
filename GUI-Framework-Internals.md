# GUI Framework Internals

How the `obj/+gui/` component layer works under the hood: the `gui.BehaviorGUI` base class lifecycle, parameter-widget binding to `hw.Parameter`, and the full component inventory. This page is for backend programmers extending the framework; the step-by-step how-to for writing a paradigm GUI is [[Building-a-Behavior-GUI]], and the illustrated per-component catalogue is [[Behavior GUI Components|Behavior-GUI-Components]].

## Table of contents

- [gui.BehaviorGUI: the abstract base for behavior GUIs](#guibehaviorgui-the-abstract-base-for-behavior-guis)
  - [The BehaviorGUI contract](#the-behaviorgui-contract)
  - [Constructor sequence](#constructor-sequence)
  - [Hooks and event dispatch](#hooks-and-event-dispatch)
  - [Component registry and teardown](#component-registry-and-teardown)
  - [Statics](#statics)
- [Reference subclass and siblings](#reference-subclass-and-siblings)
- [How parameter widgets bind to hw.Parameter](#how-parameter-widgets-bind-to-hwparameter)
- [Component inventory (obj/+gui/)](#component-inventory-objgui)

## gui.BehaviorGUI: the abstract base for behavior GUIs

[`obj/+gui/@BehaviorGUI/BehaviorGUI.m`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorGUI/BehaviorGUI.m) owns everything a paradigm GUI needs except its layout: single-instance enforcement, figure creation with position persistence, runtime event listeners, a teardown-guaranteed component registry, and automatic `gui.Parameter_Update` wiring. A subclass implements exactly one required method — `build(fig)` — and optionally overrides protected hooks.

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
4. **Figure creation** — a `uifigure` at the saved position (or `DefaultPosition`).
5. **`build(fig)`** — the subclass lays out components.
6. **Update-button wiring** — `wireUpdateButtons_` fills each registered `gui.Parameter_Update`'s `watchedHandles` with every registered non-trigger, non-autoCommit control, regardless of creation order.
7. **Listener attachment** — `NewTrial`, `NewData`, and `ModeChange` listeners. When `Psych` is non-empty, **NewData is listened on `Psych.Helper`** rather than `RUNTIME.EVENTS`, so the psych object has already processed the trial before `onNewData` runs (see [[Runtime-and-Events]]).

> 🔑 **When `createPsych` returns an object, `NewData` is listened on `Psych.Helper`, not `RUNTIME.EVENTS`.** That one substitution is why `onNewData` can assume the analysis has already processed the trial. Return `[]` and the hook fires straight off the runtime instead.

### Hooks and event dispatch

| Hook (protected) | When |
|---|---|
| `build(obj, fig)` | **Required, abstract.** Once, after the figure exists |
| `createPsych(obj, RUNTIME)` | Before the figure; return a psychophysics object or `[]` |
| `onNewTrial` / `onNewData` / `onModeChange` | Per event; `event.NewMode` on ModeChange is an `hw.DeviceState` |
| `onFirstTrial(obj, src, event)` | Exactly once at the first `NewTrial`, after deferred closures run |

Events route through private dispatchers (`dispatchNewTrial_`, `dispatchNewData_`, `dispatchModeChange_`) that catch and log hook errors with `vprintf(0,1,ME)` — a display bug never kills the event chain. The ModeChange dispatcher also stops registered `Parameter_Monitor` polling on `hw.DeviceState.Stop` before calling the hook. `defer(fcn)` queues a closure until the first `NewTrial` (when trial data and late-bound parameters exist); it runs immediately if the first trial already happened.

### Component registry and teardown

Every helper (`addControl`, `addButton`, `addUpdateButton`, `addMonitor`, `controlColumn`) registers what it creates; `register(comp)` adds anything built with a native constructor (`gui.ParameterScatter`, `gui.History`, `gui.PhaseSelector`, a secondary figure, ...). The destructor then: disables and deletes the three event listeners → deletes every registered component **in reverse order** → deletes the psych object → deletes the figure. This matters because deleting a figure alone only removes graphics — component handle objects (and their timers and listeners) would leak otherwise. A subclass normally needs no destructor; if it owns unregistered resources, it adds one and ends with `delete@gui.BehaviorGUI(obj)`. The figure close button routes through `closeGUI`, which saves the window position and deletes the object.

> ⚠️ **Deleting the figure is not teardown.** The destructor deletes the listeners, then every registered component **in reverse order**, then the psych object, then the figure — because a figure delete removes graphics only, leaving component timers and listeners alive. Anything not built by an `add*` helper must be handed to `register`, and a subclass that adds its own destructor must end with `delete@gui.BehaviorGUI(obj)`.

### Statics

- `classifyParameters(params)` — splits an `hw.Parameter` array into trigger-style, writable, and read-only visible groups (`isTrigger` or a `~`/`!` name prefix marks a trigger). This is how `ep_GenericGUI` auto-builds itself.
- `getSavedFigurePosition(prefTag, default)` / `saveFigurePosition(prefTag, pos)` — position-preference helpers keyed by `PreferenceTag`.

Full reference: [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md); concepts in [Customized_GUI_Instructions.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/Customized_GUI_Instructions.md); runnable template in [examples/customgui/](https://github.com/dstolz/epsych2/tree/master/examples/customgui).

## Reference subclass and siblings

- [`ep_GenericGUI`](https://github.com/dstolz/epsych2/blob/master/runtime/guis/%40ep_GenericGUI/ep_GenericGUI.m) (`runtime/guis/`) — the default behavior GUI, a ~95-line `BehaviorGUI` subclass whose `build` auto-discovers all visible parameters via `classifyParameters` and produces a button panel (triggers/toggles), a scrollable control panel (writable), a polling monitor table (read-only), and an event log. Its own position-pref statics are thin shims onto the `BehaviorGUI` statics.
- [`gui.BasicGUI`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BasicGUI/BasicGUI.m) — a separate, *protocol-driven* prototyping GUI (not a `BehaviorGUI` subclass): one tab per `hw.Interface`, one panel per `hw.Module`, a `Parameter_Control` per visible writable parameter, a monitor table, and an update button when a `RUNTIME` is supplied. Useful for exercising a protocol before writing a real GUI.
- [`gui.BehaviorBuilder`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorBuilder/BehaviorBuilder.m) — a design-time *generator* of subclasses rather than a subclass itself. It emits only the documented `add*` helpers plus guarded `register` calls, and never lifecycle code, which is what makes its output subject to everything on this page. Its spec model and code generator are headless statics; see [[Behavior GUI Builder|Behavior-GUI-Builder]].

![DetectionBehaviorGUI, a BehaviorGUI subclass in use](images/DetectionBehaviorGUI.png)

*What the sequence above produces. `createPsych` returned a `psychophysics.Detection`, so the d′ axes and the per-level table are driven by `Psych.Helper` rather than `RUNTIME.EVENTS`; the "Nothing to Update" button is a `Parameter_Update` whose `watchedHandles` were filled by `wireUpdateButtons_` after `build` returned. Source: [examples/detection_task/DetectionBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/DetectionBehaviorGUI.m).*

## How parameter widgets bind to hw.Parameter

Three loose classes in `obj/+gui/` form the binding layer over the [[Hardware-Abstraction-Layer]]:

- **`gui.Parameter_Control`** ([Parameter_Control.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/Parameter_Control.m)) binds one `hw.Parameter` to one widget. `Type` is `auto` (inferred from parameter metadata), `editfield` (limits from `Parameter.Min`/`Max`), `dropdown`, `checkbox`, `toggle`, `momentary` (calls `Parameter.Trigger` instead of writing `Value`), `readonly` (shows `Parameter.ValueStr`, highlights on external change), or `stimtype`. `BoundProperty` retargets the binding to any parameter property (`isRandom`, `Min`, ...). With `autoCommit=false` (default) an edit only stages: `ValueUpdated` goes true and the widget recolors `colorOnUpdate`. With `autoCommit=true` user edits write through immediately (programmatic `obj.Value = ...` assignments deliberately do not). An optional `EvaluatorFcn` validates/coerces input, flashing `colorOnError` on failure. The control also listens to `parameter.Parent.mode` (PostSet) and enables its widget only when `mode > 1` — system state locks out edits.
- **`gui.Parameter_Update`** ([Parameter_Update.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/Parameter_Update.m)) owns the "Update Parameters" button. It watches the `ValueUpdated` flags of its `watchedHandles` and, on click, commits staged values into `RUNTIME.TRIALS.trials` via `RUNTIME.TRIALS.writeParamIdx` and `Parameter.validName` (so new values apply from the next trial). Ctrl+Shift+Alt-click additionally writes `P.Value` immediately; Ctrl-click becomes "Reset Parameters" and calls each control's `reset_value()` to discard staged edits. Caveats: single-subject only, and it installs `WindowKeyPressFcn`/`WindowKeyReleaseFcn` on the owning figure.
- **`gui.Parameter_Monitor`** ([obj/+gui/@Parameter_Monitor/](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui/%40Parameter_Monitor)) is the read side: a timer polls parameters and renders as a sortable `uitable`, a `graphical` lamp/label/gauge dashboard, or plain text. Visible set, order, sorts, and column arrangement persist via `getpref`/`setpref` keyed by `PreferenceTag`. Hidden parameters are skipped by the poll entirely; the monitor deletes itself (stopping its timer) when its container is destroyed.

Alongside those three, **`gui.ParameterDebugger`** ([obj/+gui/@ParameterDebugger/](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui/%40ParameterDebugger)) is a window rather than an embeddable widget: it takes an `epsych.Protocol`, an `epsych.Runtime`, or a bare `hw.Interface` array and exposes every `hw.Parameter` beneath it in one table. Construct it against anything that owns interfaces —

```matlab
gui.ParameterDebugger                     % binds to the open session, if any
gui.ParameterDebugger(myProtocol)
gui.ParameterDebugger(RUNTIME.Interfaces)
```

— or open it from a session with `RX.OpenParameterDebugger` (**Help > Parameter Debugger...**, `Ctrl+E`). It is the deliberate inverse of `Parameter_Monitor`: **no timer, no auto-refresh**, so it costs the backend nothing while it sits open. Sources come from `CONFIG(i).PROTOCOL.Interfaces` rather than `RUNTIME`, which is why it works with a config merely loaded; the table is deliberately unsortable, because every callback translates a row index back into an `hw.Parameter` and a sorted view makes that translation a place to write to the wrong parameter on live hardware. Values typed into it are matched against a numeric-literal pattern before `str2num` sees them, and every write is followed by a read-back.

> ⚠️ **The debugger's table is deliberately unsortable.** Every callback translates a row index back into an `hw.Parameter`; a sorted view would make that translation a place to write to the wrong parameter on live hardware. For the same reason, typed values are matched against a numeric-literal pattern before `str2num` sees them, and every write is followed by a read-back.

Docs: [Parameter_Control.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Control.md), [Parameter_Update.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Update.md), [Parameter_Monitor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Monitor.md), [gui_ParameterDebugger.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDebugger.md).

## Component inventory (obj/+gui/)

Verified against the package directory. [[Behavior GUI Components|Behavior-GUI-Components]] shows most of these in use, one screenshot each.

| Component | One-liner |
|---|---|
| `@BasicGUI` | Auto-built protocol-driven prototyping GUI (tabs per interface, controls per parameter) |
| `@BehaviorGUI` | Abstract base for custom behavior GUIs (this page) |
| `@ElapsedTrialTimer` | Elapsed-time display driven by trial events; usable headlessly for its `ElapsedTime` alone |
| `@FilenameValidator` | Data-filename validation UI used by session setup and behavior GUIs |
| `@Helper` | Shared GUI utilities (e.g. `timed_color_change`) |
| `@History` | Trial-by-trial `uitable`, rows colored by decoded response bit; listens to a psych object's `Helper.NewData` ([gui_History.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_History.md)) |
| `@ModeIndicator` | Lamp and label reflecting the current `hw.DeviceState` |
| `@NextTrial` | Upcoming-trial table driven by `NewTrial` ([gui_NextTrial.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_NextTrial.md)) |
| `@OnlinePlot` | Real-time multi-trace plotting of parameters or an RPvds bitmask bank, on its own timer; reads are batched one `get_parameter` per interface per tick, and traces, order and styling persist per `PreferenceTag`. TDT-oriented by convention rather than by API — it resolves everything through `Runtime.find_parameter`, but the names it looks for are the ones the standard RPvds macros publish ([gui_OnlinePlot.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_OnlinePlot.md)) |
| `@ParameterScatter` | Generic X/Y/color-by scatter over any per-trial parameters, online or offline ([gui_ParameterScatter.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterScatter.md)) |
| `@ParameterDebugger` | Standalone window over every parameter a protocol defines, read and written on demand; reads nothing on its own ([gui_ParameterDebugger.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDebugger.md)) |
| `@Parameter_Monitor` | Timer-driven polling display (table/graphical/text) |
| `@Performance` | Per-stimulus-value performance table fed by a psych object |
| `@PhaseSelector` | Phase selection widget — a phase is a protocol file (`.eprot`); JSON parameter snapshots also load ([[Parameter-Files-and-Phases]]) |
| `@PopOut` | Abstract mixin adding "Open in Separate Window" to a display component ([gui_PopOut.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md)) |
| `@PsychPlot` | Psychometric plot fed by `psychophysics.Detection` |
| `@SelfTest` | Window for `epsych.SelfTest` pre-flight diagnostics |
| `@SessionClock` | Four live "how long" readouts (last trial, first trial, session, wall clock) |
| `@SessionPerformance` | Session summary — rates, counts, d′ — computed by `psychophysics.SessionMetrics` over a selectable trial window ([gui_SessionPerformance.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionPerformance.md)) |
| `@SlidingWindowPerformancePlot` | Windowed performance-over-time plot |
| `@StaircaseTraining` | Staircase training control panel ([[Training-and-Online-Analysis]]) |
| `@StatusBar` | Footer status label; color chosen by matching the text against `ErrorPatterns` |
| `@Triggers` | Manual TDT trigger table |
| `@VideoConverterSetup`, `@VlcRecorderSetup` | Video tooling setup dialogs ([[Video-and-Peripherals]]) |
| `Parameter_Control.m`, `Parameter_Update.m` | Loose-file binding classes described above |
| `GenericTimer.m`, `MicrophonePlot.m` | Small utility timer and mic-level plot |
| `eval_staircase_training_mode.m`, `eval_dependent_parameter_randomization.m` | Runtime evaluation helpers used by training modes |

Plot-style components consume analyzers from the [[Psychophysics-Framework]]; the widgets bind to `hw.Parameter` objects from the [[Hardware-Abstraction-Layer]]. Headless validation pattern: `matlab -batch "run('tmp/smoke_test_behaviorgui.m')"`.
