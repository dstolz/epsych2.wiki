# Parameter Files and Phases

This page explains how operators adjust experiment parameters during and between sessions: the parameter widgets found in task GUIs (edit, monitor, staged commits), and phase files — named parameter sets that move a subject between training stages without editing the protocol. It is written for people running sessions; GUI builders should also see [[Building-a-Behavior-GUI]].

## Table of contents

- [Parameters in a running session](#parameters-in-a-running-session)
- [Editing values: staged vs. immediate](#editing-values-staged-vs-immediate)
- [Watching values: Parameter_Monitor](#watching-values-parameter_monitor)
- [Phases: named parameter sets for training stages](#phases-named-parameter-sets-for-training-stages)
  - [What is in a phase file](#what-is-in-a-phase-file)
  - [Using the phase selector](#using-the-phase-selector)
  - [Adding a phase selector to your GUI (builders)](#adding-a-phase-selector-to-your-gui-builders)
- [How the pieces fit together](#how-the-pieces-fit-together)
- [See also](#see-also)

## Parameters in a running session

Every adjustable value in a session — timing, sound level, trigger flags — is an `hw.Parameter` owned by a hardware or software interface (see [[Hardware-Abstraction-Layer]] for the model). Task GUIs expose them through three cooperating widgets:

| Widget | Role |
|---|---|
| `gui.components.Parameter_Control` | Edit one parameter (edit field, dropdown, checkbox, toggle, momentary button, or read-only label) |
| `gui.components.Parameter_Update` | The **Update Parameters** button that commits staged edits |
| `gui.components.Parameter_Monitor` | Read-only live display that polls parameters (table, text, or lamp/label/gauge dashboard) |

![The three parameter widgets and the phase selector](images/ParameterWidgets.png)

*Left: three `gui.components.Parameter_Control` edit fields under one `gui.components.Parameter_Update` button, disabled here because nothing has been edited yet. Center: `gui.components.Parameter_Monitor` in `graphical` mode — the boolean `InTrial` renders as a lamp, numerics as value labels. Right: `gui.components.PhaseSelector`, with **Load** greyed until a phase is chosen from the dropdown, **Save** writing the live session out as a phase, and **Dir...** repointing the component at another phase folder.*

## Editing values: staged vs. immediate

Most editable controls in an EPsych task GUI use **staged commits** (`autoCommit=false`, the default). Typing a new value does not change anything yet:

1. You edit the control. It highlights (green by default) to show a pending, uncommitted edit, and the **Update Parameters** button enables.
2. Clicking **Update Parameters** writes the new values into the trial table (`RUNTIME.TRIALS.trials`), so they apply **from the next trial onward**. For hardware-backed parameters this deliberately does not poke the device mid-trial.
3. If nothing is pending, the button disables and reads **"Nothing to Update"**.

> 🔑 **Typing a value changes nothing until you click Update Parameters.** The green highlight means *pending*, not applied, and a commit takes effect from the **next trial** — the device is deliberately not poked mid-trial. Once committed there is no undo; `Ctrl+click` (**Reset Parameters**) only discards edits that are still pending.

Two keyboard modifiers change what a click does:

- **Ctrl + Shift + Alt + click** — *immediate* mode: additionally writes the value straight into the underlying `hw.Parameter` (and hence the hardware) right away, rather than waiting for the next trial boundary.
- **Ctrl + click** — the button relabels to **"Reset Parameters"**: clicking discards all pending edits and restores each control from the value its parameter currently holds. Nothing is written anywhere. Once an edit is committed, there is no undo.

Some controls are configured to commit immediately (`autoCommit=true`) — typically toggle buttons like "Deliver Trials" and momentary action buttons (which fire `Parameter.Trigger` rather than writing a value). These need no Update click.

Controls also give feedback beyond the pending-edit highlight: a distinct color when the parameter changed *externally* (e.g., another component or a phase load wrote it), and a brief error flash when input fails validation. Controls disable automatically when the system state does not permit edits.

Details: [Parameter_Control.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Control.md), [Parameter_Update.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Update.md).

## Watching values: Parameter_Monitor

`gui.components.Parameter_Monitor` is the read-only counterpart: hand it parameters and a poll period and it renders them live. Three display types:

- **table** (default) — sortable, rearrangeable table of Parameter/Value plus optional property columns
- **graphical** — a dashboard of lamps (booleans such as `InTrial`), value labels that flash on change, and gauges
- **text** — one `Name: Value` line per parameter

Right-click any display to choose which parameters are shown and in what order; hidden parameters are skipped by the poll entirely. The visible set, order, and table sorting persist across MATLAB sessions via preferences, keyed to the hosting figure. See [Parameter_Monitor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Monitor.md) for styles, layout options, and the runtime API.

## Phases: named parameter sets for training stages

A **phase file** is a saved parameter set under a name like `1_Shaping.eprot` or `3_Psychometric.eprot`. Phases let an operator move a subject between training stages — shaping → detection → psychometric testing — by loading a file, instead of editing the protocol or restarting the session.

A phase file *is* a protocol file. Saving a phase serializes the whole session protocol, so the file carries not just current values but design-time `Values` lists, `Expression`s, and trial options — which means a phase can change the trial structure, not only the numbers. It opens in `epsych.ProtocolDesigner` like any other `.eprot`.

> 🔑 **A phase file *is* a protocol file.** Saving one serializes the whole session protocol — design-time `Values`, `Expression`s, and trial options, not just the current numbers — so loading a phase can change the trial structure, not only the levels. It opens in the Protocol Designer like any other `.eprot`.

### What is in a phase file

The phase selector's **Save** button calls `epsych.Runtime.writeParametersProtocol`, which writes `RUNTIME.Protocol.toStruct()` into a MAT file with the `.eprot` extension.

On load, `epsych.Runtime.readParameters` resolves each entry to the live parameter by `ParentType` (which interface type owned it) and `Name`. Entries with no match are skipped, so a phase file survives protocol changes gracefully.

A JSON phase file is also accepted: one object per parameter — name, value, bounds, randomization flag, callbacks as strings, plus `ParentType` — excluding trigger and invisible parameters. Saves are always `.eprot`, which has no such exclusion and captures everything; `epsych.Runtime.createTemplateJSON` writes a JSON starter file if you need to hand-author one.

### Using the phase selector

`gui.components.PhaseSelector` appears in task GUIs as a dropdown with **Load** and **Save** buttons. The configured phase directory is scanned for `*.eprot` and `*.json` files, each listed by filename followed by the version of the protocol it was captured from — `Phase_5_Psychometric_Testing (v103.260820)`. Saving a phase never mints a version of its own, so a folder reading `v103, v103, v101, v103` says at a glance which stage was last captured from an older protocol; a phase with no recorded version is listed without one.

- **Dropdown** — pick a phase. Selecting alone changes nothing; it prints a comparison table to the MATLAB command window showing each parameter's current value next to the value the phase would apply, so you can sanity-check before committing.
- **Load** — apply the phase. Values are written to the live parameters and synchronized into the trial table so trials already dispatched use them, and a recompile is requested for the next safe trial boundary so the phase's *trial structure* takes effect too.
- **Save** — write the current session protocol to a new phase file (you are prompted for a name).

> ⚠️ **Selecting a phase applies nothing — only Load does.** Picking from the dropdown prints a current-vs-proposed comparison to the command window; read it, then click **Load**. Entries in the file that no longer match a live parameter are skipped silently, which is what lets an old phase file survive a protocol change.

Typical workflow:

1. During setup, get each training stage's parameters right once, then **Save** a phase file per stage into the task's phase directory (e.g. `paradigms/BehaviorGUIs/@cl_AppetitiveDetection_BehaviorGUI/Phases/`).
2. In later sessions, pick the subject's stage from the dropdown, review the printed changes, then **Load**.

Loads are logged on the runtime (`RUNTIME.Phase`) with a timestamp and source path, so the session record shows which phase was active.

### Adding a phase selector to your GUI (builders)

```matlab
ps = gui.components.PhaseSelector(RUNTIME, phaseDir);   % phaseDir contains *.eprot phase files
ps.createGUI(parentContainer);               % dropdown + Load/Save buttons
```

Individual controls (`addPhaseSelectDropdown`, `addLoadPhaseButton`, `addSavePhaseButton`, `addDescriptionLabel`) can be placed separately for custom layouts. In a `gui.BehaviorGUI` subclass, `obj.register(ps)` handles cleanup — see [[Building-a-Behavior-GUI]]. Full reference: [PhaseSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/PhaseSelector.md).

## How the pieces fit together

- **Per-trial tweaks** during a session: edit a control, click **Update Parameters**.
- **Stage changes** between (or during) sessions: **Load** a phase — a bulk version of the same commit, with a printed preview.
- **Automated stepping** driven by the subject's performance: adaptive training adjusts one parameter for you — see [[Training-and-Online-Analysis]].

All three paths converge on the same `hw.Parameter` objects and trial table, so they compose safely; a control whose parameter is changed by a phase load highlights the external change rather than fighting it.

## See also

- [[Running-a-Session]] — where parameter adjustment fits in a session
- [[Building-a-Behavior-GUI]] — wiring these widgets into a custom GUI
- [[Training-and-Online-Analysis]] — adaptive training and performance displays
- [[Protocol-Internals]] — how parameters and the trial table are compiled from a protocol
