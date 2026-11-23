# First Experiment — Run the Session

Part 3 of [[Your First Experiment|Your-First-Experiment]].
Example file: [run_first_experiment.m](https://github.com/dstolz/epsych2/blob/master/examples/first_experiment/run_first_experiment.m).

Two ways to run the identical experiment: a one-command script for the first
taste, and the real path through the `epsych.RunExpt` session GUI — the way
every actual experiment day starts. Do both; the script shows you the task,
the RunExpt path teaches you the workflow you will use with animals.

Both need the toolbox on the path first (once per MATLAB session):

```matlab
addpath('C:\path\to\epsych2')   % your clone
epsych_startup
```

## Path A: one command

```matlab
run_first_experiment                 % 40 trials
run_first_experiment(NumTrials=15)   % a quick taste
```

The script loads the protocol (building it first if the `.eprot` does not
exist yet), connects the software interface, opens the behavior GUI, and starts
the session timer. Then it returns — the session runs in the background,
exactly as it does under RunExpt. **Fix your eyes on the lamp** and press
RESPOND when it flashes; let catch trials pass. The session stops itself at
the trial quota (or when you close the window), saves your data, and prints
the file path and the analysis command to run next.

Under the hood this driver is RunExpt's Run button spelled out: the same
three timer functions (`ep_TimerFcn_Start`, `ep_TimerFcn_RunTime` on every
tick, `ep_TimerFcn_Stop`) on the same `epsych.Runtime`. It exists so you can
read, break, and single-step a whole session in one file.

## Path B: the RunExpt GUI, step by step

This is how a real experiment runs ([[Running a Session|Running-a-Session]]
is the full reference). One-time setup — the protocol file and the subject —
then the daily loop.

**One-time setup**

1. Create the protocol file if you have not yet:
   `create_first_protocol` writes `FirstExperiment.eprot` into
   `examples/first_experiment/`.
2. Launch the session GUI: `epsych.RunExpt`.
3. Open the subject manager: **Subjects** on the toolbar (Ctrl+B). If this
   rig has never used the roster, it asks for a roster file the first time
   you create something — choose **Create New...** and pick any location you
   like (or **Open Existing...** if the lab already keeps one).
4. **New Project...** — name it (say, `FirstExperiment`). On the **Session
   Defaults** tab set:
   - **Default Protocol** → the `FirstExperiment.eprot` you just created;
   - **Behavior GUI** → `FirstExperimentBehaviorGUI`.
   The behavior GUI is a property of the project, so it reaches the session
   automatically with the project's subjects.
5. **New Subject...** — add yourself (any name; BoxID 1). The subject joins
   the selected project.

**Every session**

6. Tick your subject and press **Add Checked to Session**. You appear as a
   row in the session table with your box, name, and protocol.
7. Right-click the row → **View Trials**. This shows the compiled condition
   list exactly as the runtime will use it — five rows: four flash durations
   and the catch. Make previewing a habit; it is the last look before a
   subject sees the design.
8. Press **Run** (or **Preview** for a dry run — the session executes
   identically but every record is flagged as test data). RunExpt compiles
   the protocol, connects the interface, starts the trial timer, and launches
   the behavior GUI. The header goes green: **Mode: Record**.
9. Do the task. Watch the Session Performance panel fill in as you go.
10. Press **Stop** when you have had enough, then **Save Data** on the
    toolbar. The default saving function asks where to put the session
    `.mat` file.

> 🔑 **Preview writes data marked as a test; Run writes real data.** Both
> execute the full session — the difference is one flag (`isTest`) stamped
> into every record, which the analysis in the next step reports. Use
> Preview to rehearse; use Run when it counts.

> ⚠️ **The GUI class must be on the MATLAB path** (`addpath` above) when the
> session starts, or RunExpt reports that the behavior GUI failed to launch —
> the session still runs, but you have no way to respond. The same applies
> on any rig that uses a custom behavior GUI.

## What is happening while you play

Every 10 ms, the session timer asks one question: *is `x_TrialComplete_1`
raised?* Between your trials the answer is no and nothing happens. When the
behavior GUI scores your response and raises the flag, that tick collects every
readable parameter — your `RespCode`, your reaction time, the trial's
`FlashDur` — into a DATA record, appends it to a crash-safe journal on disk,
broadcasts `NewData` (which updates the performance panel), picks the next
condition, and dispatches it. The [[Trial Lifecycle|Trial-Lifecycle]] page
walks this loop in full for the developer path.

Because the journal is written as you go, a MATLAB crash mid-session costs at
most the trial in progress — [[Your Data|First-Experiment-Data]] shows where
that file lives.

Next: [[Your Data|First-Experiment-Data]]
