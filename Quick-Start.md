# Quick Start

A condensed end-to-end first session: build a minimal protocol, load it into the session GUI, preview the trials, and run. This page is for new users who have already completed [[Installation and Setup|Installation-and-Setup]].

Prefer to learn by *doing* an experiment? [[Your First Experiment|Your-First-Experiment]] is the guided version of this page: a ready-made flash-detection task in which you are the subject, from protocol to analyzing your own data.

![Design a protocol, configure subjects, run the session, analyze the data](images/workflow-diagram.svg)

*This page walks stages 1–3; stage 4 is [[Data and Save Functions|Data-and-Save-Functions]] and [[Training and Online Analysis|Training-and-Online-Analysis]].*

The whole toolbox reduces to three stages:

- `epsych_startup` prepares MATLAB
- `epsych.ProtocolDesigner` prepares the protocol
- `epsych.RunExpt` runs the session

```matlab
addpath('C:\path\to\epsych2')
epsych_startup
epsych.ProtocolDesigner
epsych.RunExpt
```

You do not need hardware for any of this. Every new protocol starts with an `hw.Software` interface — an in-memory backend that stores parameter values MATLAB-side — so you can build, compile, and run a protocol on a laptop with nothing plugged in.

> 🔑 **The whole page runs with nothing plugged in.** `hw.Software` is a real backend, not a stub: the protocol compiles, the timer fires, trials dispatch, and data save. Learn the workflow on a laptop first, then swap the interface for your rig's.

## Table of contents

