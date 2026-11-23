# <img src="images/icons/trial-selection.svg" width="26" height="26" alt=""> `cl_AppetitiveStimDetect` Class Reference

The closed-loop trial selector for the appetitive stimulus-detection task — depth staircase, catch-trial hazard, reminder override, and a block-randomized stimulus delay: [paradigms/TrialSelectors/@cl_AppetitiveStimDetect/cl_AppetitiveStimDetect.m](https://github.com/dstolz/epsych2/blob/master/paradigms/TrialSelectors/%40cl_AppetitiveStimDetect/cl_AppetitiveStimDetect.m).

> **This is one lab's paradigm code, not framework.** `cl_*` classes live in `paradigms/` as a worked pattern — a real adaptive selector, with the traps written down — for someone building their own. Copy it; do not depend on it as API. The contract that *is* stable is [[epsych.TrialSelector|epsych.TrialSelector-Class-Reference]].

This page is the class card. For the selector contract, read [[Trial-Selectors]]; for the long-form rationale — every rule below is argued at length there — the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Lifecycle](#lifecycle)
- [Configuration and parameters](#configuration-and-parameters)
- [Selection logic](#selection-logic)
  - [The depth staircase](#the-depth-staircase)
- [The block-randomized stimulus delay](#the-block-randomized-stimulus-delay)
- [Methods](#methods)
- [Internal state worth knowing about](#internal-state-worth-knowing-about)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`TrialSelector`, `BlockSequence`, `BitMask`, and `Runtime` are in the `epsych` package and `Parameter`/`Software` are in `hw`; the diagram drops the prefixes. `*` marks an abstract member, `$` a static one, `-` a private one.

```mermaid
classDiagram
    direction TB

    class TrialSelector {
        <<abstract>>
        #runtime_
        #subjectIdx_
        +initialize(TRIALS)*
        +selectNext(TRIALS)*
        +onRecompile(TRIALS)*
        +onComplete(trialID, data)
        +setRuntime(runtime, subjectIdx)
        +create(selectorConfig)$
    }

    class cl_AppetitiveStimDetect {
        +initialize(TRIALS)
        +selectNext(TRIALS)
        +onRecompile(TRIALS)
        +advanceHazard(p, RC, ttStim, ttCatch, pMin, pStep, pMax)$
        +stimDelayValues(pList, pStep)$
        +ensureStimDelayStep(RUNTIME, pList)$
        +stimDelayJitter(pJitter)$
        +parameterLevel(p)$
        -selectNextRow_(TRIALS)
        -forceReminderTrial_(TRIALS)
        -consumeReminderRequest_(TRIALS)
        -ensureSelectorParameter_(name, value, options)
        -setupStimDelay_(TRIALS)
        -applyStimDelay_(TRIALS, nextTrialID)
        -rebuildStimDelaySequence_()
        -stimDelayBlockActive_()
        -restore_stimdelay_randomization_(pStimDelay)
        -warnStimDelayBounds_(v, j)
        -trialsTableLive_()
    }

    class BlockSequence {
        +Values
        +Jitter
        +MaxConsecutive
        +Seed
        +IsValid
        +valueAt(index)
    }

    class BitMask {
        +decode(respCodes)$
    }

    class Runtime {
        +TRIALS
        +Interfaces
        +find_parameter(name)
    }

    class Parameter
    class Software

    TrialSelector <|-- cl_AppetitiveStimDetect
    cl_AppetitiveStimDetect "1" o-- "0..1" BlockSequence : stimulus delay
    cl_AppetitiveStimDetect ..> BitMask : decodes the response history
    cl_AppetitiveStimDetect --> Runtime : writes the live trials table
    cl_AppetitiveStimDetect ..> Software : creates its own parameters here
    Software "1" o-- "0..*" Parameter

    note for cl_AppetitiveStimDetect "One instance per subject. Everything it decides is written into RUNTIME.TRIALS(i).trials, never onto the parameter directly — dispatchNextTrial assigns every UpdateEveryTrial parameter from that table a moment later."
```

## Lifecycle

The runtime instantiates the selector through `epsych.TrialSelector.create` and drives it through the standard hooks:

| Call | When | What this class does |
|---|---|---|
| `initialize(TRIALS)` | Once at run start | Builds `obj.P` (parameter handles) and `obj.T` (trial-table columns) keyed by `validName`, and seats the catch hazard at `P_Catch.Min` |
| `setRuntime(runtime, i)` | After `initialize` | Inherited. This is what lets the selector write into the live trials table |
| `selectNext(TRIALS)` | Every trial boundary | `selectNextRow_` chooses the row, then `applyStimDelay_` writes that row's delay |
| `onRecompile(TRIALS)` | Operator recompile mid-run | Re-reads `StimDelay`'s column index. A recompile that adds or removes a parameter shifts every column after it |
| `onComplete` | After each trial | Not overridden — the base class no-op. Everything is derived from `TRIALS.DATA` on the next selection pass instead |

`selectNext` is split deliberately: the delay is applied on **every** path out of the selection logic — the first trial, the reminder override, and the ordinary schedule — rather than being repeated at each of `selectNextRow_`'s several early returns.

## Configuration and parameters

Set the protocol's trial function to the class name, in the Protocol Designer's **Protocol Options** dialog or programmatically:

```matlab
P.setOption('trialFunc', 'cl_AppetitiveStimDetect');
```

### Trial type codes

The compiled trials table must carry a `TrialType` write parameter with at least one row per category. The selector always takes the first matching row.

| Code | Meaning |
|---|---|
| `0` | Stimulus (signal-present) |
| `1` | Catch (no-signal) |
| `2` | Reminder |

### Required parameters

`TrialType`, `Depth`, `ReminderTrials`, `Depth_StepOnHit`, `Depth_StepOnMiss`, `P_Catch`, `RepeatDelayOnAbort`, and `StimDelay`.

`P_Catch` is the one whose three fields all carry meaning, and not the ones their names suggest:

| Field | Meaning |
|---|---|
| `P_Catch.Min` | Floor — the probability at session start and immediately after a catch trial |
| `P_Catch.Value` | Step added per delivered stimulus trial |
| `P_Catch.Max` | Ceiling the probability is clamped to |

### Optional parameters

| Parameter | Effect when present |
|---|---|
| `StimDelayList` | Its `Min`/`Max` are the ends of the block-randomized delay list. **Declaring it is what switches the delay** from `StimDelay.isRandom` to a balanced [[epsych.BlockSequence|epsych.BlockSequence-Class-Reference]] |
| `StimDelayStep` | Spacing between list values, in ms. Created by the selector when absent |
| `StimDelayJitter` | ±ms added to each delivered delay |
| `CatchTrialsEnabled` | Boolean switch gating catch-trial presentation. Created by the selector when absent |
| `StimDelayBlockEnabled` | Boolean switch turning block randomization on and off. Created by the selector, defaulting to on whenever the list describes more than one value |

### Parameters the selector creates

`P_Catch_Current`, `CatchTrialsEnabled`, `StimDelayBlockEnabled`, and `StimDelayStep` are created on the session's `hw.Software` interface when the protocol does not declare them. They are made on the **first `selectNext`**, not in `initialize`, because `ep_TimerFcn_Start` makes that call before `epsych.RunExpt` launches the behavior GUI — so the GUI's parameter snapshot already contains them and its controls resolve.

Declaring them in the protocol yourself is preferable, since they then persist and serialize. Either way `ensureSelectorParameter_` asserts the two flags that matter: `UpdateEveryTrial = false` (the operator owns the value for the session; a mid-run recompile must not give it a trials-table column that dispatch would clobber) and, where it applies, `PersistWithPhase = true`.

## Selection logic

1. **Trial 1** — return the first stimulus row.
2. Decode the completed history with `epsych.BitMask.decode([TRIALS.DATA.RespCode])`, then **drop reminder trials from it**, along with the matching `Depth` vector.
3. Find the depth of the last stimulus trial; with none yet, start from the maximum compiled depth.
4. Step from the last outcome — `Hit` adds `Depth_StepOnHit.Value`, `Miss` adds `Depth_StepOnMiss.Value`, and `Abort`/`CorrectReject`/`FalseAlarm` leave the depth alone.
5. **Only on a Hit or Miss**, write the new depth into every stimulus row of the live trials table. `hw.Parameter` clamps it to `Depth.Min`/`Depth.Max` when the trial is dispatched.
6. Advance and clamp the catch hazard, then draw against it.
7. **Last**, apply the reminder override if one is pending.
8. Write the selected row's stimulus delay.

### The depth staircase

The step is a plain **signed add**: `nextStim = lastStim + Depth_StepOnHit.Value` (or `Depth_StepOnMiss.Value`).

**There is no step-direction parameter.** The direction *is* the sign of the step value — a negative `Depth_StepOnHit` is what steps down to a weaker stimulus, and inverting the staircase means negating the step. `StepDirectionOnHit`/`StepDirectionOnMiss` were never read; the private helper that would have resolved them (`stepSign_`) was removed as dead code, and a protocol still declaring them can drop them.

Two consequences of *where* the arithmetic happens:

- The selector writes the stepped value **unclamped**. `Depth.Min`/`Depth.Max` are enforced by `hw.Parameter` one step later, at dispatch — the staircase is bounded in effect, not in the arithmetic.
- Each step nevertheless starts from `[TRIALS.DATA.Depth]`, the depth **as recorded for the last stimulus trial**, which is the clamped value that was actually dispatched. So a single pending table entry can sit outside the bounds, but the excess is discarded rather than accumulated — the staircase cannot run away past a bound.

### The catch-trial hazard

A flat catch probability produces geometric waiting times, so the false-alarm rate ends up estimated from an unevenly spaced sample. Instead:

```
delivered stimulus trial  ->  p = p + P_Catch.Value
completed catch trial     ->  p = P_Catch.Min
aborted or reminder trial ->  p unchanged
then, every trial         ->  p = min(max(p, P_Catch.Min), P_Catch.Max)
```

`advanceHazard` is that rule, static and free of runtime state. The live value is mirrored onto `P_Catch_Current` every trial, so it appears in the **Trial State** monitor and in every saved `DATA` record — the hazard state can be reconstructed offline.

### Reminder trials

The **Reminder** button sets `ReminderTrials = 1` and does nothing else: the request is **queued, not immediate**. The trial in progress runs to its natural end, and the reminder is presented as the next trial at `REMINDER_DEPTH_ = 0` dB — full modulation, the most salient stimulus the task produces — written into the reminder row rather than read from it.

The trial keeps `TrialType = 2`, which is what makes the override safe: the staircase measures from the last completed *stimulus* trial, the hazard ignores reminders entirely, and the Next Trial panel and Response History label it as a reminder rather than as an anomalous stimulus trial.

Two edge cases are reported at operator level rather than papered over: a protocol that compiled **no reminder row** gets an ordinary stimulus trial (borrowing a stimulus row would overwrite the depth the staircase is holding there), and a `Depth.Max` below 0 dB is announced because dispatch would clamp the reminder and quietly weaken it.

## The block-randomized stimulus delay

Declaring `StimDelayList` replaces `StimDelay.isRandom`'s `randi([Min Max])` with an [[epsych.BlockSequence|epsych.BlockSequence-Class-Reference]] the selector owns and indexes. Every delay in the list then appears **exactly its share within each block** rather than merely on average — which a few hundred trials of `randi` cannot deliver.

Three parameters describe the list: `StimDelayList.Min`/`.Max` are the ends, `StimDelayStep.Value` the spacing, `StimDelayJitter.Value` the ±ms. So `1000` / `4000` with a step of `250` is `1000:250:4000` — thirteen delays. Colon semantics throughout: a span that is not a whole number of steps stops short of `Max` rather than adding an unevenly spaced final value, and `Min == Max` or a step of zero is a single fixed delay rather than an error.

**No two consecutive delays come from the same list value**, across a block boundary and across a mid-session edit included. A block holds each value once, so the constraint only binds at a block boundary, where one boundary in `numel(v)` would otherwise repeat the last value of one block as the first of the next. The sequence is built with `MaxConsecutive = 1` for that, and `Inf` for a one-value list, which has nothing to alternate with (and whose run cap `epsych.BlockSequence` would refuse as unsatisfiable). A repeat-on-abort is the one deliberate exception — see below.

A protocol **without** `StimDelayList` gets none of this. `StimDelay` is left entirely to `isRandom` and the `UserData.CORRECTVAL` machinery, exactly as before.

## Methods

### Public

| Method | Role |
|---|---|
| `initialize(TRIALS)` | Build the `P`/`T` lookups; seat the hazard at its floor |
| `selectNext(TRIALS)` | `selectNextRow_` then `applyStimDelay_` |
| `onRecompile(TRIALS)` | Re-read `StimDelay`'s column from `TRIALS.writeParamIdx`. Nothing else is rebuilt |

### Static

Each of these is static and runtime-free so it can be exercised headlessly — and so the behavior GUI can compute the same answers without a selector.

| Method | Returns |
|---|---|
| `advanceHazard(p, RC, ttStim, ttCatch, pMin, pStep, pMax)` | The catch probability after the one trial that just completed. Standing proof: `tmp/smoke_test_pcatch_hazard.m` |
| `stimDelayValues(pList, pStep)` | The delay pool the list parameters describe, `lo:step:hi`. Falls back to `StimDelayList`'s own value when no step parameter is given; empty when unusable |
| `ensureStimDelayStep(RUNTIME, pList)` | The `StimDelayStep` handle, creating it on the software interface when the protocol has none, seeded from `StimDelayList`'s own value. `Min = 0`, `Max = Inf` — these really are bounds on the step |
| `stimDelayJitter(pJitter)` | The ± jitter in ms as a non-negative scalar; `0` when absent |
| `parameterLevel(p)` | A parameter's `Value`, falling back to `Values{1}`. `add_parameter` seeds `Values`, not `Value`, and the dispatcher has not run when the selector first reads these |

### Private helpers worth naming

| Helper | Role |
|---|---|
| `selectNextRow_` | Steps 1–7 above |
| `forceReminderTrial_` / `consumeReminderRequest_` | The reminder override, and clearing the one-shot at the moment it is granted |
| `ensureSelectorParameter_` | Resolve-or-create a selector-owned parameter on `hw.Software`, asserting `UpdateEveryTrial=false` and `PersistWithPhase` |
| `setupStimDelay_` / `applyStimDelay_` / `rebuildStimDelaySequence_` | Lazy setup, per-trial write, and reconciliation with an operator edit |
| `stimDelayBlockActive_` | Whether the sequence owns `StimDelay` right now |
| `restore_stimdelay_randomization_` | Restore a suspended `isRandom` — **a no-op under the block sequence** |
| `warnStimDelayBounds_` | Announce a list that `StimDelay`'s own `Min`/`Max` would clip — clipping is otherwise silent and biases the ends of the list |
| `trialsTableLive_` | Whether `RUNTIME.TRIALS` holds a table the selector can write into; false during the session-start `selectNext` |
| `stimDelayColumn_` | `StimDelay`'s column in the compiled trials table, or 0 |

## Internal state worth knowing about

These are private, and three of them explain behavior that is otherwise inexplicable from the outside.

| Field | Role |
|---|---|
| `pCatch_` | The accumulated catch probability, carried forward rather than recomputed from history |
| `lastHazardOutcome_` | The count of completed **non-reminder** trials the hazard has already advanced on. Keyed on that count rather than on `TrialIndex`, so a reminder — which adds a `TrialIndex` but no outcome — cannot advance it |
| `reminderIndex_` | The `TrialIndex` a reminder was committed to, so a repeated `selectNext` for the same trial still returns the reminder row after the toggle is spent |
| `stimDelayIdx_` | The selector's own index into the block sequence. **The caller owns the index** — which is the whole mechanism behind repeat-on-abort |
| `repeatStimDelay_` | Set on an abort under the block sequence: hold `stimDelayIdx_` for the next trial |
| `stimDelaySpec_` | `[values NaN jitter NaN limits]`, cached to detect an operator edit |

## Defaults that are decisions

- **The staircase direction is the sign of the step, not a parameter.** One number per outcome is the whole configuration; a separate direction parameter would let a protocol state a direction that contradicts its own step value, and the helper that once resolved one was deleted rather than kept as an unread option.
- **The step lives on its own parameter, and it has to.** `hw.Parameter` clamps `Value` into `[Min Max]` on every assignment, and `gui.components.Parameter_Control` limits the edit field to the same range — so a 250 ms step stored on a `StimDelayList` whose `Min` is 1000 silently becomes 1000, both when written and when typed. `StimDelayStep` is a parameter whose `Min`/`Max` really are bounds on its value, created by the selector and seeded from `StimDelayList`'s own value so a protocol that only defines the list still works.
- **`StimDelay.isRandom` is held false for the whole session** while block randomization is on, and re-asserted on every selection pass rather than once at setup — a phase load can turn it back on halfway through a session. `randomize_value` runs inside `set.Value`, so an `isRandom` left true overwrites the balanced value at dispatch. The two mechanisms are alternatives, not layers, which is why the GUI's **Randomize Stimulus Delay** checkbox binds to `StimDelayBlockEnabled` here rather than to `isRandom`.
- **Repeat-on-abort is a held index, not a stashed value.** Because the caller owns the index, repeating a delay means simply not advancing it: the next trial reads the same position and gets the identical value, jitter included. Nothing is stashed and no randomization is suspended. It is also the one place two consecutive trials share a delay, which `MaxConsecutive = 1` does not see because the index never advanced.
- **The hold is released on every third consecutive abort, not on every abort after the third.** The run length is counted from the last non-abort trial and released when it is a multiple of 3, so the count restarts at each release and the new delay is itself held for two more aborts. The earlier test — "were the last three trials all aborts?" — stayed true for the rest of the run, so once a subject passed three aborts the delay moved on every trial.
- **Anything else driving `StimDelay` has to make the sequence stand down.** Suspending `isRandom` does not stop a selector. While `StimDelayTrainingEnabled` is on, [[gui.AdaptiveTraining|gui.AdaptiveTraining-Class-Reference]] steps `StimDelay` itself and writes it into the trials table, so `stimDelayBlockActive_` returns false for the duration — without clearing the operator's checkbox, so switching training off resumes where the sequence stood.
- **`restore_stimdelay_randomization_` is a no-op under the block sequence.** Restoring a saved `isRandom` there would switch `randi` back on underneath the sequence.
- **The sequence is rebuilt only when the spec changes.** Assigning `Values` or `Jitter` freezes the delivered prefix and abandons the partial block in progress, so an unconditional assignment would throw the balance away once per trial. A mid-session edit therefore does not rewrite the subject's history, and the no-repeat constraint is re-asserted with it (`MaxConsecutive` is assigned beside `Values`), so the first delay after an edit still differs from the last one before it.
- **Trial 1 keeps its compiled delay.** `ep_TimerFcn_Start` does not install the trials table on the runtime until after the session-start `selectNext` returns, so there is nowhere to write on the first trial; the sequence starts at trial 2, consuming no index for trial 1. This is exactly what the depth staircase already does — step 1 returns the first stimulus row without touching `Depth` either.
- **Reminder trials are dropped from the decoded history before anything reads it.** A reminder is an operator interruption, not a measurement: scoring it as a hit must not walk the staircase down. Combined with applying the override *last*, subsequent trials continue exactly as they would have had no reminder been presented — proved directly by `tmp/smoke_test_reminder_trial.m`, which runs one outcome sequence twice, with and without a reminder spliced in, and requires the same final depth.
- **The reminder request is consumed at selection, not at trial completion.** `ep_TimerFcn_RunTime` broadcasts `NewData` for the completed trial *before* it calls `selectNext` for the next one, so a listener clearing the toggle there withdrew the request during the very pass about to honor it — and the button did nothing but force the trial in progress to end early.
- **Only Hit and Miss touch the trials table.** Leaving it alone on Abort/CorrectReject/FalseAlarm is what lets a pending step survive any number of intervening catch trials instead of being reverted to `lastStim` by the next non-stepping outcome.
- **The hazard accumulates rather than being recomputed.** An operator edit therefore applies from that point forward and is never retroactive; the `Min`/`Max` clamp is re-applied every trial, so tightening the bounds takes effect immediately rather than at the next step.
- **Aborts are inert on both sides of the schedule.** An aborted stimulus trial never delivered a stimulus, so it does not advance `p`; an aborted catch trial never measured a false-alarm rate, so it does not reset it. A run of aborts leaves the catch rate exactly where it was.
- **Switching catch trials off holds the hazard at its floor** rather than letting it accumulate unseen, so re-enabling resumes from the bottom of the schedule instead of firing a catch trial on the next draw. An **absent** `CatchTrialsEnabled` means enabled — which is what a protocol without the switch, and the runtime-free `epsych.SelfTest` pass, get.
- **The selector writes the trials table, never the parameter.** `dispatchNextTrial` assigns every `UpdateEveryTrial` parameter from that table a moment later and would overwrite anything written directly.

## Usage

Wiring it to a protocol:

```matlab
P = epsych.Protocol.load('appetitive_detection.eprot');
P.setOption('trialFunc', 'cl_AppetitiveStimDetect');
```

Exercising the hazard headlessly, with no runtime at all:

```matlab
RC = epsych.BitMask.decode(respCodes);
p  = cl_AppetitiveStimDetect.advanceHazard(0.3, RC, 0, 1, 0, 0.1, 1);
```

Computing the delay pool the way the GUI does:

```matlab
pList = RUNTIME.find_parameter('StimDelayList');
pStep = cl_AppetitiveStimDetect.ensureStimDelayStep(RUNTIME, pList);
v     = cl_AppetitiveStimDetect.stimDelayValues(pList, pStep);   % 1000:250:4000
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.TrialSelector Class Reference|epsych.TrialSelector-Class-Reference]] — the contract this implements
- [[epsych.BlockSequence Class Reference|epsych.BlockSequence-Class-Reference]] — the sequence the delay is drawn from; this selector is its first consumer
- [[epsych.DefaultTrialSelector Class Reference|epsych.DefaultTrialSelector-Class-Reference]] — what runs when no `trialFunc` is set
- [[epsych.BitMask Class Reference|epsych.BitMask-Class-Reference]] — the response-code decoding the schedule reads
- [[cl_AppetitiveDetection_BehaviorGUI Class Reference|cl_AppetitiveDetection_BehaviorGUI-Class-Reference]] — the GUI that exposes these parameters
- [[gui.AdaptiveTraining Class Reference|gui.AdaptiveTraining-Class-Reference]] — the other thing that drives `StimDelay`
- [[Trial-Selectors]] · [[Trial-Lifecycle]] · [[Training-and-Online-Analysis]] · [[Parameter-Files-and-Phases]]
- Repo docs: [cl_AppetitiveStimDetect.md](https://github.com/dstolz/epsych2/blob/master/documentation/paradigms/cl_AppetitiveStimDetect.md), [cl_SaveDataFcn.md](https://github.com/dstolz/epsych2/blob/master/documentation/paradigms/cl_SaveDataFcn.md), [epsych_BlockSequence.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_BlockSequence.md)
