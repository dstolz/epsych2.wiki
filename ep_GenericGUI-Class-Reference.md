# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `ep_GenericGUI` Class Reference

The stock behavior GUI — a `gui.BehaviorGUI` subclass that discovers the session's parameters and builds a working control panel out of them: [runtime/guis/@ep_GenericGUI/ep_GenericGUI.m](https://github.com/dstolz/epsych2/blob/master/runtime/guis/%40ep_GenericGUI/ep_GenericGUI.m).

This page is the class card. For the base class it is built on, read [[gui.BehaviorGUI|gui.BehaviorGUI-Class-Reference]]; for writing one of your own, [[Building-a-Behavior-GUI]].

## Table of contents

- [Class diagram](#class-diagram)
- [When it runs](#when-it-runs)
- [What build produces](#what-build-produces)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Compared with gui.BasicGUI](#compared-with-guibasicgui)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything except `ep_GenericGUI` and `Runtime` (`epsych.Runtime`) is in the `gui` package; the diagram drops the prefixes. `#` marks a protected member, `$` a static one.

```mermaid
classDiagram
    direction TB

    class BehaviorGUI {
        <<abstract>>
        +RUNTIME
        +P
        +hButtons
        +Psych
        +addButton(parent, param)
        +addControl(parent, param)
        +add(cls, parent, options)
        +register(component)
        #build(fig)*
        +classifyParameters(params)$
    }

    class ep_GenericGUI {
        +ParameterMonitor
        +ParamControls
        +h_logArea
        +log_event(msg)
        #build(fig)
        #onNewTrial()
        #onNewData()
        #onModeChange()
        +getSavedFigurePosition(defaultPosition)$
        +saveFigurePosition(position)$
    }

    class Parameter_Monitor
    class Parameter_Control
    class Runtime {
        +all_parameters(options)
    }

    BehaviorGUI <|-- ep_GenericGUI
    ep_GenericGUI --> Runtime : reads all_parameters
    ep_GenericGUI "1" o-- "0..1" Parameter_Monitor : ParameterMonitor
    ep_GenericGUI "1" o-- "0..*" Parameter_Control : ParamControls

    note for ep_GenericGUI "Single instance per session, enforced by the base class. The constructor takes exactly one argument, RUNTIME — that signature is the behavior-GUI contract epsych.RunExpt calls through."
```

## When it runs

`ep_GenericGUI` is the **built-in default behavior GUI**. `epsych.RunExpt.GetDefaultFuncs` returns `F.BehaviorGUI = 'ep_GenericGUI'`, so a membership whose `BehaviorGUI` field is empty — meaning *inherit the built-in default* — runs this one. The Subjects & Projects session-defaults dialog offers it as `(built-in default)`, alongside `(none)`, which runs no GUI at all.

Two other places reach for it:

- [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]] falls back to it when reopening a finished session whose own paradigm GUI cannot be resolved — precisely because it builds itself from the parameters and therefore works against any protocol.
- `epsych.SelfTest` names it among the functions it checks for on the path, and its check I6 requires it to open against a runtime with no connected interfaces.

Being buildable from any protocol is what makes it the fallback, and it is also why it is a useful second reference to read next to a hand-written paradigm GUI: everything it does, it does through the base class's documented `add*` helpers.

## What build produces

[build.m](https://github.com/dstolz/epsych2/blob/master/runtime/guis/%40ep_GenericGUI/build.m) asks the runtime for every parameter and sorts them into three groups:

```matlab
allParams = R.all_parameters(Access='All', includeTriggers=true);
[trigParams, ctrlParams, monitorParams] = gui.BehaviorGUI.classifyParameters(allParams);
```

`classifyParameters` is a static on the base class and its rules are named there as *the `ep_GenericGUI` rules*: a parameter is trigger-style if `isTrigger` is set **or** its name begins with `~` or `!`; of the rest, the visible writable ones become controls and the visible `Access = 'Read'` ones become monitor rows. Invisible parameters appear nowhere.

The layout is a 2×3 grid:

| Region | Contents |
|---|---|
| Row 1, all columns — **Controls** | One button per trigger parameter, via `addButton` |
| Row 2, columns 1–2 — **Parameter Controls** | One `gui.components.Parameter_Control` per writable parameter, in a scrollable column |
| Row 2, column 3 top — **Parameter Monitor** | A `gui.components.Parameter_Monitor` over the read-only parameters, polling at 1 s |
| Row 2, column 3 bottom — **Event Log** | A read-only `uitextarea` fed by `log_event` |

Control type is chosen from the parameter itself: `Boolean` → checkbox, more than one entry in `Values` → dropdown, otherwise an edit field.

Each of the three regions has an explicit empty state — *No trigger parameters found.*, *No writable parameters found.*, *No read-only parameters found.* — rather than an empty panel, so a protocol that defines nothing of a kind says so.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `ParameterMonitor` | `SetAccess = protected` | The `gui.components.Parameter_Monitor` instance, or empty when the protocol has no read-only visible parameters |
| `ParamControls` | `SetAccess = protected` | Cell array of the writable parameters' `gui.components.Parameter_Control` handles, in build order |
| `h_logArea` | `Hidden` | The event log's `uitextarea` |

Everything else — `RUNTIME`, `P`, `hButtons`, `Psych`, the listeners, the component registry — is inherited from [[gui.BehaviorGUI|gui.BehaviorGUI-Class-Reference]].

## Methods

| Method | Kind | Role |
|---|---|---|
| `ep_GenericGUI(RUNTIME)` | constructor | Opens the window. `Name='Behavior Box'`, `PreferenceTag='ep_GenericGUI'`, `DefaultPosition=[100 100 1100 680]` |
| `log_event(msg)` | public | Prepend a `HH:mm:ss.SSS`-stamped line to the event log. Newest first, and a no-op once the text area is gone |
| `build(fig)` | protected | The layout above. In its own file, `build.m` |
| `onNewTrial` / `onNewData` / `onModeChange` | protected | Each logs one line — `New trial`, `Data received`, `Mode: <state>` |
| `getSavedFigurePosition(defaultPosition)` / `saveFigurePosition(position)` | static | Back-compatible shims onto `gui.BehaviorGUI`'s static position preferences, under the same `ep_GenericGUI` preference group as before the class was refactored onto the base, so saved positions carried over |

## Defaults that are decisions

- **It logs events rather than analyzing them.** The three event hooks write one line each and do nothing else — no psych object, no plot, no contingency. That is what makes this GUI safe against an arbitrary protocol: it never assumes a `Depth`, a `TrialType`, or a response code exists. A paradigm that needs analysis overrides `createPsych` in its own subclass.
- **`createPsych` is not overridden**, so the base class takes `NewData` from `RUNTIME.EVENTS` directly rather than from a psych object's `Events`. There is nothing that must have processed the trial before the log line is written.
- **Triggers are included in the sweep** (`includeTriggers=true`) and then separated by `classifyParameters`, rather than being fetched in a second pass. One call is what guarantees the three groups partition the same set.
- **The monitor polls at 1 s.** Fast enough to watch a state flag, slow enough to leave a rig alone — a paradigm GUI that wants lamps at a glance asks for a shorter period explicitly (`cl_AppetitiveDetection_BehaviorGUI` uses 0.1 s).
- **The event log is newest-first and read-only.** It is a running record for the operator, not a notes field; typed notes are [[gui.components.Notes|gui.components.Notes-Class-Reference]], which this GUI does not add.
- **The position shims stayed.** The class predates `gui.BehaviorGUI` and its two static position methods were public API; they now forward, keyed by the same preference tag, so no operator lost a window position to the refactor.

## Compared with `gui.BasicGUI`

Both build themselves out of what they are given, and they are given different things.

| | `ep_GenericGUI` | [[gui.BasicGUI|gui.BasicGUI-Class-Reference]] |
|---|---|---|
| Built from | `epsych.Runtime` — a live session | `epsych.Protocol` — a design-time document |
| Base class | `gui.BehaviorGUI` | `handle` |
| Launched by | `epsych.RunExpt`, per the behavior-GUI contract | Called directly, for development and prototyping |
| Layout | One fixed grid: triggers, controls, monitor, event log | One tab per interface, one panel per module |
| Events | Listens to `NewTrial`/`NewData`/`ModeChange` | None; `RUNTIME` is optional and only enables the update button |

So: `gui.BasicGUI` is what to reach for while designing a protocol without a session; `ep_GenericGUI` is what actually runs one when a paradigm has not supplied its own GUI.

## Usage

Normally nothing calls this class — `epsych.RunExpt` does, at run start:

```matlab
feval(FUNCS.BehaviorGUI, RUNTIME)     % 'ep_GenericGUI' by default
```

Opening it by hand against a runtime, which is what the smoke test does:

```matlab
g = ep_GenericGUI(rt);
g.log_event('bench check')
delete(g)                              % teardown removes the monitor and its timer
```

Choosing it explicitly for a project: **Subjects & Projects → Edit Project → Session Defaults → Behavior GUI**, either by name or as `(built-in default)`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the base class, and the `add*` helper DSL this GUI is written in
- [[gui.BasicGUI Class Reference|gui.BasicGUI-Class-Reference]] — the protocol-driven counterpart
- [[gui.components.Parameter_Control Class Reference|gui.components.Parameter_Control-Class-Reference]] · [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]]
- [[cl_AppetitiveDetection_BehaviorGUI Class Reference|cl_AppetitiveDetection_BehaviorGUI-Class-Reference]] — a full paradigm GUI, for contrast
- [[Behavior-GUI]] · [[Building-a-Behavior-GUI]] · [[Behavior-GUI-Components]] · [[Running-a-Session]]
- Repo doc: [gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md)
