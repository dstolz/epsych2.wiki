# `epsych.BlockSequence` Class Reference

A pregenerated, block-randomized sequence of values, indexed by the caller: [obj/+epsych/@BlockSequence/BlockSequence.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40BlockSequence/BlockSequence.m).

This page is the class card. For using one in a paradigm, read [[Trial-Selectors]]; for the long-form rationale and the practical traps, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [What it is for](#what-it-is-for)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Traps](#traps)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class BlockSequence {
        +Values
        +Repeats
        +Seed
        +MaxConsecutive
        +NoRepeatAcrossBlocks
        +Jitter
        +JitterQuantum
        +ValueLimits
        +Exhaustion
        +MinLength
        +ChunkBlocks
        +MaxLength
        +Label
        +CommittedThrough
        +Length
        +BlockSize
        +NumBlocks
        +IsValid
        +valueAt(idx)
        +indexAt(idx)
        +blockAt(idx)
        +preview(startIdx, count)
        +tally(throughIdx)
        +describe()
        +validate()
        +regenerate()
        +reseed(seed)
        +extend(nBlocks)
        +ensureLength(n)
        +setCommitted(idx)
        +toStruct(opts)
        +fromStruct(s)$
        -seqIdx_
        -jit_
        -frozenVal_
        -frozenBase_
        -rng_
        -dirty_
        -remapSeamOK_()
    }

    class TrialSelector {
        <<abstract>>
        +selectNext(TRIALS)*
    }

    class Parameter {
        +Value
        +isRandom
        +Min
        +Max
    }

    TrialSelector --> BlockSequence : indexes by trial number
    BlockSequence ..> Parameter : the drawn value is written to one

    note for BlockSequence "Handle class holding NO cursor — the caller owns the index. That is what makes a rewind exact: extension only ever appends, and jitter is baked at generation rather than drawn at read."
