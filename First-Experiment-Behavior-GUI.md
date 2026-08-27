# First Experiment — The Behavior GUI

Part 2 of [[Your First Experiment|Your-First-Experiment]].
Example file: [FirstExperimentBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/first_experiment/FirstExperimentBehaviorGUI.m).

`FirstExperimentBehaviorGUI` is a subclass of `gui.BehaviorGUI`, the base class every
custom behavior GUI builds on ([[Building a Behavior GUI|Building-a-Behavior-GUI]]).
The base class provides the window, runtime event listeners, position memory,
and teardown; the subclass lays out its controls in one `build(fig)` method
and reacts to trials in a few event hooks. This one does two jobs at once:

- **it is the subject's box** — a stimulus lamp and a RESPOND button; and
- **it is the rig** — it runs each trial's timeline, scores the outcome, and
  tells the runtime the trial is over, which is what the hardware does in a
  real experiment.

![The tutorial behavior GUI showing HIT feedback](images/FirstExperimentBehaviorGUI_feedback.png)

*Just after a go trial: the RESPOND button has disarmed and the outcome —
HIT, in the toolbox-wide outcome color — shows beneath it. The feedback stays
up through the next trial's intertrial interval and clears at its stimulus
onset.*

## The subject panel

The left panel is everything the "animal" sees: the lamp (`uilamp`), dark
gray between stimuli and bright yellow during a flash; the RESPOND button,
which is **enabled only while the response window is open** — its arming is
the "respond now" cue, the same role a response LED or lever light plays in an
operant box; and a feedback line showing the outcome of the trial you just
finished.

The header deliberately never announces the upcoming trial type. Subject and
operator share one screen here, and a label reading "catch trial" would tell
the subject the answer — the same reason a real rig's operator display faces
away from the animal.

## The GUI as the rig

In a real experiment, the trial's timeline and scoring live in the hardware —
an RPvds circuit on a TDT rig, a compiled
[trial program](Teensy-Trial-Designer) on a Teensy. The runtime's contract
with that hardware is startlingly small: **`ep_TimerFcn_RunTime` polls one
parameter, `x_TrialComplete_<BoxID>`, on every timer tick.** Everything else
is the rig's business. So this GUI implements the rig's half on a 20 ms MATLAB
timer:

1. **`onNewTrial`** — the runtime just dispatched the next condition. Clear
   `x_TrialComplete_1`, read this trial's `TrialType` and `FlashDur` from the
   dispatched condition row, and start the timeline: ITI → flash → response
   window.
2. **Response window** — arm the button; a press during the window (or the
   window lapsing) scores the trial by the Go/No-Go contingency.
3. **Score** — pack the outcome bits with `epsych.BitMask.Bits2Mask`, write
   the `RespCode` and `RT_ms` read-back parameters, then raise
   `x_TrialComplete_1.Value = 1`.
4. The next runtime tick sees the flag: it collects every readable parameter
   into a DATA record, appends it to the crash-safe journal, broadcasts
   `NewData`, selects the next condition, and dispatches it — which fires
   `onNewTrial` here, and the cycle repeats.

> 🔑 **The parameter names are the contract, not where they are set.** Swap
> `hw.Software` for a real backend and steps 1–3 move into the device;
> `RespCode` and `x_TrialComplete_1` keep their names, and nothing else in
> the session — selector, journal, events, analysis — changes.

One wrinkle worth knowing: writing `RespCode` requires temporarily widening
its `Access` from `'Read'`, because read-back parameters refuse MATLAB-side
writes. That is the "simulation-only trick" — it exists only because the
software backend stores values in the parameter object; rig code never needs
it.

## The operator panel

The right column is built almost entirely from reusable
[[behavior GUI components|Behavior-GUI-Components]]:

- **Session Controls** — `addControl` rows for `RespWinDelay` and
  `RespWinDur`, committed together by an `addUpdateButton`. Edit them
  mid-session to make the task easier or harder.
- **Session Performance** — a `gui.components.SessionPerformance` panel
  (`gui.components.SessionPerformance` over a `psychophysics.Detection` created in
  `createPsych`): trial counts, hit and false-alarm rates, d′, updating on
  every `NewData`.
- **Manual Scoring** — four plain buttons (Hit / Miss / False Alarm /
  Correct Reject) that end the current trial with a forced outcome through
  the very same scoring path. They let an operator exercise the whole data
  pipeline without playing subject — and they are the tutorial's smallest
  demonstration that *any* code with the parameter handles can be the rig.

## What to steal for your own GUI

The subject panel's buttons are ordinary `uibutton`s with a
`ButtonPushedFcn`, registered with `obj.register(...)` so teardown is
automatic. That is the pattern for any control that does more than set one
parameter — the built-in `addButton` helper is for trigger/toggle parameters,
and on a software backend a trigger fires without changing any value, so a
"respond" button must write state itself. The rig timer is created in
`build` and stopped in the class's `delete`; the base class tears down
everything registered.

Next: [[Run the Session|First-Experiment-Running]]
