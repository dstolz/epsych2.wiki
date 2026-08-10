# <img src="images/icons/run-session.svg" width="26" height="26" alt=""> Running a Session

How to use the `epsych.RunExpt` session GUI to configure subjects, attach protocols, preview trials, run and stop experiments, and save data. Written for experiment operators; the runtime internals are in [[Runtime-and-Events]] and [[Trial-Lifecycle]].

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

- **Toolbar** (under the menu bar): one-click access to the most common actions, left to right — **Browse Configs**, **Load Config**, **Refresh Config**, **Save Config**, **Add Subject**, **Remove Subject**, **Save Data**, **Customize**, **Protocol Designer**, **Live View** (toggle), **Record video** (toggle), **Always On Top** (toggle), and **Wiki**. Hover any tool for its tooltip. The config tools, **Remove Subject**, and the two webcam toggles are disabled while a session is RUNNING; **Save Data** enables only after Stop (or on error).
- **Subject table**: one row per subject — **BoxID**, **Name** (unique within the session), **Protocol**, and **Version**. Subjects whose loaded protocol is older than the file on disk are flagged. Right-click a row for protocol actions, including **View Trials**.
- **Bottom control bar**: the transport buttons **Run**, **Preview**, **Pause**, **Stop**.
- **Status bar**: reports what the program is doing and what comes next; green for normal, red for failures. Double-click it to copy the text.

## Setting up a session

1. *(Recommended)* Set a default data directory: **Customize → Customize... → Data Path**.
2. Click the **Add Subject** toolbar button, fill in the subject information (including BoxID), and choose the subject's `*.eprot` protocol when prompted (legacy `*.prot` files also load).
3. Repeat per subject. Duplicate names are rejected.
4. Right-click a subject row and choose **View Trials** to preview the compiled trial list before anything runs.

### Working with protocols

Right-click a subject row:

- **Edit Protocol...** — opens the protocol in the [[Protocol Designer|Designing-Protocols]].
- **Update to Latest Version** — reloads the protocol from disk. Protocol edits are *not* picked up automatically; use this after saving in the designer.
- **Change Protocol File...** — assigns a different `.eprot` to the subject.
- **View Trials** — previews the compiled trials for that subject.

Which hardware backend runs the session is defined in the protocol file, not chosen in RunExpt. Protocols are validated when loaded and again at **Run**/**Preview**; protocols that need compilation are compiled automatically at start.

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

Each check reports `PASS` / `FAIL` / `WARN` / `SKIP` / `INFO`; every failure carries a **What to do** remedy. Three invasive groups (connect hardware, launch the Box GUI, cycle GUI state) are opt-in, marked `[!]`, and refused while a session is running. **Copy Report** / **Save Report...** produce a shareable plain-text report, and every run is fully logged under `.error_logs/`.

The engine also runs headlessly:

```matlab
st  = epsych.SelfTest;   % binds to the open session
res = st.run();
disp(st.formatReport(res))
```

Full reference: [documentation/overviews/RunExpt_SelfTest.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_SelfTest.md).

## Running

### Run vs. Preview

- **Run** starts the experiment in Record mode.
- **Preview** is a dry run — the session executes identically but data are marked as a test. Preview never records video.

Clicking either one: raises MATLAB process priority to reduce timing jitter, resets the runtime, validates and compiles each protocol as needed, connects the protocol's hardware interfaces, creates a temporary `DATA` directory with one crash-recovery `.mat` per subject, starts the trial timer (default period 0.01 s, configurable in **Customize**), sets the hardware mode, and launches the Box GUI if one is configured (see [[Building-a-Box-GUI]]).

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

During the session, every completed trial is appended to a per-subject crash-recovery file (`RUNTIME_DATA_<name>_Box_<nn>_<timestamp>.mat`) in the temporary data directory — a mid-session computer failure loses at most the in-progress trial.

After **Stop** (or on error), click the **Save Data** toolbar button. The default saving function, `ep_SaveDataFcn(RUNTIME)`, prompts once per subject for an output `.mat` file. Both the saving function and the suggested data path are configurable — see **Customize → Customize...** and [[Data-and-Save-Functions]] for the data format and how to write a custom saver.

## Customization

Everything lives in **Customize → Customize...** (`Ctrl+U`, also the gear toolbar button); values persist in MATLAB preferences and travel with `.ecfg` files. Key settings: **Saving Function** (`ep_SaveDataFcn`), **Box GUI Function** (`ep_GenericGUI`; empty is fine — the session runs without a live performance GUI), **Add Subject Function** (`epsych.DefaultSubject.open`), **Data Path**, **Config Browser Root**, **Video Recording Path**, **Intan Recording Path** and **Settings File** (paths must contain no spaces), **Error Log Path** (must be absolute; defaults to `<EPsych root>\.error_logs`) and **Error Log Viewer** (`notepad.exe` on Windows), and **Timer Period**. The Intan settings belong to the `hw.Intan_RHX` backend, which is 🚧 under development and may not be fully functional yet.

Video recording (the **Record video** toolbar toggle) and the live webcam view are covered in [[Video-and-Peripherals]], along with **Utilities → Webcam Recorder Setup...** and the commutator GUI.

## Menus at a glance

- **Config** — Browse / Load / Refresh / Save Config, Recent Configs.
- **Customize** — Customize... (all settings above).
- **Utilities** — the standalone tools, launched from the session window instead of the command line: Protocol Designer... (`Ctrl+P`), Teensy Trial Designer..., Stimulus Player..., Stimulus Inspector..., Calibration GUI... (see [[Stimuli-and-Calibration]]), Commutator GUI (`Ctrl+G`), Webcam Recorder Setup... (`Ctrl+W`), and Live Webcam View (No Recording). Each opens its own window with its own lifecycle; one that fails to open reports on the status bar rather than interrupting the session.
- **View** — Always On Top (also the pushpin toolbar toggle).
- **Help** — Version Info, Open Current Error Log, Open Current Error Log (External Viewer), Run Self-Test... (`Ctrl+D`), Assign RUNTIME to Command Window, Verbosity..., and links to the repository and documentation.

Keyboard: `Ctrl+0`–`Ctrl+4` set message verbosity; menu accelerators are shown next to each item.

## Common gotchas

- **Protocol edits are not picked up automatically** — use **Update to Latest Version** or **Config → Refresh Config**.
- **Save Data is intentionally post-run** — it enables after Stop (and on error).
- **Hardware comes from the protocol** — if a connection fails, check the protocol's interface configuration and the device, not RunExpt.
- **Check before you run** — the Self-Test catches a missing trigger parameter, an unwritable data path, or a stale protocol before the session starts rather than partway through.

More in [[Troubleshooting]].

## Related pages and docs

- [[Quick-Start]] — the condensed first session
- [[Designing-Protocols]] — building the protocols this GUI runs
- [[Data-and-Save-Functions]] — data format and custom saving
- [[Training-and-Online-Analysis]] — live performance monitoring during a run
- Full GUI reference: [documentation/overviews/RunExpt_GUI_Overview.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_GUI_Overview.md)
