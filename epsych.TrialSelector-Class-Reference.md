# `epsych.TrialSelector` Class Reference

The abstract base class for pluggable trial selection — what decides which trial runs next: [obj/+epsych/@TrialSelector/TrialSelector.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40TrialSelector/TrialSelector.m).

This page is the class card. For writing one, read [[Trial-Selectors]]; for the long-form contract, the repo doc linked at the bottom.

## Class diagram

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

    class DefaultTrialSelector {
        +TrialCount
        +activeTrials
        +initialize(TRIALS)
        +selectNext(TRIALS)
        +onRecompile(TRIALS)
    }

    class cl_AppetitiveStimDetect {
        +a lab's closed-loop selector
    }

    class Runtime {
        +TRIALS
        +dispatchNextTrial(i)
    }

    TrialSelector <|-- DefaultTrialSelector
    TrialSelector <|-- cl_AppetitiveStimDetect
    Runtime --> TrialSelector : TRIALS(i).selector
    TrialSelector ..> DefaultTrialSelector : create falls back to

    note for TrialSelector "Handle class. setRuntime hands the selector the runtime and its subject index, which is what lets an adaptive selector read parameters and past trials rather than only the trial table."
```

`TrialSelector`, `DefaultTrialSelector` and `Runtime` are in the `epsych` package; `cl_AppetitiveStimDetect` is a paradigm class in `paradigms/TrialSelectors/`.

## What a subclass must define

Three abstract methods:

| Method | Called | Must do |
|---|---|---|
| `initialize(obj, TRIALS)` | Once at run start, with the runtime `TRIALS` struct for this subject | Set up internal state — trial counts, an active-trial mask, whatever the strategy needs |
| `nextTrialID = selectNext(obj, TRIALS)` | Every trial | Return the next trial **row index** into the compiled table, and update selection state |
| `onRecompile(obj, TRIALS)` | After an operator-triggered recompile | Reconcile internal state with a trial table that has changed underneath it |

`onRecompile` is the one people forget. An operator can recompile mid-session, which replaces the trial table wholesale — a selector holding per-row counts must decide what those counts now mean rather than indexing off the end.

## Optional hook

| Method | Role |
|---|---|
| `onComplete(obj, trialID, data)` | Called after each trial completes. Concrete and empty in the base, so a non-adaptive selector ignores it. **This is the seam for closed-loop behaviour** — a staircase, a threshold-seeker, a repeat-on-abort |

## Concrete members

| Member | Role |
|---|---|
| `runtime_` | `Access = protected`. The `epsych.Runtime` handle |
| `subjectIdx_` | `Access = protected`. Which subject's `TRIALS` this selector drives; defaults to 1 |
| `setRuntime(runtime, subjectIdx)` | Hands the selector its runtime and subject index |
| `create(selectorConfig)` | **Static factory.** Instantiates from `selectorConfig.trialFunc` |

## The factory

`create` resolves a selector by class name, with two deliberate behaviours:

- **An empty `trialFunc`, `''`, or the literal `'< default >'` yields `epsych.DefaultTrialSelector`.** The designer writes that sentinel, so a protocol nobody configured still runs.
- **A named class must be an `epsych.TrialSelector` subclass**, asserted after construction (`epsych:TrialSelector:InvalidClass`). An unresolvable name errors (`epsych:TrialSelector:UnresolvableSelector`) rather than silently falling back — a protocol naming a selector that is not on the path is a configuration mistake, not a request for the default.

## Defaults that are decisions

- **`onComplete` is concrete and empty**, not abstract. Most selectors are not adaptive, and forcing every one of them to write an empty method would be noise — the same reasoning that makes the `hw.Interface` recovery hooks concrete with safe defaults.
- **`selectNext` returns a row index, not a trial.** The compiled table is the authority on what a row *is*; a selector chooses among rows and never constructs one.
- **The selector is handed the runtime rather than only the trial table**, which is what lets an adaptive strategy read a parameter's current value or look at past trials. A selector that needs neither can ignore `runtime_` entirely.

## Usage

```matlab
sel = epsych.TrialSelector.create(selectorConfig);
sel.setRuntime(RUNTIME, 1);
sel.initialize(TRIALS);

id = sel.selectNext(TRIALS);
sel.onComplete(id, responseData);
```

A minimal subclass:

```matlab
classdef MySelector < epsych.TrialSelector
    properties (SetAccess = private)
        Order (:,1) double = zeros(0,1)
        Next  (1,1) double = 1
    end
    methods
        function initialize(obj, TRIALS)
            obj.Order = randperm(size(TRIALS.trials,1))';
            obj.Next  = 1;
        end
        function nextTrialID = selectNext(obj, ~)
            nextTrialID = obj.Order(obj.Next);
            obj.Next = mod(obj.Next, numel(obj.Order)) + 1;
        end
        function onRecompile(obj, TRIALS)
            obj.initialize(TRIALS);   % the table changed; start over
        end
    end
end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.DefaultTrialSelector Class Reference|epsych.DefaultTrialSelector-Class-Reference]] — the stock implementation
- [[epsych.BlockSequence Class Reference|epsych.BlockSequence-Class-Reference]] — block-randomized values a selector indexes by trial number
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — where the selector lives
- [[Trial-Selectors]] · [[Trial-Lifecycle]]
- Repo doc: [epsych_TrialSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialSelector.md)
