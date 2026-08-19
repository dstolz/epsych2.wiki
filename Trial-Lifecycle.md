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
            R->>R: data = all_parameters(Access='Read', valueOnly=true)
            R->>R: append data to TRIALS(i).DATA and to recovery .mat
            R->>S: onComplete(NextTrialID, data)
            R->>H: notify NewData (epsych.TrialsData)
            opt RECOMPILE_REQUESTED
                R->>R: protocol.compile(), then selector.onRecompile(TRIALS)
            end
            R->>S: NextTrialID = selectNext(TRIALS)
            R->>HW: dispatchNextTrial: ResetTrig, write params, NewTrial
            R->>H: notify NewTrial (epsych.TrialsData)
        end
    end
    Note over T: Stop: ep_TimerFcn_Stop sets interfaces Idle,<br/>notifies ModeChange, deletes EVENTS
```

## Phase 1 — Session startup (`ep_TimerFcn_Start`)

Called once with `(RUNTIME, CONFIG)`. For each subject it:

1. Copies the compiled protocol into `TRIALS(i)`: `parameters`, `trials`, `writeparams`, and builds `writeParamIdx` (valid-name → trial column).
2. Creates the trial selector via `epsych.TrialSelector.create(struct('trialFunc', Options.trialFunc))`, then calls `selector.initialize(T(i))` and `selector.setRuntime(RUNTIME, i)`.
3. Creates the **crash-recovery file** `RUNTIME_DATA_<subject>_Box_<nn>_<timestamp>.mat` in `RUNTIME.TempDataDir`, seeded with an `info` struct (subject, start timestamp, `EPsychInfo` metadata, `isTest`).
4. Resolves the final data filename (honoring the per-subject name RunExpt reserved in `RUNTIME.SessionDataFilename`).
5. Sets `TrialIndex = 1` and asks the selector for the first `NextTrialID`.

Assigning `RUNTIME.TRIALS = T` then triggers the Runtime's one-time initialization: `resolveTriggerParameters(i)` and `dispatchNextTrial(i)` per subject, caching `RUNTIME.P`, and stamping `StartTime`. Later `TRIALS` writes (mid-run syncs) do not re-dispatch ([[Runtime-and-Events]]).

## Phase 2 — Dispatch (`Runtime.dispatchNextTrial`)

Programs hardware for the *upcoming* trial (`TRIALS.NextTrialID`), in order:

1. `TRIGGERS.ResetTrig.Trigger()` — return hardware to a known state.
2. Select the dispatchable columns: parameters with `Access ~= 'Read'` **and** `UpdateEveryTrial == true`. Parameters with `UpdateEveryTrial = false` are set once and left alone across trials (e.g. operator-adjusted training controls).
3. Reorder those parameters by **expression dependency** (`hw.Parameter.orderByDependencies`, cached per subject and revalidated against the parameter handles each trial): a parameter whose `Expression` reads another dispatched parameter (e.g. `RespWinDelay` referencing a randomized `StimDelay`) must be assigned after it, or it evaluates against the previous trial's value.
4. Assign `P(j).Value = trialRow{j}` for each — setting `Value` on a hardware-backed parameter pushes it to the device immediately and runs the parameter's callback chain.
5. `TRIGGERS.NewTrial.Trigger()` — start the trial.
6. Broadcast `NewTrial` with an `epsych.TrialsData` payload.

> ⚠️ **Dispatch order is expression-dependency order, not table order.** A parameter whose `Expression` reads another dispatched parameter must be assigned after it, or it evaluates against the *previous* trial's value. `hw.Parameter.orderByDependencies` handles this — code that writes parameters itself, outside `dispatchNextTrial`, does not get it for free.

> 🔑 **`UpdateEveryTrial = false` is what keeps an operator's adjustment alive.** Only parameters with `Access ~= 'Read'` **and** `UpdateEveryTrial == true` are rewritten each trial; the rest are set once and left alone.

## Phase 3 — Monitoring and completion (`ep_TimerFcn_RunTime`)

Each tick, per subject: read `TRIGGERS(i).TrialComplete.Value`; if low, `continue` to the next subject. `TRIALS(i).FORCE_TRIAL = true` bypasses the check for one trial (manual advance), then resets.

When the trial is over:

1. **Collect** — `RUNTIME.all_parameters(Access='Read', asStruct=true, valueOnly=true)` snapshots every readable parameter into a `data` struct keyed by `validName`.
2. **Annotate** — `data.TrialIndex` (chronological counter), `data.TrialID` (= `NextTrialID`, the **schedule row**, *not* chronological order), `data.computerTimestamp`, `data.isTest`.
3. **Store and append** — `TRIALS(i).DATA(TrialIndex) = data`, then the single new entry is saved to the recovery file as a uniquely named variable (`data_0001`, `data_0002`, ...) with `save(..., '-append', '-v6')`, so prior trials are never rewritten and a crash loses at most the in-progress trial.
4. **Notify** — `selector.onComplete(trialID, data)` (adaptive state), then `NewData` is broadcast.
5. **Increment** `TrialIndex`.

## Phase 4 — Between trials

- **Operator recompile**: if `RECOMPILE_REQUESTED` (set by `RunExpt.requestRecompile`), the protocol is recompiled at this safe boundary; `TRIALS.parameters`/`trials` are replaced and `selector.onRecompile(TRIALS)` reconciles selector state. On failure the previous state is preserved and the error logged.
- **Selection**: `NextTrialID = selector.selectNext(TRIALS(i))`, wrapped in try/catch and timed (a warning is logged if selection takes > 0.25 s). The default `epsych.DefaultTrialSelector` picks among the least-used active trials with random tie-break.
- **Dispatch**: `RUNTIME.dispatchNextTrial(i)` — back to Phase 2.

> 🔑 **A recompile happens only at the between-trials boundary.** `RunExpt.requestRecompile` sets a flag; the loop acts on it after a trial completes and before the next is selected, then `selector.onRecompile` reconciles selector state. On failure the previous state is preserved and the error logged — a bad recompile never leaves a session half-changed.

## Session stop (`ep_TimerFcn_Stop`)

Sets all interfaces to `hw.DeviceState.Idle`, broadcasts `ModeChange(Idle)`, deletes `RUNTIME.EVENTS`, and flushes the logger so the run's log is on disk by the time the operator goes looking for it. The recovery `.mat` stays on disk; consolidating and writing the final data file is the job of the configured save function (default `ep_SaveDataFcn`), invoked by RunExpt after the run — see [[Data-and-Save-Functions]].

## Where paradigm code hooks in

| Hook | Mechanism | Page |
|---|---|---|
| Trial selection | Subclass `epsych.TrialSelector` (`initialize`, `selectNext`, `onRecompile`, optional `onComplete`); name it in `Protocol.Options.trialFunc` | [[Trial-Selectors]] |
| React to trials/data/mode | Listen to `NewTrial` / `NewData` / `ModeChange` on `RUNTIME.EVENTS` | [[Runtime-and-Events]] |
| Custom experiment GUI | Subclass `gui.BehaviorGUI`; gets `onNewTrial`/`onNewData`/`onModeChange` hooks and teardown for free | [[Building-a-Behavior-GUI]] |
| Data persistence | Custom save function set in RunExpt's Customize dialog (`FUNCS.SavingFcn`) | [[Data-and-Save-Functions]] |
| Replace the loop itself | Substitute `FUNCS.TIMERfcn.Start/RunTime/Stop/Error` with your own functions | [[Runtime-and-Events]] |
| Per-parameter behavior | `hw.Parameter` expressions, `UpdateEveryTrial`, callback chain | [[Hardware-Abstraction-Layer]] |

> ⚠️ **`DATA(k).TrialID` is the condition row, not the trial number.** Chronological order is the index into `DATA` (equivalently `TrialIndex`). Never sort by `TrialID` to reconstruct session order — see [[Data-and-Save-Functions]].
