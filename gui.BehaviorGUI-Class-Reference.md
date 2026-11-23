# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.BehaviorGUI` Class Reference

The abstract base class for a paradigm's own experiment window: [obj/+gui/@BehaviorGUI/BehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BehaviorGUI/BehaviorGUI.m).

This page is the class card. For writing a subclass, read [[Building-a-Behavior-GUI]]; for the parts you assemble, [[Behavior-GUI-Components]]; for the long-form API, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [What a subclass must define](#what-a-subclass-must-define)
- [Properties](#properties)
- [Placing components: `add`](#placing-components-add)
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
        #build(fig)*
        +add(cls, parent, options)
        +addControl(parent, param, options)
        +addButton(parent, param, options)
        +controlColumn(parent, options)
        +addUpdateButton(parent, options)
        +addStaircasePlot(parent)
        +waitForSessionGate(timeout) bool
        +addPopOutButton(...)
        +register(comp, name)
        +componentsOfClass(cls)
        +defer(fcn)
        #createPsych(RUNTIME)
        #onNewTrial(src, event)
        #onNewData(src, event)
        #onModeChange(src, event)
        #onFirstTrial(src, event)
        #deferDisplayWork() bool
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

    class EventHub {
        +DeferralEnabled
        +defer(owner, tag, fcn)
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
    Runtime --> EventHub : EVENTS
    BehaviorGUI ..> EventHub : sets DeferralEnabled when deferDisplayWork is true
    BehaviorGUI "1" o-- "1" KeyBindings : Keys, owns the figure's key callbacks
    BehaviorGUI ..> PopOut : registers, and listens for PopOutStateChanged
    BehaviorGUI --> Psych : Psych, from createPsych

    note for BehaviorGUI "Handle class, one instance per session. The base owns the WHOLE lifecycle — figure, position, maximized state, single-instance enforcement, key bindings, listeners, teardown registry. A subclass writes build(fig)."
```

`BehaviorGUI`, `KeyBindings` and `PopOut` are in the `gui` package, `Runtime` and `EventHub` in `epsych`, `Psych` in `psychophysics`; the diagram drops the prefixes. `$` marks the static methods; `build` is the one abstract member.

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
| `hButtons` | `Dependent, SetAccess = private` | `addButton` controls keyed by `validName`. Derived from the component registry rather than accumulated, so it cannot drift from what was built: a button whose parameter did not resolve was never registered and is simply absent |
| `PreferenceTag` | `SetAccess = protected` | The figure `Tag` and the `getpref`/`setpref` group |
| `Keys` | `SetAccess = protected` | The `gui.KeyBindings` that owns this figure's key callbacks. Created **before** `build`, so `build` can bind |
| `RestorePopOuts` | public | Reopen the displays left open last session. Default `false`; also a constructor option |
| `ReviewMode` | `Dependent, SetAccess = private` | True when opened over a **finished** session |
| `hl_NewTrial`, `hl_NewData`, `hl_ModeChange` | `Hidden, SetAccess = protected` | The event listeners |

## Placing components: `add`

Every reusable component is placed with **one** method. `add` builds the class into `parent`, wires it to the runtime, the analysis object or the key bindings as the component's own [[gui.ComponentSpec|gui.ComponentSpec-Class-Reference]] says, and registers it for teardown, so teardown is guaranteed.

```matlab
h = obj.add('gui.components.NextTrial', pnl, FontSize=14);
obj.add('mylab.RasterPlot', pnl, Channel=3);   % no registration of any kind
```

Nothing per-component lives in this class any more. Adding a component to the toolbox — or to a lab folder outside it — requires no edit here, which is the point: it used to mean touching five hand-maintained places, one of them the base class.

**`add` never throws.** A component the session cannot support — a parameter name that does not resolve, an analysis that was never built, a class that is not on the path, an abstract class — comes back `[]` with a log line. That is what keeps a GUI opening against a runtime with no interfaces ([[RunExpt-SelfTest]] check I6). A class name that does not resolve, a `getComponentSpec` that throws, and a class that will not parse are logged at **level 1, not 2**: a typo in a paradigm's `build` must be visible at default verbosity, or the self-test passes over a GUI quietly missing a display.

**Options are forwarded verbatim.** An option you do not name is not passed at all, which is what lets a component fall back to the operator's saved preference rather than being handed a default nobody chose. Three names are consumed by `add` and never forwarded:

| Option | Effect |
|---|---|
| `Variant` | Select a non-primary variant of a class declaring several — `gui.components.Parameter_Control` is both the Control and the Button. |
| `KeyBinding` | Replace the component's default chord, or drop it with `'none'`. |
| `RegisterName` | Name this instance for the component toolbar and the pop-out memory. |

### The short names that survive

| Method | What it is |
|---|---|
| `addControl(parent, param, …)` | Sugar over `add` for `gui.components.Parameter_Control`. Kept because `addControl(col,'ITIDur')` says what it means at 68 call sites. |
| `addButton(parent, param, …)` | The **Button variant** of the same class. Differs from Control in one word: Control injects the runtime so an `autoCommit` edit lands in the trial table; Button deliberately does not, because its toggles are self-clearing. |
| `controlColumn(parent, …)` | A titled panel with a scrollable fixed-row grid. Builds layout, not a component — nothing is registered. |
| `addUpdateButton(parent, …)` | A `gui.components.Parameter_Update` commit button, its watch list filled after `build` from every registered non-trigger, non-autoCommit control. |
| `addStaircasePlot(parent)` | Returns a `uiaxes`, not a component: a `psychophysics.Staircase` draws **itself** and owns its own listener. |
| `addPopOutButton(parent, comp, …)` | Opens a `gui.PopOut` adopter in a window of its own. |
| `register(comp, name)` | Put any natively-constructed component, or a secondary figure, in the teardown registry. |
| `componentsOfClass(cls)` | The registered components of a class, in registration order, as a cell array — public so a component's own spec helpers can ask what else this GUI already holds. |
| `defer(fcn)` | Queue a closure until the first `NewTrial` — trial data and late-bound parameters do not exist when `build` runs. |

`addStaircasePlot` and `addPopOutButton` are not wrappers: they build something that is not a component at all.

### Components worth a note beyond the spec

- **`gui.components.PsychPlot`** draws into a **classic** axes rather than a `uiaxes`, so one is created inside the container you give it. Pass a panel or a grid cell, not an axes of your own.
- **`gui.components.OnlinePlot`** makes a classic axes the same way, and comes back `[]` when `Source` is empty rather than opening its list dialog — a starting session must never block on one. `TimeWindow` is a `hostOptions` value: it applies only when nothing was remembered under the preference key.
- **`gui.components.BufferPlot`** is the per-trial counterpart, drawing what is *in* a buffer parameter once per completed trial, taken from the trial record the runtime already read rather than by reading the device again. `Buffers` left empty auto-selects the session's `Buffer` parameters, which is why — unlike OnlinePlot's source — there is nothing here to refuse. `SampleRate` takes a number, or `"auto"` to read it from the owning `hw.Module`; without one the x axis is buffer samples.
- **`gui.components.SessionClock`** builds its own panel, so place it through the returned object: `c.PanelH.Layout.Row = 1`.
- **`gui.components.RegenerateTrial`** dispatches the pending trial *again*, so `isRandom` parameters redraw and committed edits reach the hardware without waiting for the next trial. The button is dead until **Ctrl+Alt+Shift are all held** and dies again as one is released (`RequireArming=false` removes that); once armed it **interrupts the trial in progress and asks nothing first**. Its spec takes `keys`, so it reads the held modifiers from the figure's one dispatcher and installs no figure callback of its own. See [[gui.components.RegenerateTrial Class Reference|gui.components.RegenerateTrial-Class-Reference]].
- **`gui.components.ComponentToolbar`** is collected **after** `build` returns, so asking for it on the first line of `build` still lists everything created below it.

### The session gate is two calls, not one

Adding `gui.components.SessionGate` places the button; `waitForSessionGate` is what actually holds the session, and it **cannot be called from `build`** — `build` runs inside the base constructor, before the figure is shown, so blocking there would hold the session at a window nobody can click. Put the wait in your own constructor, after the base one returns. It returns `true` immediately when there is no gate, and in `ReviewMode`. See [[gui.components.SessionGate Class Reference|gui.components.SessionGate-Class-Reference]].

### Session-record notes come free

The stock commit paths record what the operator changed into `RUNTIME.NOTES` through `epsych.SessionNotes.log`: a `gui.components.Parameter_Update` commit, an `autoCommit` `addControl` edit, a `gui.components.PhaseSelector` phase load or save. Those trial-stamped entries are folded into the `Info` variable every saving function writes and journaled per trial, so they are in **every** subject's data file whether or not the GUI includes a `gui.components.Notes` component.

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
| `Ctrl+Shift+C` | `gui.components.ScreenCapture` — copy the window to the clipboard |
| `Ctrl+Shift+N` | `gui.components.Notes` — jump to the entry field, or open the notes window |

Each of those three takes `KeyBinding='none'` to drop the chord, or a chord of your own to replace it — `add` consumes that option and applies it to whatever the component's spec declared. **`SessionGate`, `SyringePump` and `RegenerateTrial` deliberately have none**: those start a session, move a syringe, or interrupt the trial in progress, and a keystroke is the wrong way to do any of them.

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
| `deferDisplayWork()` | Once, in the constructor. Return `true` to have the displays draw **after** the next trial is dispatched. Default `false` — see below |

### Drawing after the trigger: `deferDisplayWork`

A trial's data reaches every display between that trial ending and the next one starting — inside the trial boundary the subject waits through — and a history table plus a few plots redrawn there is tens of milliseconds, every trial. A GUI whose `deferDisplayWork` returns `true` sets the session hub's `epsych.EventHub.DeferralEnabled`, and the stock displays (History, ParameterScatter, the Staircase, NAFC, psychometric and sliding-window plots, BufferPlot, SessionPerformance) hand their drawing to the hub, which runs it as soon as the `NewTrial` pulse has gone out: same timer tick, same order, before the `NewTrial` event.

```matlab
methods (Access = protected)
    function tf = deferDisplayWork(~)
        tf = true;
    end
end
```

Nothing the next trial depends on moves: every analysis object still recomputes inside `NewData`, `onNewData` still runs there, and so does `gui.AdaptiveTraining`'s step. It is off by default because of the one thing that does change — code in `onNewData` (or any other `NewData` listener) that **reads a display**, a table's `Data` or a line's `YData`, now sees the previous trial's drawing. Read the analysis object instead, or leave it off. It is never switched on in a review, which notifies `NewData` with no dispatch to follow. The rig preference `EPsych/DeferDisplays` turns deferral on for every session whatever the GUI. See [[Runtime-Performance]].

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
- **`add` registers what it creates.** A GUI that leaked a polling timer or an event listener would keep loading the runtime after its window closed; making registration automatic removes the chance to forget.
- **Nothing per-component lives in this class.** A component declares what it needs in its own [[gui.ComponentSpec|gui.ComponentSpec-Class-Reference]], and one that declares nothing gets a spec inferred from its constructor signature — so a display from a lab folder outside the toolbox needs no registration anywhere, and adding one to the toolbox needs no edit here.
- **`P` may be empty before hardware exists**, and `addControl` **skips a parameter it cannot resolve** rather than failing. That is what lets the pre-flight self-test launch a GUI against a hardware-free runtime — and what makes a review of a file with no protocol degrade to "displays but no controls" instead of not opening.
- **Parameter edits are staged by default** and applied together at the commit button, so a half-typed number never reaches an animal mid-trial.
- **The component toolbar is added first but collects last.** The automatic entries are gathered *after* `build` returns, so a GUI can ask for the toolbar on its first line and still list everything built afterwards.
- **The base owns the figure's key callbacks, not the components.** A figure has one `WindowKeyPressFcn` slot, and three parties used to claim it by assignment; last write won, silently. `obj.Keys` hands out bindings instead, and `claimFigure` runs again after `build` to chain anything that claimed the slot in the meantime.
- **Only one instance runs per session**, enforced by `closeExistingInstance_`.
- **`register(comp, name)` is what pins a component's identity** when a GUI holds two of a class — otherwise the name is the class name spaced out, uniquified by registration order.
- **`add` returns `[]` rather than throwing** when the analysis a component needs was never built, extending `addControl`'s tolerance to every component. One missing psych object must not take down every component placed after it in `build`. The one thing it does report at level 1 is a class name that will not resolve or a spec that throws — a typo in `build` is a defect, not a condition.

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
            obj.add('gui.components.Parameter_Monitor', p, ...
                'Parameters', {'InTrial','RespCode'}, pollPeriod=0.5);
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
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.components.ComponentToolbar Class Reference|gui.components.ComponentToolbar-Class-Reference]] · [[gui.components.SessionGate Class Reference|gui.components.SessionGate-Class-Reference]]
- [[gui.KeyBindings Class Reference|gui.KeyBindings-Class-Reference]] — the dispatcher behind `obj.Keys` · [[gui.components.BufferPlot Class Reference|gui.components.BufferPlot-Class-Reference]] · [[gui.components.RegenerateTrial Class Reference|gui.components.RegenerateTrial-Class-Reference]]
- [[gui.BehaviorBuilder Class Reference|gui.BehaviorBuilder-Class-Reference]] — generates subclasses of this
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] · [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]]
- [[Behavior-GUI]] · [[Building-a-Behavior-GUI]] · [[Behavior-GUI-Components]] · [[GUI-Framework-Internals]]
- Repo doc: [gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md)
