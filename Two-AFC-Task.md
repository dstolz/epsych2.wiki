# Two-AFC Task

The companion tutorial to [[Your First Experiment|Your-First-Experiment]],
covering the other major family of psychophysical task. Two rectangles flash
together, one brighter than the other; you report which side was brighter by
clicking **LEFT** / **RIGHT** or pressing an arrow key. A choice is
compulsory — there is no "withhold" response — which is what *forced choice*
means, and it changes what the data can tell you.

Do the [[first tutorial|Your-First-Experiment]] first if you have not: this
page assumes you know how a protocol, a behavior GUI, and a session fit together,
and concentrates on what a two-alternative task does differently.

![The 2AFC behavior GUI during a stimulus presentation](images/TwoAFCBehaviorGUI.png)

*Mid-stimulus on an early trial: both fields are lit and one is brighter — here
the right one, so RIGHT is the correct answer. The operator panel shows trials,
percent correct, the side split, and the two ways of not answering, with the
live choice curve underneath. The flash
duration is set to 2500 ms in this shot so the stimulus is visible in a still
image — the default is 150 ms, brief enough that you have to be watching.*

> 🔑 **Guessing scores 50%, not 0%.** In a Go/No-Go task a subject who does
> nothing scores no hits. In a 2AFC a subject who answers at random is right
> half the time, so accuracy alone cannot tell you whether they learned
> anything near chance — which is why this tutorial's analysis reports the
> **choice curve** and **bias** alongside percent correct.

## Run it

```matlab
addpath('C:\path\to\epsych2'); epsych_startup

run_2afc_experiment            % 64 trials, saves automatically
explore_2afc_data              % choice curve, accuracy, PSE, d'
```

The session runs on the real timer loop, exactly as the first tutorial's does.
To run it through the session GUI instead, follow
[[Run the Session|First-Experiment-Running]] and set the project's **Behavior GUI**
to `TwoAFCBehaviorGUI` and its **Default Protocol** to `TwoAFC.eprot`.

Answer with the buttons or the **left/right arrow keys** — the keys let you
keep your eyes on the stimulus instead of hunting for a button, which matters
when the flash lasts 150 ms. If you do not answer within the response window
the trial **aborts**: it is recorded, but excluded from accuracy, because a
trial the subject never answered is not evidence about their perception.

![The 2AFC behavior GUI showing CORRECT feedback](images/TwoAFCBehaviorGUI_feedback.png)

*Just after a correct answer on the first trial. Both response buttons have
disarmed, the fields are dark again, and the choice plot has taken its first
point — one per alternative, at that trial's signed contrast, either side of
the dashed chance line. It is the psychometric function being built one trial
at a time.*

## What is different from the first tutorial

| | First experiment (Go/No-Go) | This tutorial (2AFC) |
|---|---|---|
| Response | One button: press or withhold | Two buttons (or arrow keys); answering is compulsory |
| Conditions | **Paired** parameters — 5 conditions | **Crossed** parameters: side × difficulty — 8 conditions |
| No response | Scored as Miss / Correct Reject | **Undefined** — no outcome bit at all, excluded from accuracy |
| Chance | 0% | 50% |
| Measures | Hit rate, d′ | Accuracy, choice curve, **PSE** (bias), JND |

### Crossed conditions

The first tutorial paired its parameters with a `UserData.Pair` group so they
advanced together. Here `TrialType` (which side is correct) and `Contrast`
(difficulty) are deliberately left **unpaired**, so the compiler crosses them
into every combination: 2 sides × 4 contrasts = 8 conditions.

That cross *is* the experimental design. It counterbalances side against
difficulty, so a subject who favours one hand cannot inflate their score at
any one contrast. Pair or cross is the main decision in any protocol —
[[Designing Protocols|Designing-Protocols]] covers both.

### Scoring two alternatives

A 2AFC has no "signal absent" trial and no yes-response, so **the side is
carried by the choice bit** — `Choice_0` for left, `Choice_1` for right — and
the outcome bit says only whether that choice was right:

