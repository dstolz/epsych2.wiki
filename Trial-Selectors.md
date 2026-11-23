# <img src="images/icons/trial-selection.svg" width="26" height="26" alt=""> Trial Selectors

How EPsych decides which trial to present next: the abstract `epsych.TrialSelector` contract, the built-in balancing selector, and a walkthrough of a full closed-loop implementation. This page is for backend programmers writing custom (typically adaptive) trial selection logic.

## Table of contents

- [Where selection fits](#where-selection-fits)
- [Configuration: `Options.trialFunc`](#configuration-optionstrialfunc)
- [The contract](#the-contract)
  - [The TRIALS struct](#the-trials-struct)
- [Minimal custom selector](#minimal-custom-selector)
- [Built-in: `epsych.DefaultTrialSelector`](#built-in-epsychdefaulttrialselector)
- [Reference custom implementation: `cl_AppetitiveStimDetect`](#reference-custom-implementation-cl_appetitivestimdetect)
- [Block-randomizing a value: `epsych.BlockSequence`](#block-randomizing-a-value-epsychblocksequence)
- [Pairing with threshold-seeking procedures](#pairing-with-threshold-seeking-procedures)
- [Further reading](#further-reading)

## Where selection fits

Trial selection is a pluggable strategy object, not a runtime callback you edit. The runtime instantiates one selector **per subject** at run start and stores it in `RUNTIME.TRIALS(i).selector`. From then on, the timer functions drive it:

| Stage | Timer function | Selector calls |
|---|---|---|
| Run start | [`ep_TimerFcn_Start`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_Start.m) | `create(selectorConfig)` → `initialize(TRIALS)` → `setRuntime(RUNTIME, i)` → `selectNext(TRIALS)` for the first trial |
| After each trial | [`ep_TimerFcn_RunTime`](https://github.com/dstolz/epsych2/blob/master/runtime/timerfcns/ep_TimerFcn_RunTime.m) | `onComplete(NextTrialID, data)` → `selectNext(TRIALS)` |
| Recompile at a safe boundary | `ep_TimerFcn_RunTime` | `onRecompile(TRIALS)` → `selectNext(TRIALS)` |

A recompile is requested by the operator, and also by loading a phase — a phase file is a protocol, so applying one can change the trial structure ([[Parameter-Files-and-Phases]]). Either way it lands at the next safe trial boundary, so `onRecompile` must expect to reconcile against a table it did not ask to have changed.

`selectNext` returns a **row index into `TRIALS.trials`** (the compiled trials matrix). The runtime stores it in `TRIALS.NextTrialID` and dispatches that row's parameter values to hardware before the next trial. See [[Trial-Lifecycle]] for the full per-trial sequence.

> 🔑 **`selectNext` returns a row index, not a set of values.** To vary a stimulus, either return a different row or edit the live trials table through the `runtime_` handle `setRuntime` gave you — the dispatcher sends whatever that row holds at dispatch time.

> ⚠️ **`selectNext` may be called twice for one trial.** `gui.components.RegenerateTrial` re-arms the held trial by calling `dispatchNextTrial` again, and does *not* re-select by default — selecting is where a paradigm's state moves (a staircase steps, a catch hazard climbs, a queued reminder is consumed), so redrawing a delay must not advance the schedule. `Reselect=true` asks for a second `selectNext` on the same trial, and is safe only because every stock selector tolerates that. A new selector must too.

Both `onComplete` and `selectNext` run inside the **trial boundary** — the dead time the subject waits through between one trial ending and the next `NewTrial` pulse — and are timed there by `epsych.TickStats` when it is on. A selection slower than 0.25 s is logged ([[Runtime Performance|Runtime-Performance]]).

> ⚠️ **`onRecompile` must reconcile against a table it did not ask to have changed.** Both an operator recompile and a phase load land there at the next safe boundary — and a phase file is a protocol, so the trial *structure* may have changed, not just the values.

## Configuration: `Options.trialFunc`

The protocol's `Options.trialFunc` field names the selector class. Set it in the ProtocolDesigner's Protocol Options dialog, or programmatically:

```matlab
P.setOption('trialFunc', 'MyRandomSelector');
```

At run start, `ep_TimerFcn_Start` builds `selectorConfig = struct('trialFunc', C.PROTOCOL.Options.trialFunc)` and calls the factory:

```matlab
sel = epsych.TrialSelector.create(selectorConfig);
```

Factory logic (verified in [`obj/+epsych/@TrialSelector/TrialSelector.m`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40TrialSelector/TrialSelector.m)):

- Empty, whitespace, or `'< default >'` → returns an `epsych.DefaultTrialSelector`.
- A class name string → `feval(className)`, then asserts the result `isa epsych.TrialSelector` (error `epsych:TrialSelector:InvalidClass` otherwise).
- Anything unresolvable → error `epsych:TrialSelector:UnresolvableSelector`.

See [[Designing-Protocols]] for where protocol options live in the designer, and [[Protocol-Internals]] for the compiled `TRIALS` structure.

## The contract

`epsych.TrialSelector` is an abstract handle class. A subclass **must** implement three methods:

| Method | Called | Purpose |
|---|---|---|
| `initialize(obj, TRIALS)` | Once at run start | Allocate internal state (counts, model parameters) from the compiled TRIALS struct |
| `nextTrialID = selectNext(obj, TRIALS)` | Before every trial, including the first | Return the row index of the next trial; update internal bookkeeping |
| `onRecompile(obj, TRIALS)` | When the operator recompiles mid-run | Reconcile state with the (possibly resized) trials matrix |

Two concrete methods can be overridden:

- `onComplete(obj, trialID, data)` — called after every completed trial with the response data collected by the runtime. The base implementation is a no-op; override it to drive adaptive selection.
- `setRuntime(obj, runtime, subjectIdx)` — called once after `initialize` with the live `epsych.Runtime` handle and the subject index. The base implementation stores them in the protected properties `runtime_` and `subjectIdx_`. Use those handles when a selector must write back into `RUNTIME.TRIALS` — e.g. pushing staircase-computed values into the trials table.

### The TRIALS struct

Every method receives the runtime `TRIALS` entry for its subject. Fields relevant to selection:

| Field | Meaning |
|---|---|
| `trials` | Compiled trial matrix; rows are candidate trials, columns are write parameters |
| `parameters` | Parameter definitions for the columns |
| `writeparams` / `writeParamIdx` | Column-ordered valid names / name→column map |
| `TrialIndex` | 1-based trial counter |
| `NextTrialID` | Row chosen by the previous `selectNext` |
| `DATA` | Per-trial response records accumulated so far (`DATA.RespCode`, parameter values, ...) |
| `FORCE_TRIAL`, `RECOMPILE_REQUESTED` | Runtime control flags |
| `Subject`, `BoxID` | Subject identity |

## Minimal custom selector

```matlab
classdef MyRandomSelector < epsych.TrialSelector
    properties (SetAccess = private)
        nTrials (1,1) double = 0
    end

    methods
        function initialize(obj, TRIALS)
            obj.nTrials = size(TRIALS.trials, 1);
        end

        function nextTrialID = selectNext(obj, ~)
            nextTrialID = randi(obj.nTrials);
        end

        function onRecompile(obj, TRIALS)
            obj.nTrials = size(TRIALS.trials, 1);
        end
    end
end
```

Put the class on the MATLAB path, set `Options.trialFunc` to `'MyRandomSelector'`, and the runtime does the rest. Override `onComplete` when the selection should depend on responses.

> 🔑 **One selector is created per subject, and `selectNext` runs inside the trial loop.** Keep it fast — the runtime logs a warning past 0.25 s — and keep per-subject state on the object rather than in globals. Errors are caught and logged, so a selector that throws every trial degrades quietly rather than announcing itself.

## Built-in: `epsych.DefaultTrialSelector`

Used whenever `trialFunc` is unset. Implementation ([`obj/+epsych/@DefaultTrialSelector/DefaultTrialSelector.m`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40DefaultTrialSelector/DefaultTrialSelector.m)) keeps two properties:

- `TrialCount (:,1) double` — presentations per trial row
- `activeTrials (:,1) logical` — eligibility mask (all `true` by default)

`selectNext` finds the minimum count among active rows, collects every row tied at that minimum, and picks one uniformly at random — a balanced, pseudorandom sequence in which no condition can lag more than one presentation behind the others:

```matlab
activeCounts = obj.TrialCount(obj.activeTrials);
activeIdx    = find(obj.activeTrials);
m   = min(activeCounts);
idx = activeIdx(activeCounts == m);
nextTrialID = idx(randi(length(idx), 1));
obj.TrialCount(nextTrialID) = obj.TrialCount(nextTrialID) + 1;
```

`onRecompile` resets counts and mask only when the number of trial rows actually changed.

> 🔑 **The default is balanced, not merely random.** It draws uniformly among the *least-presented* active rows, so no condition can fall more than one presentation behind another. If your paradigm needs plain sampling with replacement, you have to write it — you will not get it by leaving `trialFunc` empty.

## Reference custom implementation: `cl_AppetitiveStimDetect`

[`paradigms/TrialSelectors/@cl_AppetitiveStimDetect/cl_AppetitiveStimDetect.m`](https://github.com/dstolz/epsych2/blob/master/paradigms/TrialSelectors/%40cl_AppetitiveStimDetect/cl_AppetitiveStimDetect.m) is the working example of closed-loop selection: an appetitive stimulus-detection task with a response-driven staircase on `Depth`, a catch-trial hazard function, a block-randomized stimulus delay, and a reminder-trial override. Configure with `P.setOption('trialFunc', 'cl_AppetitiveStimDetect')`.

The trials table categorizes rows with a `TrialType` write parameter: `0` = stimulus, `1` = catch, `2` = reminder. The selector always returns the *first* matching row for a category, and varies the stimulus by editing the live table instead.

- **`initialize`** builds named lookups from `TRIALS.parameters`: `obj.P` (parameter handles) and `obj.T` (trial-table columns). Required protocol parameters: `TrialType`, `Depth`, `ReminderTrials`, `Depth_StepOnHit`, `Depth_StepOnMiss`, `P_Catch`, `RepeatDelayOnAbort`, `StimDelay`. The operator switch `CatchTrialsEnabled` and the live-probability readout `P_Catch_Current` are created on the `hw.Software` interface at the first `selectNext` when the protocol does not declare them — created *there* rather than in `initialize` because `ep_TimerFcn_Start` makes that call before RunExpt launches the behavior GUI, so the GUI's parameter snapshot already contains them.
- **`selectNext`** is the private `selectNextRow_` followed by the stimulus-delay write. The split exists so the delay is applied on **every** path out of the selection logic — the first trial, the reminder override, and the ordinary schedule all leave through the same tail — rather than being repeated at each of `selectNextRow_`'s early returns. `selectNextRow_`:
  1. First trial → the first stimulus row, `Depth` untouched.
  2. Read whether a reminder is pending, but do not act on it yet.
  3. Decode the response history with `epsych.BitMask.decode([TRIALS.DATA.RespCode])`, then **drop reminder trials from it**, so every "last trial" below means the last *real* one.
  4. On **Hit**: `Depth = lastDepth + Depth_StepOnHit`. On **Miss**: `+ Depth_StepOnMiss`. `lastDepth` is read from `[TRIALS.DATA.Depth]` — the depth as *recorded*, which is the clamped value that was actually dispatched. On Abort / CorrectReject / FalseAlarm: hold the depth, so a pending step survives any number of intervening catch trials.
  5. Only on Hit/Miss: write the new depth into every stimulus row of the **live** trials table through the `runtime_` handle stored by `setRuntime`, so the dispatcher sends the value to hardware on the next stimulus trial. **The selector applies no clamp** — `hw.Parameter` enforces `Depth.Min`/`Depth.Max` at dispatch. A single pending table entry can therefore sit outside the bounds, but because step 4 reads the recorded value back, the excess is discarded rather than accumulated and the staircase cannot walk past a bound.
  6. Advance the catch hazard and draw against it, unless `CatchTrialsEnabled` is off — while it is off every trial is a stimulus trial and the hazard is **held at its floor**, so switching catch trials back on resumes from the bottom of the schedule instead of firing one on the next draw.
  7. Apply the reminder override **last**, so it takes the scheduled trial's slot without altering the schedule.

> ⚠️ **The staircase direction is the sign of the step, not a setting.** `Depth_StepOnHit` and `Depth_StepOnMiss` are *added* to the current depth, so a negative `Depth_StepOnHit` is what steps down toward a weaker stimulus. There is no step-direction parameter; a protocol still declaring `StepDirectionOnHit` / `StepDirectionOnMiss` can drop them, since they were never read.

**The catch hazard.** A flat catch probability produces geometric waiting times — long catch-free runs are common, so the false-alarm rate ends up estimated from an unevenly spaced sample. The selector instead raises the probability with each delivered stimulus trial, which clusters the waiting times around the target rate. All three of `P_Catch`'s fields carry meaning: `Min` is the floor, and the value restored after a completed catch trial; `Value` is the step added per delivered stimulus trial; `Max` is the ceiling. With `Min = 0`, `Value = 0.1`, `Max = 1` the probability runs 0, 0.1, 0.2, … and reaches certainty on the tenth stimulus trial, so no run of stimulus trials can exceed ten — but that ceiling is a consequence of those numbers, not a rule in the code. Because the probability is carried forward on the selector rather than recomputed from history, an operator edit applies from that point forward and is never retroactive. Aborts are inert on both sides: an aborted stimulus trial delivered no stimulus, so it does not advance `p`; an aborted catch trial measured no false-alarm rate, so it does not reset it. The static `cl_AppetitiveStimDetect.advanceHazard` is the runtime-free implementation of the rule, applied at most once per completed trial.

**The reminder is invisible to the schedule.** A reminder is a signal-present trial at 0 dB depth — the most salient stimulus the task produces — regardless of where the staircase currently sits, and the trials after it continue exactly as they would have had no reminder been presented. That is a property of the construction rather than a set of special cases: reminder trials are filtered out of the decoded history, the override is applied after the staircase step and the catch draw have already run, and the hazard's advance-once guard counts completed **non-reminder** trials. The request is a one-shot cleared in the same `selectNext` pass that grants it — it cannot be cleared on trial completion, because `ep_TimerFcn_RunTime` broadcasts `NewData` for the completed trial *before* it calls `selectNext`, so a listener clearing it there withdraws the request during the very pass about to honor it.

**Abort handling** depends on which delay mechanism is in play. Without `StimDelayList`, `RepeatDelayOnAbort` suspends `StimDelay.isRandom` and stashes the value in `StimDelay.UserData` so the identical delay repeats; the private `restore_stimdelay_randomization_` puts the flag back. Under the block sequence below it is simply a **held index** — the next trial reads the same position and gets the identical value, jitter included, so nothing is stashed and no randomization is suspended. Either way, the third consecutive abort releases the hold — and the count restarts there, so aborts four and five hold the delay the third moved to and the sixth releases again. Before issue #27 every abort past the third released it, so a subject that kept aborting got a new delay on every trial.

**`onRecompile`** re-reads the cached `StimDelay` column from `TRIALS.writeParamIdx`, because a recompile that adds or removes a parameter shifts every column after it. Nothing else is rebuilt.

Full task documentation: [documentation/paradigms/cl_AppetitiveStimDetect.md](https://github.com/dstolz/epsych2/blob/master/documentation/paradigms/cl_AppetitiveStimDetect.md).

## Block-randomizing a value: `epsych.BlockSequence`

A selector often needs a per-trial value that is *balanced* rather than merely random — an ITI, a hold duration, a level. The obvious tool, `hw.Parameter.isRandom`, is the wrong one: it redraws `randi([Min Max])` inside `set.Value` on every dispatch, so it is memoryless, integer-only, uniform over a *range* rather than a list, and unbalanced over any finite session. Forty trials can easily deliver twelve 500 ms intervals and three 2000 ms ones, and nothing can say afterwards what trial 12 got.

`epsych.BlockSequence` generates the sequence ahead of time in **blocks** — one shuffled permutation of the value list per block — and the **caller supplies the index**, usually `TRIALS.TrialIndex`:

```matlab
s = epsych.BlockSequence([500 1000 1500 2000], Repeats=[2 2 2 1], Label="ITI");
[iti, info] = s.valueAt(TRIALS.TrialIndex);
```

Because the class holds no cursor, a rewind is exact — the same index always returns the same value — which is what makes the sequence a session *record* rather than a generator. `Values` may be numeric, strings, or filenames; the sequence stores positions internally, so every type block-randomizes identically. `Repeats` is a whole number per value, so a 25% catch rate is `Repeats=[3 1]`; fractional weights are refused, because a weight that is not an exact per-block count is precisely what block randomization exists to eliminate.

`MaxConsecutive`, `NoRepeatAcrossBlocks`, and `Jitter` are all **off by default** — each distorts the sampling distribution, so none is inherited silently. An impossible combination is caught analytically by `validate()` before any generation, rather than being quietly relaxed. Jitter is baked in at generation, not applied at read time, so a rewind returns what was actually dispatched.

Record the sequence with the session so the run can be reconstructed:

```matlab
sessionInfo.ITI = s.toStruct();   % config, seed, and the generated sequence
```

`Seed` resolves eagerly and never touches the global stream, so it can be recorded and replayed.

> ⚠️ **A parameter driven from a BlockSequence must have `isRandom = false`.** `hw.Parameter.set.Value` calls `randomize_value` on every assignment, which overwrites the balanced value with `randi([Min Max])` at dispatch. The two mechanisms are alternatives, not layers — and anything *else* that drives the same parameter (`gui.AdaptiveTraining` in training mode, for one) has to make the sequence stand down too, since suspending `isRandom` does not stop a selector.

Its first consumer is `cl_AppetitiveStimDetect`'s stimulus delay, which is where the practical traps are written down. Declaring `StimDelayList` is what switches that delay from `StimDelay.isRandom` to a balanced sequence: `StimDelayList.Min`/`.Max` are the ends of the list, `StimDelayStep.Value` the spacing, `StimDelayJitter.Value` the ±ms added to each delivered value, so `1000`/`4000` stepped by `250` is the thirteen delays `1000:250:4000`. The step needs a **parameter of its own** and cannot be `StimDelayList.Value`, however obvious that reads: `hw.Parameter` clamps `Value` into `[Min Max]` on every assignment and `gui.components.Parameter_Control` limits the edit field to the same range, so a 250 ms step in a 1000–4000 ms list would silently become 1000 both when written and when typed. `StimDelay.isRandom` is held false for the whole session and re-asserted on every selection pass, so a phase load cannot switch `randi` back on underneath the sequence. And **no two consecutive delays share a list value**: a block holds every value once, so a repeat can only happen where one block ends and the next begins — about one boundary in seven for `1000:500:4000` — and the selector gives the sequence `MaxConsecutive = 1` whenever the list has more than one value. The rule holds across a mid-session edit too: the first block after a rebuild is checked against the values already delivered (matched by value, since a stored position means nothing once the list changed), and a seam no block can satisfy is left unconstrained and logged rather than throwing on a running session. Reference: [documentation/epsych/epsych_BlockSequence.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_BlockSequence.md).

## Pairing with threshold-seeking procedures

For model-based placement (rather than fixed-step staircases), a selector can own or query a `psychophysics.BestPEST` or `psychophysics.MLP` object and read `Results.NextLevel` in `selectNext` / `onComplete`. See [[Psychophysics-Framework]] for that integration pattern.

## Further reading

- [documentation/epsych/epsych_TrialSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialSelector.md) — exhaustive base-class reference
- [[Trial-Lifecycle]] — where selector calls happen within a session
- [[Designing-Protocols]] — setting protocol options in the designer
- [[Runtime-and-Events]] — the event system selectors coexist with