```

`BlockSequence` and `TrialSelector` are in the `epsych` package and `Parameter` is `hw.Parameter`; the diagram drops the prefixes.

## What it is for

It draws from a fixed list the way an experiment wants it drawn: **in blocks**, so every value appears exactly its share within each block rather than merely on average over an infinite session.

This is the alternative to `hw.Parameter`'s `isRandom`, which redraws `randi([Min Max])` inside `set.Value` on every dispatch — memoryless, integer-only, and unbalanced over any finite session. Where `isRandom` gives you a number nobody can reconstruct, a `BlockSequence` gives you a sequence that can be recorded, replayed, and rewound.

A block is a shuffled permutation of `Values` with optional integer `Repeats`.

## Properties

### Composition — changing these invalidates the sequence

| Property | Default | Role |
|---|---|---|
| `Values` | `[]` | The pool drawn from: numeric, string, or cellstr |
| `Repeats` | `1` | Occurrences per block; scalar, or one per value for exact unequal proportions |
| `Seed` | `-1` | `RandStream` seed, resolved on assignment; assign `< 0` to shuffle. Reads back the seed actually in use |

### Constraints — all off by default

| Property | Default | Role |
|---|---|---|
| `MaxConsecutive` | `Inf` | Cap on runs of one value |
| `NoRepeatAcrossBlocks` | `false` | A block may not start with the previous block's last value |
| `Jitter` | `0` | `±j`, or `[lo hi]`, added to numeric values |
| `JitterQuantum` | `0` | Round the jittered value to a multiple of this; `0` is off |
| `ValueLimits` | `[-Inf Inf]` | Clamp applied after jitter |

**Each of these is a real distortion of the sampling distribution and must be asked for.** That is why every one defaults to off.

### Buffering and exhaustion — these never change *what* is generated

| Property | Default | Role |
|---|---|---|
| `Exhaustion` | `"extend"` | What happens past the end: `"extend"`, `"wrap"`, or `"error"` |
| `MinLength` | `1000` | Elements pregenerated on a rebuild |
| `ChunkBlocks` | `20` | Blocks appended per automatic extension |
| `MaxLength` | `1e6` | Hard cap on growth; guards against a bad caller index |
| `Label` | `""` | Free-text tag used in log messages |

All of the above are `SetObservable`.

### Read-only

| Property | Role |
|---|---|
| `CommittedThrough` | Highest index handed out as a real trial value |
| `Length` | `Dependent` — highest index the sequence can serve without extending |
| `BlockSize` | `Dependent` — elements per block, `sum` of the resolved `Repeats` |
| `NumBlocks` | `Dependent` — whole blocks currently generated |
| `IsValid` | `Dependent` — true when `validate` would succeed |

## Methods

| Method | Role |
|---|---|
| `valueAt(idx)` | The value(s) at one or more caller indices — the main call. Returns an `info` struct as a second output |
| `indexAt(idx)` | Position(s) into `Values`, without jitter |
| `blockAt(idx)` | Block number and position within the block |
| `preview(startIdx, count)` | Look ahead **without committing** |
| `tally(throughIdx)` | How many times each value has been used so far |
| `describe()` | One-line summary for logs and GUIs |
| `validate()` | Throw the specific reason this configuration cannot work |
| `regenerate()` / `reseed(seed)` | Rebuild with the current seed (identical output) / with a new one |
| `extend(nBlocks)` / `ensureLength(n)` | Grow the sequence |
| `setCommitted(idx)` | Move the committed mark, **including downward** |
| `toStruct(opts)` / `fromStruct(s)` | Round trip for session records and preferences |

## Defaults that are decisions

- **The caller owns the index, so the class holds no cursor.** Usually `TRIALS.TrialIndex`. This is what makes a rewind exact — the value for a trial can be re-read, rewound, or fast-forwarded and is always the same value.
- **Extension only ever appends**, and **jitter is baked at generation** rather than drawn at read. Both follow from the previous point: a sequence that regenerated or re-jittered on access could not answer the same question twice.
- **`Seed` resolves eagerly and never touches the global stream.** The object owns a private `RandStream`, so it can be recorded and replayed without a session's other randomness interfering — and without it interfering with theirs.
- **A mid-session edit to `Values` freezes what was already delivered** and regenerates only from the next **whole block**. A partial block is abandoned rather than spliced, because half-old/half-new would break balance silently. The `frozen*_` fields are the materialized prefix, kept before a configuration change discards the sequence that produced it.
- **A same-length `Values` replacement is a lookup-table swap**, not a rebuild: the sequence stores positions, so ordering and baked jitter survive an operator retuning `[500 1000 1500]` to `[600 1100 1600]`. A change of value *type* after trials were delivered throws `epsych:BlockSequence:ValueTypeChanged`, since the frozen prefix could not be kept.
- **The run constraints hold across an edit.** The first block after a rebuild is checked against the values already delivered — matched by *value*, since a stored position means nothing once the list has changed — so an edit cannot open the new sequence on the value the subject was just given. A remap is checked the same way (`remapSeamOK_`) and rebuilds instead when it would move the delivered value into the next slot. If the delivered values leave a seam no block can satisfy (possible only when the constraints themselves just changed), that one seam goes unconstrained and is logged at level 1, rather than throwing on a running session.
- **Rejection first, repair second.** `MAX_ATTEMPTS` (100) uniform permutations are tried before the generator falls back to repairing one — a uniform permutation preserves the distribution over valid arrangements, which a swap-based repair does not. A tight `MaxConsecutive` therefore slows generation rather than failing it; only a configuration no arrangement can satisfy throws `epsych:BlockSequence:UnsatisfiableConstraints`.
- **`MaxLength` is a guard against a bad caller index**, not a design limit. A caller passing a runaway index would otherwise generate until memory ran out.

## Traps

> ⚠️ **A parameter driven from a `BlockSequence` must have `isRandom = false`**, or `set.Value` overwrites the drawn value on dispatch.

Two more, from the first consumer (`cl_AppetitiveStimDetect`'s stimulus delay):

- **A step needs its own parameter.** The list ends live on `StimDelayList.Min`/`.Max`, but `hw.Parameter` clamps `Value` into `[Min Max]` and `gui.components.Parameter_Control` limits the edit field to the same range — so a 250 ms step in a 1000–4000 ms list silently becomes 1000.
- **A repeat-on-abort is a held index, not a stashed value.** Holding the index is what keeps the sequence and the trial record consistent.
- **Anything else driving the same parameter has to make the sequence stand down.** `gui.AdaptiveTraining` in training mode is the case that exists; suspending `isRandom` does not stop a selector.

## Usage

```matlab
% A block-randomized inter-trial interval
s   = epsych.BlockSequence([500 1000 1500 2000], Label="ITI");
iti = s.valueAt(TRIALS.TrialIndex);

% Unequal but exact proportions, a run cap, and jitter
s = epsych.BlockSequence([500 1000 1500 2000], Repeats=[2 2 2 1], ...
        MaxConsecutive=2, Jitter=50, ValueLimits=[250 Inf]);

% Non-numeric values work the same way
s = epsych.BlockSequence(["tone" "noise" "am"]);
```

Recording and replaying one:

```matlab
rec = s.toStruct();              % seed included — replay is exact
s2  = epsych.BlockSequence.fromStruct(rec);
isequal(s.preview(1,100), s2.preview(1,100))   % true
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.TrialSelector Class Reference|epsych.TrialSelector-Class-Reference]] — what indexes it
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]] — `isRandom`, and why it must be off
- [[Trial-Selectors]] · [[Trial-Lifecycle]]
- Repo doc: [epsych_BlockSequence.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_BlockSequence.md)
