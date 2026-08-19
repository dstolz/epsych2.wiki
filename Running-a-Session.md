# <img src="images/icons/run-session.svg" width="26" height="26" alt=""> Running a Session

How to use the `epsych.RunExpt` session GUI to configure subjects, attach protocols, preview trials, run and stop experiments, and save data. Written for experiment operators; the runtime internals are in [[Runtime-and-Events]] and [[Trial-Lifecycle]].

## Table of contents

- [Launching](#launching)
- [The main window](#the-main-window)
- [Setting up a session](#setting-up-a-session)
  - [Working with protocols](#working-with-protocols)
- [Session configs (`.ecfg`)](#session-configs-ecfg)
- [The pre-flight Self-Test](#the-pre-flight-self-test)
- [The Parameter Debugger](#the-parameter-debugger)
  - [Watching a parameter change over time](#watching-a-parameter-change-over-time)
- [Running](#running)
  - [Run vs. Preview](#run-vs-preview)
  - [Program states](#program-states)
  - [Pause and Stop](#pause-and-stop)
- [Where the data goes](#where-the-data-goes)
- [Customization](#customization)
- [Menus at a glance](#menus-at-a-glance)
- [Common gotchas](#common-gotchas)
- [Related pages and docs](#related-pages-and-docs)

## Launching

```matlab
epsych.RunExpt
epsych.RunExpt("C:\path\to\mySession.ecfg")            % load a config immediately
epsych.RunExpt("C:\path\to\mySession.ecfg", Run=true)  % load and start in one step
```

Only one RunExpt window exists at a time — calling it again brings the existing window to the foreground. Closing the window while an experiment is running prompts first, then stops the session and releases the hardware.

## The main window

![The RunExpt main window](images/RunExpt.png)

*Two subjects, each in their own box, sharing a protocol. The toolbar under the menus carries the one-click actions — configs, subjects, Save Data, the webcam toggles. The lamp at bottom right reports hardware state (Idle → Standby → Preview/Record), and the green status bar tells you what the program just did and what to do next.*

- **Toolbar** (under the menu bar): one-click access to the most common actions, left to right — **Browse Configs**, **Load Config**, **Refresh Config**, **Save Config**, **Subjects**, **Remove Subject**, **Save Data**, **Customize**, **Protocol Designer**, **Live View** (toggle), **Record video** (toggle), **Always On Top** (toggle), and **Wiki**. Hover any tool for its tooltip. The config tools and **Remove Subject** are disabled while a session is RUNNING; **Save Data** enables only after Stop (or on error). The two webcam toggles stay available in every state, including RUNNING — each restarts VLC and stalls the trial loop for about a second, so use them between trials where timing matters.
- **Config strip**: a line directly above the subject table naming the configuration in effect (**Config: `<filename>.ecfg`**, or *(none loaded)*). Hover it for the full path — configs with the same name routinely live under different subject folders, and this is the only place the session says which one it read.
- **Subject table**: one row per subject — **BoxID**, **Name** (unique within the session), **Protocol**, and **Version**. Subjects whose loaded protocol is older than the file on disk are flagged. Right-click a row for protocol actions, including **View Trials**.
- **Bottom control bar**: the transport buttons **Run**, **Preview**, **Pause**, **Stop**.
- **Status bar**: reports what the program is doing and what comes next; green for normal, red for failures. Double-click it to copy the text.

## Setting up a session

1. *(Recommended)* Set a default data directory: **Customize → Customize... → Data Path**.
2. Click the **Subjects** toolbar button (**Subjects → Subjects & Projects...**, `Ctrl+B`) to open the [[subject manager|Subjects-and-Projects]].
3. Pick a project, tick the animals running today, and press **Add Checked to Session**. Each one gets a free box and the protocol it last ran; the project's behavior GUI is applied at the same time. For an animal that is not in the roster yet, use **New Subject...** in the same window — it opens the usual subject dialog and files the animal into the selected project.
4. Right-click a subject row and choose **View Trials** to preview the compiled trial list before anything runs.

Duplicate names are rejected, and so is a box another subject already holds. `epsych.RunExpt.AddSubject` remains as the programmatic path for a script that builds a session directly.

### Working with protocols

Right-click a subject row:

- **Edit Protocol...** — opens the protocol in the [[Protocol Designer|Designing-Protocols]].
- **Update to Latest Version** — reloads the protocol from disk. Protocol edits are *not* picked up automatically; use this after saving in the designer.
- **Change Protocol File...** — assigns a different `.eprot` to the subject.
- **View Trials** — previews the compiled trials for that subject.
- **Edit Subject Details...** — edits this session's subject in place, mirroring the change back into the roster.
- **Show in Subject Manager** — opens the [[roster window|Subjects-and-Projects]] with that animal selected.

Which hardware backend runs the session is defined in the protocol file, not chosen in RunExpt. Protocols are validated when loaded and again at **Run**/**Preview**; protocols that need compilation are compiled automatically at start.

> ⚠️ **A protocol edited in the designer is not picked up automatically.** The session holds the copy it loaded. After saving in the Protocol Designer, use **Update to Latest Version** on the row (or **Config → Refresh Config**) — the **Version** column flags rows still on the older file, but it will not reload them for you.

> 🔑 **The protocol chooses the hardware, not this window.** If a connection fails at **Run**, the fix is in the protocol's interface configuration or the device itself — there is no backend setting in RunExpt to change.

## Session configs (`.ecfg`)

A saved config captures the subject list and protocol associations, the configured callback function names (saving function, add-subject function, timer callbacks), and EPsych version metadata.

- **Config → Save Config...** / **Load Config...** — save and restore a full session setup.
- **Config → Refresh Config** — reload the current config from disk after outside changes.
- **Config → Recent Configs** — one-click reload of configs used in the past seven days.
- **Config → Browse Configs...** — recursively lists `.ecfg` files under the root set in **Customize → Customize... → Config Browser Root**.

## The pre-flight Self-Test

**Help → Run Self-Test...** (`Ctrl+D`) runs real checks against whatever is currently loaded, moving failure discovery to *before* you press Run: it compiles protocols (on an isolated copy), exercises the trial selector, writes and reads back probe data files, and probes hardware. Nine check groups cover environment and installation, callback functions, timer accuracy, config and subjects, protocol (including the required `x_NewTrial_<BoxID>`, `x_ResetTrig_<BoxID>`, `x_TrialComplete_<BoxID>` trigger parameters), trial selection, hardware, data saving, and GUI wiring.

![The Self-Test window after a run](images/SelfTest.png)

*A real pre-flight result. The two red rows are the point of the window: the selected one expands below into details and a **What to do** remedy — here, a subject was put in box 2 while the protocol only defines the box-1 trigger parameters, so the run would have aborted at start. The `[!]` groups are the invasive ones, opt-in via the toolbar checkboxes.*

> 🔑 **Run the Self-Test before the first session on a new or edited protocol.** It moves failure discovery to before you press **Run** — a missing `x_NewTrial_<BoxID>` trigger, an unwritable data path, or a stale protocol is found in seconds instead of aborting a session with an animal in the box.

Each check reports `PASS` / `FAIL` / `WARN` / `SKIP` / `INFO`; every failure carries a **What to do** remedy. Three invasive groups (connect hardware, launch the Behavior GUI, cycle GUI state) are opt-in, marked `[!]`, and refused while a session is running. **Copy Report** / **Save Report...** produce a shareable plain-text report, and every run is fully logged under `.error_logs/`.

The engine also runs headlessly:

```matlab
st  = epsych.SelfTest;   % binds to the open session
res = st.run();
disp(st.formatReport(res))
```

Full reference: [documentation/overviews/RunExpt_SelfTest.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_SelfTest.md).

## The Parameter Debugger

**Help → Parameter Debugger...** (`Ctrl+E`) lists every parameter the loaded protocol defines — including the ones no behavior GUI exposes — in one table you can read and write by hand. It answers the question a behavior GUI cannot: *is the hardware actually holding what I think it is?*

![The Parameter Debugger over a detection protocol](images/components/ParameterDebugger.png)

*A detection protocol's thirteen parameters after **Read All** — every Value cell green, because every read came back. The trigger rows have no value to show; the legend along the bottom decodes the tints, and the count on the right (`1 of 1 interface(s) live`) says the backend really was connected.*

**It never polls.** A read happens only when you ask for one — **Read All** (`F5`), **Read Selected** (`Ctrl+Enter`), or a double-click on a parameter's name. That is what makes it safe to leave open beside a running experiment: it adds no hardware traffic of its own. When you want a value that updates itself, use the polling monitor in your behavior GUI instead ([[Behavior-GUI-Components]]).

> 🔑 **The debugger never polls, so it is safe to leave open during a run.** Every read is one you asked for — **Read All** (`F5`), **Read Selected**, or a double-click. Nothing here adds hardware traffic on its own; for a value that updates itself use a polling monitor in the behavior GUI instead.

**Colour on the Value cell is the read report:**

| Colour | Meaning |
|---|---|
| pale green | the read came back |
| blue | this window wrote the value, and it read back as written |
| amber | it was written, but reads back as something else |
| pale red | the read or the write threw, or the text could not be parsed |
| grey | cannot be read — write-only, or a buffer the sweep skipped |
| uncoloured | never read |

Amber is not an error: clamping to `Min`/`Max`, an `Expression`, and a coarse hardware quantiser all legitimately change a written value, and the note column shows both numbers (`wrote 5.4, read 5`). Uncoloured matters just as much — a row nobody has asked about never looks like one that came back empty.

To write, type into the **Value** cell; every write is followed immediately by a read-back, because on live hardware that is the only proof it landed. A **write-only** parameter has no read-back to offer, so the cell shows the value after `Min`/`Max` clamping — what was stored, not what the device confirmed — and the note says so. Numeric text is checked against a numeric-literal pattern before it is evaluated, so a cell pointed at live hardware cannot run arbitrary code; the result is checked too, since `1e999` and `(-1)^0.5` are digits alone but not a number any backend can take. Triggers are fired with **Fire Trigger** rather than by typing.

Two things to know when a value looks wrong:

- **`(offline)`** on a **Last Read** timestamp means the backend was never asked, because that interface is not connected — the value shown is the design-time default the host holds. The count on the right (`13 parameter(s) | 1 of 1 interface(s) live`) says the same thing for the whole source.
- The **`expr`** and **`per-trial`** flags explain most writes that appear not to stick: an `Expression` is re-evaluated on every dispatch, and a per-trial parameter is rewritten by the trial dispatcher at the start of the next trial.

> ⚠️ **Uncoloured, grey, and `(offline)` do not mean "the value is zero".** Uncoloured means nobody asked; grey means the parameter cannot be read; `(offline)` means the interface was never connected and you are looking at the design-time default. Only a green or blue cell is evidence about what the hardware currently holds.

The window works before a run as well as during one — the **Source** dropdown lists one entry per subject in the session, and marks `- live` the one a run is actually using. Full reference: [documentation/gui/gui_ParameterDebugger.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDebugger.md).

### Watching a parameter change over time

A table of numbers answers *what is it now*. It cannot answer *is it moving, and when did it move* — whether the staircase is stepping, whether an ITI really is being redrawn each trial, whether a level drifts after an hour. Select the rows and press **Track Selected** (`Ctrl+T`, also on the right-click menu) to open `gui.ParameterTracker`: those parameters plotted against seconds since tracking started, one colour each.

This window is the one that **does** poll — which is exactly why it is a separate window rather than a tab in the debugger. It owns its timer, the rate is yours to set (0.1–20 Hz, default 5), and a **Pause** button stops the reads; bus traffic is something you visibly turn on rather than something a diagnostic window does behind your back.

Three behaviors worth knowing before you read a trace:

- **Only scalars can be tracked** — `Float`, `Integer`, `Boolean`, and untyped parameters that are not write-only. A buffer, a string, or a write-only parameter is refused when you add it, with the reason on the status line, rather than drawn as a flat line that means nothing.
- **A gap is a gap.** Every sample carries the clock at the moment of the read, so a period the timer could not keep (a slow backend, a busy MATLAB) widens the spacing between points instead of quietly drifting the time axis away from real time. A read that fails or comes back non-scalar is `NaN`, so the line breaks — an honest picture of a backend that stopped answering.
- **The y-axis is shared.** A 20 kHz frequency alongside a 3-second ITI flattens the ITI onto the bottom of the plot; use **Track Selected in New Plot** for a second window when the scales are that far apart.

Right-click the plot for **Assign Data to Command Window** to take the recording away as `PT.Time` / `PT.Values` / `PT.Names`, or call `T.data` on the object. Nothing but the window position is remembered — what was tracked, and everything sampled, belongs to the one debugging session. Full reference: [documentation/gui/gui_ParameterTracker.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterTracker.md).

## Running

### Run vs. Preview

- **Run** starts the experiment in Record mode.
- **Preview** is a dry run — the session executes identically but data are marked as a test. Preview never records video.

Clicking either one: raises MATLAB process priority to reduce timing jitter, resets the runtime, validates and compiles each protocol as needed, connects the protocol's hardware interfaces, creates a temporary `DATA` directory with one crash-recovery `.mat` and journal per subject, starts the trial timer (default period 0.01 s, configurable in **Customize**), sets the hardware mode, and launches the Behavior GUI if one is configured (see [[Building-a-Behavior-GUI]]).

### Program states

The session moves through a fixed state machine, and button enabling follows it — Add/Remove/Edit actions are disabled while running:

```
NOCONFIG → CONFIGLOADED → READY → RUNNING → POSTRUN → STOP
```

`ERROR` is reachable from any state. The status bar announces each change (Ready, Session running, Preview running, Session stopped, Session ended with an error).

### Pause and Stop

- **Pause** requests a pause via the runtime's ModeChange event; exact behavior depends on your hardware and listeners.
- **Stop** signals Stop, returns the hardware to Idle, stops the timers, and enables **Save Data**. The hardware connection stays open so you can run again without reconnecting; it is released only when you close the window.

## Where the data goes

During the session, every completed trial is appended to a per-subject crash-recovery journal (`RUNTIME_DATA_<name>_Box_<nn>_<timestamp>.epj`) in the temporary data directory — a mid-session computer failure loses at most the in-progress trial. The journal is merged into the matching `.mat` when the session stops; after a crash, `epsych.TrialJournal.recover` does the merge instead. See [[Data-and-Save-Functions]].

> 🔑 **Trials are journalled as they complete — a crash costs at most the trial in progress.** The `.epj` journal is merged into the `.mat` at **Stop**; after a crash, run `epsych.TrialJournal.recover` to do the merge instead. **Save Data** is still the step that produces the final file, and it only enables after **Stop**.

After **Stop** (or on error), click the **Save Data** toolbar button. The default saving function, `ep_SaveDataFcn(RUNTIME)`, prompts once per subject for an output `.mat` file. Both the saving function and the suggested data path are configurable — see **Customize → Customize...** and [[Data-and-Save-Functions]] for the data format and how to write a custom saver.

## Customization

Settings are split by **what owns them**. **Customize → Customize...** (`Ctrl+U`, also the gear toolbar button) holds what describes *this machine*; values persist in MATLAB preferences and travel with `.ecfg` files. Key settings: **Saving Function** (`ep_SaveDataFcn`), **Add Subject Function** (`epsych.DefaultSubject.open`), **Subject Roster File** (which shared `.esub` roster this rig reads), **Data Path**, **Config Browser Root**, **Video Recording Path**, **Intan Recording Path** and **Settings File** (paths must contain no spaces), **Error Log Path** (must be absolute; defaults to `<EPsych root>\.error_logs`) and **Error Log Viewer** (`notepad.exe` on Windows), and **Timer Period**. The Intan settings belong to the `hw.Intan_RHX` backend, which is 🚧 under development and may not be fully functional yet.

Everything a *paradigm* decides — the behavior GUI, the saving function, the timer period, the data path, the video and Intan roots — belongs to the **project** instead: **Subjects → Subjects & Projects → Project → Edit Project... → Session Defaults**. Those are applied to the session when that project's animals are committed, so a rig alternating between two paradigms picks up the right settings from the animals it is running rather than from a per-rig setting. A project can name no behavior GUI at all, and the session still runs — you just get no live performance window. See [[Subjects-and-Projects]] and [[Building-a-Behavior-GUI]].

> 🔑 **Settings are split by who owns them: the rig or the paradigm.** **Customize** describes *this machine* (data path, log path, roster file, config root) and persists in MATLAB preferences. The **project** carries what the *paradigm* decides (behavior GUI, saving function, timer period, data path, video and Intan roots) and applies it when that project's animals are committed — so a rig alternating between paradigms gets the right settings from the animals it is running. Nothing a project applies is written back to the rig's preferences.

Video recording (the **Record video** toolbar toggle) and the live webcam view are covered in [[Video-and-Peripherals]], along with **Utilities → Video → Webcam Recorder Setup...**, the batch video converter, and the commutator GUI.

## Menus at a glance

- **Config** — Browse / Load / Refresh / Save Config, Recent Configs.
- **Subjects** — Subjects & Projects... (`Ctrl+B`, the [[subject manager|Subjects-and-Projects]]), Remove Selected Subject, and Roster File... (which `.esub` roster this rig uses).
- **Customize** — Customize... (all settings above).
- **Utilities** — the standalone tools, launched from the session window instead of the command line: Protocol Designer... (`Ctrl+P`), Teensy Trial Designer..., a **StimGen** submenu (Stimulus Player..., Stimulus Inspector..., Calibration GUI... — see [[Stimuli-and-Calibration]]), Commutator GUI (`Ctrl+G`), and a **Video** submenu (Webcam Recorder Setup... `Ctrl+W`, Live Webcam View (No Recording), Batch Video Converter...). Each opens its own window with its own lifecycle; one that fails to open reports on the status bar rather than interrupting the session.
- **View** — Always On Top (also the pushpin toolbar toggle) and Version Info (`Ctrl+I`), which names the toolbox version, the git commit, and the worktree when the session is running from one.
- **Help** — Open Current Error Log, Open Current Error Log (External Viewer), Run Self-Test... (`Ctrl+D`), Parameter Debugger... (`Ctrl+E`), Assign RUNTIME to Command Window, Verbosity..., an **Example Experiments** submenu opening the [[Your-First-Experiment]] and [[Two-AFC-Task]] walkthroughs in a browser, and links to the repository, the documentation, and the commit-history overview.

Keyboard: `Ctrl+0`–`Ctrl+4` set message verbosity; menu accelerators are shown next to each item.

## Common gotchas

- **Protocol edits are not picked up automatically** — use **Update to Latest Version** or **Config → Refresh Config**.
- **Save Data is intentionally post-run** — it enables after Stop (and on error).
- **Hardware comes from the protocol** — if a connection fails, check the protocol's interface configuration and the device, not RunExpt.
- **Check before you run** — the Self-Test catches a missing trigger parameter, an unwritable data path, or a stale protocol before the session starts rather than partway through.
- **A value that looks wrong may never have been read** — the Parameter Debugger marks a disconnected interface `(offline)`, which is the difference between hardware holding the wrong value and hardware never having been asked.

More in [[Troubleshooting]].

## Related pages and docs

- [[Quick-Start]] — the condensed first session
- [[Subjects-and-Projects]] — the roster the subject list is filled from
- [[Designing-Protocols]] — building the protocols this GUI runs
- [[Data-and-Save-Functions]] — data format and custom saving
- [[Training-and-Online-Analysis]] — live performance monitoring during a run
- Full GUI reference: [documentation/overviews/RunExpt_GUI_Overview.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_GUI_Overview.md)
