# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.TrialDesigner` Class Reference

🚧 The window an operant paradigm is drawn, simulated, compiled, and uploaded in: [obj/+teensy/@TrialDesigner/TrialDesigner.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40TrialDesigner/TrialDesigner.m). **Under development.**

This page is the class card. For the workflow — building a paradigm tab by tab — read [[Teensy-Trial-Designer]]; for the classes underneath it, [[Teensy-Program-Model]].

## Table of contents

- [Class diagram](#class-diagram)
- [Opening it](#opening-it)
- [Properties](#properties)
- [The five tabs](#the-five-tabs)
- [Undo](#undo)
- [Live monitor mode](#live-monitor-mode)
- [Methods](#methods)
- [Constants and preferences](#constants-and-preferences)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `teensy` package except `Teensy` (`hw.Teensy`), `Runtime` (`epsych.Runtime`), and `StatusBar` (`gui.components.StatusBar`); the diagram drops the prefixes. `#` marks a protected member.

```mermaid
classDiagram
    direction TB

    class TrialDesigner {
        +Program
        +Interface
        +RUNTIME
        +Figure
        +TabGroup
        +StatusBar
        +CompileResult
        +Simulator
        +setStatus(message, nextStep)
        +suggestNextStep()
        +pushUndo(label)
        +onUndo()
        +onRedo()
        +onNew()
        +onNewFromTemplate()
        +onOpen()
        +onSave()
        +onSaveAs()
        +onEditInfo()
        +onCloseRequest()
        +buildUI(visible)
        +refreshAll()
        +drawDiagram()
        +onChannels(verb, args)
        +onStates(verb, args)
        +onVariables(verb, args)
        +onSimulate(verb, args)
        +onCompile(verb, args)
        #setProgram_(program, filename)
        #applySnapshot_(snapshot)
        #bindInterfaceFromRuntime_()
        #attachRuntimeListeners_()
        #onSessionModeChange_(evt)
        #onLiveTick_()
        #refreshEnableState_()
        #closeExistingInstance_()
    }

    class Program
    class Simulator
    class Compiler
    class Templates
    class Teensy
    class Runtime
    class StatusBar

    TrialDesigner "1" o-- "1" Program : the document
    TrialDesigner ..> Simulator : test bench
    TrialDesigner ..> Compiler : Compile tab
    TrialDesigner ..> Templates : New From Template
    TrialDesigner --> Teensy : upload and live I/O
    TrialDesigner --> Runtime : live monitor
    TrialDesigner "1" o-- "1" StatusBar : what happened, what next

    note for TrialDesigner "Single instance: constructing one closes any designer already open, the house idiom. Undo snapshots are Program.toStruct payloads, so undo is exact rather than an inverse operation."
```

## Opening it

```matlab
teensy.TrialDesigner                                            % blank program
teensy.TrialDesigner(teensy.Templates.get("GoNoGoDetection"))   % from a template
teensy.TrialDesigner('paradigm.etsm')                           % from a file
teensy.TrialDesigner(Interface = iface)                         % enables Upload
teensy.TrialDesigner(RUNTIME)                                   % live monitor mode
```

The first positional argument is polymorphic: a `teensy.Program`, an `epsych.Runtime`, a path, or nothing. `Interface=` binds an [[hw.Teensy|hw.Teensy-Class-Reference]] for **Upload**, **Live I/O**, and **Insert Into Protocol**; `Visible=false` builds the window without showing it, which is what the headless smoke tests use.

## Properties

`SetAccess = protected`:

| Property | Role |
|---|---|
| `Program` | The [[teensy.Program\|teensy.Program-Class-Reference]] being edited |
| `Interface` | Bound `hw.Teensy`, or `[]` when working offline |
| `RUNTIME` | Bound `epsych.Runtime` for live monitoring, or `[]` |
| `Figure` | The `uifigure` |

`Hidden` — the tab handle structs, selection indices, and the compile/simulate state. They are **hidden rather than protected on purpose**: `buildUI` and the refresh methods delegate to local functions, and a local function in a method file is not a class method, so it cannot write a protected property.

| Hidden property | Role |
|---|---|
| `HChannels`, `HStates`, `HVariables`, `HSim`, `HCompile`, `HMenu`, `HToolbar` | One handle struct per tab, so a tab can be rebuilt wholesale without disturbing the others |
| `SelectedChannel`, `SelectedState`, `SelectedVariable` | Current row in each tab's list |
| `CurrentFile`, `CompileResult` | The `.etsm` path, and the last `teensy.Compiler.compile` result |
| `Simulator`, `SimTimer`, `SimSpeed` | The test bench's [[teensy.Simulator\|teensy.Simulator-Class-Reference]] and its playback timer |
| `LiveTimer` | The 0.25 s poll behind live monitor mode |

Private: `IsModified_`, `IsLocked_`, the undo and redo stacks with their labels, listener handles, and `DragState_` for node dragging on the diagram.

## The five tabs

Each has one dispatcher method taking a verb, implemented in its own file:

| Tab | Method | Covers |
|---|---|---|
| Channels | [`onChannels`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40TrialDesigner/onChannels.m) | Pin bindings, polarity, debounce, thresholds, and Live I/O against a connected board |
| States | [`onStates`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40TrialDesigner/onStates.m) | The state list, the diagram, the inspector, and the transition table |
| Variables | [`onVariables`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40TrialDesigner/onVariables.m) | Per-trial quantities, the `hw.Parameter` preview, and a **Where used** list |
| Test | [`onSimulate`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40TrialDesigner/onSimulate.m) | The virtual box, the timeline, and Monte Carlo |
| Compile | [`onCompile`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40TrialDesigner/onCompile.m) | The validation report, the wire program, the capacity table, Upload, and Insert Into Protocol |

`drawDiagram` renders the state machine, tinting terminal nodes by outcome and labelling each arrow with its condition in plain English (`Transition.describe`). Nodes drag; `View > Auto Layout Diagram` calls `Program.autoLayout`.

Three modal editors are separate method files as well: `editAction_`, `editTransition_`, and `editCondition_` — the condition builder that turns "all of several" into a nested [[teensy.Condition|teensy.Condition-Class-Reference]] tree.

## Undo

`pushUndo(label)` snapshots `Program.toStruct()` before a change and names it. The Undo menu item shows that name, so a user sees what would be undone.

`onUndo`/`onRedo` push the current state onto the opposite stack and hand the snapshot to `applySnapshot_`, which **copies field by field rather than swapping the handle** — every listener bound to the current `Program` keeps working. Depth is `UNDO_DEPTH = 50`; a new edit clears the redo stack.

Undo is **exact** because `toStruct`/`fromStruct` round-trips exactly: it restores a snapshot rather than replaying an inverse operation, so it cannot drift from what was on screen.

## Live monitor mode

Passing an `epsych.Runtime` binds the designer to a running session. `bindInterfaceFromRuntime_` adopts the session's first `hw.Teensy` interface, and `attachRuntimeListeners_` does two things:

- Listens to `ModeChange` on the runtime's [[epsych.EventHub|epsych.EventHub-Class-Reference]]. `Preview` or `Record` sets `IsLocked_`, and `refreshEnableState_` disables every mutating control on the Channels, States, and Variables tabs.
- Starts `LiveTimer` at 0.25 s, `BusyMode = 'drop'`, polling the board's `StateIndex` parameter and highlighting that node on the diagram.

A `Runtime` only gets its `EVENTS` when a session starts, so **opening the designer from RunExpt before pressing Run is an ordinary case, not an error**: the listener is skipped, a level-2 message says so, and the poll runs anyway.

The window stays available during a run precisely because watching the state machine is what you want when a paradigm is behaving oddly mid-experiment.

## Methods

| Method | Role |
|---|---|
| `setStatus(message, nextStep)` | Show what happened and what to do next. An empty `nextStep` calls `suggestNextStep()` |
| `suggestNextStep()` | Reads the program and names the next sensible action — add channels, add states, fix errors, compile, connect a board |
| `onNew`, `onNewFromTemplate`, `onOpen`, `onSave`, `onSaveAs` | File handling; each offers to save a modified program first |
| `onEditInfo` | Name, description, author, box, board |
| `onCloseRequest` | Confirm, then delete |
| `refreshAll` | Refresh every tab and the window chrome |
| `delete` | Stop both timers, delete listeners, save the window position, close the figure |

## Constants and preferences

| Constant | Value |
|---|---|
| `PREF_GROUP` | `'epsych2_teensy_TrialDesigner'` — also the figure `Tag`, which is how `closeExistingInstance_` finds an open designer |
| `UNDO_DEPTH` | `50` |
| `FILE_EXT` | `'.etsm'` |
| `APPDATA_RECENT` | `'EPsychTeensyRecentPrograms'` |
| `COLOR_*`, `SEVERITY_COLORS` | The repo palette, kept in one place so every tab tints rows the same way |

Window position is stored under `PREF_GROUP`.

## Defaults that are decisions

- **Single instance.** Constructing a designer closes any already open — the house idiom — saving that window's position on the way out. Two windows over two programs would make "the program" ambiguous for Upload and Insert Into Protocol.
- **Undo restores a snapshot, in place.** `applySnapshot_` copies fields onto the existing `Program` handle rather than replacing it, so panels holding a reference to the document do not go stale.
- **A failed load degrades to a blank program** rather than leaving the window half-built.
- **Editing locks on `Preview` and `Record`, not on "a session exists".** The designer is deliberately usable beside a configured-but-stopped session; what it must not do is let a paradigm change under a running animal.
- **The live poll uses `silenceParameterNotFound = true`.** A program that does not export `StateIndex` — or a board that is not running one — is a normal case, and logging once per 0.25 s would fill the session log.
- **Handle structs are `Hidden`, not `Access = protected`.** The tab builders are local functions inside method files, which MATLAB does not treat as class methods; protected would make them unable to write what they just built.
- **Status is two-part.** `setStatus` always pairs what happened with what to do next, and `suggestNextStep` derives the second half from the program itself, so the bar is useful without anyone writing the advice at each call site.

## Usage

```matlab
% Design offline
d = teensy.TrialDesigner(teensy.Templates.get("AppetitiveDetection"));

% With a board bound: Upload and Live I/O become available
iface = hw.Teensy('COM6');
d = teensy.TrialDesigner(program, Interface = iface);

% Live monitor, bound to a running session
d = teensy.TrialDesigner(RUNTIME);
```

Headless, the way the smoke tests drive it:

```matlab
d = teensy.TrialDesigner(program, Visible = false);
d.pushUndo('Rename state');
d.Program.renameState("Cue", "Stimulus");
d.onUndo();
delete(d);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — the document it edits
- [[teensy.Templates Class Reference|teensy.Templates-Class-Reference]] · [[teensy.Simulator Class Reference|teensy.Simulator-Class-Reference]] · [[teensy.Compiler Class Reference|teensy.Compiler-Class-Reference]]
- [[hw.Teensy Class Reference|hw.Teensy-Class-Reference]] — upload, live I/O, and the interface it inserts parameters onto
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] · [[gui.components.StatusBar Class Reference|gui.components.StatusBar-Class-Reference]]
- [[Teensy-Trial-Designer]] · [[Teensy-Program-Model]] · [[Designing-Protocols]]
- Repo docs: [teensy_TrialDesigner_UserGuide.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_TrialDesigner_UserGuide.md), [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
