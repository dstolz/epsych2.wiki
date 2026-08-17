# Your First Experiment

A hands-on tutorial for someone who has never run an EPsych session: you will
build a complete Go/No-Go experiment, run it, and analyze the data it saved —
and **you will be the subject**. The behavior GUI shows a stimulus lamp and a
RESPOND button; on go trials the lamp flashes for a few tens of milliseconds,
on catch trials it stays dark. Press the button when you saw a flash, withhold
when you did not. Every trial is scored, journaled, and saved through the same
runtime machinery a real rig uses.

No hardware is needed at any point. The protocol runs on `hw.Software`, the
in-memory backend every new protocol starts with, so the whole tutorial works
on a laptop.

![The tutorial behavior GUI mid-session: the RESPOND button armed during a response window](images/FirstExperimentBehaviorGUI.png)

*The tutorial's behavior GUI during trial 8 of a session. The subject panel (left)
holds the stimulus lamp and the RESPOND button, armed here because a response
window is open; the operator panel (right) shows the editable timing controls,
live session performance — 5 hits in 5 go trials, d′ 3.29 — and the manual
scoring buttons.*

> 🔑 **This is a real session, not a demo loop.** The tutorial drives the same
> timer functions (`ep_TimerFcn_Start` / `RunTime` / `Stop`), trial selector,
> crash-safe journal, and data files as an animal experiment on a rig. The only
> thing missing is the hardware — and the tutorial shows exactly which role the
> hardware would take over.

## The tutorial in one command

If you want to see it before reading anything:

```matlab
addpath('examples/first_experiment')
run_first_experiment            % 40 trials; saves your data automatically
explore_first_data              % decode + plot the session you just ran
```

## The parts

Everything lives in
[examples/first_experiment/](https://github.com/dstolz/epsych2/tree/master/examples/first_experiment)
— four short MATLAB files, each the subject of one tutorial page:

| Step | Page | You will |
|---|---|---|
| 1 | [[The Protocol\|First-Experiment-Protocol]] | Build the experiment's design — conditions, timing, data fields — as an `.eprot` file |
| 2 | [[The Behavior GUI\|First-Experiment-Behavior-GUI]] | Meet the GUI you'll respond in, and see how it stands in for the rig hardware |
| 3 | [[Run the Session\|First-Experiment-Running]] | Run the experiment — the one-command way, then the real way through `epsych.RunExpt` |
| 4 | [[Your Data\|First-Experiment-Data]] | Find the saved files and decode your own hit rate, d′, and reaction times |

## What the experiment does

On each trial:

1. an **intertrial interval** (1–2.5 s, redrawn randomly every trial) passes
   with the lamp dark;
2. on a **go trial** the lamp flashes — for 250 ms on the easiest condition,
   down to 30 ms on the hardest; on a **catch trial** nothing happens;
3. 400 ms after trial onset the **response window** opens: the RESPOND button
   arms for 1.5 s;
4. the outcome follows the standard Go/No-Go contingency:

|  | Go trial (flash) | Catch trial (dark) |
|---|---|---|
| **Pressed** | Hit | False alarm |
| **Withheld** | Miss | Correct reject |

Short flashes are easy to miss if you are not watching — which is the point:
your session will produce a real psychometric function, hit rate rising with
flash duration, exactly the analysis a detection experiment runs on animal
data.

## Where this leads

[[Two-AFC Task|Two-AFC-Task]] is the direct follow-on: the same hands-on
format, but a two-alternative discrimination — two fields, a compulsory
choice, crossed conditions, and an analysis that measures your bias as well
as your threshold. After that, the
[worked detection-task example](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Detection_Task_Walkthrough.md)
adds a custom trial selector, live psychometrics, and a simulated observer in
place of a human. From there, [[Building a Behavior GUI|Building-a-Behavior-GUI]] and
[[Designing Protocols|Designing-Protocols]] cover building your own.

Next: [[The Protocol|First-Experiment-Protocol]]
