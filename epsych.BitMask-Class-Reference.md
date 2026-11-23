# `epsych.BitMask` Class Reference

The `uint32` enumeration that encodes a trial's outcome, contingency, type, and choice: [obj/+epsych/@BitMask/BitMask.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40BitMask/BitMask.m).

This page is the class card. For decoding a saved session's response codes, read [[Data-and-Save-Functions]]; for the long-form rationale and worked examples, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class BitMask {
        <<enumeration>>
        Undefined
        Hit
        Miss
        CorrectReject
        FalseAlarm
        Abort
        Reward
        Punish
        PreResponseWindow
        ResponseWindow
        PostResponseWindow
        TrialType_0..5
        Choice_0..5
        Option_A..I
        +list()$
        +getResponses()$
        +getContingencies()$
        +getResponsePeriod()$
        +getTrialTypes()$
        +getChoices()$
        +getOptions()$
        +getDefined()$
        +getAll()$
        +isValidValue(v)$
        +getDefaultColors()$
        +Mask2Bits(mask)$
        +Bits2Mask(bits)$
        +decode(mask)$
        +responseBits(codes, bits)$
        +GUI()$
    }

    class Detection {
        +reads Hit, Miss, FalseAlarm, CorrectReject
    }

    class NAFC {
        +reads Choice_k, Hit, Miss, Abort
    }

    BitMask <.. Detection : scores a go/no-go task
    BitMask <.. NAFC : scores a forced choice

    note for BitMask "Derives from uint32: a member IS its bit index, so uint32(BitMask.Hit) is 1. Every method is static — the enumeration is the whole interface."
```

`BitMask` is in the `epsych` package; `Detection` and `NAFC` are in `psychophysics`.

## The members

A member's value is its **bit index**, not its bit weight. `Bits2Mask` turns indices into the packed `uint32` that is stored in `DATA`.

| Group | Members | Indices |
|---|---|---|
| Undefined | `Undefined` | 0 |
| Outcome | `Hit`, `Miss`, `CorrectReject`, `FalseAlarm`, `Abort` | 1–5 |
| Contingency | `Reward`, `Punish` | 6–7 |
| Response window | `PreResponseWindow`, `ResponseWindow`, `PostResponseWindow` | 8–10 |
| Trial type | `TrialType_0` … `TrialType_5` | 11–16 |
| Choice | `Choice_0` … `Choice_5` | 17–22 |
| Options | `Option_A` … `Option_I` | 23–31 |

Thirty-two indices, 0–31, which is exactly what a `uint32` mask holds.

## Two families of outcome, and they do not mix

What the outcome bits *mean* depends on the task. This is the part that most often gets read wrong.

**Detection** — go/no-go, where a trial is either a stimulus or a catch:

| Bit | Means |
|---|---|
| `Hit` | responded on a stimulus trial |
| `Miss` | withheld on a stimulus trial |
| `FalseAlarm` | responded on a catch trial |
| `CorrectReject` | withheld on a catch trial |

**Forced choice** — N alternatives, every trial demanding a response:

| Bit | Means |
|---|---|
| `Choice_k` | which alternative was chosen — and the **only** bit that carries which one |
| `Hit` | that choice was the correct alternative |
| `Miss` | the subject chose, and chose wrong |
| *no outcome bit* | no response at all — `Undefined`, which is what distinguishes it from `Miss` |
| `CorrectReject`, `FalseAlarm` | **never used.** They name what a subject does when there is nothing to respond to, and a forced choice has no such trial |

Either way: `Abort` marks a response that arrived **before** the response window opened; `TrialType_k` names the trial's *category* (stimulus, catch, remind, …); and `Reward` / `Punish` record the contingency the paradigm delivered rather than how the trial was scored, so a paradigm may omit them.

## Methods

Every method is static.

| Method | Role |
|---|---|
| `Bits2Mask(bits)` | Bit arrays or bit positions → a packed `uint32` mask |
| `Mask2Bits(mask)` | Masks → logical bit arrays, and the active flags |
| `decode(mask)` | Masks → a struct with named logical fields — the readable form |
| `responseBits(codes, bits=getResponses())` | The **one** outcome each code was scored as: the LAST member of `bits` the code carries (so `bits` is in increasing priority), or `Undefined` when it carries none. Returns a row of `BitMask`, one per code. This is the rule `psychophysics.Psych.responseBits` applies and `gui.components.History` labels its rows by; it lives here so an analysis that supplies response codes without being a `Psych` gets the same labels |
| `list()` | Return or print the names and their bit indices |
| `getResponses()` | The outcome flags. **This is the list that says which response types are valid** |
| `getContingencies()`, `getResponsePeriod()`, `getTrialTypes()`, `getChoices()`, `getOptions()` | The other groups |
| `getDefined()` | Every defined flag except `Undefined` |
| `getAll()` | Every member |
| `isValidValue(v)` | Whether a value is a defined member |
| `getDefaultColors()` | Default hex colours for visualisation, so plots agree on what a Hit looks like |
| `GUI()` | The interactive bitmask helper |

## Defaults that are decisions

- **The enumeration derives from `uint32`**, so a member *is* its bit index and arithmetic on it works without a conversion. `uint32(epsych.BitMask.Hit)` is `1`.
- **A member's value is an index, not a weight.** `Bits2Mask` does the shifting. Storing weights directly would cap the useful set at far fewer than 32 names.
- **`Undefined` is 0 and is excluded from `getDefined`.** In a forced choice it is not a filler value but a real state: a trial the subject never answered, distinguishable from `Miss` precisely by carrying no outcome bit.
- **The outcome names never carry the side.** In an N-AFC every alternative is a response, so a name like "FalseAlarm" cannot be made to mean one — which is why `Choice_k` is the only bit saying which alternative was picked, and why `psychophysics.NAFC` computes correctness from choice-versus-correct-alternative and **never** from the outcome bits.
- **32 members exactly fill the mask.** Adding a name means taking one, which is why the `Option_*` block exists as a paradigm's own scratch space.

## Usage

```matlab
flags = [epsych.BitMask.Hit epsych.BitMask.Reward];
mask  = epsych.BitMask.Bits2Mask(uint32(flags));

[bits, activeFlags] = epsych.BitMask.Mask2Bits(mask);
s = epsych.BitMask.decode(mask);
if s.Hit, disp('rewarded hit'), end

outcome = epsych.BitMask.responseBits(mask);   % epsych.BitMask.Hit
```

Decoding a saved session:

```matlab
S = load('MOUSE_2026_08_21.mat');
codes = uint32([S.Data.RespCode]);   % or ResponseCode, depending on the protocol
d     = epsych.BitMask.decode(codes);
hitRate = sum(d.Hit) / sum(d.Hit | d.Miss);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[Data-and-Save-Functions]] — decoding trial outcomes in a saved file
- [[Psychophysics-Framework]] — the analysis objects that read these bits
- [[Trial-Lifecycle]] — where in a trial the code is written
- Repo doc: [epsych_BitMask.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_BitMask.md)
