# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.BehaviorGUI` Class Reference

The abstract base class for a paradigm's own experiment window: [obj/+gui/@BehaviorGUI/BehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorGUI/BehaviorGUI.m).

This page is the class card. For writing a subclass, read [[Building-a-Behavior-GUI]]; for the parts you assemble, [[Behavior-GUI-Components]]; for the long-form API, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [What a subclass must define](#what-a-subclass-must-define)
- [Properties](#properties)
- [The helper DSL](#the-helper-dsl)
- [Keyboard shortcuts](#keyboard-shortcuts)
- [Event hooks](#event-hooks)
- [Lifecycle and teardown](#lifecycle-and-teardown)
- [ReviewMode](#reviewmode)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class BehaviorGUI {
        <<abstract>>
        +RUNTIME
        +P
        +Psych
        +h_figure
        +hButtons
        +PreferenceTag
        +Keys
        +RestorePopOuts
        +ReviewMode
        +hl_NewTrial
        +hl_NewData
        +hl_ModeChange
        #build(fig)*
        +addControl(parent, param, options)
        +addButton(parent, param, options)
        +controlColumn(parent, options)
        +addUpdateButton(parent, options)
        +addMonitor(parent, params, options)
        +addNextTrial(...)
        +addPerformance(...)
        +addHistory(...)
        +addScatter(...)
        +addOnlinePlot(...)
        +addBufferPlot(...)
        +addPsychPlot(parent)
        +addStaircasePlot(parent)
        +addSessionClock(...)
        +addTrialTimer(...)
        +addModeIndicator(...)
        +addSyringePump(...)
        +addNotes(...)
        +addNotesButton(...)
        +addScreenCapture(...)
        +addSessionGate(...)
        +waitForSessionGate(timeout) bool
        +addRegenerateTrial(...)
        +addPopOutButton(...)
        +addComponentToolbar(fig, options)
        +register(comp, name)
        +defer(fcn)
        #createPsych(RUNTIME)
        #onNewTrial(src, event)
        #onNewData(src, event)
        #onModeChange(src, event)
        #onFirstTrial(src, event)
        +savePopOutLayout()
        +restorePopOutLayout()
        +forgetPopOutLayout()
        +closeGUI(src)
        +delete()
        +getSavedFigurePosition(prefTag, default)$
        +saveFigurePosition(prefTag, position)$
        +saveFigureLayout(prefTag, fig)$
        +getSavedFigureWindowState(prefTag)$
        +classifyParameters(params)$
    }

    class Runtime {
        +EVENTS
        +TRIALS
        +ReviewMode
    }

    class KeyBindings {
        +bind(chord, callback, options)
        +claimFigure()
        +showHelp()
    }

    class PopOut {
        <<abstract>>
        +PopOutStateChanged
    }

    class Psych {
        <<abstract>>
    }

    class MyTaskGUI {
        #build(fig)
    }

    BehaviorGUI <|-- MyTaskGUI
    BehaviorGUI --> Runtime : RUNTIME
    BehaviorGUI "1" o-- "1" KeyBindings : Keys, owns the figure's key callbacks
    BehaviorGUI ..> PopOut : registers, and listens for PopOutStateChanged
    BehaviorGUI --> Psych : Psych, from createPsych

    note for BehaviorGUI "Handle class, one instance per session. The base owns the WHOLE lifecycle — figure, position, maximized state, single-instance enforcement, key bindings, listeners, teardown registry. A subclass writes build(fig)."
```

`BehaviorGUI`, `KeyBindings` and `PopOut` are in the `gui` package, `Runtime` in `epsych`, `Psych` in `psychophysics`. `$` marks the static methods; `build` is the one abstract member.

## What a subclass must define

**One method**: `build(obj, fig)` — populate the figure with layout and components. That is the entire required surface.

The base class owns everything else: the window and its remembered position, single-instance enforcement, the runtime event listeners, the commit-button wiring, and a teardown registry that guarantees no listener or timer outlives the window.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `RUNTIME` | `SetAccess = protected` | The `epsych.Runtime` |
| `P` | `SetAccess = protected` | Parameters keyed by `validName`. **May be empty before hardware exists** |
| `Psych` | `SetAccess = protected` | The analysis object from `createPsych`, or `[]` |
| `h_figure` | `SetAccess = protected` | The main `uifigure` |
| `hButtons` | `SetAccess = protected` | `addButton` controls keyed by `validName` |
| `PreferenceTag` | `SetAccess = protected` | The figure `Tag` and the `getpref`/`setpref` group |
| `Keys` | `SetAccess = protected` | The `gui.KeyBindings` that owns this figure's key callbacks. Created **before** `build`, so `build` can bind |
| `RestorePopOuts` | public | Reopen the displays left open last session. Default `false` |
| `ReviewMode` | `Dependent, SetAccess = private` | True when opened over a **finished** session |
| `hl_NewTrial`, `hl_NewData`, `hl_ModeChange` | `Hidden, SetAccess = protected` | The event listeners |

## The helper DSL

Every helper constructs **and registers** what it makes, so teardown is guaranteed.

| Group | Helpers |
|---|---|
| Parameters | `addControl`, `addButton`, `controlColumn`, `addUpdateButton`, `addMonitor` |
| Displays | `addNextTrial`, `addPerformance`, `addHistory`, `addScatter`, `addOnlinePlot`, `addBufferPlot`, `addPsychPlot`, `addStaircasePlot`, `addSessionClock`, `addTrialTimer`, `addModeIndicator` |
| Add-ons | `addSyringePump`, `addNotes`, `addNotesButton`, `addScreenCapture`, `addSessionGate` (+ `waitForSessionGate`), `addRegenerateTrial` |
| Windows | `addPopOutButton`, `addComponentToolbar` |
| Manual | `register(comp, name)` for any component built with its native API; `defer(fcn)` to queue a closure until the first `NewTrial` |

**A helper whose component needs something the session has not got returns `[]`** and says so at debug level, the same tolerance `addControl` has for a parameter name that does not resolve. `addHistory`, `addPsychPlot` and `addStaircasePlot` need an analysis object, so they are the ones this bites — and it is what keeps a GUI opening against a runtime with no interfaces ([[RunExpt-SelfTest]] check I6).

Six of them are worth a note beyond the table:

- **`addPsychPlot`** creates a **classic** axes inside the container you give it, because `gui.PsychPlot` cannot draw into a `uiaxes`. Pass a panel or a grid cell, not an axes of your own.
- **`addOnlinePlot`** makes a classic axes the same way, and returns `[]` when `Source` is empty rather than letting `gui.OnlinePlot` open its list dialog — a starting session must never block on one. `TimeWindow=` applies only when nothing was remembered under the preference key.
- **`addBufferPlot`** is the per-trial counterpart: `gui.BufferPlot` draws what is *in* a buffer parameter, once per completed trial, taking it out of the trial record the runtime already read rather than reading the device again. `Buffers=` left empty auto-selects the session's `Buffer` parameters, which is why — unlike `addOnlinePlot` — this helper has nothing to refuse: there is no dialog it could put in front of a running session. `SampleRate=` takes a number, or `"auto"` to read it from the owning `hw.Module`; without one the x axis is buffer samples.
- **`addStaircasePlot`** returns the `uiaxes` rather than a component: a `psychophysics.Staircase` draws **itself** and owns its own listener, so there is nothing extra to register.
- **`addSessionClock`** builds its own panel, so place it through the returned object: `c.PanelH.Layout.Row = 1`.
- **`addRegenerateTrial`** dispatches the pending trial *again*, so `isRandom` parameters redraw and committed edits reach the hardware without waiting for the next trial. The button is dead until **Ctrl+Alt+Shift are all held** and dies again as one is released (`RequireArming=false` removes that); once armed it **interrupts the trial in progress and asks nothing first**. The helper hands it `obj.Keys` as its `KeySource`, so it reads the held modifiers from the figure's one dispatcher and installs no figure callback of its own. See [[gui.RegenerateTrial Class Reference|gui.RegenerateTrial-Class-Reference]].

Components still without a helper are built with their native API and handed to `register`, which is all a helper does beyond filling in arguments and attaching the runtime:

```matlab
obj.register(gui.PhaseSelector(obj.RUNTIME));
obj.register(gui.StatusBar(panel));
```

`defer` exists because trial data and late-bound parameters do not exist when `build` runs.

### The session gate is two calls, not one

`addSessionGate` places the button; `waitForSessionGate` is what actually holds the session, and it **cannot be called from `build`** — `build` runs inside the base constructor, before the figure is shown, so blocking there would hold the session at a window nobody can click. Put the wait in your own constructor, after the base one returns. It returns `true` immediately when there is no gate, and in `ReviewMode`. See [[gui.SessionGate Class Reference|gui.SessionGate-Class-Reference]].

### Session-record notes come free

The stock commit paths record what the operator changed into `RUNTIME.NOTES` through `epsych.SessionNotes.log`: a `gui.Parameter_Update` commit, an `autoCommit` `addControl` edit, a `gui.PhaseSelector` phase load or save. Those trial-stamped entries are folded into the `Info` variable every saving function writes and journaled per trial, so they are in **every** subject's data file whether or not the GUI includes a `gui.Notes` component.

Automatic per-trial writes — a staircase stepping a parameter, a selector's dispatch — deliberately record nothing, and neither do `addButton`'s toggles and triggers: they are momentary by design and the trial record already carries their effect. See [[epsych.SessionNotes Class Reference|epsych.SessionNotes-Class-Reference]].

## Keyboard shortcuts

`obj.Keys` is a [[gui.KeyBindings|gui.KeyBindings-Class-Reference]] that owns this figure's `WindowKeyPressFcn` and `WindowKeyReleaseFcn`. It is created **before** `build`, so `build` can bind:

```matlab
obj.Keys.bind('leftarrow', @() obj.respondSide(0), Description='Respond LEFT');
```

> ⚠️ **Never assign `fig.WindowKeyPressFcn` or `WindowKeyReleaseFcn` on the main figure.** There is one slot for each, and assigning it takes the keys away from every component that already asked for one — the bug this centralization exists to prevent.

The base calls `obj.Keys.claimFigure()` *again after `build` returns*, so a component that assigned the slot itself inside `build` is chained rather than thrown away, and both keep working.

| Chord | Bound by |
|---|---|
| `Ctrl+Shift+?`, `F1` | The base class — lists everything bound. The only bindings live in a review |
| `Ctrl+Enter` | `addUpdateButton` — commits pending edits, inert when nothing is pending |
| `Ctrl+Shift+C` | `addScreenCapture` — copy the window to the clipboard |
| `Ctrl+Shift+N` | `addNotes` / `addNotesButton` — jump to the entry field, or open the notes window |

Each of those three helpers takes `KeyBinding='none'` to drop the chord, or a chord of your own to replace it. **`addSessionGate`, `addSyringePump` and `addRegenerateTrial` deliberately have none**: those start a session, move a syringe, or interrupt the trial in progress, and a keystroke is the wrong way to do any of them.

A helper's default chord is bound with the component as its `Owner`, so it dies with the component; a chord the paradigm already used is *reported at debug level rather than thrown*, because losing a shortcut must not stop the GUI opening ([[RunExpt-SelfTest]] check I6).

Two limits worth knowing: a uifigure delivers **no window key event while an edit field has focus** (which is also what stops a shortcut firing mid-note), and a binding is suppressed in a review unless it was bound with `EnableInReview=true`.

## Event hooks

Override any of these instead of wiring listeners by hand:

| Hook | Called |
|---|---|
| `onNewTrial(src, event)` | A trial began |
| `onNewData(src, event)` | A trial completed |
| `onModeChange(src, event)` | The session's mode changed |
| `onFirstTrial(src, event)` | Once, at the first `NewTrial` — where the deferred closures run |
| `createPsych(RUNTIME)` | Return the paradigm's analysis object, which lands on `Psych` |

## Lifecycle and teardown

Components are held in `Components_` and **deleted in reverse registration order** on teardown, which is the order that lets a component built on top of another go first. `TearingDown_` is set by `delete` before components go, so a component's own destruction is not mistaken for an operator action. `Keys` is deleted **after** the components, since one may unbind on its way out; `Psych` and the figure follow.

`RestorePopOuts` records which displays were open under `OpenPopOuts`, rewritten at **each change** rather than at teardown — so a killed MATLAB still remembers. An entry this GUI cannot resolve is skipped but kept in `UnresolvedPopOuts_`, because a protocol showing fewer displays must not erase the fuller layout. `forgetPopOutLayout` clears the remembered list.

Closing the window saves its **position and maximized state** through `saveFigureLayout`, and the next launch reopens it there — maximized again if it was closed maximized.

### Statics

| Static | Purpose |
|---|---|
| `getSavedFigurePosition(prefTag, default)` · `saveFigurePosition(prefTag, position)` | The position preference, keyed by `PreferenceTag` |
| `saveFigureLayout(prefTag, fig)` · `getSavedFigureWindowState(prefTag)` | The maximize-aware layer over those. A maximized figure's `Position` reports the screen-filling bounds, so it is deliberately **not** written — the position on record stays the last normal one, which is what un-maximizing the reopened window should restore. Fullscreen is remembered as maximized, minimized as normal (nobody wants a GUI that opens minimized) |
| `classifyParameters(params)` | Split an `hw.Parameter` array into trigger-style, writable, and read-only visible groups — the rules `ep_GenericGUI` auto-builds itself with |

## ReviewMode

True when this GUI was opened over a finished session by `epsych.ReviewSession` rather than over a running one.

**Displays need not care.** The events, the trial data, and the parameter reads are all real, so a component that only shows things works unchanged.

This is for the *other* kind of subclass — one that drives the rig, running its own timer, writing parameters, and raising `x_TrialComplete_*` to hand the trial back. That code must stand down in a review, and **the base class cannot do it for you**: it does not know which of your methods are display and which are contingency.

> 🔑 **The rule of thumb: guard anything that would still be a mistake if the hardware were switched off.**

```matlab
function onNewTrial(obj, ~, ~)
    if obj.ReviewMode, return; end
    obj.beginTrial_();
end
```

## Defaults that are decisions

- **`build` is the only abstract method.** Every other seam is a concrete hook with a working default, so a subclass writes what it needs and nothing else.
- **Helpers register what they create.** A GUI that leaked a polling timer or an event listener would keep loading the runtime after its window closed; making registration automatic removes the chance to forget.
- **`P` may be empty before hardware exists**, and `addControl` **skips a parameter it cannot resolve** rather than failing. That is what lets the pre-flight self-test launch a GUI against a hardware-free runtime — and what makes a review of a file with no protocol degrade to "displays but no controls" instead of not opening.
- **Parameter edits are staged by default** and applied together at the commit button, so a half-typed number never reaches an animal mid-trial.
- **`addComponentToolbar` is called first but collects last.** The automatic entries are gathered *after* `build` returns, so a GUI can ask for the toolbar on its first line and still list everything built afterwards.
- **The base owns the figure's key callbacks, not the components.** A figure has one `WindowKeyPressFcn` slot, and three parties used to claim it by assignment; last write won, silently. `obj.Keys` hands out bindings instead, and `claimFigure` runs again after `build` to chain anything that claimed the slot in the meantime.
- **Only one instance runs per session**, enforced by `closeExistingInstance_`.
- **`register(comp, name)` is what pins a component's identity** when a GUI holds two of a class — otherwise the name is the class name spaced out, uniquified by registration order.
- **A display helper returns `[]` rather than throwing** when the analysis it needs was never built, extending `addControl`'s tolerance to the whole DSL. One missing psych object must not take down every component placed after it in `build`.

## Usage

```matlab
classdef MyTaskGUI < gui.BehaviorGUI
    methods
        function obj = MyTaskGUI(RUNTIME)
            obj@gui.BehaviorGUI(RUNTIME, Name='My Task');
            if nargout == 0, clear obj; end
        end
    end

    methods (Access = protected)
        function build(obj, fig)
            g   = uigridlayout(fig, [1 2]);
            col = obj.controlColumn(g, Title='Trial Controls', Row=1, Column=1);
            obj.addControl(col, 'ITIDur', Text='Intertrial Interval (s)');
            obj.addButton(col, 'DropPellet', Text='Pellet');
            obj.addUpdateButton(col);

            p = uipanel(g, 'Title', 'Monitor');
            obj.addMonitor(p, {'InTrial','RespCode'}, pollPeriod=0.5);
        end

        function onNewData(obj, src, event)
            % runs after every completed trial
        end
    end
end
```

The session launches it as `feval(FUNCS.BehaviorGUI, RUNTIME)` — one input, no outputs.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.ComponentToolbar Class Reference|gui.ComponentToolbar-Class-Reference]] · [[gui.SessionGate Class Reference|gui.SessionGate-Class-Reference]]
- [[gui.KeyBindings Class Reference|gui.KeyBindings-Class-Reference]] — the dispatcher behind `obj.Keys` · [[gui.BufferPlot Class Reference|gui.BufferPlot-Class-Reference]] · [[gui.RegenerateTrial Class Reference|gui.RegenerateTrial-Class-Reference]]
- [[gui.BehaviorBuilder Class Reference|gui.BehaviorBuilder-Class-Reference]] — generates subclasses of this
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] · [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]]
- [[Behavior-GUI]] · [[Building-a-Behavior-GUI]] · [[Behavior-GUI-Components]] · [[GUI-Framework-Internals]]
- Repo doc: [gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md)
