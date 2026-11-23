# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> Building a Behavior GUI

This page shows a lab member how to build a custom behavior GUI for their task: subclass `gui.BehaviorGUI`, lay out your controls in one method, and let the base class handle everything else. Internals of the framework are in [[GUI-Framework-Internals]].

> 🖱️ Prefer not to write the code at all? [[Behavior GUI Builder|Behavior-GUI-Builder]] is a drag-and-drop window that produces this same subclass: load a protocol, drag components onto a grid, export the class. The output calls the same helpers documented below, so a builder-made GUI is a fine starting point for hand edits.
>
> 🤖 Prefer to have an AI assistant draft it? [[Generating a Behavior GUI with AI|Generating-a-Behavior-GUI-with-AI]] is the same destination by a third route — which files to give the model, a worked prompt, and a headless check to run before the GUI touches an animal. Read this page first; you still need to know what the widgets do.

## Table of contents

- [The idea](#the-idea)
- [Start from the example](#start-from-the-example)
- [Attaching the GUI to a session](#attaching-the-gui-to-a-session)
  - [If your code predates the rename](#if-your-code-predates-the-rename)
- [Placing components](#placing-components)
  - [The short names that survive](#the-short-names-that-survive)
  - [The stock components](#the-stock-components)
  - [Adding a component of your own](#adding-a-component-of-your-own)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Event hooks](#event-hooks)
- [What the base class does for you](#what-the-base-class-does-for-you)
- [A worked subclass](#a-worked-subclass)
- [Common additions](#common-additions)
- [Going deeper](#going-deeper)

## The idea

Your experiment already has "knobs" (parameters — `hw.Parameter` objects for timing, levels, triggers) and "signals" (events — `NewTrial`, `NewData`, `ModeChange`). A behavior GUI is just a clean way to edit the knobs and display the signals. The base class `gui.BehaviorGUI` owns everything a paradigm GUI needs besides its layout:

- single-instance enforcement (opening the GUI twice replaces the old window)
- figure creation with saved window position
- runtime event listeners with per-trial hooks
- a teardown-guaranteed component registry (no leaked listeners or timers)
- automatic wiring of the "Update Parameters" commit button

A subclass implements one required method — `build(fig)` — and optionally overrides a handful of hooks.

## Start from the example

Copy [examples/customgui/ExampleBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/customgui/ExampleBehaviorGUI.m) and rename it. You can launch it immediately, without any hardware, via [examples/customgui/run_example.m](https://github.com/dstolz/epsych2/blob/master/examples/customgui/run_example.m).

![ExampleBehaviorGUI](images/ExampleBehaviorGUI.png)

*`run_example` — the template running against a software-only runtime, before any trials. The component toolbar runs across the very top (four tools: the declared **Performance** panel, then the three displays below it); under it the two trigger buttons and the camera button that copies this window to the clipboard; then a column of staged parameter controls with its commit button (idle, so it reads **Nothing to Update**), a polled monitor table, a scatter plot, and a staircase plot — both empty until trials arrive. Every widget here comes from one of the helpers in the table below.*

A minimal working subclass:

```matlab
classdef MyTaskGUI < gui.BehaviorGUI
    methods
        function obj = MyTaskGUI(RUNTIME)
            obj@gui.BehaviorGUI(RUNTIME, Name='My Task', DefaultPosition=[100 100 1100 650]);
            if nargout == 0, clear obj; end
        end
    end

    methods (Access = protected)
        function build(obj, fig)
            g = uigridlayout(fig, [2 2]);

            % Trigger buttons across the top
            row = uigridlayout(g, [1 4]);
            row.Layout.Row = 1; row.Layout.Column = [1 2];
            obj.addButton(row, 'DropPellet', Text='Pellet');
            obj.addButton(row, '~TrialDelivery', Text='Deliver Trials');

            % Editable parameters, one line each, plus a commit button
            col = obj.controlColumn(g, Title='Trial Controls', Row=2, Column=1);
            obj.addControl(col, 'ITIDur', Text='Intertrial Interval (s)');
            obj.addControl(col, 'Depth',  Text='Modulation Depth (%)');
            obj.addUpdateButton(col);

            % Live read-only display
            p = uipanel(g, 'Title', 'Monitor');
            p.Layout.Row = 2; p.Layout.Column = 2;
            obj.add('gui.components.Parameter_Monitor', p, {'InTrial','RespCode'}, pollPeriod=0.5);
        end

        function onNewData(obj, src, event)
            % runs after every completed trial
        end
    end
end
```

No destructor, no close callback, no listener plumbing, no `isfield` guards. Parameter names that do not exist in the loaded protocol are skipped silently, so one build method can serve protocols with differing parameter sets.

> 🔑 **A subclass writes `build(fig)` and nothing else is mandatory.** The base class owns single-instance enforcement, the figure and its saved position, the three event listeners, the component registry, and the Update Parameters wiring. Every hook besides `build` is optional.

> ⚠️ **Unresolved parameter names are skipped silently, by design.** That is what lets one `build` method serve protocols with different parameter sets — and it also means a typo in a parameter name produces a missing widget, not an error. The GUI must tolerate a runtime with no interfaces at all: the pre-flight self-test launches it that way.

## Attaching the GUI to a session

`epsych.RunExpt` launches the configured behavior GUI at session start as `feval(FUNCS.BehaviorGUI, RUNTIME)` — one input, no outputs, opens a window. A `gui.BehaviorGUI` subclass satisfies this contract automatically as long as its constructor accepts the runtime and forwards it to the base.

To point a session at your class, name it on the **project** that runs it: **Subjects → Subjects & Projects**, then **Project → Edit Project...** and the **Behavior GUI** field. Committing that project's animals into a session is what puts the name on `FUNCS.BehaviorGUI`, so a rig alternating between two paradigms picks up the right GUI from the animals it is running rather than from a per-rig setting. See [[Subjects-and-Projects]] for the three states — inherit, none, or a named GUI.

> 🔑 **The behavior GUI is named on the project, not on the rig.** Committing that project's animals is what sets `FUNCS.BehaviorGUI`, so a workstation alternating between paradigms gets the right GUI from the animals it is running. Only one behavior GUI runs per session.

### If your code predates the rename

This base class was called `gui.BoxGUI` until August 2026, and the session field
was `FUNCS.BoxFig`. **The deprecation shim has since been removed**: `gui.BoxGUI`
no longer exists, so a subclass of it fails to construct. Two edits fix it:

- Change the superclass to `gui.BehaviorGUI` and any `FUNCS.BoxFig` reference to
  `FUNCS.BehaviorGUI`, then point the project's **Behavior GUI** field at the
  class name.
- Change any `isa(x, 'epsych.Helper')` type check to `isa(x, 'epsych.EventHub')` —
  the event broadcaster was renamed at the same time, and no alias could cover a
  type check.

The stock choice is `ep_GenericGUI`, a small `gui.BehaviorGUI` subclass that auto-discovers all parameters — worth reading as a second reference ([runtime/guis/@ep_GenericGUI](https://github.com/dstolz/epsych2/tree/master/runtime/guis/@ep_GenericGUI)). A name that is not on the path yet is still accepted, so you can register the GUI with the project before you have finished writing it.

The GUI is created *after* the runtime timer starts, so parameters already carry live values when `build` runs. It must nonetheless tolerate a runtime with no interfaces — the pre-flight self-test launches it that way — which the base guarantees: `addControl`/`addButton` silently skip parameter names that do not resolve.

## Placing components

Every reusable component goes in with **one** method:

```matlab
h = obj.add('gui.components.NextTrial', pnl, FontSize=14);
```

`add` builds the class, wires it to the runtime, the analysis object or the key
bindings as the component's own `gui.ComponentSpec` says, and registers it for
teardown. It **never throws**: a component the session cannot support — a
parameter that does not resolve, an analysis that was never built — comes back
`[]` with a log line, which is what keeps a GUI opening against a runtime with
no interfaces.

Options are forwarded **verbatim**. An option you do not name is not passed at
all, so a component falls back to the operator's own saved preference rather
than a default nobody chose. Three names `add` consumes itself: `Variant`
(pick a non-primary variant of a class that declares several), `KeyBinding`
(replace or drop the default chord with `'none'`), and `RegisterName` (name
this instance for the toolbar and the pop-out memory).

A class from **outside the toolbox** works with no registration anywhere — its
constructor signature is enough:

```matlab
obj.add('mylab.RasterPlot', pnl, Channel=3);
```

### The short names that survive

| Method | Creates |
|---|---|
| `addControl(parent, param, ...)` | A `gui.components.Parameter_Control` widget bound to a parameter (by handle or by name; `~`/`!` trigger prefixes tolerated). Options include `Type` (default `'auto'`), `Text`, `autoCommit`, `BoundProperty`, `EnabledBy`/`DisabledBy`, and validation hooks. Unresolved names return `[]` quietly. See [[Parameter-Files-and-Phases]]. |
| `addButton(parent, param, ...)` | The Button **variant** of the same class: an auto-committing button. `~`-prefixed parameters become toggles, others momentary push buttons that fire `Parameter.Trigger`. |
| `controlColumn(parent, Title=, Row=, Column=)` | A titled panel with a scrollable fixed-row grid, ready for a stack of `addControl` calls. Layout, not a component. |
| `addUpdateButton(parent, KeyBinding=)` | A `gui.components.Parameter_Update` commit button, bound to **`Ctrl+Enter`** by default. Its watched controls are filled automatically after `build` with every registered non-trigger, non-autoCommit control — see [[Parameter-Files-and-Phases]] for the commit/reset workflow. |
| `addStaircasePlot(parent)` | Plots `obj.Psych`'s staircase track, reversals and threshold into a new `uiaxes` and returns the axes. A `psychophysics.Staircase` draws itself, so there is no component to register. |
| `addPopOutButton(parent, component, Text=)` | A button that opens one `gui.PopOut` component in a separate window. A component that is not poppable is skipped with a log message rather than an error. |
| `register(comp, name)` | Put a natively-constructed component in the teardown registry. |
| `defer(fcn)` | Queue a closure until the first `NewTrial`. |

### The stock components

| `add` line | Creates |
|---|---|
| `obj.add('gui.components.Parameter_Monitor', p, 'Parameters', {...}, pollPeriod=0.5)` | A polled table, text block, or lamp/label/gauge dashboard. Registered monitors stop polling when the session stops. |
| `obj.add('gui.components.NextTrial', p)` | The upcoming trial's parameters, refreshed on every `NewTrial`. |
| `obj.add('gui.components.SessionPerformance', p)` | Hit / false-alarm / abort rates, d', counts. See [[Training-and-Online-Analysis]]. |
| `obj.add('gui.components.History', p)` | A per-trial outcome table over `obj.Psych`. Returns `[]` when there is no analysis object. |
| `obj.add('gui.components.ParameterScatter', p, XParameter=…, YParameter=…)` | Any two recorded trial parameters. Driven by the runtime rather than an analysis object, so it works in a paradigm with none. |
| `obj.add('gui.components.OnlinePlot', p, Source=…)` | Live hardware activity — one trace per parameter, or per labelled bit of an RPvds bitmask bank. Makes a **classic** axes inside `parent`. `Source` is required in practice: left empty it returns `[]` and logs, rather than opening a list dialog in front of a starting session. |
| `obj.add('gui.components.BufferPlot', p, Buffers=…, SampleRate="auto")` | What is *inside* one or more buffer parameters, redrawn once per completed trial. It takes each buffer out of the trial record the runtime already read, so it costs the device nothing. Unlike OnlinePlot's source, an empty `Buffers` is a real answer — it auto-selects the session's `Buffer` parameters. |
| `obj.add('gui.components.PsychPlot', p)` | A psychometric curve over `obj.Psych`. It needs a **classic** axes, so pass a panel or grid cell and one is made inside it. |
| `obj.add('gui.components.SessionClock', p)` | Session and inter-trial elapsed time, wired to the runtime and started. It builds its own panel — place it with `c.PanelH.Layout.Row = 1`. The elapsed readouts stop with the session (Stop or Idle holds them; Pause does not), so after a run it says how long the session lasted. Right-click → *Reset Session Duration to 0* (or `c.resetSessionDuration()`) restarts only the session line and notes the reset. |
| `obj.add('gui.components.ElapsedTrialTimer', p)` | Time since the last completed trial. |
| `obj.add('gui.components.ModeIndicator', p)` | A lamp showing the session's run mode. |
| `obj.add('gui.components.SessionGate', g)` | A **Begin Experiment** button, for a rig that must not dispatch until the animal is placed. Pair it with `waitForSessionGate()` in your constructor — see below. |
| `obj.add('gui.components.RegenerateTrial', g)` | Re-dispatches the trial the rig is holding, so randomized parameters redraw and committed edits reach the hardware without waiting for the next trial. **Dead until Ctrl+Alt+Shift are all held** — and it **interrupts the trial in progress without asking**, so read its entry in [[Behavior GUI Components\|Behavior-GUI-Components]] first and keep it clear of the trigger buttons a mis-click can reach. |
| `obj.add('gui.components.SyringePump', p, Sections=…)` | A panel over the session's `hw.NE1000` reward pump — dispensed volume, port picker, syringe diameter, rate, direction, and manual Start / Stop / Zero. With no pump in the protocol it makes a standalone interface, so the GUI still opens. See [[Video-and-Peripherals]]. |
| `obj.add('gui.components.ComponentToolbar', fig)` | An icon toolbar across the top of the figure: one tool per display, opening it in a window of its own. Add it **first** in `build` — every `gui.PopOut` component registered afterwards still gets a tool, because the list is collected after `build` returns. `addLazyComponent(name, factory, ...)` on the returned toolbar declares a display the GUI does not show, built on first click. |
| `obj.add('gui.components.Notes', g)` | A note pad bound to **`Ctrl+Shift+N`**: an entry line over a log of everything typed, each line stamped with the trial it was typed on. The notes go into this session's store, which means they are **saved with the data** and journalled as they are committed. |
| `obj.add('gui.components.Notes', row, ButtonOnly=true)` | The same notes as a single button, for a GUI with no room for a log. It opens them in a window of its own, over the same store. |
| `obj.add('gui.components.ScreenCapture', row)` | A camera button bound to **`Ctrl+Shift+C`**. One click copies a picture of the whole window — controls and plots alike — to the system clipboard for a notebook entry. |

Each takes the options its own class documents; see [[Behavior GUI Components|Behavior-GUI-Components]] for what they do and how the operator configures them.

### Adding a component of your own

A component declares one static method, and `add`, the builder palette and its
code generator all read that one declaration:

```matlab
methods (Static)
    function s = getComponentSpec()
        s = gui.ComponentSpec();
        s.shape    = ["runtime","parent"];
        s.category = 'Displays';
    end
end
```

A class that declares nothing still works — the spec is inferred from the
constructor's argument *names* (`runtime`, `parent`, `fig`, `pObj`, `ax`, …),
which is what makes the `mylab.RasterPlot` line above need no registration.
Declaring one also puts the component on the [[Behavior-GUI-Builder]]'s
palette without a builder edit. See
[[gui.ComponentSpec Class Reference|gui.ComponentSpec-Class-Reference]].

By default, edits made in `addControl` widgets are *staged* (highlighted, not applied) until the operator clicks the **Update Parameters** button; pass `autoCommit=true` for immediate writes.

> ⚠️ **Anything you build outside `add` must go through `register`.** `add` registers what it creates; a component you construct yourself with its native API does not, and deleting the figure removes only its graphics — the listener or timer behind it leaks. `register(comp)` is what guarantees teardown, and it is why a subclass needs no destructor.

[[Behavior GUI Components|Behavior-GUI-Components]] shows each component on its own, with what it is for and how it is wired.

## Keyboard shortcuts

A figure has exactly **one** `WindowKeyPressFcn` slot, so a GUI whose components each claimed it silently lost whichever binding got there first. The base class owns that slot through `obj.Keys` — a [[gui.KeyBindings|gui.KeyBindings-Class-Reference]] built *before* `build` and re-claimed *after* it — and hands out bindings instead:

```matlab
function build(obj, fig)
    obj.Keys.bind('leftarrow',  @() obj.respondSide(0), ...
        Description='Respond LEFT',  Group='Subject response');
    obj.Keys.bind('rightarrow', @() obj.respondSide(1), ...
        Description='Respond RIGHT', Group='Subject response');
    obj.addUpdateButton(col);      % Ctrl+Enter — and the arrow keys still work
end
```

That last line is the point: binding a key and *then* calling a helper used to leave the key dead. Bind in any order now.

- A chord is the **whole** modifier set — `ctrl+shift+r` does not fire `ctrl+r` — and spelling is normalized, so `Ctrl+Shift+R` and `shift+ctrl+r` are one binding.
- A **duplicate chord errors** rather than warning. Bindings live in code, so a collision is a paradigm bug, and failing on the first run beats leaving one command quietly dead; `Replace=true` is the deliberate override.
- `Owner=` ties a binding to a component so it dies with it. `EnableInReview=true` opts a read-only command into an [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]], where dispatch is otherwise suppressed.
- **`Ctrl+Shift+?` or `F1` lists everything bound** — the only place an operator can see it, since nothing is persisted and there is no rebinding UI.
- `SessionGate`, `SyringePump` and `RegenerateTrial` deliberately declare **no** chord: they start a session dispatching trials, move a syringe, or interrupt the trial in progress.

> ⚠️ **A shortcut that seems dead is usually a focused text field.** A uifigure delivers no window key event while an edit field or text area has focus — which is also what stops a chord firing while the operator types a note. Click the background first.

## Event hooks

Override any of these protected methods (all optional except `build`):

| Hook | When it runs |
|---|---|
| `build(obj, fig)` | **Required.** Once, after the figure exists. |
| `createPsych(obj, RUNTIME)` | Before the figure. Return a psychophysics object (e.g. `psychophysics.Staircase(R, obj.P.Depth)`) or `[]`. When non-empty, `NewData` is listened on the psych object's `Events` hub, so the analysis has already processed the trial when `onNewData` runs. See [[Training-and-Online-Analysis]]. |
| `onNewTrial(obj, src, event)` | Every `NewTrial` event (a new trial begins). |
| `onNewData(obj, src, event)` | Every `NewData` event (a trial completed). |
| `onModeChange(obj, src, event)` | Every `ModeChange`; `event.NewMode` is an `hw.DeviceState`. The base stops registered monitors' polling on Stop before calling this hook. |
| `onFirstTrial(obj, src, event)` | Exactly once, at the first `NewTrial`. |
| `tf = deferDisplayWork(obj)` | Once, in the constructor. Return `true` to have the stock displays draw **after** the next trial has been dispatched instead of before it (default `false`). |

Hook errors are caught and logged, so a display bug never kills the runtime's event chain.

`onNewData` runs between one trial ending and the next starting — time the subject spends waiting. A history table and a few plots redrawn there are tens of milliseconds on every trial, so a GUI can ask for them to draw just after the next trial's `NewTrial` pulse instead:

```matlab
methods (Access = protected)
    function tf = deferDisplayWork(~)
        tf = true;
    end
end
```

Nothing the next trial depends on moves — analysis still recomputes before the next trial is chosen, and `onNewData` itself still runs at the same moment. The one change: code in `onNewData` that **reads a display** (a table's `Data`, a line's `YData`) sees the previous trial's drawing, so read the analysis object instead. Keep per-trial `vprintf` out of hooks and displays too — the log takes every level by default. [[Runtime Performance|Runtime-Performance]] has the numbers.

> 🔑 **A crash in your hook cannot take the session down.** Hook errors are caught and logged rather than propagated — which also means a hook that silently does nothing is worth checking in `.error_logs/` rather than assuming it never ran.

Inside hooks, `obj.RUNTIME` is the live runtime and `obj.P` is a struct of all parameters cached at construction (`RUNTIME.all_parameters(asStruct=true, includeTriggers=true)`), so `obj.P.Depth` is the `hw.Parameter` handle for `Depth`.

## What the base class does for you

Constructor sequence: single-instance replacement → cache `obj.P` → `createPsych` → create the `uifigure` → construct `obj.Keys` → `build(fig)` → re-claim the figure's key slot → wire the update button's watched controls from the registry → attach the three event listeners.

- **Single instance**: constructing a second GUI with the same `PreferenceTag` (defaults to the class name) saves the old window's position and tears the old instance down first.
- **Position persistence**: the window position is saved via MATLAB preferences on close and restored next launch; `DefaultPosition` applies only when nothing is saved. The **maximized state** is remembered too, so a GUI closed maximized reopens maximized — and a maximized window deliberately does *not* overwrite the saved position, because a maximized figure's `Position` reports the screen-filling bounds, so un-maximizing the reopened window restores the last normal size.
- **Teardown**: closing the figure routes through the base, which deletes the event listeners, every registered component in reverse order, the psych object, then the figure. Deleting a figure alone would only remove graphics — the registry is what prevents leaked listeners and timers. A subclass normally needs **no destructor at all**; if you own resources the registry cannot know about, add one and call `delete@gui.BehaviorGUI(obj)` at the end.

Constructor options: `Name` (figure title), `DefaultPosition`, `PreferenceTag`, and `Visible` (set `false` to build hidden, useful in tests).

## A worked subclass

[examples/detection_task/DetectionBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/DetectionBehaviorGUI.m) is the same base class with every hook used:

![DetectionBehaviorGUI at the end of a simulated session](images/DetectionBehaviorGUI.png)

*After 150 simulated trials. `createPsych` returned a `psychophysics.Detection`, so the d′ plot and the per-level table update themselves; `onNewTrial` writes the header line, `onNewData` the running tally, `onModeChange` the red **Mode: Stop**. The fourth panel, response latency against trial number, is not a hook at all — it is one line in `build`, `obj.register(gui.components.ParameterScatter(obj.RUNTIME, pnl, XParameter='Trial Number', YParameter='RT_ms', ColorParameter='Response'))`, the same "Common additions" pattern below. Run it yourself with `run_detection_session` — no hardware needed.*

A second worked subclass, [examples/first_experiment/FirstExperimentBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/first_experiment/FirstExperimentBehaviorGUI.m), goes one step further: it plays the **rig's** role too, scoring human button presses and completing trials through the real timer loop. [[First-Experiment-Behavior-GUI]] walks it; it is the pattern to copy when a GUI must run the trial contingency itself (a software-only rig, or piloting a task before the hardware exists).

## Common additions

- **Trial history table**: `obj.add('gui.components.History', panel)` — see [[Training-and-Online-Analysis]].
- **Parameter scatter plot**: `obj.add('gui.components.ParameterScatter', panel, XParameter='Trial Number', YParameter='Depth')`.
- **Buffer contents per trial**: `obj.add('gui.components.BufferPlot', pnl, Buffers="Waveform~1", SampleRate="auto")` — the recorded waveform or lick trace for the trial just finished, taken from the trial record rather than re-read off the device.
- **Phase selector** for switching training stages: `obj.register(gui.components.PhaseSelector(obj.RUNTIME, phaseDir))` — see [[Parameter-Files-and-Phases]]. A load during a run re-dispatches the held trial so the phase reaches the hardware at once (`RegenerateOnLoad=false` turns that off), and its **Parameters...** button loads a chosen subset with edited values ([[Protocol-Internals]]).
- **Psychometric plots**: give `createPsych` a real analysis object, then `obj.add('gui.components.PsychPlot', panel)` or `obj.addStaircasePlot(panel)`.
- **A Begin Experiment gate**: `obj.add('gui.components.SessionGate', col)` in `build` plus `obj.waitForSessionGate()` in your constructor, when nothing should run until the operator is at the box.
- **Reward pump panel**: `obj.add('gui.components.SyringePump', pnl, Sections=["Volume" "Status" "Triggers"])` — the dispensed-volume readout and manual buttons for an `hw.NE1000`, with the protocol owning rate and dose. See [[Video-and-Peripherals]].
- **A notes pad**: `obj.add('gui.components.Notes', g)`, or `obj.add('gui.components.Notes', row, ButtonOnly=true)` when the layout is full — trial-stamped remarks that end up in the data file. See [[Data-and-Save-Functions]].

Each of these, and a dozen more, is catalogued with a screenshot in [[Behavior GUI Components|Behavior-GUI-Components]].

## Going deeper

- [documentation/examples/Detection_Task_3_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_3_BehaviorGUI.md) — a prose walkthrough of the worked subclass above, part of the end-to-end [Detection Task Walkthrough](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_Walkthrough.md)
- [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md) — full API reference for the base class
- [documentation/design/Customized_GUI_Instructions.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/Customized_GUI_Instructions.md) — the concepts underneath (parameters, controls, monitors, events, layout strategy), including the pre-BehaviorGUI hand-rolled pattern used by `cl_AppetitiveDetection_GUI_B`
- [[Behavior GUI Components|Behavior-GUI-Components]] — the parts list: every reusable component, screenshotted on its own
- [[Behavior GUI Builder|Behavior-GUI-Builder]] — building the same subclass by dragging components onto a canvas, and what the generated code looks like
- [[Generating a Behavior GUI with AI|Generating-a-Behavior-GUI-with-AI]] — using Claude (or another model) to draft the subclass, with a headless verification harness
- [[GUI-Framework-Internals]] — how the registry, listeners, and lifecycle work internally
- [[Runtime-and-Events]] — the event system your hooks subscribe to
- [[Parameter-Files-and-Phases]] — the parameter widgets in operator terms
