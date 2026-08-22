# `epsych.DefaultTrialSelector` Class Reference

The stock balancing trial selector — least-used first, ties broken at random: [obj/+epsych/@DefaultTrialSelector/DefaultTrialSelector.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40DefaultTrialSelector/DefaultTrialSelector.m).

This page is the class card. For choosing or writing a selector, read [[Trial-Selectors]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class TrialSelector {
        <<abstract>>
        +initialize(TRIALS)*
        +selectNext(TRIALS)*
        +onRecompile(TRIALS)*
        +onComplete(trialID, data)
        +create(selectorConfig)$
    }

    class DefaultTrialSelector {
        +TrialCount
        +activeTrials
        +initialize(TRIALS)
        +selectNext(TRIALS)
        +onRecompile(TRIALS)
    }

    TrialSelector <|-- DefaultTrialSelector
    TrialSelector ..> DefaultTrialSelector : create returns one when trialFunc is empty

    note for DefaultTrialSelector "Does not override onComplete: it is not adaptive. What a subject did on the last trial has no bearing on which trial comes next."
```

Both classes are in the `epsych` package; the diagram drops the prefix.

## What it does

Every trial row starts at a use count of zero. `selectNext` takes the **minimum** count among active rows, collects every row tied at that minimum, and picks one uniformly at random — then increments that row's count.

The effect is a balanced design without a fixed order: over a full pass every condition runs once before any runs twice, and the sequence differs run to run. It is functionally equivalent to the legacy `DefaultTrialSelectFcn` it replaced.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `TrialCount` | `SetAccess = private`, `(:,1) double` | Use count per trial row |
| `activeTrials` | `SetAccess = private`, `(:,1) logical` | Active-trial mask. Every row starts active |

## Methods

| Method | Role |
|---|---|
| `initialize(TRIALS)` | Size both arrays from `size(TRIALS.trials, 1)`: counts to zero, mask to all-true |
| `selectNext(TRIALS)` | The least-used active row, ties at random. **`TRIALS` is ignored** — the selector's own state is sufficient |
| `onRecompile(TRIALS)` | Reconcile after an operator recompile |

## Defaults that are decisions

- **`selectNext` ignores its `TRIALS` argument.** Everything it needs is in `TrialCount` and `activeTrials`; the argument is there because the abstract signature requires it, and a selector that *does* need the table has it.
- **`onRecompile` resets only when the row count changed.** A recompile that produced the same number of rows keeps the accumulated counts, so an operator adjusting a parameter mid-session does not restart the balancing. A different count means the rows no longer mean what the counts were about, so both arrays are rebuilt and the change is logged at debug level.
- **Ties break with `randi`, not by taking the first.** Taking the first would turn "balanced" into "in table order within each pass", which is a fixed sequence a subject can learn.
- **`activeTrials` exists but nothing here clears it.** The mask is the seam a subclass or a paradigm uses to retire conditions mid-session; the default selector keeps every row active for the whole run.
- **`onComplete` is not overridden.** This selector is not adaptive — the outcome of a trial has no bearing on which trial follows.

## Usage

```matlab
sel = epsych.DefaultTrialSelector();
sel.initialize(TRIALS);

id = sel.selectNext(TRIALS);
sel.onComplete(id, data);       % inherited no-op
```

It is what `epsych.TrialSelector.create` returns when a protocol's `trialFunc` is empty or `'< default >'`, so most sessions get it without naming it.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.TrialSelector Class Reference|epsych.TrialSelector-Class-Reference]] — the contract it implements
- [[epsych.BlockSequence Class Reference|epsych.BlockSequence-Class-Reference]] — for balancing a *value* rather than a trial row
- [[Trial-Selectors]] · [[Trial-Lifecycle]]
- Repo doc: [epsych_TrialSelector.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_TrialSelector.md)