| Correct side | You chose | Recorded as |
|---|---|---|
| left | left | `Choice_0` + Hit + Reward |
| left | right | `Choice_1` + Miss + Punish |
| right | right | `Choice_1` + Hit + Reward |
| right | left | `Choice_0` + Miss + Punish |
| either | nothing (window lapsed) | **Undefined** — no outcome bit, no choice bit |
| either | answered before the window opened | Abort |

Every trial also carries a **trial-type bit** — `TrialType_0` or
`TrialType_1` here, naming which side carried the target. `TrialType_*` is the
trial's *category*: in another paradigm it might be stimulus, catch, or remind.

Three things follow from this table:

- **Correct is `Hit`, and only `Hit`.** The side lives in the choice bit, so
  percent correct reads the same for a 2AFC and a 4AFC.
- **`Miss` means you chose wrong**, not that you failed to answer. A trial you
  never answered has *no* outcome bit — that absence is the encoding, and it is
  exactly what separates "never chose" from "chose the wrong side".
- **`Correct Reject` and `False Alarm` never appear.** They name what a subject
  does when there is nothing to respond to. A forced choice has no such trial,
  so those two names belong to detection tasks only.

`Reward` and `Punish` are this tutorial's contingency, not part of the scoring
— a paradigm that delivers neither simply leaves them out.

> 🔑 **A forced choice is not scored by `psychophysics.SessionMetrics`.** Hit
> rate over stimulus trials, false-alarm rate over catch trials, and the d′ and
> criterion built on that pair all assume a stimulus/catch split this task does
> not have. [`psychophysics.NAFC`](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_NAFC.md)
> is the analysis here: proportion correct against the 50% chance level, the
> choice functions, the confusion matrix, and the per-alternative choice bias.
> It works out correctness by comparing what you chose with what was correct —
> never by reading the Hit/Miss bits — which is why it also scores a rig that
> could only record *which* alternative was chosen.

## Watching it live

The operator panel's third box is a `gui.components.ParameterScatter` — every answered
and aborted trial as its own point, `SignedContrast` against `ChoiceSide`,
colored by the decoded outcome. It is the per-trial complement to the
**Choices by Signed Contrast** plot below it: the plot answers "what fraction
chose each side at this contrast so far", the scatter shows every trial that
went into that fraction, as it happens.

![The Signed Contrast by Chosen Side scatter and the choice plot after 72 trials](images/TwoAFCBehaviorGUI_scatter.png)

*72 trials in. **Above:** two columns of points at `ChoiceSide` 0 and 1,
colored by decoded outcome — Hit for a correct choice, Miss for a wrong one. A
subject with no side bias shows negative `SignedContrast` clustering at 0 and
positive at 1 — column and sign lining up is the "getting it right" pattern
to watch for mid-session. **Below:** the two choice functions crossing near
zero, P(chose left) falling as P(chose right) rises, with the dashed 1/N
chance line between them. The X, Y, and Color dropdowns can be re-aimed at
any other recorded field, live, the same as every other
`gui.components.ParameterScatter` in the toolbox.*

That lower panel is a [`psychophysics.NAFC`](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_NAFC.md)
drawing itself. `TwoAFCBehaviorGUI.createPsych` builds one over
`SignedContrast` — `ChoiceField="ChoiceSide"`, labels `Left`/`Right` — so it
is the GUI's psych object, scoring every trial before `onNewData` runs and
redrawing the plot on its own. Right-click it to switch the picture to
**proportion correct** or the **confusion matrix**, or to open it in a window
of its own; the header tally the GUI keeps is read straight from
`Psych.Results`.

> 🔑 **The score does not come from the Hit/Miss bits.** `NAFC` compares the
> chosen alternative with the correct one, so a rig that mis-set an outcome bit
> cannot distort the choice curves — and a rig that could only record *which*
> alternative was chosen is still fully scorable. `teensy.Templates.twoAFC` is
> exactly that case: its condition language has no variable comparison, so the
> board writes `Choice_0` / `Choice_1` and deliberately claims no `Hit`.

