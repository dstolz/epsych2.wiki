# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Templates` Class Reference

🚧 Ready-made operant paradigms, each a complete and valid [[teensy.Program|teensy.Program-Class-Reference]]: [obj/+teensy/Templates.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Templates.m). **Under development.**

This page is the class card. For what each template is for and how to retarget one at your box, read [[Teensy-Trial-Designer]].

## Class diagram

Everything below is in the `teensy` package; the diagram drops the prefix. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Templates {
        +list()$
        +names()$
        +get(name)$
        -blank_()$
        -goNoGoDetection_()$
        -twoAFC_()$
        -fixedRatio_()$
        -progressiveRatio_()$
        -appetitiveDetection_()$
        -nosePokeShaping_()$
        -passiveExposure_()$
        -addTransition_(p, state, transition)$
        -addEntry_(p, state, action)$
        -addExit_(p, state, action)$
        -addVars_(p, rows)$
    }

    class Program
    class Channel
    class Variable
    class State

    Templates ..> Program : get returns a laid-out program
    Program "1" o-- "0..*" Channel
    Program "1" o-- "0..*" Variable
    Program "1" o-- "0..*" State

    note for Templates "Static only; never constructed. Every template is complete and valid, not a skeleton: get() calls autoLayout and clearDirty before returning."
```

## Methods

| Method | Returns |
|---|---|
| `list()` | Table of `Name`, `Title`, `Description`, `Tags` |
| `names()` | The `Name` column as a string array |
| `get(name)` | A laid-out `teensy.Program` that passes `validate()` with no error-severity issues. An unrecognized name yields `Blank` |

`get` always finishes with `autoLayout()` and `clearDirty()`, so a template opens with a readable diagram and no unsaved-changes prompt on the first close.

## The templates

| Name | Title | What it is |
|---|---|---|
| `Blank` | Empty program | One idle state and `teensy.Channel.defaultSet()` |
| `GoNoGoDetection` | Go / No-Go detection | Signal and catch trials scored hit / miss / correct reject / false alarm, with aborts |
| `TwoAlternativeForcedChoice` | Two-alternative forced choice | Center initiation, then a left or right choice |
| `FixedRatio` | Fixed ratio | N responses on the active operandum deliver a reward, using a counter |
| `ProgressiveRatio` | Progressive ratio | Like fixed ratio, with the requirement raised between trials **by the host** |
| `NosePokeShaping` | Nose-poke shaping | Autoshaping: any poke pays, plus free rewards for a naive animal |
| `AppetitiveDetection` | Appetitive detection (Caras Lab) | Platform-hold detection with pellet reward |
| `PassiveExposure` | Passive exposure | No contingency; a cue and a sync pulse on a fixed interval |

Three of them encode a decision worth reading before editing:

**`GoNoGoDetection`** splits signal from catch trials with a **probability transition reading `@P_Catch`**. That is what makes one mechanism cover both host-driven and device-driven randomization: set `P_Catch` to 0 from the trial table and every trial is a signal trial, set it to 1 and every trial is a catch trial, leave it at 0.3 and the board randomizes. `TrialType_0` is a signal trial and `TrialType_1` a catch trial, matching how `cl_AppetitiveDetection_BehaviorGUI` decodes them, so the shipped [[psychophysics.Detection|psychophysics.Detection-Class-Reference]] analysis works unmodified.

**`ProgressiveRatio`** deliberately does **not** escalate on the board. `Requirement` is an ordinary per-trial variable, so a trial table, a [[psychophysics.Staircase|psychophysics.Staircase-Class-Reference]], or a custom [[epsych.TrialSelector|epsych.TrialSelector-Class-Reference]] raises it after each rewarded trial. The board owns the within-trial contingency and the host owns the across-trial schedule — which is how the rest of EPsych already divides the work; putting the schedule in both places is how the two drift apart. There is no on-device read-modify-write of a variable for exactly that reason.

**`AppetitiveDetection`** uses the same channel, variable, and state names as `cl_AppetitiveDetection_BehaviorGUI` — `Platform`, `Trough`, `InTrial`, `DelayPeriod`, `RespWindow`, `PelletTotal`, `RespWinDelay`, `RespLatency`, `RespCode` — so a Teensy-backed protocol lights up that behavior GUI with no edits to it. `DelayPeriod` and `RespWindow` are digital **outputs held high for the duration of their phase**: an output driven purely as a phase flag becomes a readable parameter, which [[gui.components.Parameter_Monitor|gui.components.Parameter_Monitor-Class-Reference]] renders as a lamp and a scope can trigger on.

## `twoAFC_` and who scores the trial

The two-alternative template is the clearest case of the board reporting **what happened** and the host deciding **what it means**.

Its `ChoseLeft` and `ChoseRight` states set `Choice_0` / `Choice_1` plus `Reward`, and nothing else. They do **not** claim a `Hit`, because the board cannot know whether the choice was correct: [[teensy.Condition|teensy.Condition-Class-Reference]]'s language has no variable comparison, so there is no way to test the chosen side against `@TrialType` on-device. `NoChoice` is terminal with **no outcome bit at all** — Undefined — and `Abort` carries `Abort`.

[[psychophysics.NAFC|psychophysics.NAFC-Class-Reference]] scores it from choice-versus-correct-alternative rather than from outcome bits, which is exactly the case this template leaves to the host. That is also why forced-choice correctness is never computed from the outcome bits anywhere in the toolbox.

## Defaults that are decisions

- **Templates are complete working paradigms, not skeletons.** Starting from one and editing it is far more reliable than assembling a state machine from an empty canvas, which is why the designer's New dialog leads with this list.
- **Every duration is already exposed as a variable.** A researcher retargeting a template changes channels and numbers, not structure — and the numbers are already trial-table columns.
- **`get` on an unknown name returns `Blank`** rather than throwing: the caller is a dialog list, and a stale name in a recent-files entry should not be fatal.
- **A `Free` reward and a `Breakpoint` trial are marked with `Option_A`**, not with a new bit. The outcome bits stay the toolbox's shared vocabulary; a template's own distinction goes in the spare option bits.
- **The board never scores an N-AFC choice.** See above — the condition language cannot compare a channel against a variable, so a template that claimed correctness would be lying on the rigs where it is wrong.

## Usage

```matlab
disp(teensy.Templates.list())
disp(teensy.Templates.names())

p = teensy.Templates.get("GoNoGoDetection");
teensy.TrialDesigner(p);
```

Retarget one and check it still compiles:

```matlab
p = teensy.Templates.get("AppetitiveDetection");
p.renameChannel("Trough", "FoodCup");     % cascades through every reference
p.BoxID = 2;

r = teensy.Compiler().compile(p);
fprintf('%d records, ok=%d\n', numel(r.Lines), r.Ok);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — what each template returns
- [[teensy.TrialDesigner Class Reference|teensy.TrialDesigner-Class-Reference]] — File > New From Template
- [[psychophysics.NAFC Class Reference|psychophysics.NAFC-Class-Reference]] — scores the two-alternative template
- [[Two-AFC-Task]] · [[Teensy-Trial-Designer]] · [[Teensy-Program-Model]]
- Repo docs: [teensy_TrialDesigner_UserGuide.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_TrialDesigner_UserGuide.md), [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
