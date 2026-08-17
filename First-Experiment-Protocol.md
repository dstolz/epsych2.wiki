# First Experiment — The Protocol

Part 1 of [[Your First Experiment|Your-First-Experiment]].
Example file: [create_first_protocol.m](https://github.com/dstolz/epsych2/blob/master/examples/first_experiment/create_first_protocol.m).

A **protocol** (`.eprot` file) is the experiment's design: which hardware it
talks to, which parameters exist, which of them vary from trial to trial, and
what gets recorded. The tutorial builds its protocol in code so that every
design decision is a visible, commented line — but everything here could be
done interactively in `epsych.ProtocolDesigner` instead
([[Designing Protocols|Designing-Protocols]] covers that workflow).

Run it once:

```matlab
addpath('examples/first_experiment')
create_first_protocol        % writes FirstExperiment.eprot next to itself
```

## One interface, no hardware

```matlab
P = epsych.Protocol(Info = 'Tutorial: Go/No-Go flash detection with a human subject');
sw = P.SoftwareModule;
```

A new `epsych.Protocol` already owns a connected `hw.Software` interface — an
in-memory backend that stores parameter values MATLAB-side. For a
hardware-free experiment that is the only interface needed; a real experiment
would add a TDT or other backend and put the stimulus parameters there.

## Conditions: paired parameters

```matlab
sw.add_parameter('TrialType', [0 0 0 0 1], Type = 'Integer', ...
    UserData = struct('Pair', 'StimCondition'));
sw.add_parameter('FlashDur', [30 60 125 250 0], Unit = 'ms', ...
    UserData = struct('Pair', 'StimCondition'));
```

A parameter with **several values becomes a trial-varying dimension** when the
protocol compiles. Left alone, multi-valued parameters are fully crossed; the
shared `UserData.Pair` group makes these two advance **together** instead, so
the lists define five conditions — four go trials (flash durations 30–250 ms,
`TrialType 0`) and one silent catch (`FlashDur 0`, `TrialType 1`) — rather
than ten crossed combinations.

> 🔑 **Pairing is how "condition tables" are written.** Any time two or more
> parameters must change in lockstep — a stimulus level and its label, a
> frequency and its calibrated voltage — give them the same `UserData.Pair`
> group and list their values in matching order.

## Timing: a randomized ITI and two operator knobs

```matlab
p = sw.add_parameter('ITI', 1750, Unit = 'ms');
p.Min = 1000;  p.Max = 2500;  p.isRandom = true;

sw.add_parameter('RespWinDelay', 400, Unit = 'ms');
sw.add_parameter('RespWinDur', 1500, Unit = 'ms');
```

`isRandom` redraws the value uniformly in `[Min, Max]` on **every dispatch**,
so no two intertrial intervals are alike — without that, you could time your
button presses instead of watching the lamp. `RespWinDelay` and `RespWinDur`
are single-valued, so they do not add conditions; they are dispatched every
trial and editable live from the behavior GUI's Session Controls panel.

The response window opens at the same fixed delay on go and catch trials
alike. If it opened right after the flash ended, a window that opened early
would whisper "that was a catch trial."

## Read-backs: what lands in your data

```matlab
p = sw.add_parameter('RespCode', 0, Type = 'Integer');
p.Value = 0;
p.Access = 'Read';
```

`Access='Read'` marks a parameter as **rig-owned**: it is excluded from
compile and dispatch, and instead its value is collected into the session's
DATA record at every trial end. The tutorial defines three — `RespCode` (the
[epsych.BitMask](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_BitMask.md)-encoded
outcome), `RT_ms` (reaction time), and `InTrial`. `RespCode` is the
conventional name every analysis tool looks for.

Note the order: the `Value` is seeded **before** `Access` is set, because a
`Read` parameter refuses writes from the MATLAB side afterward — on a real rig
those values come from the device.

## The three triggers every protocol needs

```matlab
p = sw.add_parameter('x_NewTrial_1',      0, isTrigger = true); p.Value = 0;
p = sw.add_parameter('x_ResetTrig_1',     0, isTrigger = true); p.Value = 0;
p = sw.add_parameter('x_TrialComplete_1', 0, isTrigger = true); p.Value = 0;
```

The runtime refuses to start without `x_NewTrial_<BoxID>`,
`x_ResetTrig_<BoxID>`, and `x_TrialComplete_<BoxID>`. On TDT hardware these
are RPvds tags; on a software rig, plain trigger parameters.
`x_TrialComplete_1` is the important one for this tutorial: **it is the one
thing the runtime polls to know a trial ended**, and the behavior GUI raises it.
The `p.Value = 0` seeds matter — an unset value would make the very first
timer tick misread the trial as already complete.

## Validate, compile, save

```matlab
issues = P.validate();          % human-readable problems, if any
P.compile();                    % expands the design into the condition table
P.save(filename);               % writes FirstExperiment.eprot
```

`compile` builds the trial table — five rows, one per condition. Trial
selection is left at the default (`epsych.DefaultTrialSelector`: the
least-presented condition, ties broken at random), so roughly one trial in
five is a catch trial. The [[detection example|Quick-Start]]'s custom selector
shows what to do when that policy is not enough.

> 🔑 **Compile, then look.** After any protocol change, previewing the
> compiled trial list — in the ProtocolDesigner's **Preview...**, or
> RunExpt's **View Trials** — is how you check the design before a subject
> ever sees it.

Next: [[The Behavior GUI|First-Experiment-Behavior-GUI]]