- [1. Start MATLAB and EPsych](#1-start-matlab-and-epsych)
- [2. Create a simple protocol](#2-create-a-simple-protocol)
- [3. Open the session GUI and add a subject](#3-open-the-session-gui-and-add-a-subject)
- [4. Preview the trials](#4-preview-the-trials)
- [5. Run](#5-run)
- [6. There is nothing to save](#6-there-is-nothing-to-save)
- [Example assets](#example-assets)
- [Where to go next](#where-to-go-next)

## 1. Start MATLAB and EPsych

```matlab
addpath('C:\path\to\epsych2')
epsych_startup
```

Run this once per MATLAB session. If `epsych_startup` warns about a missing stimgen submodule, or stops because granary was not found, run `git submodule update --init --recursive` before continuing (see [[Installation-and-Setup]]).

## 2. Create a simple protocol

Open the designer:

```matlab
epsych.ProtocolDesigner
```

![Protocol Designer with a small detection protocol loaded](images/ProtocolDesigner.png)

*The designer with a finished protocol: one Software interface holding thirteen parameters. `ToneLevel` has five values, so it becomes a trial-varying dimension; `RespWinDelay` is driven by an expression; `ITI` is randomized between 2000 and 4000 ms.*

The window is a toolbar over the full-width **Protocol Parameters** table; every other working area — interfaces, options, the compiled preview — is a dialog opened from that toolbar. A minimal first protocol:

1. **Add an interface.** Click **Interfaces...**, choose a type under **Interface Type**, and click **Add Interface**. For a hardware-free test, the Software interface is all you need; a new protocol already includes one as the default parameter store.
2. **Add parameters.** Choose the target in **Add To Interface** / **Module** above the table, then click **Add Parameter**. Give each parameter a `Name`, a `Type` (float, integer, boolean, string, file, StimType, ...), and a `Value`. A parameter with *multiple* values becomes a trial-varying dimension when the protocol is compiled.
3. **Check protocol options.** Click **Options...** and confirm the trial function (leave empty for the default balanced-random selection) and other settings.
4. **Compile and preview.** Click **Compile**, then **Preview...** to see the trial list the protocol generates — how many trials, and what value each parameter takes on each trial.
5. **Save.** Use the **File** menu (or `Ctrl+S`) to save the protocol as an `.eprot` file.

Watch the status bar at the bottom of the window — after every major action it reports what happened and usually what to do next.

> 🔑 **A parameter with more than one value becomes a trial dimension.** That single rule is what turns a parameter table into a trial list: one value is a constant applied every trial, several values are conditions the compiler crosses with every other multi-valued parameter. **Compile** then **Preview...** is how you check the result before an animal sees it.

![The compiled trial preview](images/CompiledPreview.png)

*The **Preview...** dialog expands the protocol into the actual trial list — here six conditions: five tone levels plus a catch trial. One row per condition, one column per parameter, exportable to the workspace or a file.*

For the full designer workflow — pairing parameters, expressions, trial-level Values, validation — see [[Designing-Protocols]].

## 3. Open the session GUI and add a subject

```matlab
epsych.RunExpt
```

1. *(Recommended)* Set a default data directory: **Customize → Customize... → Data Save Path**.
2. Click **Subjects** on the toolbar (`Ctrl+B`) to open the subject manager.
3. **New Project...** — name the study and set its **Default Protocol** to the `.eprot` you just saved. Every animal in it then starts from that protocol.
4. **New Subject...** — fill in the subject information (including BoxID). It joins the selected project.
5. Tick the animal and press **Add Checked to Session**. It appears as a row in the session table with its BoxID, name, and protocol.

Steps 3 and 4 are the one-time part. From the next session onwards you tick and commit: the roster remembers each animal and the protocol it last ran. See [[Subjects-and-Projects]].

![The RunExpt session window with two subjects](images/RunExpt.png)

*Two subjects committed from the roster, each on its own box. **Run** and **Preview** are enabled because every subject has a valid protocol; **Save Data** stays disabled until the session stops.*

Subject names must be unique within a session. You can add multiple subjects, each with their own protocol and box.

## 4. Preview the trials

Right-click the subject's row and choose **View Trials**. This shows the compiled trial list exactly as the runtime will use it — the same sanity check as the designer's Compiled Preview, but on the protocol the session actually loaded. Do this before every first run of a new or edited protocol.

For a deeper pre-flight, run the Self-Test: **Help → Diagnostics → Run Self-Test...** (`Ctrl+D`). It compiles the protocol, exercises the trial selector, probes data paths, and reports pass/fail per check with remedies. See [[Running-a-Session]].

## 5. Run

- **Preview** starts a dry run — the session executes normally but data are marked as a test.
- **Run** starts the experiment in Record mode.

When you click either, RunExpt validates and (if needed) compiles each subject's protocol, connects the hardware interfaces defined in the protocol, starts the trial timer, and launches the behavior GUI if one is configured. During the session, use **Pause** if needed, and **Stop** to end it.

After **Stop**, click **Save Data** on the toolbar — the default saving function prompts once per subject for an output `.mat` file. Every trial was also appended to a crash-recovery file during the session, so a mid-session failure loses at most the in-progress trial.

> ⚠️ **Preview writes data marked as a test; Run writes real data.** Both execute the full session — the difference is the record mode stamped into the saved file, not what the hardware does. Use **Preview** for a dry run, and remember that **Save Data** only becomes available after **Stop**.

## 6. There is nothing to save

Tomorrow's session needs no setup file. The [[roster|Subjects-and-Projects]] already remembers which animals are in the project, which protocol each one last ran, and the behavior GUI, saving function, timer period, and data paths the study uses — so tomorrow is the same ticks in **Subjects & Projects**, or one call:

```matlab
epsych.RunExpt("My Project")                        % every active animal
epsych.RunExpt("My Project", Subjects=["M1","M2"])  % just these two
```

The positional argument names a roster **project**, not a file.

## Example assets

The repository ships demo assets in [examples/](https://github.com/dstolz/epsych2/tree/master/examples):

- [examples/first_experiment/](https://github.com/dstolz/epsych2/tree/master/examples/first_experiment) — the [[Your First Experiment|Your-First-Experiment]] tutorial's files: a Go/No-Go flash-detection task in which **you are the subject**, responding by button in an interactive behavior GUI while a real session records your data
- [examples/detection_task/](https://github.com/dstolz/epsych2/tree/master/examples/detection_task) — a complete simulated Go/No-Go tone detection task that runs with **no hardware**: it builds its protocol in code (`create_detection_protocol.m`), supplies a custom trial selector and behavior GUI, runs a session (`run_detection_session.m`), and decodes the saved data (`explore_saved_data.m`). Walked through end to end in [Detection_Task_Walkthrough.md](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_Walkthrough.md) — the best next step after this page.
- [examples/stimgen/](https://github.com/dstolz/epsych2/tree/master/examples/stimgen) — demo protocols (`StimGen.eprot`, `StimGenCal.eprot`, `StimGen_TDTCalibration.eprot`) and the RPvds circuits for TDT-based stimulus playback and calibration
- [examples/customgui/](https://github.com/dstolz/epsych2/tree/master/examples/customgui) — a template behavior GUI (`ExampleBehaviorGUI.m`) and a `run_example.m` driver; see [[Building-a-Behavior-GUI]]

## Where to go next

**Experimenter path:**

- [[What-Runs-Where]] — which half of the rig owns what, and why a paradigm is written as parameters
- [[Designing-Protocols]] — the full ProtocolDesigner workflow
- [[Running-a-Session]] — RunExpt in depth, including the Self-Test
- [[Stimuli-and-Calibration]] — stimulus generation and speaker calibration
- [[Parameter-Files-and-Phases]] — switching parameter sets between training phases
- [[Training-and-Online-Analysis]] — staircases, performance plots, online psychophysics
- [[Data-and-Save-Functions]] — where your data goes and how to customize saving

**Developer path:**

- [[Developer-Orientation]] — repository layout and architecture
- [[Runtime-and-Events]] and [[Trial-Lifecycle]] — how a session actually executes
- [[Writing-a-Hardware-Backend]] — adding support for new hardware
