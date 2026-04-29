# epsych.RunExpt GUI overview

> Quick links: [Home](Home) | [Getting Started](Getting-Started) | [Developer Guide](Developer-Guide) | [Reference Index](Reference-Index)

This document is a practical overview of how to use the `epsych.RunExpt` session GUI to configure subjects, load or save session configurations, and run or preview experiments on the current `master` branch.

## Table of contents

- [1) Launching the GUI](#1-launching-the-gui)
- [2) Quick-start workflow](#2-quick-start-workflow)
- [3) Main window layout](#3-main-window-layout)
- [4) Running, pausing, stopping, and saving data](#4-running-pausing-stopping-and-saving-data)
- [5) Config files (`*.config`)](#5-config-files-config)
- [6) Menus and customization](#6-menus-and-customization)
- [7) Keyboard shortcuts](#7-keyboard-shortcuts)
- [8) Notes and common gotchas](#8-notes-and-common-gotchas)

## 1) Launching the GUI

In MATLAB, run:

```matlab
epsych.RunExpt
```

Optional: load a saved configuration immediately:

```matlab
epsych.RunExpt("C:\path\to\mySession.config")
```

Notes:

- Only one RunExpt window is kept open at a time. If one already exists, calling `epsych.RunExpt` will bring it to the foreground and reuse it.
- Closing the window while an experiment is running will prompt you and will stop the experiment if you proceed.

## 2) Quick-start workflow

A typical session looks like this:

1. (If needed) Build and save a protocol (`*.prot`) using the experiment designer.
   - The RunExpt GUI can open the designer for an existing protocol via **Edit Protocol**.
2. Launch the GUI: `epsych.RunExpt`.
3. If you already have a saved session, use **Config -> Load Config...**, **Config -> Browse Configs...**, or **Config -> Recent configs ...** instead of rebuilding the subject list by hand.
4. (Recommended) Set a default data directory:
   - **Customize -> Define Save path...**
5. Add one or more subjects:
   - Click **Add Subject**.
   - Fill in subject information (including BoxID).
   - Choose the subject's protocol file when prompted (`*.prot`).
6. (Optional) Sanity check the protocol and compiled trials:
   - Select a subject row.
   - Click **View Trials** to preview compiled trials.
7. Start the session:
   - Click **Preview** for a dry-run mode, or **Run** to record.
8. During the session:
   - Use **Pause** if needed.
   - Use **Stop** to end the session.
9. After stopping:
   - The configured save callback is invoked automatically when the timer stops normally or errors out.
   - Use **Save Data** if you need to re-run the configured save function manually.

10. (Optional) Save your session configuration for reuse with **Config -> Save Config...**.

## 3) Main window layout

### 3.1 Subject table (left)

The main table shows one row per configured subject, with columns:

- **BoxID**: behavioral box identifier.
- **Name**: subject name (must be unique within the session).
- **Protocol**: the protocol filename (without path) associated with that subject.

Selecting a row prints the selected subject's struct to the MATLAB command window.

### 3.2 Bottom control bar

Buttons at the bottom:

- **Run**: starts an experiment in "Record" mode.
- **Preview**: starts an experiment in "Preview" mode.
- **Pause**: requests a pause via the runtime ModeChange event.
- **Stop**: stops timers, signals Stop mode, and transitions the GUI to a post-run state.

### 3.3 Right-side action buttons

- **Add Subject**: launches the configured Add-Subject dialog/function, then prompts you to select a `*.prot` protocol.
- **Remove Subject**: removes the selected subject (or clears the session if there is only one subject).
- **Edit Protocol**: opens the selected `*.prot` in the experiment design editor.
- **View Trials**: previews compiled trials for the selected subject (truncated preview).
- **Save Data**: invokes the configured saving function to write data to disk (enabled after Stop or on Error).

## 4) Running, pausing, stopping, and saving data

If you need the underlying event model for GUI updates or runtime hooks, see [Event Notifications](Event_Notifications).

### 4.1 What happens when you click Run / Preview

When you click **Run** or **Preview**, RunExpt:

- Raises MATLAB process priority (Windows) to reduce timing jitter.
- Resets the session runtime (`RUNTIME = epsych.Runtime`).
- Reloads each subject's protocol from the saved `protocol_fn` path rather than trusting any stale in-memory copy.
- Ensures a trial selection function exists (uses `DefaultTrialSelectFcn` if protocol specifies `< default >`).
- Initializes hardware based on whether Synapse is running:
  - If `Synapse.exe` is detected, it uses `hw.TDT_Synapse()`.
  - Otherwise it uses `hw.TDT_RPcox(...)` constructed from protocol modules.
- Creates a high-frequency MATLAB timer (`PsychTimer`, period 0.01 s).
- Delegates into the configured timer callback names in `FUNCS.TIMERfcn.Start`, `RunTime`, `Stop`, and `Error`.
- Sets the hardware mode to `Record` or `Preview`.
- Starts the timer.

### 4.2 Pause

**Pause** signals a pause via the runtime's ModeChange event. The exact behavior depends on your hardware/runtime listeners.

### 4.3 Stop

**Stop**:

- Signals Stop via ModeChange.
- Stops and deletes the `BoxTimer` (if present) and the `PsychTimer`.
- Enables **Save Data** and returns **Run**/**Preview** availability.

### 4.4 Save Data

When the timer stops normally, `RunExpt` automatically invokes `SaveDataCallback`, which in turn calls the configured save function. The same automatic path runs on timer errors.

By default, `ep_SaveDataFcn(RUNTIME)` prompts once per subject for an output `.mat` file and saves the per-subject `Data` struct array.

The **Save Data** button is still useful if you want to re-run the configured save function after a stop.

The runtime also maintains a temporary runtime file per subject during the session as crash-recovery support. The default start callback populates this using `RUNTIME.TempDataDir` and `RUNTIME.DataFile`.

## 5) Config files (`*.config`)

RunExpt session configurations are stored in MAT-files with the extension `*.config`. A saved config includes:

- `config`: the subject list and protocol associations (the RunExpt `CONFIG` struct array).
- `funcs`: the configured callback function names (saving function, add-subject function, box GUI function, and timer callback names).
- `meta`: EPsych version metadata (via `EPsychInfo`) for reproducibility.

### 5.1 Loading and saving

- **Config -> Load Config...** loads a `*.config` file.
- **Config -> Save Config...** saves the current configuration.

### 5.2 Browsing configs

- **Config -> Browse Configs...** opens a modal config browser that recursively lists `*.config` files under a chosen root folder.
- **Customize -> Define Config Browser Root...** sets that root folder (stored in MATLAB preferences).
- The browser includes a live text filter and only loads one selected config at a time.

### 5.3 Recent configs

- **Config -> Recent configs ...** lists recently loaded configuration files and lets you reopen them without browsing for the file again.
- The recent-config menu is built from the configs you have actually loaded through RunExpt and currently keeps the recent window to the last seven days.

## 6) Menus and customization

The current GUI exposes four menus: **Config**, **Customize**, **View**, and **Help**.

Most day-to-day customization happens through **Customize**. Those values are stored in MATLAB preferences and also saved or restored with `*.config` files.

### 6.1 Saving function

Menu:

- **Customize -> Define Saving Function...**

Expected signature:

```matlab
SavingFcn(RUNTIME)
```

Constraints enforced by the GUI:

- Must take exactly 1 input.
- Must return 0 outputs.

Default: `ep_SaveDataFcn`.

### 6.2 Add-subject function

Menu:

- **Customize -> Define Add Subject Function...**

Expected signature:

```matlab
S = AddSubjectFcn(S, boxids)
```

Where:

- `S` is an input struct (possibly empty) and output subject struct.
- `boxids` is the set of currently-available box IDs (typically 1-16 excluding IDs already in use).

Default: `ep_AddSubject`.

### 6.3 Behavior GUI (per-box performance GUI)

Menu:

- **Customize -> Define Box GUI Function...**

Expected signature:

```matlab
BoxFig(RUNTIME)
```

Default: `ep_GenericGUI`.

Notes:

- If the Box GUI function is empty or disabled, the session can still run; you just will not get an automatically launched performance GUI.
- In the current build, there is no separate View-menu action for launching the behavior GUI manually. The configured function is attempted during `PsychTimerStart`.

### 6.4 Default data directory

Menu:

- **Customize -> Define Save path...**

This sets the default root folder used to pre-fill suggested data filenames during the run (stored as the `RunExpt` preference `DataPath`).

### 6.5 Other current menu actions

- **View -> Always On Top** toggles the main RunExpt figure between normal and always-on-top window style.
- **View -> Commutator GUI** launches `peripherals.NanoMotorControlGUI` using the configured COM-port preference.
- **Help -> Version Info** opens a version dialog backed by `EPsychInfo`.
- **Help -> Assign RUNTIME to Command Window** exports the active runtime object as `RUNTIME` in the base workspace when the runtime is live.
- **Help** also links out to the GitHub repository, documentation, and commit history overview.

## 7) Keyboard shortcuts

In the RunExpt figure:

- `Ctrl+0` ... `Ctrl+4` sets the global verbosity level.

## 8) Notes and common gotchas

- **Buttons enabling/disabling is state-driven**: Add/Remove/Edit actions are disabled while the experiment is running.
- **Subject names must be unique** within a session; adding a duplicate name will be rejected.
- **The save callback is automatic on timer stop**: by default, stopping the timer triggers the configured save function without waiting for a separate manual click.
- **Synapse detection is process-based**: the GUI checks whether `Synapse.exe` appears in the Windows task list. If your Synapse setup differs, hardware selection may not match expectations.
- **The View menu only exposes Always On Top and Commutator GUI** in the current build.
- **Protocols are reloaded from disk at run time**: if you edit a protocol file outside the GUI, the next Preview or Run uses that saved file path.
- **Recent configs are not a permanent history of every file you ever opened**: the menu is trimmed to valid files loaded within the current recent window.
- **Closing the GUI stops the session**: closing while running prompts first, then stops timers and cleans up.

## Related documentation

- [Event Notifications](Event_Notifications)
- [Architecture Overview](Architecture_Overview)
- [Recording and Peripherals](Recording_and_Peripherals)
