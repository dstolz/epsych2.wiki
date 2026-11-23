# Trial Lifecycle

This page traces one trial from dispatch to data save — the loop that `runtime/timerfcns/` runs on every timer tick — and marks the points where paradigm code can hook in. It is for programmers writing trial selectors, custom GUIs, save functions, or custom timer functions.

Sources: [epsych_TrialLifecycle.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialLifecycle.md), [`ep_TimerFcn_Start.m`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Start.m), [`ep_TimerFcn_RunTime.m`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_RunTime.m), [`ep_TimerFcn_Stop.m`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Stop.m), [`dispatchNextTrial.m`](https://github.com/dstolz/epsych2/blob/master/obj/+epsych/@Runtime/dispatchNextTrial.m).

## Table of contents

- [The two structs that drive the loop](#the-two-structs-that-drive-the-loop)
- [The loop](#the-loop)
- [Phase 1 — Session startup (`ep_TimerFcn_Start`)](#phase-1--session-startup-ep_timerfcn_start)
- [Phase 2 — Dispatch (`Runtime.dispatchNextTrial`)](#phase-2--dispatch-runtimedispatchnexttrial)
- [Phase 3 — Monitoring and completion (`ep_TimerFcn_RunTime`)](#phase-3--monitoring-and-completion-ep_timerfcn_runtime)
- [Phase 4 — Between trials](#phase-4--between-trials)
- [Session stop (`ep_TimerFcn_Stop`)](#session-stop-ep_timerfcn_stop)
- [Where paradigm code hooks in](#where-paradigm-code-hooks-in)

## The two structs that drive the loop

**`RUNTIME.TRIALS(i)`** — per-subject state, built by `ep_TimerFcn_Start` from the compiled protocol ([[Protocol-Internals]]): `parameters` (`hw.Parameter` array, one per trial column), `trials` (cell matrix, rows = conditions), `writeparams`/`writeParamIdx` (writable-column mapping), `selector` (an `epsych.TrialSelector`), `TrialIndex` (completed-trial counter), `NextTrialID` (row to dispatch next), `DATA` (per-trial results), `FORCE_TRIAL` and `RECOMPILE_REQUESTED` (operator flags), `protocol` (the `epsych.Protocol` handle the safe-boundary recompile operates on), plus `Subject`, `BoxID`, `DataFilename`.

**`RUNTIME.TRIGGERS(i)`** — cached handles to the three mandatory trigger parameters, resolved once by `resolveTriggerParameters` using the naming pattern `x_<Trigger>_<BoxID>`: `NewTrial` (start pulse), `ResetTrig` (reset pulse), `TrialComplete` (polled each tick). Missing triggers raise an error at startup.

## The loop

```mermaid
sequenceDiagram
    participant T as PsychTimer
    participant R as ep_TimerFcn_RunTime
    participant HW as Hardware (TRIGGERS)
    participant S as TrialSelector
    participant H as EVENTS (events)

    Note over T: Session start: ep_TimerFcn_Start builds TRIALS,<br/>selector.selectNext picks trial #1,<br/>dispatchNextTrial programs hardware
    loop every timer tick (default 10 ms)
        T->>R: tick
        R->>HW: read TRIGGERS(i).TrialComplete.Value
        alt not complete and ~FORCE_TRIAL
            R-->>T: return, wait for next tick
        else trial over
            R->>R: data = RUNTIME.trialRecord()
            R->>R: append data to TRIALS(i).DATA and to the .epj journal
            R->>S: onComplete(NextTrialID, data)
            R->>H: beginDeferral, then notify NewData (epsych.TrialsData)
            opt RECOMPILE_REQUESTED
                R->>R: protocol.compile(), then selector.onRecompile(TRIALS)
            end
            R->>S: NextTrialID = selectNext(TRIALS)
            R->>HW: dispatchNextTrial: ResetTrig, write params, NewTrial
            R->>H: run deferred display work, notify NewTrial
        end
    end
    Note over T: Stop: ep_TimerFcn_Stop sets interfaces Idle,<br/>notifies ModeChange, deletes EVENTS
```

## Phase 1 — Session startup (`ep_TimerFcn_Start`)

Called once with `(RUNTIME, CONFIG)`. For each subject it:

1. Copies the compiled protocol into `TRIALS(i)`: `parameters`, `trials`, `writeparams`, and builds `writeParamIdx` (valid-name → trial column).
2. Creates the trial selector via `epsych.TrialSelector.create(struct('trialFunc', Options.trialFunc))`, then calls `selector.initialize(T(i))` and `selector.setRuntime(RUNTIME, i)`.
3. Captures the session snapshot (`epsych.SessionSnapshot.capture`) onto `TRIALS(i).SessionInfo` — the serialized protocol, compiled trial table and provenance a later review needs. It is taken here rather than at save time so a session that ends in a crash is as reviewable as one that saves.
4. Creates the **crash-recovery file** `RUNTIME_DATA_<subject>_Box_<nn>_<yyMMddHHmmss>.mat` in `RUNTIME.TempDataDir`, seeded with that snapshot as its `info` struct, and opens the per-trial **journal** beside it (`.epj`, an `epsych.TrialJournal`). The name's last two digits are seconds; until 2026-09-25 they were hundredths (`SS`), so two starts in one minute could share a name.
5. Resolves the final data filename (honoring the per-subject name RunExpt reserved in `RUNTIME.SessionDataFilename`).
6. Sets `TrialIndex = 1` and asks the selector for the first `NextTrialID`.

Before any of this, at the first Run or Preview of a MATLAB session, `RunExpt` runs `epsych.warmUp`: six boundaries of the real loop on a small `hw.Software` protocol, about 2 s, because the first boundaries after MATLAB starts are several times slower than the rest simply because the code is new to MATLAB. `setpref('EPsych','WarmUp',false)` refuses it. It also sets High process priority through .NET at every Run ([[Runtime Performance|Runtime-Performance]]).

Assigning `RUNTIME.TRIALS = T` then triggers the Runtime's one-time initialization: `resolveTriggerParameters(i)` and `dispatchNextTrial(i)` per subject, caching `RUNTIME.P`, and stamping `StartTime`. Later `TRIALS` writes (mid-run syncs) do not re-dispatch ([[Runtime-and-Events]]).

## Phase 2 — Dispatch (`Runtime.dispatchNextTrial`)

Programs hardware for the *upcoming* trial (`TRIALS.NextTrialID`), in order:

1. `TRIGGERS.ResetTrig.Trigger()` — return hardware to a known state.
2. Select the dispatchable columns: parameters with `Access ~= 'Read'` **and** `UpdateEveryTrial == true`. Parameters with `UpdateEveryTrial = false` are set once and left alone across trials (e.g. operator-adjusted training controls).
3. Reorder those parameters by **expression dependency** (`hw.Parameter.orderByDependencies`, cached per subject and revalidated against the parameter handles each trial): a parameter whose `Expression` reads another dispatched parameter (e.g. `RespWinDelay` referencing a randomized `StimDelay`) must be assigned after it, or it evaluates against the previous trial's value.
4. Assign `P(j).Value = trialRow{j}` for each — setting `Value` on a hardware-backed parameter pushes it to the device immediately and runs the parameter's callback chain.
5. `TRIGGERS.NewTrial.Trigger()` — start the trial. **The subject waits through everything up to here.**
6. Run the display work deferred while the trial was prepared (`EVENTS.flushDeferred`; nothing unless the session opted in).
7. Broadcast `NewTrial` with an `epsych.TrialsData` payload.

From step 1 to the end of step 5 every interface's `InDispatch` is true. Backends leave their per-write success record out while it is set, and the dispatcher writes **one** trace record listing what each parameter was given — with the log taking every level by default there used to be two records per parameter per trial. Trigger pulses are held with `hw.Interface.holdPulse`, a busy wait: a `pause` here would not let other timers in, but it would render every pending graphics update inside the boundary.

The trial loop calls `dispatchNextTrial(i, AllowSkip=true)`, which lets an interface with `SkipUnchangedWrites` on leave out a write the device was just read back holding. Every other caller — the first dispatch of a run, a regenerated trial (`gui.components.RegenerateTrial`, or `PhaseSelector` after a load) — writes everything. Independently, a `StimType` whose regenerated samples match what the tag was last sent is not uploaded again (`SkipUnchangedStimulus`, on by default).

> ⚠️ **Dispatch order is expression-dependency order, not table order.** A parameter whose `Expression` reads another dispatched parameter must be assigned after it, or it evaluates against the *previous* trial's value. `hw.Parameter.orderByDependencies` handles this — code that writes parameters itself, outside `dispatchNextTrial`, does not get it for free.

> 🔑 **`UpdateEveryTrial = false` is what keeps an operator's adjustment alive.** Only parameters with `Access ~= 'Read'` **and** `UpdateEveryTrial == true` are rewritten each trial; the rest are set once and left alone.

## Phase 3 — Monitoring and completion (`ep_TimerFcn_RunTime`)

Each tick, per subject: read `TRIGGERS(i).TrialComplete.Value`; if low, `continue` to the next subject. `TRIALS(i).FORCE_TRIAL = true` bypasses the check for one trial (manual advance), then resets.

When the trial is over:

1. **Collect** — `RUNTIME.trialRecord()` reads every readable parameter into a `data` struct keyed by `validName`, with one backend call per interface (`hw.ReadPlan`). With the defaults it returns exactly what `all_parameters(Access='Read', asStruct=true, valueOnly=true)` would; `RUNTIME.RecordBuffers = false` leaves buffer parameters out, and `RecordStimulusSettings = true` records a `StimType` as its settings rather than the live handle.
2. **Annotate** — `data.TrialIndex` (chronological counter), `data.TrialID` (= `NextTrialID`, the **schedule row**, *not* chronological order), `data.computerTimestamp`, `data.isTest`.
3. **Store and append** — `TRIALS(i).DATA(TrialIndex) = data`, then the record is appended to the subject's `.epj` journal as `data_0001`, `data_0002`, .... An append costs a flat ~2 ms however long the session runs, where the `save('-append')` it replaced grew to 40 ms by trial 600; a crash loses at most the in-progress trial.
4. **Notify** — `selector.onComplete(trialID, data)` (adaptive state), then the hub opens a deferral boundary and `NewData` is broadcast. Analysis recomputes here; display drawing may be deferred until after the next `NewTrial` pulse.
5. **Increment** `TrialIndex`.

Before the read, an interface with `SkipUnchangedWrites` on has its earlier read-backs retired (`DeviceEpoch` is bumped), so only what *this* read finds can excuse a write in the dispatch that follows. With preference `EPsych/TickStats` on, `RUNTIME.TickStats` times each of these phases and the dispatch, and reports at Stop.

> 🔑 **The trial boundary is the one thing MATLAB controls.** Timing inside a trial lives in the hardware; what the code here decides is the dead time from one trial ending to the next `NewTrial` pulse. Everything — the trial loop, every polling GUI timer, every listener, all graphics — shares one MATLAB thread. [[Runtime Performance|Runtime-Performance]] lists what that time is spent on and how to measure it on a rig.

## Phase 4 — Between trials

- **Operator recompile**: if `RECOMPILE_REQUESTED` (set by `RunExpt.requestRecompile`), the protocol is recompiled at this safe boundary; `TRIALS.parameters`/`trials` are replaced and `selector.onRecompile(TRIALS)` reconciles selector state. On failure the previous state is preserved and the error logged.
- **Selection**: `NextTrialID = selector.selectNext(TRIALS(i))`, wrapped in try/catch and timed (a warning is logged if selection takes > 0.25 s). The default `epsych.DefaultTrialSelector` picks among the least-used active trials with random tie-break.
- **Dispatch**: `RUNTIME.dispatchNextTrial(i)` — back to Phase 2.

> 🔑 **A recompile happens only at the between-trials boundary.** `RunExpt.requestRecompile` sets a flag; the loop acts on it after a trial completes and before the next is selected, then `selector.onRecompile` reconciles selector state. On failure the previous state is preserved and the error logged — a bad recompile never leaves a session half-changed.

## Session stop (`ep_TimerFcn_Stop`)

Sets all interfaces to `hw.DeviceState.Idle`, broadcasts `ModeChange(Idle)`, deletes `RUNTIME.EVENTS`, merges each subject's journal back into its recovery `.mat` (`epsych.TrialJournal.mergeToMat`, keeping the `info` + `data_NNNN` layout; after a crash `epsych.TrialJournal.recover` does the same), and flushes the logger so the run's log is on disk by the time the operator goes looking for it. The recovery `.mat` stays on disk; consolidating and writing the final data file is the job of the configured save function (default `ep_SaveDataFcn`), invoked by RunExpt after the run — see [[Data-and-Save-Functions]].

## Where paradigm code hooks in

| Hook | Mechanism | Page |
|---|---|---|
| Trial selection | Subclass `epsych.TrialSelector` (`initialize`, `selectNext`, `onRecompile`, optional `onComplete`); name it in `Protocol.Options.trialFunc` | [[Trial-Selectors]] |
| React to trials/data/mode | Listen to `NewTrial` / `NewData` / `ModeChange` on `RUNTIME.EVENTS` | [[Runtime-and-Events]] |
| Custom experiment GUI | Subclass `gui.BehaviorGUI`; gets `onNewTrial`/`onNewData`/`onModeChange` hooks and teardown for free | [[Building-a-Behavior-GUI]] |
| Data persistence | Custom save function, named on the project's Session Defaults and carried by each subject's roster membership (`FUNCS.SavingFcn`) | [[Data-and-Save-Functions]] |
| Display drawing off the boundary | `epsych.EventHub.deferFor` from a `NewData` listener | [[Runtime-and-Events]] |
| Replace the loop itself | Substitute `FUNCS.TIMERfcn.Start/RunTime/Stop/Error` with your own functions | [[Runtime-and-Events]] |
| Per-parameter behavior | `hw.Parameter` expressions, `UpdateEveryTrial`, callback chain | [[Hardware-Abstraction-Layer]] |

> ⚠️ **`DATA(k).TrialID` is the condition row, not the trial number.** Chronological order is the index into `DATA` (equivalently `TrialIndex`). Never sort by `TrialID` to reconstruct session order — see [[Data-and-Save-Functions]].
