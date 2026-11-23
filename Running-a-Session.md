# <img src="images/icons/run-session.svg" width="26" height="26" alt=""> Running a Session

How to use the `epsych.RunExpt` session GUI to configure subjects, attach protocols, preview trials, run and stop experiments, and save data. Written for experiment operators; the runtime internals are in [[Runtime-and-Events]] and [[Trial-Lifecycle]].

## Table of contents

- [Launching](#launching)
- [The main window](#the-main-window)
- [Setting up a session](#setting-up-a-session)
  - [Working with protocols](#working-with-protocols)
- [There is no session file](#there-is-no-session-file)
- [The pre-flight Self-Test](#the-pre-flight-self-test)
- [The Parameter Debugger](#the-parameter-debugger)
  - [Watching a parameter change over time](#watching-a-parameter-change-over-time)
- [Running](#running)
  - [Run vs. Preview](#run-vs-preview)
  - [Program states](#program-states)
  - [What a running session looks like](#what-a-running-session-looks-like)
  - [Pause and Stop](#pause-and-stop)
- [Where the data goes](#where-the-data-goes)
- [Reviewing a finished session](#reviewing-a-finished-session)
- [Customization](#customization)
- [Menus at a glance](#menus-at-a-glance)
- [Common gotchas](#common-gotchas)
- [Related pages and docs](#related-pages-and-docs)

## Launching

```matlab
epsych.RunExpt                                              % empty session
epsych.RunExpt("Aversive Detection")                        % every active animal in that project
epsych.RunExpt("Aversive Detection", Subjects=["M1","M2"])  % just these two
epsych.RunExpt("Aversive Detection", Subjects="M1", Run=true)  % assemble and start
```

The positional argument names a **project in the subject roster**, not a file. Naming one assembles the whole session — its subjects, each animal's protocol and box, and the session settings each membership carries. There are no configuration options at launch: the project names the grouping, and everything else rides the membership. `Boxes` and `Protocols` override the per-subject defaults where a script needs to.

Only one RunExpt window exists at a time — calling it again brings the existing window to the foreground. Closing the window while an experiment is running prompts first, then stops the session exactly as **Stop** does — the saving function runs — before releasing the hardware. Deleting the session object from a script (`delete(rx)`) does the same without the prompt.

## The main window

![The RunExpt main window](images/RunExpt.png)

*Two subjects, each in their own box, sharing a protocol. The toolbar under the menus carries the one-click actions — subjects, protocol reload, Save Data, session review, the webcam toggles. The lamp at bottom right reports hardware state (Idle → Standby → Preview/Record), and the green status bar tells you what the program just did and what to do next.*

- **Toolbar** (under the menu bar): one-click access to the most common actions, left to right — **Subjects**, **Remove Subject**, **Reload Protocols**, **Save Data**, **Review Saved Session**, **Customize**, **Protocol Designer**, **Live View** (toggle), **Record video** (toggle), **Always On Top** (toggle), and **Wiki**. Hover any tool for its tooltip. The subject tools are disabled while a session is RUNNING; **Save Data** enables only after Stop (or on error). The webcam toggles and **Review Saved Session** stay available in every state, including RUNNING — the webcam ones each restart VLC and stall the trial loop for about a second, so use them between trials where timing matters.
- **Subject table**: one row per subject — **BoxID**, **Name** (unique within the session), **Protocol**, and **Version**. Subjects whose loaded protocol is older than the file on disk are flagged. Right-click a row for protocol actions, including **View Trials**.
- **Bottom control bar**: the transport buttons **Run**, **Preview**, **Pause**, **Stop**.
- **Status bar**: reports what the program is doing and what comes next; green for normal, red for failures. Double-click it to copy the text.

## Setting up a session

1. *(Recommended)* Set a default data directory: **Customize → Customize... → Data Save Path**.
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

> ⚠️ **A protocol edited in the designer is not picked up automatically.** The session holds the copy it loaded. After saving in the Protocol Designer, use **Update to Latest Version** on the row, or **Subjects → Reload All Protocols from Disk** (`Ctrl+R`, the circular-arrow tool) to put every subject onto the freshly saved file at once. The **Version** column flags rows still on the older file, but it will not reload them for you.

> 🔑 **The protocol chooses the hardware, not this window.** If a connection fails at **Run**, the fix is in the protocol's interface configuration or the device itself — there is no backend setting in RunExpt to change.

## There is no session file

There is nothing to save at the end of a session, and nothing to load at the start of the next one. The [[subject roster|Subjects-and-Projects]] already holds everything a session needs: which animals exist, which project they belong to, which protocol each one last ran, and — on each animal's **membership** — the behavior GUI, saving function, timer period, data path, and recording roots the paradigm decided. Committing subjects applies all of it.

So tomorrow's session is the same ticks in **Subjects & Projects**, or one call:

```matlab
epsych.RunExpt("Aversive Detection")
```

> 🔑 **The roster replaced the session file.** EPsych used to save a `.ecfg` capturing the subject list, protocol associations, and callback settings. That subsystem is gone — with it the **Config** menu, its four toolbar tools, and the config browser. A stale `epsych.RunExpt('mySession.ecfg')` now fails with *No project matches*, which is the migration message: name the project instead. Rebuild an old config's contents once in **Subjects & Projects** and the roster carries it from then on.

## The pre-flight Self-Test

**Help → Diagnostics → Run Self-Test...** (`Ctrl+D`) runs real checks against whatever is currently loaded, moving failure discovery to *before* you press Run: it compiles protocols (on an isolated copy), exercises the trial selector, writes and reads back probe data files, and probes hardware. Nine check groups cover environment and installation, callback functions, timer accuracy, config and subjects, protocol (including the required `x_NewTrial_<BoxID>`, `x_ResetTrig_<BoxID>`, `x_TrialComplete_<BoxID>` trigger parameters), trial selection, hardware, data saving, and GUI wiring.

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

**Help → Diagnostics → Parameter Debugger...** (`Ctrl+E`) lists every parameter the loaded protocol defines — including the ones no behavior GUI exposes — in one table you can read and write by hand. It answers the question a behavior GUI cannot: *is the hardware actually holding what I think it is?*

![The Parameter Debugger over a detection protocol](images/components/ParameterDebugger.png)

*An appetitive detection protocol's forty parameters after **Read All** — every Value cell green, because every read came back. The trigger rows have no value to show; the legend along the bottom decodes the tints, and the count on the right (`2 of 2 interface(s) live`) says both backends really were connected. The interfaces read `Replay` because this shot is of a finished session reopened for review; on a live rig they name the real backend.*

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

To write, type into the **Value** cell; every write is followed immediately by a read-back, because on live hardware that is the only proof it landed. A **write-only** parameter has no read-back to offer, so the cell shows the value after `Min`/`Max` clamping — what was stored, not what the device confirmed — and the note says so. Numeric text is checked against a numeric-literal pattern before it is evaluated, so a cell pointed at live hardware cannot run arbitrary code; the result is checked too, since `1e999` and `(-1)^0.5` are digits alone but not a number any backend can take. Triggers are fired with **Fire Trigger** rather than by typing. Every hand-write is also written into the session's notes as `Parameter Debugger wrote StimDelay = 1200`, so a value typed straight into live hardware mid-session is part of every subject's data file — including a session running with no behavior GUI at all, since this window opens from RunExpt's own **Help** menu.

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

Clicking either one: raises MATLAB to High process priority to reduce timing jitter, resets the runtime, applies each subject's [parameter defaults](#per-subject-parameter-defaults), validates and compiles each protocol as needed, connects the protocol's hardware interfaces, creates a temporary `DATA` directory with one crash-recovery `.mat` and journal per subject, starts the trial timer (default period 0.01 s, set per subject in the membership's Session Settings), sets the hardware mode, and launches the Behavior GUI if one is configured (see [[Building-a-Behavior-GUI]]).

**The first Run or Preview after MATLAB starts takes about two seconds longer.** MATLAB is slow the first time it runs any code, and the first few trial boundaries of a fresh MATLAB used to make the animal wait several times longer than later ones (384 ms at the first on the lab's rig, against about 75 ms once warm). So before the hardware starts, RunExpt rehearses a handful of trials of the real trial loop on a throwaway software-only protocol; nothing of your session is touched. The paradigm's own GUI and the hardware cannot be rehearsed, so the very first real trial is still the slowest. Set the preference `setpref('EPsych','WarmUp',false)` to skip it. See [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md#the-first-boundaries-after-matlab-starts).

#### Per-subject parameter defaults

A subject can carry its own values for some of its protocol's parameters — a start depth, a reward volume — set in [[Subjects & Projects|Subjects-and-Projects#parameter-defaults-for-one-animal]]. They are read from the roster **every time Run or Preview is pressed**, so an edit made after the animal was added still counts, and what was applied (and anything skipped because the protocol no longer fits it) is written into that subject's session notes and named on the status bar. **View Trials** previews with them.

### Program states

The session moves through a fixed state machine, and button enabling follows it — Add/Remove/Edit actions are disabled while running:

```
NOCONFIG → CONFIGLOADED → READY → RUNNING → POSTRUN → STOP
```

`ERROR` is reachable from any state. The status bar announces each change (Ready, Session running, Preview running, Session stopped, Session ended with an error).

### What a running session looks like

![RunExpt during a Preview on the lab rig](images/RunExpt_Running.png)

*The session window during a Preview on the lab's RZ6 rig: one subject in box 1 on the appetitive platform protocol, Run, Preview and the subject tools disabled, Pause and Stop live, the lamp reading **Preview**, and the status bar reminding the operator that nothing is being saved.*

The session window stays small; what the operator watches is the paradigm's own [[Behavior GUI|Behavior-GUI]], opened by the same click:

![The appetitive detection behavior GUI running on the RZ6](images/AppetitiveDetectionBehaviorGUI_Rig.png)

*`cl_AppetitiveDetection_BehaviorGUI` 40 trials into that Preview, captured from the real circuit on the RZ6 with a simulated animal stepping on and off the platform. Along the top: the reward and trial-mode buttons, the Notes button, and the [Regenerate Trial](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_RegenerateTrial.md) button (dead until Ctrl+Alt+Shift are held), then the session clock, the next trial and the session's performance with trial counts. In the middle, the depth staircase with its reversals, threshold band and sliding threshold. Below that: the phase selector and the staircase, trial and sound controls on the left; a latency-by-depth scatter; the live Trial State monitor read from the circuit; and the response history. **Stimulus Delay** is amber because the trial selector has just written the next trial's delay to it, not the operator.*

### Pause and Stop

- **Pause** requests a pause via the runtime's ModeChange event; exact behavior depends on your hardware and listeners.
- **Stop** signals Stop, returns the hardware to Idle, stops the timers, and enables **Save Data**. The hardware connection stays open so you can run again without reconnecting; it is released only when you close the window.

## Where the data goes

During the session, every completed trial is appended to a per-subject crash-recovery journal (`RUNTIME_DATA_<name>_Box_<nn>_<timestamp>.epj`) in the temporary data directory — a mid-session computer failure loses at most the in-progress trial. The journal is merged into the matching `.mat` when the session stops; after a crash, `epsych.TrialJournal.recover` does the merge instead. See [[Data-and-Save-Functions]].

> 🔑 **Trials are journalled as they complete — a crash costs at most the trial in progress.** The `.epj` journal is merged into the `.mat` at **Stop**; after a crash, run `epsych.TrialJournal.recover` to do the merge instead. **Save Data** is still the step that produces the final file, and it only enables after **Stop**.

After **Stop** (or on error), click the **Save Data** toolbar button. The default saving function, `ep_SaveDataFcn(RUNTIME)`, prompts once per subject for an output `.mat` file. Both the saving function and the suggested data path come from the subject's membership — see [[Subjects-and-Projects]] and [[Data-and-Save-Functions]] for the data format and how to write a custom saver. So do the two **Trial Record** settings that decide whether buffers are saved in every trial and how a stimulus is recorded ([[What a trial record holds|Subjects-and-Projects#what-a-trial-record-holds]]).

Every subject of every Run is given a unique **session id** (`Info.SessionUID`), carried in the crash-recovery file and the saved `.mat` alike, so two copies of a file — or a file and the lab database's record of it — can be told to be the same session.

**Notes go into the same file.** When the paradigm's behavior GUI carries a notes pad ([[gui.components.Notes|Behavior-GUI-Components]]) — as a panel, or as a single button that opens one — anything typed there is stamped with the trial it was typed on and saved into every subject's `.mat` alongside the data, with no saving function edited. Notes are journalled as they are committed too, so a crash keeps them. Add one from a script or a paradigm callback with `RUNTIME.NOTES.add('water bottle refilled')`.

**What you changed is recorded whether you type anything or not.** The stock commit paths write into that same log as you use them: a commit from **Update Parameters** (`gui.components.Parameter_Update`), an edit to an auto-committing parameter control, and a phase load or save (`gui.components.PhaseSelector`). Each entry is stamped with the completed trial count — the axis the data is already on, where a wall clock would have to be reconciled with the session's start first — and rides into every subject's `.mat` and its journal exactly as a typed note does. A session's record of operator intervention therefore does not depend on the GUI showing a notes component, or on anyone remembering to type it.

What an entry names is the value **requested**. No commit path reads the parameter back to build its note: a read is a device round trip that rethrows whatever the backend throws, so the record of a successful write could otherwise fail the write that had already landed. An immediate commit reads `Updated StimDelay: 1000 -> 1500`; a deferred one reads `Staged StimDelay = 1500 for the next trial`, written only for a parameter that has a trials-table column, and only once that table has actually been written — so a commit that throws part way leaves no entry claiming a staging that was lost. What the hardware holds after clamping, an `Expression`, or `isRandom` is the trial record's job, not the log's.

Three things are deliberately absent from the log: automatic per-trial writes (a staircase stepping a level, a `BlockSequence` redrawing a delay, the dispatcher re-applying the trial table), which are the paradigm running rather than an intervention and are already in the trial record; the momentary toggles and triggers on a behavior GUI's buttons, whose effect is likewise in the trial record; and a commit of the value a parameter already held. `epsych.SessionNotes.log` never throws — the record of an action must not be able to break the action — and records nothing during an offline review.

## Reviewing a finished session

**Utilities → Review Saved Session...** (`Ctrl+K`, also the toolbar tool beside **Save Data**) reopens a saved session **in the paradigm's own behavior GUI**, with every display showing what it showed when the session ended — then lets you wind back to any trial. To find a session by animal rather than by file, right-click the subject in [[Subjects & Projects|Subjects-and-Projects#a-subjects-data-files]] and choose **View Data Files...**: a sortable list of every session that animal has saved, with a button that opens the selected one here (between sessions only).

```matlab
epsych.ReviewSession                        % pick a file
R = epsych.ReviewSession('session.mat');    % opens at the last trial
R.seek(42);
R.play(4);                                  % 4 trials per second
```

A separate **transport** window carries the scrubber: `|<` `<` **Play** `>` `>|`, the trial readout, a playback rate, and elapsed time, plus a camera button that copies a picture of the *behavior GUI* to the clipboard for a notebook entry, and an **On Top** pin so the review stays readable while you work elsewhere. Closing the transport leaves the review open (`R.showTransport()` brings it back); closing the behavior GUI ends the review.

Three things worth knowing:

- **It never touches the running session.** A review reads a file, attaches read-only `hw.Replay` backends to a runtime of its own, and dispatches nothing. That is why the menu item and the toolbar tool stay enabled during a run — you can compare today's animal against yesterday's without stopping today's.
- **It opens saved `.mat` files, crash-recovery files, and `.epj` journals.** A journal is readable *while its session is still running*, so a second MATLAB can watch a run in progress.
- **A file saved before this feature still opens**, just without the parameter controls — nothing in an old file records what the protocol's parameters were. The window title says so; pass `Protocol="MyProtocol.eprot"` to get the controls back.

The session's notes come back with it, read-only: the entry line is disabled and the log cannot be made editable, because what a review shows is the record the file was saved with and there is nothing left to write to.

The parameter controls are deliberately frozen at the values the session ended on: they are what the rig was set to, not something a review may change. Monitors and the [[Parameter Debugger|Troubleshooting]] do follow the scrubber. Full reference: [documentation/epsych/epsych_ReviewSession.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ReviewSession.md).

## Customization

Settings are split by **what owns them**. **Customize → Customize...** (`Ctrl+U`, also the gear toolbar button) holds what describes *this machine*, and only that; values persist in MATLAB preferences. Three tabs:

- **Functions** — **Add Subject Function** (`epsych.DefaultSubject.open`).
- **Paths** — **Data Save Path** (the rig's default data root, used when no membership names one), **Error Log Path** (must be absolute; defaults to `<EPsych root>\.error_logs`) with **Error Log Viewer** (`notepad.exe` on Windows), and **Subject Roster File** (which shared `.esub` roster this rig reads).
- **Subject Registry** — the lab database this computer records sessions and weighings in, if any. `(none)` is the default and changes nothing; see [[the lab database|Subjects-and-Projects#the-lab-database-optional]].

Everything a *paradigm* decides — the behavior GUI, the saving function, the timer period, the data path, the video and Intan roots (Intan paths must contain no spaces; the `hw.Intan_RHX` backend is 🚧 under development), and what a trial record holds — belongs to the **project** instead: **Subjects → Subjects & Projects → Project → Edit Project... → Session Defaults**. Those are applied to the session when that project's animals are committed, so a rig alternating between two paradigms picks up the right settings from the animals it is running rather than from a per-rig setting. A project can name no behavior GUI at all, and the session still runs — you just get no live performance window. See [[Subjects-and-Projects]] and [[Building-a-Behavior-GUI]].

> 🔑 **Settings are split by who owns them: the rig or the paradigm.** **Customize** describes *this machine* (data path, log path, roster file, add-subject dialog) and persists in MATLAB preferences. The **project** carries what the *paradigm* decides (behavior GUI, saving function, timer period, data path, video and Intan roots) and applies it when that project's animals are committed — so a rig alternating between paradigms gets the right settings from the animals it is running. Nothing a project applies is written back to the rig's preferences.

Video recording (the **Record video** toolbar toggle, which a subject's roster membership can also set when it is committed) and the live webcam view are covered in [[Video-and-Peripherals]], along with **Utilities → Video → Webcam Recorder Setup...** and the batch video converter.

## Menus at a glance

**Subjects** is the first menu, because assembling a session is where one starts.

- **Subjects** — Subjects & Projects... (`Ctrl+B`, the [[subject manager|Subjects-and-Projects]]), Remove Selected Subject, Reload All Protocols from Disk (`Ctrl+R`), and Open Roster File... / New Roster File... (which `.esub` roster this rig uses).
- **Customize** — Customize... (the machine settings above).
- **Utilities** — the standalone tools, launched from the session window instead of the command line: Review Saved Session... (`Ctrl+K`), a **Designers** submenu (Protocol Designer... `Ctrl+P`, Teensy Trial Designer..., [[Behavior GUI Builder...|Behavior-GUI-Builder]]), a **StimGen** submenu (Stimulus Player..., Stimulus Inspector..., Spot Check..., Calibration GUI... — see [[Stimuli-and-Calibration]]), a **Hardware** submenu (I/O Benchmark... — see [[Utilities|Utilities#hardware-io-benchmark]]), and a **Video** submenu (Webcam Recorder Setup... `Ctrl+W`, Live Webcam View (No Recording), Batch Video Converter...). Each opens its own window with its own lifecycle; one that fails to open reports on the status bar rather than interrupting the session. Spot Check, Calibration, and I/O Benchmark drive the hardware, so they are disabled while a session is running.
- **View** — Always On Top (also the pushpin toolbar toggle), Version Info (`Ctrl+I`), which names the toolbox version, the git commit, and the worktree when the session is running from one, and Psychophysics Metrics... (`Ctrl+M`), a map of d′, criterion and the other detection metrics over every hit and false-alarm rate — see [[Metrics Explorer|Metrics-Explorer]].
- **Help** — Documentation, an **Example Experiments** submenu opening the [[Your-First-Experiment]] and [[Two-AFC-Task]] walkthroughs in a browser, a **Diagnostics** submenu (Run Self-Test... `Ctrl+D`, Parameter Debugger... `Ctrl+E`, the two error-log items, Verbosity... `Ctrl+V`, Assign RUNTIME to Command Window), and a **GitHub** submenu (Repository, Commit History Overview, [[Report an Issue...|Troubleshooting]], Request a Feature...).

Keyboard: `Ctrl+0`–`Ctrl+4` set message verbosity; menu accelerators are shown next to each item.

## Common gotchas

- **Protocol edits are not picked up automatically** — use **Update to Latest Version** on the row, or **Subjects → Reload All Protocols from Disk** (`Ctrl+R`) for all of them.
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
