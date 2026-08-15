# Teensy Trial Designer

How to build an operant conditioning paradigm as a state machine with `teensy.TrialDesigner`, test it against a simulated subject, and load it onto a Teensy that runs the contingency with sub-millisecond timing. For experimenters designing behavioral tasks; developers should see [[Teensy-Program-Model]] for the classes behind the GUI.

> 🚧 **Under development.** The whole Teensy path — the `hw.Teensy` backend, the firmware in [`firmware/EPsychTeensy/`](https://github.com/dstolz/epsych2/tree/master/firmware/EPsychTeensy), and this designer — is still being built and validated, and **may not be fully functional yet**. The designer, simulator, and compiler are usable today and worth experimenting with; on-board behavior, upload, and live monitoring are evolving, and file formats and APIs may change without notice. Do not depend on this path for production data collection without validating it on your own rig first.

## Table of contents

- [Why a state machine on the board](#why-a-state-machine-on-the-board)
- [Opening the designer](#opening-the-designer)
- [The one rule that catches everybody](#the-one-rule-that-catches-everybody)
- [The workflow](#the-workflow)
  - [1. Start from a template](#1-start-from-a-template)
  - [2. Point the channels at your box](#2-point-the-channels-at-your-box)
  - [3. Read the diagram, wire the logic](#3-read-the-diagram-wire-the-logic)
  - [4. Expose variables](#4-expose-variables)
  - [5. Test it before an animal sees it](#5-test-it-before-an-animal-sees-it)
  - [6. Validate and compile](#6-validate-and-compile)
  - [7. Upload and insert into a protocol](#7-upload-and-insert-into-a-protocol)
- [Files, undo, shortcuts](#files-undo-shortcuts)
- [When something is wrong](#when-something-is-wrong)
- [See also](#see-also)

## Why a state machine on the board

A behavioral trial is a set of rules: *wait three seconds, play a tone, and if the animal pokes within two seconds give it a pellet — but if it pokes before the tone, abort the trial.* Running those rules in MATLAB means every deadline inherits timer jitter; baking them into firmware means every new paradigm needs a firmware engineer. The Trial Designer puts the rules in a file: you draw the states, say what leaves each one, and the designer compiles that into a compact table the Teensy executes on its own clock. Changing the paradigm is an edit and an upload, not a recompile.

The pieces you work with:

- **Channels** — things wired to the board: a nose poke, a lick spout, a reward valve, a house light, a piezo.
- **States** — the phases of a trial: inter-trial interval, delay, stimulus, response window, outcomes.
- **Transitions** — what moves between states: an input edge, a threshold crossing, a timer running out, a counter reaching a value, a coin flip.
- **Actions** — what happens along the way: open a valve, pulse a sync line, record a response code, mark the response latency.
- **Variables** — numbers you change between trials without redrawing anything.

## Opening the designer

From a running session, open it with **Utilities → Teensy Trial Designer...**. From the command line:

```matlab
teensy.TrialDesigner
teensy.TrialDesigner(teensy.Templates.get("GoNoGoDetection"))
teensy.TrialDesigner(Interface = iface)   % hw.Teensy: enables Upload / Insert Into Protocol
teensy.TrialDesigner(runtimeObj)          % epsych.Runtime: live monitor mode
```

![The Channels tab](images/TeensyTrialDesigner.png)

*The **Channels** tab of the Go/No-Go template: everything wired to the board, with pin, debounce, thresholds, and idle level per channel. The inspector on the right edits the selected channel; **Live I/O** at the bottom right drives outputs directly when a board is bound (here it isn't — note "No board bound" in the top corner).*

In live monitor mode the designer follows a running session — highlighting the board's current state and locking editing while the session is in Preview or Record — which is exactly what you want when a paradigm is behaving oddly mid-experiment.

## The one rule that catches everybody

> ⚠️ **Transitions are tested in order, and the first match wins.** When a paradigm scores something oddly, check the transition order before anything else — the table numbers its rows precisely so you can, and `^`/`v` reorder them.

**Transitions are tested in order, and the first one that matches wins.** In a response window with "poke rises → Hit" and "state timer → Miss", the order decides what happens when the animal pokes on the last tick of the window. The transition table numbers its rows for this reason, and the `^` and `v` buttons reorder them. When a paradigm scores something oddly, check the order before anything else.

## The workflow

### 1. Start from a template

**File > New From Template...**. Templates are complete working paradigms, not skeletons — starting from one and editing is far more reliable than building from an empty canvas, and every duration is already exposed as a variable.

| Template | What it is |
|---|---|
| Blank | One state and the default channels |
| Go / No-Go detection | Signal and catch trials scored hit / miss / correct reject / false alarm, with aborts |
| Two-alternative forced choice | Center initiation, then a left or right choice |
| Fixed ratio | N responses deliver a reward, using a counter |
| Progressive ratio | Fixed ratio with the requirement raised between trials by the host |
| Nose-poke shaping | Autoshaping: any poke pays, plus free rewards for a naive animal |
| Appetitive detection (Caras Lab) | Platform-hold detection with pellet reward |
| Passive exposure | No contingency; a cue and a sync pulse on a fixed interval |

```matlab
disp(teensy.Templates.list())
p = teensy.Templates.get("TwoAlternativeForcedChoice");
```

### 2. Point the channels at your box

On the **Channels** tab, select a channel and use the inspector: rename it to what your rig calls it (**renames cascade** — every condition reading the channel is rewritten), pick the pin (the dropdown lists only usable pins and marks claimed ones), set **DebounceMs** (5–20 ms for a mechanical switch, ~1 ms for an optical beam break), and set **ActiveHigh**/**PullMode** to match your wiring. Analog channels get **ThresholdHigh**/**ThresholdLow** with hysteresis so a sensor sitting at threshold doesn't emit spurious events. With a board connected, the **Live I/O** panel drives outputs directly — the fastest way to confirm the valve is on the pin you think it is.

### 3. Read the diagram, wire the logic

![The States tab and diagram](images/TeensyTrialDesigner_States.png)

*The Go/No-Go template drawn out. `> ITI` is the start state; the five colored states are terminal, tinted the same green/red/yellow/blue/gray the trial history table uses. The `state timer AND @P_Catch ...` label on the branch out of `PreStim` is a probability transition reading a variable — that is how catch trials are randomized on the board.*

The **States** tab lists states (`>` marks the start state, `*` marks terminal outcome states); the center pane draws the machine, with terminal states filled in the outcome colors the session history GUI uses. Arrows are labelled with their conditions in plain English. **View > Auto Layout Diagram** (Ctrl+L) reflows it.

Building from scratch: channels first, then states (**Set as Start**, **Toggle End** for outcomes), then transitions (**+ Add** opens the condition builder), then actions (entry, exit, or on a transition). Give each terminal state its response bits via **Edit...** next to *Response* — a terminal state with no bits reports `Undefined`, which downstream analysis cannot use; validation warns about it.

The condition builder covers: state timer expiry, input edges, held levels (optionally for N ms), analog threshold crossings, counter comparisons, global timers, and probability draws — combinable with all-of/any-of nesting. **Edge versus level matters**: "poke rises" fires once; "poke is high" is true the whole time the animal is in the port, so a state whose only exit is a level condition exits immediately on re-entry. Probability transitions reading a variable (e.g. `@P_Catch`) are how you randomize on-device while leaving the host able to override it per trial.

> ⚠️ **Edge and level are not interchangeable.** "poke rises" fires once; "poke is high" is true for as long as the animal is in the port — so a state whose only exit is a level condition exits immediately on re-entry. Equally: give every terminal state its response bits, or it reports `Undefined` and downstream analysis cannot use the trial.

### 4. Expose variables

Any numeric field (durations, thresholds, probabilities) can follow a variable instead of a literal: pick the variable from the dropdown beside the field, and the program stores an `@Name` reference. On the **Variables** tab, checking **Per Trial** turns the variable into a trial-table column in the [[Protocol Designer|Designing-Protocols]], so a protocol can step it trial by trial. The **Where used** list jumps to every reference.

### 5. Test it before an animal sees it

The **Test Bench** tab is a virtual box: press **Start**, and each digital input becomes a button, each analog input a slider, each output a lamp. A timeline shows state occupancy over the input/output traces, and the **Outcome** panel decodes the response code when the trial ends.

![The Test Bench tab](images/TeensyTestBench.png)

*The virtual box before **Start**: `Poke` and `Lick` as press buttons, the analog `Piezo` as a slider, the three outputs as lamps. The **Monte Carlo** panel at the bottom left is where the simulated subjects live.*

Then run **Monte Carlo** with a simulated subject — `guessing` responds half the time regardless of stimulus, `impulsive` responds too early, `sluggish` responds late — for a few hundred trials. This finds paradigms that are *valid but behaviorally broken*: a response window that closes before the animal could physically respond, an unreachable outcome state, a contingency where every trial aborts. A good sanity check: a `guessing` subject on a detection task should produce d′ near zero; if it scores well above zero, the paradigm is leaking the answer.

> 🔑 **Monte Carlo finds the paradigms that are valid but behaviorally broken.** Compilation only proves the state machine is well-formed. A few hundred simulated trials is what catches a response window that closes too early, an unreachable outcome, or a contingency that aborts everything. The standing check: a `guessing` subject should score d′ near zero — well above zero means the paradigm is leaking the answer.

### 6. Validate and compile

**Program > Compile** (or the **Compile** button). The **Compile & Upload** tab shows the validation report tinted by severity — errors block compilation, warnings and notes do not — with **Go To Issue** jumping to the offending state, channel, or variable. Below it: the wire program that would be sent, and a capacity table showing usage of each fixed firmware array (amber past 80%, red at the limit).

### 7. Upload and insert into a protocol

**Upload to Board** sends the program over USB serial; every record is acknowledged individually, so a rejection names the exact record that failed. **Insert Into Protocol...** creates the program's parameters on a Teensy interface in an open Protocol Designer — including the trigger parameters the runtime requires, `RespCode`/`RespLatency`/`TrialType` for the analysis GUIs, and one parameter per variable, input, and counter. If the protocol has no Teensy interface yet, add one first with **Interface > Add Interface** in the Protocol Designer.

> 🔑 **A variable is what lets the host change the paradigm without a re-upload.** Any numeric field can hold an `@Name` reference instead of a literal, and a variable marked **Per Trial** becomes a trial-table column in the Protocol Designer — so durations and probabilities step trial by trial while the state table on the board stays put.

## Files, undo, shortcuts

Programs save as `.etsm` (a MAT-file holding one struct); **File > Save As...** can also write `.json` for diffing or hand-editing. Undo (Ctrl+Z) restores exact snapshots. Shortcuts: Ctrl+N/O/S new/open/save, Ctrl+Shift+S save-as, Ctrl+Y redo, Ctrl+I program info, Ctrl+L auto-layout.

## When something is wrong

- **"No terminal state is reachable"** — nothing reachable from the start state ends the trial; usually a missing transition or an unset start state.
- **"This state has no way out"** — no duration, no outgoing transition, not terminal.
- **Terminal state warns about response bits** — it will report `Undefined`; give it the bits you mean.
- **A capacity row is red** — the program exceeds the firmware's fixed arrays; simplify, or raise the limit in both `firmware/EPsychTeensy/Config.h` and `teensy.Compiler.LIMITS` (they must agree).
- **Test bench behaves unexpectedly** — check transition order first, then edge vs. level, then watch the state band on the timeline.

## See also

- [[Teensy-Program-Model]] — the `teensy.Program` / `Compiler` / `Simulator` classes for developers
- [[Designing-Protocols]] — building the protocol a Teensy program plugs into
- [[Data-and-Save-Functions]] — decoding the `RespCode` bitmask the board reports
- [Full user guide](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_TrialDesigner_UserGuide.md) and [wire protocol](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md)
