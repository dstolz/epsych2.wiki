# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.StaircaseTraining` Class Reference

Configures staircase training parameters, with immediate commit: [obj/+gui/@StaircaseTraining/StaircaseTraining.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40StaircaseTraining/StaircaseTraining.m).

This page is the class card. For training workflows, read [[Training-and-Online-Analysis]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class StaircaseTraining {
        +Parameter
        +StepUp
        +StepDown
        +MinValue
        +MaxValue
        +updateParameter(direction)
    }

    class Parameter {
        +Value
        +Min
        +Max
    }

    StaircaseTraining --> Parameter : writes Value directly

    note for StaircaseTraining "Handle class. Edits commit IMMEDIATELY — there is no Update button here, unlike gui.components.Parameter_Control, because a training step is meant to take effect on the next trial."
```

`StaircaseTraining` is in the `gui` package, `Parameter` is `hw.Parameter`.

## What it edits

`StepUp`, `StepDown`, `MinValue`, `MaxValue`, and their limits. Any valid change in the table is written **directly** to the corresponding public property.

## Step semantics

- `StepUp` and `StepDown` are **positive magnitudes**.
- `updateParameter("up")` **adds** `StepUp` to `Parameter.Value`.
- `updateParameter("down")` **subtracts** `StepDown`.
- The updated value is clamped to `[MinValue, MaxValue]`.

## Constraint policy: reject

- `MinValue` must be `<= MaxValue`. An edit violating this is **rejected and reverted**.
- Each value must lie within its own limits. An edit outside them is rejected and reverted.

Validation failures are shown in a status label at the bottom rather than thrown.

## Defaults that are decisions

- **Reject-and-revert, not clamp.** A clamp would silently accept a number the operator did not mean; reverting makes the refusal visible and leaves the last good value in place.
- **Steps are positive magnitudes with the direction in the call**, not signed values. A signed `StepDown` invites a double negative that walks the staircase the wrong way.
- **Edits commit immediately.** Unlike `gui.components.Parameter_Control`, which stages, a training adjustment is meant to affect the next trial — which is also why it is a separate component rather than another control type.
- **A `Parent` is optional**: pass one to embed, or the object creates and owns a `uifigure`.

> ⚠️ **`updateParameter()` writes `Parameter.Value` directly, and synchronization is the caller's problem.** The caller must ensure it is safe to update. Note also that anything *else* driving the same parameter — a `epsych.BlockSequence` behind it, for instance — has to be made to stand down, because suspending `isRandom` does not stop a trial selector.

## Usage

```matlab
G = gui.StaircaseTraining(Parameter);
G = gui.StaircaseTraining(Parameter, Parent=pnl);

G.updateParameter("up");     % Value + StepUp, clamped
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.BlockSequence Class Reference|epsych.BlockSequence-Class-Reference]] — what must stand down when this drives the same parameter
- [[gui.components.Parameter_Control Class Reference|gui.components.Parameter_Control-Class-Reference]] — the staged counterpart
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]]
- [[Training-and-Online-Analysis]] · [[Behavior-GUI-Components]]