`SignedContrast` is a genuine `Access='Read'` protocol parameter (not just
something `explore_2afc_data` computes after the fact): `TwoAFCBehaviorGUI`
writes `Contrast * (2*TrialType - 1)` into it alongside `ChoiceSide` and
`RT_ms` at the end of every trial, which is what makes it selectable in a
scatter plot in the first place — `gui.components.ParameterScatter` only offers fields
that are actually recorded into `DATA`.

## Reading your data

`explore_2afc_data` runs two analyses of the same file and they agree — one
computed by hand from the decoded bits, one straight from
`psychophysics.NAFC`:

- **Accuracy per contrast** — should climb from near 50% at the hardest
  contrast toward 100% at the easiest.
- **The choice curve** — P(chose right) against *signed* contrast (negative =
  left brighter). This is the classic 2AFC psychometric function, and the
  tutorial fits it with a cumulative Gaussian.
- **PSE**, the point of subjective equality — where the curve crosses 50%,
  i.e. the stimulus you find genuinely ambiguous. A PSE away from zero is a
  **side bias**: you needed extra evidence on one side before choosing it.
- **JND**, the just-noticeable difference — the fitted width, the contrast
  step that takes you to about 84% correct. This is your threshold.
- **Choice bias** from the toolbox — P(chose left) and P(chose right) re the
  50% chance level, the same side bias measured a different way. (d′ and the
  criterion are *not* reported: they need a stimulus/catch split a forced
  choice does not have.)

Most people discover a small but real side bias, and a JND that improves over
the first few dozen trials as they work out what to look for.

The choice curve is also available from the toolbox with no hand-fitting —
the same class the GUI plots live, pointed at a saved file:

```matlab
S = load(datafile);
A = psychophysics.NAFC(S.Data, 'SignedContrast', NumAlternatives=2, ...
    ChoiceField="ChoiceSide", ChoiceLabels=["Left","Right"]);
A.Results.ChoiceRate       % 2 x V: P(chose left) and P(chose right) per contrast
A.Results.PercentCorrect
A.Plot();                  % the same plot the session showed
A.PlotType = "confusion";  % which side gets confused with which
```

## Files

Everything is in
[examples/two_afc/](https://github.com/dstolz/epsych2/tree/master/examples/two_afc):

| File | Purpose |
|---|---|
| `create_2afc_protocol.m` | Builds `TwoAFC.eprot` — crossed conditions, randomized ITI, read-back parameters (including `SignedContrast`), core triggers |
| `TwoAFCBehaviorGUI.m` | The behavior GUI: stimulus fields, LEFT/RIGHT plus arrow keys, a live `gui.components.ParameterScatter` over a `psychophysics.NAFC` choice plot, and the rig role (timeline, scoring, `x_TrialComplete_1`) |
| `run_2afc_experiment.m` | One-command session on the real timer loop |
| `explore_2afc_data.m` | Decoding, the choice-curve fit, and the toolbox cross-check |

Two details in the code are worth knowing before you write your own paradigm:

- **A parameter cannot hold `NaN`.** Both tutorials mark "no response" with
  `-1`. Numeric writes are clamped with `max(value, Min)`, and MATLAB's `max`
  ignores `NaN`, so a `NaN` silently lands as `Min` (`-Inf` by default).
  Nothing errors — the value is just quietly wrong.
- **A stimulus field is a `uipanel`, not a `uilamp`.** A lamp is drawn as a
  shaded sphere, and the gradient swamps the luminance difference the task is
  built on. A panel's `BackgroundColor` renders as the flat, uniform field a
  brightness judgement needs.

## Where to go next

- [[Trial Selectors|Trial-Selectors]] — this tutorial uses the default
  balanced selector; staircases and adaptive procedures live here
- [[Training and Online Analysis|Training-and-Online-Analysis]] — staircases,
  performance plots, and the psychophysics classes in depth
- [[Building a Behavior GUI|Building-a-Behavior-GUI]] — write your own
- [Two_AFC_Walkthrough.md](https://github.com/dstolz/epsych2/blob/master/documentation/examples/Two_AFC_Walkthrough.md)
  — the reference version of this page, including the encoding rationale
