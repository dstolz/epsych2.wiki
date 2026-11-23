# Parameter Files and Phases

This page explains how operators adjust experiment parameters during and between sessions: the parameter widgets found in task GUIs (edit, monitor, staged commits), and phase files — named parameter sets that move a subject between training stages without editing the protocol. It is written for people running sessions; GUI builders should also see [[Building-a-Behavior-GUI]].

## Table of contents

- [Parameters in a running session](#parameters-in-a-running-session)
- [Editing values: staged vs. immediate](#editing-values-staged-vs-immediate)
- [Watching values: Parameter_Monitor](#watching-values-parameter_monitor)
- [Phases: named parameter sets for training stages](#phases-named-parameter-sets-for-training-stages)
  - [What is in a phase file](#what-is-in-a-phase-file)
  - [Using the phase selector](#using-the-phase-selector)
    - [Loading only some parameters](#loading-only-some-parameters)
    - [Bringing a phase up to the current protocol](#bringing-a-phase-up-to-the-current-protocol)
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

*Left: three `gui.components.Parameter_Control` edit fields under one `gui.components.Parameter_Update` button, disabled here because nothing has been edited yet. Center: `gui.components.Parameter_Monitor` in `graphical` mode — the boolean `InTrial` renders as a lamp, numerics as value labels. Right: `gui.components.PhaseSelector`, with **Load** and **Parameters...** greyed until a phase is chosen from the dropdown. Saving the live session as a phase, changing the phase folder and the other housekeeping actions are on the component's right-click menu.*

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

**A staged edit survives the trial boundary.** The dispatcher re-writes every per-trial parameter at the start of each trial; that re-write of the *old* value no longer replaces your pending edit, so the button stays green and a click commits what you typed. A write that genuinely *changes* the parameter — a phase load, a linked parameter — is newer than your edit and replaces it: the control shows the new value, the highlight clears, and the discarded edit is logged. (Randomized, expression-driven, and staircase-managed parameters change at every dispatch, so they cannot hold a staged edit across a boundary.) A value committed between a phase load and the next trial boundary also survives the recompile that load scheduled, rather than lasting one trial.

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

The phase selector's **Save Current Parameters as Phase...** calls `epsych.Runtime.writeParametersProtocol`, which writes `RUNTIME.Protocol.toStruct()` into a MAT file with the `.eprot` extension.

On load, `epsych.Runtime.readParameters` resolves each entry to the live parameter by `ParentType` (which interface type owned it) and `Name`. Entries with no match are skipped, so a phase file survives protocol changes gracefully.

A JSON phase file is also accepted: one object per parameter — name, value, bounds, randomization flag, callbacks as strings, plus `ParentType` — excluding trigger and invisible parameters. Saves are always `.eprot`, which has no such exclusion and captures everything; `epsych.Runtime.createTemplateJSON` writes a JSON starter file if you need to hand-author one.

### Using the phase selector

`gui.components.PhaseSelector` appears in task GUIs as a dropdown above two buttons, **Load** and **Parameters...**, with a description line below. Everything else — saving, changing the directory, updating phases — is on a **right-click menu** shared by every part of the component. The configured phase directory is scanned for `*.eprot` and `*.json` files, each listed by filename followed by the version of the protocol it was captured from — `Phase_5_Psychometric_Testing (v103.260820)`. Saving a phase never mints a version of its own, so a folder reading `v103, v103, v101, v103` says at a glance which stage was last captured from an older protocol; a phase with no recorded version is listed without one.

- **Dropdown** — pick a phase. Selecting alone changes nothing; it prints a comparison table to the MATLAB command window showing each parameter's current value next to the value the phase would apply, so you can sanity-check before committing. While a phase is selected but not loaded, the button reads **Load \*** in amber.
- **Load** — apply the phase. Values are written to the live parameters and synchronized into the trial table, and a recompile is requested for the next safe trial boundary so the phase's *trial structure* takes effect too.
- **Parameters...** — choose which of the phase's parameters Load will apply, and optionally load a different value for some of them ([below](#loading-only-some-parameters)).

The right-click menu holds **Save Current Parameters as Phase...** (formerly the Save button; you are prompted for a name), **Change Phase Directory...** (formerly Dir...), **Rescan Phase Directory**, **Print Phase Changes to Command Window**, **Always Choose Before Loading** (every Load opens the parameter chooser first; remembered on this computer), **Clear Parameter Selection**, and the two **Update ... to Session Protocol** items ([below](#bringing-a-phase-up-to-the-current-protocol)).

> ⚠️ **Selecting a phase applies nothing — only Load does.** Picking from the dropdown prints a current-vs-proposed comparison to the command window; read it, then click **Load**. Entries in the file that no longer match a live parameter are skipped silently, which is what lets an old phase file survive a protocol change.

**During a run, Load also re-dispatches the trial the rig is holding.** That trial was dispatched with the previous phase's values, so a load that changed anything while the session is in Record or Preview regenerates it at once with the new values — exactly as the [[Regenerate Trial|Behavior-GUI-Components]] button does — instead of waiting for the next trial. Like that button, this **interrupts a trial in progress** without asking, and the trial counter does not move; the session notes record it (`Regenerated trial 12 (row 3): phase "..." loaded`). A load that changed nothing, or one made while the session is idle, does not regenerate.

The session-control buttons — **Deliver Trials** and the paradigm's momentary toggles — are never moved by a load, even though the phase file recorded whatever state they were in when it was saved; otherwise loading a phase saved mid-session would start delivering trials the moment you pressed Load. Genuine on/off settings such as **Present Catch Trials** load normally.

Typical workflow:

1. During setup, get each training stage's parameters right once, then right-click → **Save Current Parameters as Phase...** for each stage, into the task's phase directory (e.g. `paradigms/BehaviorGUIs/@cl_AppetitiveDetection_BehaviorGUI/Phases/`).
2. In later sessions, pick the subject's stage from the dropdown, review the printed changes, then **Load**.

Loads are logged on the runtime (`RUNTIME.Phase`) with a timestamp and source path, so the session record shows which phase was active.

#### Loading only some parameters

To keep some of the session's current settings — a delay tuned for this animal — or to load one value differently this time, press **Parameters...**. The chooser lists every parameter the phase would change, each checked, with its **Current** and **New** value, its unit, and any **Other Changes** (range, roved levels, expression, randomization). Tick **Show unchanged** to see the rest.

- **Unchecked** means *leave it exactly as it is now* — value, range, levels, and expression, including through the recompile the load schedules.
- **Type into a shaded New cell** to load that value instead of the phase's, **for this load only**: the phase file is not changed. A cell is not editable when its value is not one fixed number you could choose — computed by an expression, randomized, roved, a stimulus or buffer, or read-only — and what you type is checked against the phase's range.
- **OK keeps the answer until you press Load**; the button then reads **Parameters... \*** and the description says how many parameters Load will apply. A kept selection belongs to one phase: choosing another phase discards it, and if the phase file is saved again before you load, **Load refuses** rather than guess what your unchecks now mean.

The session notes record what was kept and every edited value beside the file's (`StimDelay = 300 (phase: 250)`).

#### Bringing a phase up to the current protocol

A phase is a whole protocol snapshot, so **loading one saved under an older protocol version puts the old parameter definitions back** — a unit, a visibility, an expression the protocol has since changed. The version beside each phase name is how you spot one: a phase reading `v3` in a session running `v7`.

Right-click → **Update Selected Phase to Session Protocol...** rewrites the phase so it is the session's protocol version carrying the phase's own settings: **the phase keeps its values** (value, levels, range, randomization); **the protocol wins on structure** (unit, type, visibility, expression, interfaces, trial options); parameters added to or removed from the protocol are added or removed. Where the protocol changed what a value *means* — its type, unit, or array-ness — the protocol's value is taken and the confirmation names each one. You see what will change before anything is written, nothing is loaded into the session, and the previous content stays inside the file — **Protocol Designer → Version History** can restore it. **Update All Phases to Session Protocol...** does the same for the whole directory, leaving alone any phase that looks like it belongs to another protocol or was saved from a newer version.

The target is the protocol version **this session runs**, read from the protocol file — never the live session, whose values carry your edits and any per-subject [[parameter defaults|Subjects-and-Projects#parameter-defaults-for-one-animal]].

### Adding a phase selector to your GUI (builders)

```matlab
ps = gui.components.PhaseSelector(RUNTIME, phaseDir);   % phaseDir contains *.eprot phase files
ps.createGUI(parentContainer);               % dropdown + Load/Parameters... + description + right-click menu
```

Individual controls (`addPhaseSelectDropdown`, `addLoadPhaseButton`, `addSelectParametersButton`, `addSavePhaseButton`, `addChangeDirectoryButton`, `addDescriptionLabel`) can be placed separately for custom layouts; each carries the shared right-click menu. Create the component even when the phase directory does not exist yet — Save on the right-click menu is how the first phase gets made. `RegenerateOnLoad = false` turns off the post-load regeneration. In a `gui.BehaviorGUI` subclass, `obj.register(ps)` handles cleanup — see [[Building-a-Behavior-GUI]]. Full reference: [PhaseSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/PhaseSelector.md).

## How the pieces fit together

- **Per-trial tweaks** during a session: edit a control, click **Update Parameters**.
- **Stage changes** between (or during) sessions: **Load** a phase — a bulk version of the same commit, with a printed preview.
- **One animal's own values**, every session: [[per-subject parameter defaults|Subjects-and-Projects#parameter-defaults-for-one-animal]], applied at every Run from the roster. A phase loaded mid-session overrides them for the rest of that session.
- **Automated stepping** driven by the subject's performance: adaptive training adjusts one parameter for you — see [[Training-and-Online-Analysis]].

All three paths converge on the same `hw.Parameter` objects and trial table, so they compose safely; a control whose parameter is changed by a phase load highlights the external change rather than fighting it.

## See also

- [[Running-a-Session]] — where parameter adjustment fits in a session
- [[Building-a-Behavior-GUI]] — wiring these widgets into a custom GUI
- [[Training-and-Online-Analysis]] — adaptive training and performance displays
- [[Protocol-Internals]] — how parameters and the trial table are compiled from a protocol
