# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> Behavior GUI Components

A catalogue of the reusable components in [`obj/+gui/`](https://github.com/dstolz/epsych2/tree/master/obj/%2Bgui) — the widgets you assemble a behavior GUI from. Each entry says what the component is *for*, how it is *wired* (what it listens to, what it polls, where it stores state), and shows the component on its own so you can recognize it in a crowded window.

This is the parts list. [[Building-a-Behavior-GUI]] is the assembly instruction; [[GUI-Framework-Internals]] is how the frame around them works.

> Every screenshot below was captured by [tmp/generate_component_screenshots.m](https://github.com/dstolz/epsych2/blob/master/tmp/generate_component_screenshots.m) against **real saved sessions**, reopened through [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] — real parameters with real names, units and limits, and real trial outcomes. What you see is the current build against real data, not a mock-up. Where a shot needs something a saved session cannot supply — hardware on the bench, a history of outcomes to step through — its caption says what stands in.
>

## Table of contents

- [Two ways to add a component](#two-ways-to-add-a-component)
  - [Conventions the components share](#conventions-the-components-share)
- [Parameter widgets](#parameter-widgets)
  - [gui.components.Parameter_Control](#guicomponentsparameter_control)
  - [gui.components.Parameter_Update](#guicomponentsparameter_update)
  - [gui.components.Parameter_Monitor](#guicomponentsparameter_monitor)
- [Trial and session state](#trial-and-session-state)
  - [gui.components.NextTrial](#guicomponentsnexttrial)
  - [gui.components.SessionClock](#guicomponentssessionclock)
  - [gui.components.ElapsedTrialTimer](#guicomponentselapsedtrialtimer)
  - [gui.components.ModeIndicator](#guicomponentsmodeindicator)
  - [gui.components.StatusBar](#guicomponentsstatusbar)
  - [gui.components.FilenameValidator](#guicomponentsfilenamevalidator)
- [Hardware activity](#hardware-activity)
  - [gui.components.OnlinePlot](#guicomponentsonlineplot)
  - [gui.components.BufferPlot](#guicomponentsbufferplot)
- [Online analysis](#online-analysis)
  - [gui.components.History](#guicomponentshistory)
  - [gui.components.SessionPerformance](#guicomponentssessionperformance)
  - [gui.components.ParameterScatter](#guicomponentsparameterscatter)
  - [gui.components.PsychPlot](#guicomponentspsychplot)
  - [gui.components.Performance](#guicomponentsperformance)
  - [gui.components.SlidingWindowPerformancePlot](#guicomponentsslidingwindowperformanceplot)
  - [psychophysics.Staircase (plot)](#psychophysicsstaircase-plot)
- [Session control](#session-control)
  - [gui.components.SessionGate](#guicomponentssessiongate)
  - [gui.components.RegenerateTrial](#guicomponentsregeneratetrial)
  - [gui.components.PhaseSelector](#guicomponentsphaseselector)
  - [gui.AdaptiveTraining](#guiadaptivetraining)
  - [gui.components.SyringePump](#guicomponentssyringepump)
  - [gui.components.Notes](#guicomponentsnotes)
- [Window tools](#window-tools)
  - [gui.KeyBindings](#guikeybindings)
  - [gui.components.ComponentToolbar](#guicomponentscomponenttoolbar)
  - [gui.components.ScreenCapture](#guicomponentsscreencapture)
- [The gui.BehaviorGUI helpers themselves](#the-guibehaviorgui-helpers-themselves)
- [Also in the package](#also-in-the-package)
- [See also](#see-also)

## Two ways to add a component

Inside a `gui.BehaviorGUI` subclass's `build(fig)`, most components have a helper that constructs *and* registers them:

```matlab
obj.addControl(col, 'ToneFreq', Text='Tone Frequency (Hz)');   % helper
```

Anything without a helper is built with its own constructor and handed to `register`, which is what guarantees it gets torn down with the window:

```matlab
obj.register(gui.components.History(obj.Psych, panel));                   % native constructor
```

Forgetting `register` does not break the display — it leaks the listener and any timer the component owns when the GUI closes.

Either call can be produced for you: [[Behavior GUI Builder|Behavior-GUI-Builder]] emits the helper form where one exists and the guarded `register` form where it does not, from components dragged onto a canvas.

> ⚠️ **A forgotten `register` fails invisibly.** The component works; it just never gets torn down, leaving a listener or a timer alive against a dead session. If it did not come from `add` (or `addControl`/`addButton`/`addUpdateButton`), it must go through `register`.

### Conventions the components share

- **Data sources are polymorphic.** Display components accept an `epsych.Runtime`, a `psychophysics` object, or a plain per-trial `DATA` struct array. The last form is what makes them usable offline, on a saved session file, with no runtime at all.
- **Preferences are keyed by `PreferenceTag`.** Column selections, sort order, chosen metrics, trial windows, and window positions persist across sessions via `getpref`/`setpref`. The default key is the hosting figure's `Tag` — which for a `gui.BehaviorGUI` subclass is that GUI's own `PreferenceTag`, so two different behavior GUIs remember their settings separately without you doing anything.
- **A saved setting outranks a constructor default.** `XParameter=`, `Metrics=`, `Fields=` and friends apply the *first* time a component is built under a given tag; after that the operator's choice wins. This surprises people: changing the constructor argument appears to do nothing until the preference is cleared.
- **Several components adopt [`gui.PopOut`](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md).** Right-click → **Open in Separate Window** repeats the display in a window of its own — a *second instance over the same data*, with its own graphics, settings, and preference key. The embedded one is not disturbed. `obj.addPopOutButton(parent, component)` opens one from a button.
- **A popped-out window can be pinned.** Its right-click menu carries a second item, **Keep Window on Top**, for watching a display while working in a notebook or another application. It appears **only in a window holding one component** — a pop-out, or a `gui.components.ComponentToolbar` window for a lazy entry — never on the embedded copy, whose window belongs to the behavior GUI and everything else on it. The pinned state is remembered with the window position.
- **Display work can wait until the next trial has started.** The stock displays reached by `NewData` — History, ParameterScatter, PsychPlot, SlidingWindowPerformancePlot, SessionPerformance, BufferPlot, and the Staircase and NAFC plots — hand their drawing to `epsych.EventHub.deferFor`, which runs it at once unless the session opted in (a behavior GUI whose `deferDisplayWork` returns true, or the rig preference `EPsych/DeferDisplays`); then it runs right after the next `NewTrial` pulse instead of in the dead time the subject waits through. They also write a graphics property only when its value changes. Analysis is never deferred ([[Runtime-and-Events]]).
- **A GUI can reopen the windows that were open last time.** Pass `RestorePopOuts=true` to the `gui.BehaviorGUI` constructor and it records *which* displays are open and reopens them at the end of construction, each one in the position, size, font, and pinned state its own preference key already held. It stores only the list — how each window looks was already the component's own pop-out preference — which is why "restore the layout" needed no new persistence. The list is rewritten at every change rather than at teardown, so a killed MATLAB still remembers, and an entry this GUI cannot resolve is skipped but **kept**: a protocol showing fewer displays must not erase the fuller layout.

> ⚠️ **A saved preference outranks your constructor argument.** `XParameter=`, `Metrics=`, `Fields=` and friends apply only the *first* time a component is built under a given `PreferenceTag`; afterwards the operator's choice wins. Changing the argument then appears to do nothing until the preference is cleared — this catches nearly everyone once.

> 🔑 **Every display component takes a saved `DATA` struct array as its source.** That single convention is what makes the components that run the rig also review yesterday's file, with no runtime present.

<br>

---

<br>

## Parameter widgets

The binding layer over [[Hardware-Abstraction-Layer]]: these are the components that bind a widget to an `hw.Parameter` and write it to hardware. (`gui.components.SyringePump`, further down, is the one component that reaches a device outside that binding.)

### gui.components.Parameter_Control

![gui.components.Parameter_Control](images/components/Parameter_Control.png)

*Five controls over one protocol: an edit field, a second edit field, a `range` pair binding `[Min Max]` on one row, a checkbox bound to `isRandom`, and a momentary trigger button. The green field has been edited but not committed.*

**Purpose.** Bind one `hw.Parameter` to one widget. This is the workhorse — `addControl` creates one every time.

**Implementation.** `Type` is `auto` by default and inferred from the parameter's metadata; you can force `editfield`, `range`, `dropdown`, `checkbox`, `toggle`, `momentary` (calls `Parameter.Trigger` instead of writing `Value`), `readonly`, or `stimtype`. `BoundProperty` retargets the binding away from `Value` to any other parameter property — `isRandom`, `Min`, `Max`, `Expression` — which is how one class serves both "set the level" and "randomize the ITI" controls.

Edits are **staged** by default (`autoCommit=false`): the widget recolors and sets `ValueUpdated`, and nothing reaches hardware until a `gui.components.Parameter_Update` commits it. With `autoCommit=true` a user edit writes through immediately — programmatic `obj.Value = ...` assignments deliberately do not, so a display refresh never fires a hardware write. Pass the `Runtime` (as `addControl` does for you) and an auto-committing edit also lands in the trial table, instead of being reverted by the next dispatch.

> 🔑 **`BoundProperty` is what makes one class serve every knob.** The binding does not have to be `Value` — point it at `isRandom`, `Min`, `Max`, or `Expression` and the same control becomes "randomize the ITI" instead of "set the level".

The control listens to its parameter's parent interface `mode` and disables itself when the system is not in a state that accepts edits. An optional `EvaluatorFcn` validates or coerces input and flashes an error color on rejection.

**A staged edit survives the next trial boundary.** The dispatcher re-writes every per-trial parameter at every boundary, and that write used to replace the staged value with the old one while the Update button stayed green — so a click committed the *old* value. A write that merely re-asserts the value the edit was made against now leaves the widget alone; a write that **changes** the parameter (a phase load, a linked parameter) supersedes the edit, clears the highlight, and logs what was discarded. Randomized, expression-driven and selector-managed parameters change at every dispatch, so they cannot hold a staged edit across a boundary. A write that changed nothing costs no device read: the control asks the parameter what the host last gave it (`hostValue`) before reading anything back.

```matlab
obj.addControl(col, 'ITI', Type='range', Text='Intertrial Interval (ms)');
obj.addControl(col, 'ITI', BoundProperty='isRandom', Type='checkbox', Text='Randomize ITI');
```

Reference: [Parameter_Control.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Control.md)

<br>

---

### gui.components.Parameter_Update

![gui.components.Parameter_Update](images/components/Parameter_Update.png)

*Two controls and their commit button. One field has been edited, so the button has gone green and reads **Update Parameters**; with nothing staged it is grey and reads **Nothing to Update**.*

**Purpose.** The commit step for staged edits. Its label and color *are* the status display: the operator can tell at a glance whether the box is running what the screen shows.

**Implementation.** It watches the `ValueUpdated` flag of every handle in `watchedHandles`. On click it writes the staged values into `RUNTIME.TRIALS.trials` through `writeParamIdx`, so new values apply from the next trial rather than mid-trial. Two modifiers: **Ctrl+Shift+Alt-click** additionally writes `P.Value` immediately, and **Ctrl-click** turns the button into **Reset Parameters** and discards the staged edits.

Inside a `gui.BehaviorGUI` you never fill `watchedHandles` yourself — the base class wires every registered non-trigger, non-`autoCommit` control into it after `build` returns, regardless of the order you created things in.

```matlab
obj.addUpdateButton(col);   % that is the whole integration
```

`addUpdateButton` binds **Ctrl+Enter** to the same commit (inert when nothing is staged). The modifiers come from the figure's one `gui.KeyBindings` processor rather than key callbacks of the button's own, so a key a GUI binds before or after `addUpdateButton` keeps working. A commit made while a phase load's recompile is pending also updates the parameter's design `Values`, or that recompile would put the phase's value back one trial later. Single-subject only.

Reference: [Parameter_Update.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Update.md)

<br>

---

### gui.components.Parameter_Monitor

![gui.components.Parameter_Monitor in table mode](images/components/Parameter_Monitor_Table.png)

*`type='table'` with two optional metadata columns turned on. Columns are sortable and rearrangeable, and the arrangement persists.*

![gui.components.Parameter_Monitor in graphical mode](images/components/Parameter_Monitor_Graphical.png)

*`type='graphical'`: booleans (`InTrial`, `RespWindow`) render as lamps, numerics as value labels with their units. This is the compact form for a corner of a behavior GUI.*

**Purpose.** The read side. Show live parameter values without the operator being able to change them.

**Implementation.** A MATLAB timer polls the parameters every `pollPeriod` seconds — through an `hw.ReadPlan`, one backend call per interface rather than one per parameter — and renders them as a sortable `uitable`, a lamp/label/gauge dashboard (`graphical`), or a plain text block. Hidden parameters are skipped by the poll entirely, so an invisible parameter costs nothing. Changed values can flash a highlight (`HighlightOnChange`), and per-parameter colors and styles can be set through `Colors`/`Styles`.

The monitor deletes itself when its container is destroyed, and `gui.BehaviorGUI` additionally stops registered monitors' polling on `ModeChange` → `Stop`, so a finished session does not leave a timer hitting dead hardware.

```matlab
obj.add('gui.components.Parameter_Monitor', pnl, {'InTrial','RespCode'}, pollPeriod=0.5);
gui.components.Parameter_Monitor(pnl, P, type='graphical', LabelPosition="left");
```

Reference: [Parameter_Monitor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Monitor.md)

<br>

---

<br>

## Trial and session state

Small readouts. Individually trivial, collectively the difference between a GUI you can run a session from and one you have to watch the command window beside.

### gui.components.NextTrial

![gui.components.NextTrial](images/components/NextTrial.png)

*The trial about to be presented, four selected fields of it.*

**Purpose.** Tell the operator what is coming, not what happened. Useful when someone has to be ready to intervene — a reminder trial, a hand-delivered reward.

**Implementation.** Listens for `NewTrial` and reads the upcoming row out of the event payload's compiled trial table (`D.trials{D.NextTrialID, D.writeParamIdx.(name)}`). Which fields appear is both programmatic (`Fields=`) and operator-driven (right-click → **Show Field**), and the selection persists. A `Formatters` map of `validName → function_handle` decodes raw values, which is how a numeric trial-type code becomes "GO" / "catch". Before the first `NewTrial` the table is blank — nothing has declared the field names yet.

```matlab
obj.add('gui.components.NextTrial', pnl, Fields=["TrialType","ToneLevel"], FontSize=18);
```

Reference: [gui_NextTrial.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_NextTrial.md)

<br>

---

### gui.components.SessionClock

![gui.components.SessionClock](images/components/SessionClock.png)

*Up to four lines; right-click to toggle any of them off.*

**Purpose.** Four different "how long" questions an experimenter asks during a run: since the last trial started, since the first trial, since the session started, and what time it is now.

**Implementation.** A timer refreshes the lines every `UpdatePeriod` seconds; a `NewTrial` listener resets the per-trial clock; `attachRuntime` captures `RUNTIME.StartTime` for the session line. Line visibility is toggled from a right-click menu (or the `Show*` properties) and persists per `PreferenceTag`. Hidden lines collapse to zero height rather than leaving blank space.

The elapsed readouts **stop with the session**. `attachRuntime` also wires a `ModeChange` listener, and the first terminal mode — RunExpt broadcasts Stop the moment the operator presses it, `ep_TimerFcn_Stop` Idle just after — holds all three durations at that instant, so after a run the clock says how long the session ran rather than how long ago it ended (`IsStopped` is true while it holds). A Pause is not a stop: wall time passes, and the readouts keep counting. Record or Preview releases the hold. The computer-time line is never held, since a frozen wall clock would simply be wrong. A paradigm that ends a run some other way can call `sessionStopped` itself.

Right-click → **Reset Session Duration to 0** (or `c.resetSessionDuration()`) restarts only the session-duration line — for a session whose real start came after a long setup — and records the reset in the session notes. The polling timer re-applies row layout and menu checks only when they change, not every tick.

One layout gotcha: it lays itself out in a grid inside a panel, so give it a layout cell or a panel — dropping it straight into a bare `uifigure` leaves the panel at its default position and the lines can fall outside a small window.

```matlab
c = gui.components.SessionClock(cell); c.attachRuntime(obj.RUNTIME); c.start(); obj.register(c);
```

<br>

---

### gui.components.ElapsedTrialTimer

![gui.components.ElapsedTrialTimer](images/components/ElapsedTrialTimer.png)

*One line, one number, large enough to read from across the room.*

**Purpose.** The single most-watched number in an operant session: how long since the last trial completed. A subject that has stopped working shows up here first.

**Implementation.** A `NewData` listener resets the clock, a timer refreshes the label. `Format` is `'hms'`, `'ms'`, `'s'`, or any sprintf pattern receiving total seconds. It works with no parent at all — construct it without a container and read `ElapsedTime` (a `duration`) programmatically, e.g. from a trial selector deciding whether to force a reminder trial.

<br>

---

### gui.components.ModeIndicator

![gui.components.ModeIndicator](images/components/ModeIndicator.png)

*Recording. Idle is grey, Preview blue, Stop red.*

**Purpose.** Whether the rig is actually recording. Worth its space on every behavior GUI — "the session was running but nothing saved" is the failure this prevents.

**Implementation.** A `uilamp` plus a `uilabel` driven by a `ModeChange` listener (`attachRuntime`) or set directly with `setState(hw.DeviceState.Record)`. Colors and labels come from one static table keyed by `hw.DeviceState`.

<br>

---

### gui.components.StatusBar

![gui.components.StatusBar](images/components/StatusBar.png)

*Message plus next step. Green for information, red for anything that reads like an error.*

**Purpose.** A footer that says what just happened and what to do next. `epsych.RunExpt` and `epsych.ProtocolDesigner` both use it; your behavior GUI can too.

**Implementation.** `setStatus(message)` or `setStatus(message, nextStep)`. The color scheme is chosen by matching the text against `ErrorPatterns` — a public cell array of substrings (`'error'`, `'failed'`, `'not found'`, …) that you extend with your own domain terms rather than passing a severity flag. Double-clicking the label copies its text to the clipboard, which is what makes "paste me the error" work over the phone. It chains onto any existing `WindowButtonDownFcn`, so it does not steal the figure's mouse handling.

<br>

---

### gui.components.FilenameValidator

![gui.components.FilenameValidator](images/components/FilenameValidator.png)

*The data filename, editable in the behavior GUI. The blue fill means this is a Preview run — nothing will be saved.*

**Purpose.** Let the operator correct the data filename from the behavior GUI, at the rig, instead of restarting the session.

**Implementation.** An edit field bound to the runtime's data filename. On commit it enforces a `.mat` extension, rejects invalid filename characters, and warns before overwriting an existing file — reverting to the previous value if you decline. When `RUNTIME.isTest` is true it paints itself the same light blue as RunExpt's preview mode, so a preview filename cannot be mistaken for a live save target.

<br>

---

<br>

## Hardware activity

### gui.components.OnlinePlot

![gui.components.OnlinePlot](images/components/OnlinePlot.png)

*Six digital lines from one box on a scrolling time axis, newest at the right. The dashed verticals are trial onsets, numbered from `_TrialNum~<BoxID>`.*

**Purpose.** What the hardware is doing *right now* — lick spouts, stimulus gates, reward valves and trial flags firing against each other in time. Every other display on this page answers "how is the subject performing"; this one answers "is the rig wired up and behaving".

**Implementation.** Two sources. In *parameter mode* each `hw.Parameter` (by handle or name) becomes a trace. In *bitmask-bank mode* the source is the name of a bank the standard RPvds macros publish — a `~BMid-<bank>` parameter plus one `~BM-<bank>#<bit>^<label>` per bit — and the bank is read **once per tick** and decoded into one trace per labelled bit, which is what makes a dense digital display affordable during a run. Right-click → **Set Plot to Trial-Locked** anchors the window on the last trial onset instead of scrolling freely.

**Reads are batched per interface, not issued per trace.** `hw.Parameter.get.Value` costs an `isprop` probe plus an `IsConnected` probe before the value, and on `hw.TDT_RPcox` that connection probe is itself a `GetStatus` COM call per module — so an N-trace plot paid 2N round trips a tick where N+1 would do. Every backend except `hw.Software` and `hw.VlcRecorder` takes a whole `hw.Parameter` array in one `get_parameter`, so the traces are grouped by owning interface and read one call each. A backend that refuses the array is demoted to per-parameter polling **once**, rather than failing a call every tick.

**Which traces, in what order, and how they look are settable both ways.** From code: `setWatched`, `setTraceOrder`, `setTraceColor`, `setTraceWidth`, and the aesthetic properties. From the right-click menu: **Select Traces...**, **Reorder Traces...**, palette, line width, per-trace colour, redraw rate, grid, time window. The menu items call the same public setters, so nothing the operator can do is out of a script's reach.

The arrangement persists per `PreferenceTag`, with two rules that keep a remembered layout from fighting the paradigm that built the plot: the **order and per-trace style are always re-applied**, matched by trace *name*, so a colour follows its signal through a reorder or a protocol edit; the **trace selection is re-applied only when the operator chose it by hand**, because a `source` passed to the constructor is what a paradigm's `build()` asked for and a stale saved list must not silently replace it.

Popping it out is worth more here than elsewhere: the pop-out is a fully independent instance with its own timer, read plan, buffers and preference key, so the usual move — watching a *different* set of traces large on a second monitor — works without disturbing the embedded plot.

```matlab
obj.Plot = obj.add('gui.components.OnlinePlot', panel, Source={'Lick','StimOn','Reward'});
obj.Plot.setTraceOrder({'Reward','StimOn','Lick'});   % top of the axes last
```

> ⚠️ **A generated `build` must name its source.** Left empty, `gui.components.OnlinePlot` opens a `listdlg` at construction — which is why `add` returns `[]` and logs instead of blocking a starting session, and why [[Behavior-GUI-Builder]] refuses a sourceless region.

Reference: [gui_OnlinePlot.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_OnlinePlot.md)

<br>

---

### gui.components.BufferPlot

![gui.components.BufferPlot](images/components/BufferPlot.png)

*Two buffers from one trial of the appetitive AM-detection session, overlaid on a millisecond axis: five cycles of the modulated noise burst, and the trough sensor stepping high at that trial's recorded response latency. Two faded trials sit behind the newest one — `NumTrialsShown=3`.*

**Purpose.** What is *inside* a buffer parameter, redrawn once per completed trial — a recorded waveform, a lick trace, a spike-count vector. `gui.components.OnlinePlot` above polls scalars against a scrolling clock; this is the per-trial counterpart, and the two answer different questions: whether a line is firing, versus what that line recorded this trial. `Coefficient Buffer` parameters are deliberately absent from every list the component offers — they hold session-static calibration coefficients, so there is nothing per-trial about one and every redraw would show the same numbers.

**The data comes out of the trial record, not off the device.** `ep_TimerFcn_RunTime` already reads every readable parameter when a trial completes — buffers included, since `all_parameters(Access='Read')` excludes only write-only ones — so the component takes each buffer out of that trial's `DATA` rather than reading the hardware again. A second read of a 131072-sample buffer is another multi-megabyte transfer, a COM one on `hw.TDT_RPcox`, for numbers the runtime is already holding. Only a buffer the record cannot carry — an invisible parameter, filtered out of that read — falls back to reading the parameter itself, once per trial, and is kept in a small ring because `DATA` will never hold it.

That one decision is why the same component works in three places with no special case for any of them: live, offline over a saved `DATA` struct array, and under [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] — which notifies with `DATA(1:k)`, so the last record is the trial being reviewed and seeking *backward* is just a redraw. Hardware is never read in `ReviewMode`, where `hw.Replay` would answer from a snapshot whose buffer contents were deliberately blanked.

**The x axis is buffer samples until someone says otherwise**, because that is the only thing a buffer knows about itself. `SampleRate=` — a number, or `"auto"` to take it from the owning `hw.Module` — turns it into seconds or milliseconds. A rate the caller states always outranks a saved one: it is a fact about the device, not a taste. The *units* are the operator's, and those are remembered.

**Long buffers are decimated by min/max envelope, never by striding.** Dropping nine samples in ten would hide exactly the brief transient a buffer is usually being watched for, so each bin contributes its minimum and its maximum, in the order they occur. Envelopes are cached by trial index, so a `NumTrialsShown` history costs one pass per trial rather than one per redraw — and the history is *rebuilt* from `DATA` rather than accumulated, so nothing goes stale when `MaxPoints` changes and a review shows the trials before the one being scrubbed to.

```matlab
obj.add('gui.components.BufferPlot', g, Buffers="Waveform~1", SampleRate="auto");
obj.add('gui.components.BufferPlot', g, Buffers=["Lick~1" "Spout~1"], Layout='stacked', NumTrialsShown=5);
```

Unlike Online Plot, this component has nothing to refuse: an empty `Buffers` list auto-selects the session's `Buffer` parameters, capped at four, so there is no dialog it could put in front of a starting session. Layout, trial depth, resolution, y limits and appearance are all on the right-click menu as well as in code, and persist under `PreferenceTag` — but the buffer *selection* is restored only when the operator chose it by hand, since a `Buffers` list passed to the constructor is what the paradigm's `build()` asked for.

Reference: [[gui.components.BufferPlot Class Reference|gui.components.BufferPlot-Class-Reference]], [gui_BufferPlot.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BufferPlot.md)

<br>

---

<br>

## Online analysis

These display what the session is doing. All of them accept a saved `DATA` struct array as their source, so the same component that runs the rig also reviews yesterday's file.

### gui.components.History

![gui.components.History](images/components/History.png)

*Newest trial first, one row per trial, colored by decoded response bit.*

**Purpose.** The trial-by-trial record. The colors are the point: a run of red across the table is visible from the doorway.

**Implementation.** Listens on the psychophysics object's `Events.NewData` and rebuilds from `DATA` — an offline analysis broadcasts too, so a History over a saved session follows `ExcludedTrials` changes and `setData`. `ParametersOfInterest` chooses which parameter columns follow the standard Trial / Time / Response ones, with optional per-column sprintf formats; `BitColors` overrides the five response colors.

Two rendering decisions are worth knowing because they look odd until explained. The trial number is a **column**, not the `uitable` `RowName` — every changed table property costs a view round-trip of tens of milliseconds regardless of row count, so rewriting row headers once per trial was pure cost. And rows are rendered in **blocks of `RowBlockSize`** (default 50) padded with blank white rows, because a `uitable` whose row *count* changes makes the view rebuild its row model; padding pays that once per block instead of once per trial. Set `RowBlockSize = 1` for an exact row count. Column widths are **weights the class measures itself** rather than the default `'auto'`, which made MATLAB re-measure every cell and resend the column model on every `Data` assignment — about half of what a per-trial update cost on a rig. A weight only grows, so `ColumnWidth` is written a handful of times a session (the first `CorrectReject`, the first four-digit latency).

Column selection, order, and sort persist per `PreferenceTag`; the operator can rearrange columns by dragging and the arrangement survives the next trial update.

```matlab
H = obj.register(gui.components.History(obj.Psych, panel));
H.ParametersOfInterest   = {'ToneLevel','TrialType'};
H.ParameterColumnFormats = {'%g','%d'};
```

Reference: [gui_History.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_History.md)

<br>

---

### gui.components.SessionPerformance

![gui.components.SessionPerformance](images/components/SessionPerformance.png)

*Rates, counts and d′ for the trials named in the header. The small grey figures beside each value are the trials it rests on, numerator over what it was divided by — answered stimulus trials for the hit rate, so `40/41` — and d′ shows both of its fractions (`H 40/41`, `FA 1/9`).*

**Purpose.** The numbers an experimenter reads out loud: how many trials, hit rate, false alarm rate, aborts, d′.

**Implementation.** The arithmetic lives in `psychophysics.SessionMetrics`, not in the GUI, so the same numbers are available headlessly and offline. Which trials are included is a first-class, *visible* setting — the header always states the active window ("Last 20 trials (28-47)"), and it is settable programmatically (`TrialWindow = "all" | 50 | [20 100]`) or by the operator from a right-click **Trials Included** menu. The metric selection is chosen the same two ways, and so is the **row order**: **Reorder Metrics...** on the same menu (or `setMetricOrder` from code) moves the metric being watched to the top. Until an order is chosen the rows stay in catalogue order; after that a newly shown metric is appended rather than re-sorted, so switching one on does not throw away the arrangement. Window, selection, order and font size all persist.

**Every value states the trials it rests on**, in aligned numerator|/denominator columns — and the denominator is what the metric was actually *divided by*, not the window's trial count: a hit rate over the stimulus trials the subject **answered** (aborts left out unless `IncludeAborts`), a false alarm rate over answered catch trials, the abort rate over every included trial, and `Trials` out of the whole session (`Last 20` reads `20/150`). A sensitivity index rests on two rates, so it shows both fractions (`H 8/11  FA 2/8`); an empty count reads `0/0`, which is why the value beside it is `--`. The panel lays out `SessionMetrics.metric`'s fourth output, `support`, rather than parsing text. Right-click **Show Trial Counts** (or `ShowDetail=false`) hides them.

Being poppable matters here: the pop-out gets its own trial window, so you can watch the last 20 trials in a separate window while the embedded panel still shows the whole session.

```matlab
obj.add('gui.components.SessionPerformance', pnl, Metrics=["Trials","HitRate","FARate","DPrime"], TrialWindow=50);
```

Reference: [psychophysics_SessionMetrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_SessionMetrics.md), [gui_SessionPerformance.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionPerformance.md)

<br>

---

### gui.components.ParameterScatter

![gui.components.ParameterScatter](images/components/ParameterScatter.png)

*Response latency against stimulus delay, colored by decoded response, with a **Linear** trend line and its statistics in the title. All three axes are dropdowns — this aiming separates the three outcomes cleanly: hits around 300–500 ms whatever the delay, correct rejects pinned at the 1300 ms end of the response window, aborts at zero. The fit takes every plotted point, all three outcomes together, which is why its slope is flat and R² is near zero.*

**Purpose.** The general "what happened across the session" view. Not a fixed chart — the operator re-aims it mid-session when they want to see something else.

**Implementation.** Three dropdowns select the X, Y, and color parameter from whatever fields the trial data actually contains, plus two synthetic entries: `Trial Number` (the chronological `DATA` index) and `Response` (the response code decoded to its outcome name). The source can be a psychophysics object, a runtime, or an offline `DATA` array; with a runtime, `BoxID` restricts which boxes it follows. Selections persist per `PreferenceTag` and are applied once the named parameters appear in the data, so passing `XParameter=` before the first trial still works.

A **trend line** (`TrendType`: `'linear'`, `'quadratic'`, `'cubic'`, `'movmean'` over `TrendWindow` trials, or `'mean'`/`'median'` per x value) is recomputed on every completed trial rather than cached — each option is one pass over the session or a small least-squares solve, 0.1–2 ms on 5000 trials. `ShowTrendStats` puts the fit in the axes title. Two rules follow from a categorical axis holding codes rather than quantities: nothing is drawn against a categorical y, and over a categorical x only the per-value mean and median are offered — a polynomial fitted to category codes would be a fit to their arbitrary order. In both cases the line is hidden rather than an error raised.

```matlab
sc = obj.register(gui.components.ParameterScatter(obj.RUNTIME, panel, ...
    XParameter='TrialIndex', YParameter='ToneLevel', ColorParameter='Response'));
sc.TrendType = 'movmean';   % running mean; call update to redraw
sc.TrendWindow = 20;
sc.update;
```

Reference: [gui_ParameterScatter.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterScatter.md)

<br>

---

### gui.components.PsychPlot

![gui.components.PsychPlot](images/components/PsychPlot.png)

*d′ against stimulus level, refreshed as trials arrive.*

**Purpose.** The psychometric function, live. Whether the subject can do the task today, in one line.

**Implementation.** Takes a `psychophysics.Detection` object and a **classic `axes`**, not a `uiaxes` — inside a `uifigure`, `axes(panel)` gives you one. `PlotType` switches between `DPrime`, `APrime`, `HitRate`, `FARate`, `Criterion` and `BPrimePrime`; `logx` sets a log stimulus axis. It refreshes off the psych object's `Events.NewData`, and can hand its drawing to the hub so it runs after the next trial has started ([[Runtime-and-Events]]).

The right-click menu can change the **abscissa**: it lists `Detection.candidateParameters()` — the `DATA` fields that could be the independent variable — and picking one sets the analysis's `Parameter`. Because the analysis recomputes and broadcasts once when a setting changes, every display over the same object (the sliding-window plot, the history, the performance table) moves together.

```matlab
obj.register(gui.components.PsychPlot(obj.Psych, axes(pnl)));
```

<br>

---

### gui.components.Performance

![gui.components.Performance](images/components/Performance.png)

*The same session as a table: one row per stimulus value.*

**Purpose.** The numbers behind the psychometric plot — trial counts, d′ and hit rate per stimulus value. Read when the curve looks wrong and you need to know whether it is a real effect or three trials at that level.

**Implementation.** A `uitable` rebuilt from a `psychophysics.Detection` on every `NewData`. `ParametersOfInterest` names the independent variable columns; `SortDirection` orders the rows. It is superseded by `gui.components.SessionPerformance` on the [[Behavior GUI Builder|Behavior-GUI-Builder]] palette and kept for existing GUIs.

<br>

---

### gui.components.SlidingWindowPerformancePlot

![gui.components.SlidingWindowPerformancePlot](images/components/SlidingWindowPerformancePlot.png)

*d′ per stimulus level over a 100-trial sliding window, one trace per level. The steps are real: only a fifth of the trials carry a stimulus, so a window holds a handful of trials at each depth.*

**Purpose.** Performance *over time* rather than pooled over the session — how you see a subject warming up, satiating, or drifting.

**Implementation.** Draws `psychophysics.Detection.windowed(windowSize)` — the chosen metric (`plotType`: `DPrime`, `APrime`, `HitRate`, `FARate`, `Criterion`) at every trial against trial number, one line per stimulus value — and computes nothing itself. `windowSize = 0` is cumulative from trial 1; `windowSize = N` uses only the last N trials. The curve is built from running sums over the whole `DATA` array, so it **redraws the whole history** on every update rather than appending a point per event: one notification carrying a finished session draws the full curve, which is what makes it work offline and in a review. It follows the analysis's `IncludeAborts`.

<br>

---

### psychophysics.Staircase (plot)

![psychophysics.Staircase plot](images/components/Staircase_Plot.png)

*The staircase track: every trial's value, outcome-coded markers, detected reversals, and the threshold estimated from the last reversals.*

**Purpose.** For adaptive paradigms this replaces the psychometric plot — it shows the track the algorithm actually walked and the threshold it settled on.

**Implementation.** Not in `+gui` at all: the analysis object draws itself. Construct with `Plot=true` and an axes, or call `Plot(ax)` later. Online it follows `RUNTIME.EVENTS`; offline it takes a `DATA` struct array and computes immediately. It adopts `gui.PopOut`, so the operator can throw the track onto a second monitor. Reversals are detected on stimulus trials only, and values are plotted in the parameter's own units (`ConvertToDecibels` is gone: a quantity wanted in dB is recorded in dB).

The right-click menu holds the analysis settings worth changing while reviewing a session — **Threshold Reversals**, **Threshold Formula**, **Apply Weighted Correction** (the Hoover-corrected threshold of an asymmetric-step staircase, applied to the sliding-block thresholds too) — and the display ones: **Show Steps**, **Show Reversals**, **Show Sliding Threshold**, and the mutually exclusive **Show Reversal Distribution** / **Show Sliding Threshold Distribution**, a side axis sharing the track's own value axis. Choices persist per GUI and parameter; the analysis ones are restored only for a staircase following a runtime, since an offline caller's settings are the record of its analysis.

```matlab
psychophysics.Staircase(obj.RUNTIME, obj.P.Depth, Plot=true, PlotAxes=ax);
```

Reference: [[Training-and-Online-Analysis]], [[Psychophysics-Framework]]

<br>

---

<br>

## Session control

### gui.components.SessionGate

![gui.components.SessionGate](images/components/SessionGate.png)

*Both states of the same button: armed and waiting on top, and below it the status line it becomes once the session is released.*

**Purpose.** Hold a session at a **Begin Experiment** button until the operator is actually at the rig. The syringe line has to be purged, the animal placed, the headstage seated — none of which is done by the time `RunExpt` starts the trial loop.

**Implementation.** The button and the wait are **two calls in two places**, and this is the part to get right:

```matlab
function obj = MyGUI(RUNTIME, options)
    arguments
        RUNTIME (1,1)
        options.WaitForBegin (1,1) logical = true
    end
    obj@gui.BehaviorGUI(RUNTIME, Name='My Task');
    if options.WaitForBegin
        obj.waitForSessionGate();   % <- the hold, in the CONSTRUCTOR
    end
    if nargout == 0, clear obj; end
end

function build(obj, fig)
    g = uigridlayout(fig, [2 1]);
    obj.add('gui.components.SessionGate', g);          % <- the button, in build
end
```

The wait cannot go in `build`: `build` runs from inside the base constructor, before the figure is shown, so blocking there would hold the session at a window nobody can click. Blocking in the constructor works because `RunExpt` builds the behavior GUI from the PsychTimer's `StartFcn` — `start()` does not return until that callback does, and a timer will not fire its `TimerFcn` during another of its own callbacks, so the whole trial loop is held without the runtime knowing a gate exists. The wait `pause`s rather than spins, so the pump panel's readout, its port picker and its manual controls all keep working while the operator primes the line.

Pressing the button **retires** it into a status line — `Experiment Running`, `Preview Running`, or `Session Complete` — in the space it already occupies. Removing it would reflow the layout mid-session; merely greying it would leave the operator unable to tell a record run from a preview, and someone who cannot see that a run is a preview will believe data is being saved. `attachRuntime` (which `add` does for you, per the spec) catches up when a run starts without a press, so a script never leaves an armed button in front of a running trial loop.

`waitForSessionGate` returns immediately when the GUI has no gate, and in `ReviewMode` — a review has no session to hold, and blocking would hang [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]] inside `feval`.

Reference: [[gui.components.SessionGate Class Reference|gui.components.SessionGate-Class-Reference]], [gui_SessionGate.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SessionGate.md); worked example in [PumpBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/syringepump/PumpBehaviorGUI.m).

<br>

---

### gui.components.RegenerateTrial

![gui.components.RegenerateTrial](images/components/RegenerateTrial.png)

*Both states of the same button, with the gesture that separates them. It is washed out and inert until Ctrl+Alt+Shift are all held, and full amber and live while they are.*

**Purpose.** Re-arm the trial the rig is holding. One press dispatches the pending trial again from the top — `isRandom` parameters draw fresh values, `Expression`s are re-evaluated against whatever the operator has since committed, and the hardware is reset and re-triggered. A stimulus delay that came out wrong gets another draw without waiting for the next trial.

**Implementation.** A press is [`epsych.Runtime.dispatchNextTrial`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Runtime/dispatchNextTrial.m), the same call the trial loop makes at every trial boundary, so the redraw is `hw.Parameter.set.Value` doing what it always does. The button is live only while a session is running — Preview *or* Record — and its enable state **follows `ModeChange`** rather than being read at construction, because a behavior GUI is built from the PsychTimer `StartFcn`, before `RunExpt` broadcasts the mode. A review never arms it.

**It is dead until Ctrl+Alt+Shift are all held**, and dies again the moment one is released. That combination is not arbitrary: `gui.components.Parameter_Update` already uses Ctrl+Alt+Shift held-while-clicking to mean "commit now", so the gesture is not new to an operator. The gate is re-checked inside `regenerate` and not only in the button's `Enable`, so a script or a stale enable state fails closed. `RequireArming=false` removes the requirement.

> ⚠️ **Once armed it interrupts the trial in progress and asks nothing further.** There is no dialog and no undo. The component cannot tell an intertrial interval from an animal part way through a response, and the reset and new-trial triggers go out either way — the trial restarts under the subject. The `DATA` record is assembled at completion, so a regenerated trial is recorded with the **last** dispatch's values; since redrawing a randomized parameter is the usual reason to press the button, the record may no longer describe what the subject first heard. `TrialIndex` deliberately does not move — one trial, one record, so a session never counts trials the subject never saw — which is exactly why nothing downstream can see that it happened. Every press is written into `RUNTIME.NOTES` tagged with the box, and that note, reaching the data file through the `Info` variable every saving function writes, is the only trace it leaves.

**It does not re-run the trial selector.** Selecting is where a paradigm's state moves: a staircase steps, a catch hazard climbs, a queued reminder is consumed. Re-running the selector to redraw a delay value would silently advance the schedule. `Reselect=true` asks for a selector pass as well, for a paradigm whose selector is where the trial's values are actually made — safe only because every [[epsych.TrialSelector|epsych.TrialSelector-Class-Reference]] must already tolerate being called more than once for one trial.

The dispatch itself is the public static `gui.components.RegenerateTrial.redispatch(RUNTIME, subjectIdx, ...)` — no arming, an optional `Reason` for the note, and a refusal logged and returned as `false` rather than thrown — which `gui.components.PhaseSelector` calls after every load that changed something during a run, so a loaded phase reaches the held trial at once rather than at the next boundary.

```matlab
obj.add('gui.components.RegenerateTrial', row);   % amber by default; keep it clear of the trigger buttons
```

The button paints itself amber rather than the neutral grey of the controls around it, and it is **not** on the [[Behavior GUI Builder|Behavior-GUI-Builder]] palette — that builder exists for operators assembling a GUI without writing code, who are exactly the people who should not be given this button by accident. It is also the one helper with no key chord: holding the three modifiers *is* its key handling, and a chord that fired it outright would undo the arming it exists to impose.

Reference: [[gui.components.RegenerateTrial Class Reference|gui.components.RegenerateTrial-Class-Reference]], [gui_RegenerateTrial.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_RegenerateTrial.md)

<br>

---

### gui.components.PhaseSelector

![gui.components.PhaseSelector](images/components/PhaseSelector.png)

*A phase is selected but not yet applied, so **Load** has turned amber and grown a `*`. The dropdown names each phase with the version of the protocol it was captured from — `(v104.260908)` here.*

**Purpose.** Move an animal between training stages without editing the protocol. A phase is a protocol file (`.eprot`) holding a set of parameter values; loading one applies those values to the live session.

**Implementation.** Scans `PhasePath` for phase files and lists them, each followed by the protocol version stored in the file. That is the version of the *protocol the phase was captured from* — saving a phase never mints one — so a folder reading `v103, v103, v101, v103` says at a glance which stage was last captured from an older protocol; a phase with no version is listed undecorated. The label and the value are deliberately different: `Items` carries the decorated names, `ItemsData` the bare ones, so `h_PhaseSelect.Value` is always the phase name and nothing that selects by name is affected. Selecting one does **not** load it — it prints the parameter changes the phase *would* apply to the command window and stages the Load button (amber, `Load *`), so the operator can check before committing. Beside Load, **Parameters...** opens a modal table (`gui.selectPhaseParameters`) choosing which of the phase's parameters the next Load applies, with editable values where a parameter runs one fixed value; the answer is kept, tied to the file *and* its modification time, until Load consumes it, so a phase re-saved in between makes Load refuse rather than silently apply what was unchecked. Everything else — **Save Current Parameters as Phase...**, **Change Phase Directory...**, **Rescan**, **Always Choose Before Loading**, and **Update Selected / All Phases to Session Protocol...** (which rewrites a phase saved under an older protocol version so it keeps its values but takes the protocol's structure) — is on one right-click menu every part of the component shares. A missing or empty phase directory is a normal state, not an error: the component builds with an empty list and explains where it looked, so host GUIs should create it unconditionally rather than gating on `isfolder`.

**During a run, a load that changed anything re-dispatches the held trial** (`gui.components.RegenerateTrial.redispatch`), since that trial was dispatched with the previous phase's values — which interrupts a trial in progress exactly as the regenerate button does, and is noted in the session log. `RegenerateOnLoad=false` turns it off. Only the buttons consult the kept selection or `SelectParametersOnLoad`; a scripted `loadPhaseParameters` never blocks on a modal dialog or inherits an operator's pending choice.

```matlab
ps = obj.register(gui.components.PhaseSelector(obj.RUNTIME, 'D:\epsych_files\phases'));
ps.createGUI(pnl);
```

Reference: [[Parameter-Files-and-Phases]], [PhaseSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/PhaseSelector.md)

<br>

---

### gui.AdaptiveTraining

![gui.AdaptiveTraining](images/components/AdaptiveTraining.png)

*Over a copy of the session's `Depth`, with the paradigm's own step sizes — 6 dB up on a miss, 2 dB down on a hit — and the parameter's own −40 to 0 dB limits, after twenty simulated outcomes (a reviewed session's parameters are read-only, and this window writes). The **Next** line previews both possible steps from the current value; the maximum appears as a dashed line because the track came near it.*

**Purpose.** Operator-facing control of progressive training: how far to step up and down, on which outcomes, and the floor and ceiling the value is clamped to — with the history of where the rule has taken the parameter. Called `gui.StaircaseTraining` before it grew value spaces.

**Implementation.** Wraps one `hw.Parameter`. The step rule itself is a pure static, `gui.AdaptiveTraining.stepValue`, so it can be tested — or reused — with no figure. The rule can be taken in four **value spaces** (`ScaleType`: linear, logarithmic, power, piecewise), all calibrated so that `StepUp`/`StepDown` mean parameter units *at the reference value*; switching space therefore changes how a ladder spreads out, not how big it is where it already works. The space and the `≥`/`≤` edit limits live under a collapsed **Advanced** section whose open state is remembered per rig; the rule settings deliberately are not, since a remembered regime would change how a subject is trained without anyone choosing it. The preview line is refreshed after every step and never by reading the device.

Embed it with `Parent=`, or omit that and it creates and owns its own always-on-top window (remembering the position). It opens over a parameter with an empty `Value` and waits for the first one rather than failing. The runtime side of the contingency is [`gui.eval_adaptive_training_mode`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/eval_adaptive_training_mode.m), which suspends `isRandom` for the duration.

```matlab
G = gui.AdaptiveTraining(p, MinValue=400, MaxValue=4000, StepUp=100, StepDown=50, ...
    ScaleType="logarithmic", ScaleReference=400);
G.updateParameter("down");   % what the training listener calls after a hit
```

Reference: [AdaptiveTraining.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/AdaptiveTraining.md), [[Training-and-Online-Analysis]]

<br>

---

### gui.components.SyringePump

![gui.components.SyringePump](images/components/SyringePump.png)

*Over a connected pump: dispensed volume and pump status on top, the port row, the four settings — diameter, rate, direction, and the TTL-trigger enable — and the manual buttons. Every one of those parts can be hidden individually.*

**Purpose.** Hands-on control of the reward pump from the behavior GUI — how much it has dispensed, what syringe is loaded, how fast it runs, and Start / Stop / Zero for priming a line or hand-rewarding between trials. The only component here that can own a hardware connection of its own rather than borrowing the session's.

**Implementation.** Wraps an [`hw.NE1000`](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_NE1000.md). Its source is polymorphic like the display components, but in an unusual direction: given an `epsych.Runtime` it adopts the first `hw.NE1000` among the protocol's interfaces, and given `[]` — or a runtime with no pump — it **constructs an offline interface of its own** and offers a port to connect on. That is what keeps a behavior GUI opening against a hardware-free runtime (the pre-flight self-test launches it that way), and what makes the panel usable standalone for priming a line before any session exists. A panel only deletes the interface on teardown when it created it.

Its own timer polls the volume accumulators and status at 4 Hz, through a single cached `DIS` round trip. Settings write through immediately — `p.Rate = 1.2` moves the control *and* the pump — and a write the pump refuses (a diameter change while running, a rate out of range for the syringe) tints the control and explains itself on the status line rather than throwing out of a callback.

Two behaviors worth knowing. `Sections` picks which parts appear, and hiding is only hiding: a hidden control keeps its bindings and is still settable from the right-click **Set Value** menu. And the panel puts the interface into the units it displays (`RateUnits`, mL/min by default, and changeable from the right-click **Units** menu) rather than converting into them, because the pump's command grammar allows only four digits and a decimal point — it relabels the `Rate` parameter to match, so the trial table and any monitor showing it stay honest.

> ⚠️ **The pump panel changes the interface's units rather than converting into them.** `RateUnits` relabels the `Rate` parameter itself, so a protocol column writing `Rate` means those units too — which is why a units change is refused while the pump is running. It is also the one component that will construct its own hardware interface when the session has no pump, so the behavior GUI still opens.

Preferences follow this page's rule with one twist: what the *operator* changes (layout, port, diameter, rate, direction) is remembered per `PreferenceTag`, but what a *paradigm* sets from code is not — that is the paradigm's to reassert. Which is why the options carry no defaults in the `arguments` block: an option nobody passed is *absent*, so the saved configuration can fill it in.

```matlab
obj.add('gui.components.SyringePump', pnl);                                    % finds the session's pump
obj.add('gui.components.SyringePump', pnl, Sections=["Volume" "Status" "Triggers"], Rate=1.5);
```

Reference: [gui_SyringePump.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SyringePump.md), [[Video-and-Peripherals]]

<br>

---

### gui.components.Notes

![gui.components.Notes](images/components/Notes.png)

*The panel form — a log of what has been typed, an entry line, and the commit button beside it — with the one-button form at the lower right. Three notes across a session: one before the first trial, one at trial 18, one at trial 44.*

**Purpose.** The rig notebook, in the window the operator is already watching. Type a line, tap `Enter`, and it is committed to the log and **saved with the session's data** — the ear plug that slipped, the bottle that ran dry, the reason trial 60 looks wrong. Anything worth writing on a sticky note usually belongs here instead, where it arrives in the data file attached to the trial it was about.

**Implementation.** Each line is stamped with the **completed trial count**, not just a clock: `[T042 00:17:05] ear plug slipped`. The trial index is the axis the data is already on, where a wall-clock time has to be reconciled against the session's start before it means anything — the clock is carried in the record regardless, so nothing is lost.

The component **stores nothing**. Notes live in an [`epsych.SessionNotes`](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_Notes.md) store on the runtime (`RUNTIME.NOTES`), which is what lets any number of views — an embedded panel, its pop-out, a second GUI — stay in step through the store's `NotesChanged` event, and what lets a paradigm callback or a script add one with `RUNTIME.NOTES.add('water bottle refilled')`. It is also how the notes reach a file without any saving function being edited: `epsych.SessionSnapshot.forSubject`, the one line every saving function already calls, folds them into `Info` (see [[Data-and-Save-Functions]]).

They also survive a crash. Every commit rewrites the *whole* log into the session journal under one record name, and the journal reader keeps the last record of a name — so a recovered session has the newest complete log rather than fragments to reassemble.

The log box fills whatever row the layout gives it (a `'1x'` row gets a full-height log, a fixed 90 px row a three-line one), so there is no size to set. It is **read-only until the right-click *Editable* is ticked**, remembered per GUI: the log is a record, and making it typeable is a deliberate act. Once it is, hand-edited text wins — the store keeps what the operator typed verbatim, a line whose stamp is gone parses as `Trial = NaN` rather than being dropped, and `Info.NotesEdited` tells a later reader which of the two versions is the operator's own.

Notes are **session-wide by default**, since there is one behavior GUI per session rather than one per subject. `Subject=i` tags a note to one animal on a multi-box rig, and a tagged note is filtered into that subject's file alone.

```matlab
obj.add('gui.components.Notes', g);                                       % the panel; fills its row
obj.add('gui.components.Notes', g, TimeStamp="clock", Subject=2);         % wall clock, tagged to box 2
obj.add('gui.components.Notes', toolRow, ButtonOnly=true);                           % no room for a log? one button
```

> 💡 **`ButtonOnly` is the form to reach for when the layout is full.** `ButtonOnly=true` builds a single button whose click opens a full notes panel in a window of its own — over the same store, so it shows every note the session has, and anything typed there is saved exactly as an embedded panel's would be. The window remembers where it was put, pins on top, raises rather than duplicating, and closes with the GUI that owns the button.

In [[a reviewed session|Running-a-Session]] the entry line is disabled and *Editable* is refused: what a review shows is the record the file was saved with, and there is nothing left to write to.

Reference: [gui_Notes.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_Notes.md), member references [[gui.components.Notes Class Reference|gui.components.Notes-Class-Reference]] and [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]]

<br>

---

<br>

## Window tools

Not displays but window chrome: the keyboard processor behind a GUI's shortcuts, a toolbar that opens the displays above in windows of their own, and a button that copies the whole window to the clipboard. All three are optional — a GUI that never asks for them behaves exactly as it did before they existed.

### gui.KeyBindings

![gui.KeyBindings](images/components/KeyBindings.png)

*The shortcut list `Ctrl+Shift+?` opens, from a GUI that binds two subject-response arrows and then adds an Update button, a Screen Capture and a Notes button. The arrows still work, which is the entire point of the class — before it, the last component to claim the figure won.*

**Purpose.** The keyboard-command processor a behavior GUI owns as `obj.Keys`. A MATLAB figure has exactly **one** `WindowKeyPressFcn` slot, and three parties used to claim it by assignment: `gui.components.Parameter_Update` outright, `gui.components.RegenerateTrial` by chaining and re-installing on every `ModeChange`, and the subclass itself. Last write won, silently — [`TwoAFCBehaviorGUI`](https://github.com/dstolz/epsych2/blob/master/examples/two_afc/TwoAFCBehaviorGUI.m) wired its arrow keys and then called `addUpdateButton`, which left the keys its own tooltips advertised dead.

**Implementation.** The class owns both key slots for the GUI's figure and hands out bindings instead. `gui.BehaviorGUI` constructs one *before* `build` and re-claims the slot *after* it, so a component that assigned the callback during `build` is chained rather than thrown away — and a chained handler is called with the figure as its source, as MATLAB itself would. It owns the slot rather than using `addlistener` because listeners compose but leave the `Fcn` slots a live clobber surface with no defined order; owning it is also what lets the class *notice* a foreign claim and chain it for unbound keys.

A component built without a `KeySource` joins the figure's dispatcher through `gui.KeyBindings.getOrCreate(fig)` rather than claiming the slot for itself. That matters: two components that each claimed and chained the slot could chain *each other* and recurse to the recursion limit on every keystroke, which is why neither `gui.components.Parameter_Update` nor `gui.components.RegenerateTrial` keeps hook machinery of its own any more.

A chord is the **whole modifier set** — `ctrl+shift+r` does not fire `ctrl+r` — normalized to one canonical spelling, so `Ctrl+Shift+R`, `shift+ctrl+r` and `control+shift+r` are one binding (`command` means `ctrl`, `numpad3` answers as `3`, `?` and `/` are both `slash`). A **duplicate errors** rather than warning: bindings are written in code, so a collision is a paradigm bug, and failing at the first run beats leaving one of the two commands quietly dead. A bare modifier press is *state*, never looked up as a chord — otherwise holding Ctrl to arm something would also fire whatever `ctrl` was bound to.

**Bindings are code, not operator preference.** Nothing here is persisted and there is no rebinding UI. `showHelp` — `Ctrl+Shift+?` or `F1` — is the only place the set is visible.

```matlab
obj.Keys.bind('leftarrow', @() obj.respondSide(0), ...
    Description='Respond LEFT', Group='Subject response');
```

`Owner=` ties a binding to a component so it dies with it, and dispatch is suppressed in a review unless a binding asks for `EnableInReview` — defence in depth over the components' own gates. The helpers that ship a default chord take `KeyBinding=`:

| Helper | Default chord | Action |
|---|---|---|
| `addUpdateButton` | `Ctrl+Enter` | Commit pending parameter edits |
| `gui.components.ScreenCapture` | `Ctrl+Shift+C` | Copy the window to the clipboard |
| `gui.components.Notes` | `Ctrl+Shift+N` | Jump to the notes entry |

`KeyBinding='none'` drops one and any other chord replaces it — `add` consumes that option. `SessionGate`, `SyringePump` and `RegenerateTrial` deliberately declare **none** — those start a session dispatching trials, move a syringe, or interrupt the trial in progress.

> ⚠️ **A shortcut that seems dead is usually a focused text field.** A uifigure delivers no window key event while an edit field or text area has focus — which is also what stops a chord firing while the operator types a note. Click the background first. Separately, a modifier released while another window has focus is not noticed until the next keystroke in this one.

Reference: [[gui.KeyBindings Class Reference|gui.KeyBindings-Class-Reference]], [gui_KeyBindings.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_KeyBindings.md)

<br>

---

### gui.components.ComponentToolbar

![gui.components.ComponentToolbar](images/components/ComponentToolbar.png)

*The toolbar across the top of a small behavior GUI. Two tools on the left are **lazy** entries declared in `build` — a session-performance panel and a parameter monitor the GUI never shows — and after the separator come **Parameter Scatter** and **Upcoming**, discovered automatically because the two components below adopt `gui.PopOut`.*

**Purpose.** One place an operator can find every separate window the GUI can open, without knowing which display to right-click. It also lets a paradigm offer a display it does *not* put on screen at all.

**Implementation.** `obj.add('gui.components.ComponentToolbar', fig)` at the **top** of `build` makes a `uitoolbar` on the figure. Entries come in two kinds, differing in who owns the window:

| | automatic | lazy |
|---|---|---|
| Comes from | any [`gui.PopOut`](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md) component `register`ed in `build`, plus the psych object | `addLazyComponent(name, factory, ...)` |
| Exists before the first click | yes, embedded in the GUI | no — the factory runs on the click |
| Closing the window | deletes the pop-out instance | deletes the component; the next click builds a fresh one |
| Position remembered under | `<GUITag>_<Class>_PopOut` | `<GUITag>_<Name>_Tool` |

Calling it first and still getting the components registered afterwards is the point: the automatic list is collected **once `build` has returned**, not when the toolbar is made. A lazy entry is what you want for a display that is only occasionally wanted, because constructing a `gui.components.Parameter_Monitor` starts a polling timer and a `gui.components.ParameterScatter` attaches listeners the moment they exist — a declared one costs nothing until it is clicked.

Tools are labelled by the name the component was registered under, and otherwise by its class name split at camelCase. `Style="toggle"` shows which windows are open and closes one when its pressed tool is clicked — it decides from whether the window is *actually* open rather than from the state the click just set, so a window opened from a right-click menu still closes on one click. Icons come from [`gui.toolbarIcon`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/toolbarIcon.m), keyed by the class name lowercased with underscores removed; a component with no glyph of its own falls back to the generic two-window icon rather than failing to appear.

```matlab
function build(obj, fig)
    tb = obj.add('gui.components.ComponentToolbar', fig);                      % first, before anything else
    tb.addLazyComponent('Performance', ...
        @(c) gui.components.SessionPerformance(obj.RUNTIME, c), ...
        Icon='sessionperformance', WindowSize=[420 260]);
    ...
    obj.register(gui.components.ParameterScatter(obj.RUNTIME, uipanel(g)));       % -> "Parameter Scatter"
    obj.register(gui.components.NextTrial(obj.RUNTIME, uipanel(g)), 'Upcoming');  % -> "Upcoming"
end
```

> ⚠️ **A lazy factory gets a `uipanel`, not a layout cell.** Components that place themselves with normalized `Units` warn inside a `uigridlayout`, so the container handed to the factory is a borderless panel filling the new window. Give the component its own `PreferenceTag` there too, or it falls back to the window's `Tag` and reads as a different component each session.

Reference: [gui_ComponentToolbar.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ComponentToolbar.md), [gui_PopOut.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md)

<br>

---

### gui.components.ScreenCapture

![gui.components.ScreenCapture](images/components/ScreenCapture.png)

*Both forms of the same button: icon-only, as `obj.add('gui.components.ScreenCapture', row)` gives it, and labeled with `Text='Screenshot'`.*

**Purpose.** One click puts a picture of the whole window — controls, plots, panels and all — on the system clipboard, ready to paste into a notebook entry, a slide, or a message to whoever is asking what the rig is doing. Nothing is written to disk that outlives the click.

**Implementation.** The capture is `exportapp`, because it is the only one that includes UI components: `print` and `copygraphics` render the axes alone, which is not what an operator means by a picture of the window. `exportapp` renders offscreen, so an obscured, minimized, or partly offscreen window still copies correctly. The image reaches the clipboard through .NET (`System.Windows.Forms.Clipboard.SetImage`) because MATLAB's own `clipboard()` is text-only — which is what makes the full-window form Windows-only; elsewhere the button falls back to `copygraphics` and logs which of the two happened.

Because the clipboard gives no feedback of its own, the camera swaps for a green check for `FlashDuration` seconds and the tooltip says what happened. A failed capture is logged and flashes a red error glyph with the reason, never throwing: a screenshot must not take a running experiment's GUI down with it. `Target=` points the button at a different figure, and `copyToClipboard()` is callable from code, so a paradigm can capture at the end of every block and log whether it worked.

```matlab
obj.add('gui.components.ScreenCapture', row);                     % icon-only, in the trigger-button row
obj.add('gui.components.ScreenCapture', row, Text='Screenshot');  % labeled
```

Reference: [gui_ScreenCapture.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ScreenCapture.md)

<br>

---

<br>

## The gui.BehaviorGUI helpers themselves

![The gui.BehaviorGUI layout helpers](images/components/BehaviorGUI_Helpers.png)

*Everything here came from the base-class DSL: `addButton` twice across the top (rotating accent colors, prefix stripped from the label), `controlColumn` + two `addControl` + `addUpdateButton` on the left, and `add('gui.components.Parameter_Monitor', ...)` on the right.*

`controlColumn` is worth calling out because its output looks like a bug the first time: it is a titled panel wrapping a **scrollable, fixed-row grid**, so a column with two controls in it has empty space below them. That is deliberate — rows keep their height as you add controls, and the column scrolls instead of squashing them.

See the helper table in [[Building-a-Behavior-GUI]] for the full signatures.

<br>

---

<br>

## Also in the package

Present and usable, but without a place in the gallery above:

| Component | Note |
|---|---|
| `gui.ParameterDebugger` | A window of its own rather than a component: every parameter the protocol defines, read and written on demand. The counterpart to `gui.components.Parameter_Monitor` above — it polls nothing, so it can sit open beside a running session. See [[Running-a-Session]] |
| `gui.ParameterTracker` | The debugger's companion window, opened from it with **Track Selected** (`Ctrl+T`): scalar parameters plotted against time, one colour each. It *does* poll — its own timer, an operator-set rate (0.1–20 Hz), and a Pause button — which is why it is a separate window rather than part of the debugger. See [[Running-a-Session]] |
| `gui.components.MicrophonePlot` | Live plot of one numeric parameter on a lightweight timer, paused automatically when the interface drops below active |
| `gui.components.Triggers` | Table of TDT trigger tags with click-to-fire. Built on `RUNTIME.TDT.triggers` and the ActiveX handles — TDT only |
| `gui.GenericTimer` | Thin `timer` wrapper tied to a figure's lifetime; what several components above use internally |
| `gui.PopOut` | Abstract mixin, not a widget. Adopt it (`createPopOut_`, `popOutHostContainer_`) to make your own component poppable |
| `gui.BasicGUI` | A whole auto-built protocol-driven window — a tab per interface, a panel per module, a control per parameter. For exercising a protocol before writing a real GUI |
| `gui.SelfTest` | The pre-flight diagnostics window; see [[RunExpt-SelfTest]] |
| `gui.Helper` | Shared utilities rather than a component. `timed_color_change` — the flash a control shows on an outside change — runs off one shared timer instead of a timer created and deleted per control per flash |
| `gui.SessionBrowser`, `gui.ParameterDefaultsEditor` | Windows opened from the Subjects window rather than from a behavior GUI: one subject's saved sessions over `epsych.SessionFiles` (refused while a session runs, since listing reads every file on the trial loop's thread), and one membership's per-subject parameter defaults. See [[GUI-Framework-Internals]] |

<br>

---

<br>

## See also

- [[Building-a-Behavior-GUI]] — assembling these into a working GUI
- [[Behavior GUI Builder|Behavior-GUI-Builder]] — placing them on a canvas instead, and exporting the class
- [[Generating a Behavior GUI with AI|Generating-a-Behavior-GUI-with-AI]] — having a model draft the assembly, and checking it
- [[GUI-Framework-Internals]] — the registry, listeners, and lifecycle underneath
- [[Parameter-Files-and-Phases]] — the parameter widgets in operator terms
- [[Training-and-Online-Analysis]] — the analysis components in session terms
- [[Runtime-and-Events]] — the `NewTrial` / `NewData` / `ModeChange` events they all subscribe to
- [documentation/gui/](https://github.com/dstolz/epsych2/tree/master/documentation/gui) — per-component reference docs in the repository
