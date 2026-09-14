# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> Metrics Explorer

A session reports `d' = 4.65` or `c = −0.49`. Is that plausible? Which way is conservative? Would a different correction for a perfect hit rate have changed it? The Metrics Explorer answers these by drawing one signal-detection metric at **every** pair of hit and false-alarm rates, so a number from a session can be read against the whole surface it came from.

It is a reference window, not a session tool. It reads no hardware and holds no runtime, so it is safe to leave open beside a running experiment. This page is for experimenters reading their numbers; the class card is [[gui.MetricsExplorer Class Reference|gui.MetricsExplorer-Class-Reference]], and the full reference is [documentation/gui/gui_MetricsExplorer.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_MetricsExplorer.md).

## Table of contents

- [Opening it](#opening-it)
- [The window](#the-window)
- [The metrics](#the-metrics)
- [Reading the map](#reading-the-map)
- [The correction for rates of 0 and 1](#the-correction-for-rates-of-0-and-1)
- [The readout](#the-readout)
- [The explanation and its references](#the-explanation-and-its-references)
- [From the command line](#from-the-command-line)
- [See also](#see-also)

## Opening it

From the session window: **View → Psychophysics Metrics...** (`Ctrl+M`). It is available in every program state, including while a session runs.

From MATLAB:

```matlab
gui.MetricsExplorer
gui.MetricsExplorer(Metric="criterion", HitRate=0.635, FalseAlarmRate=0.738)
gui.MetricsExplorer(Correction="none")
```

Only one window is open at a time; opening it again replaces the first, which remembers where it was on screen.

## The window

![The Metrics Explorer showing the criterion map](images/MetricsExplorer.png)

*The criterion (c) map, probed at a hit rate of 0.635 and a false-alarm rate of 0.738. Blue is conservative, red liberal, and the heavy black anti-diagonal is c = 0. The readout under the map gives every metric at the crosshair — c = −0.491, d′ = −0.292 — and the panel on the right explains c, with its reference and a DOI link beneath.*

Left to right and top to bottom:

- **Metric** chooses what the map shows. **Colour range ±** sets how far from the neutral value the colour scale reaches, and **Contour labels** turns the thin labelled contours on or off.
- **Correction** chooses what the z-transform sees at rates of exactly 0 and 1, with **Bounds** and **N signal / N catch** for the corrections that need them. They grey out when the chosen metric or correction does not use them.
- The **map** itself, with a dashed crosshair at the probe point.
- The **readout** strip: the probe's two rates, then every metric at that point.
- The **status line**, which says what rates the z-transform actually saw.
- The **explanation panel** on the right, and the **Help** menu, which opens this page or the full reference document.

## The metrics

| Shown as | Metric | Neutral value | Takes a correction? |
|---|---|---|---|
| `d'` | Sensitivity | 0 — chance | yes |
| `c` | Decision criterion | 0 — unbiased | yes |
| `c'` | Relative criterion, `c/d'` | 0 — unbiased | yes |
| `ln B` | Likelihood-ratio bias, `ln β` | 0 — unbiased | yes |
| `A'` | Nonparametric sensitivity | 0.5 — chance | no |
| `B''` | Nonparametric bias | 0 — unbiased | no |
| `pc` | Balanced proportion correct | 0.5 — chance | no |

These are the same numbers a session reports. The window computes nothing itself: every value on the map and in the readout comes from [`psychophysics.Metrics`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/Metrics.m), the code `psychophysics.SessionMetrics` and the live performance panels also call. A number read off this window therefore cannot disagree with the one in your data file. `β` itself is not offered, because it spans orders of magnitude; `exp` of the `ln B` readout is `β`.

## Reading the map

- **Colour.** Blue below the neutral value, white at it, red above. The scale is always symmetric about the neutral value, so white means chance or no bias in every metric, and each pole keeps one meaning. Only the half-width can be changed, so the scale can never be centred on a value that means nothing.
- **The heavy black line** is the neutral level. For `d'` it is the `H = F` diagonal; for `c` the `H = 1 − F` anti-diagonal. `ln B` has both, because `ln β = c · d'`: it is zero where the subject is unbiased *and* where the subject is at chance. That is why a strongly biased subject at chance and an unbiased expert can report the same `ln β`.
- **Thin contours** mark round levels across the colour range.
- **`<=` or `>=` on an end tick** means the colour scale is clipped: part of the surface runs past the range. A saturated colour that did not say so would read as a measured value.
- **Blank patches** are undefined values. On the `c'` map the band along the diagonal is `d' = 0`, where there is no sensitivity to express a criterion relative to.

## The correction for rates of 0 and 1

The edges of the map are the interesting part, and they are exactly where the z-transform breaks: `z(0)` is `−∞` and `z(1)` is `+∞`. Which finite number appears there is a choice the analysis makes, so the window puts it on screen rather than hiding it in a default.

| Correction | What happens at the edges |
|---|---|
| `none` | ±∞: the edges saturate |
| `clamp` (default) | Rates are pulled into `[0.01 0.99]` (editable) |
| `halfcell` | 0 becomes `1/(2N)` and 1 becomes `1 − 1/(2N)` |
| `loglinear` | **Every** rate becomes `(nYes + 0.5)/(N + 1)`, not only the extreme ones |

Two things are worth seeing for yourself with the dropdown. Under the default clamp, no session can report a `d'` above `2·z(0.99) = 4.653`, however good the subject; the whole top-left corner of the map is that one number. And under `loglinear` the surface moves everywhere, which is why the correction belongs in a methods section.

`A'`, `B''`, and the balanced proportion correct are defined at 0 and 1 and take no correction; correcting them would only bias them toward chance. Choosing one of them greys the correction controls out, and the status line says why.

## The readout

Click anywhere on the map, type into the **false alarm** and **hit rate** fields, or nudge the probe with the arrow keys (0.01 per press, 0.001 with Shift). The strip shows every metric at that point, with the selected one in bold. `n/a` means the value is undefined; `Inf` and `-Inf` are printed as themselves rather than rounded into a number that was never computed.

To compare a session's result, type its hit and false-alarm rates into the two fields. If the numbers differ from your data file, check the correction first. The status line names the rates the z-transform used.

Right-click the map for **Assign Surface to Command Window**, which puts the surface, the rate vectors, and every value at the probe in the base workspace as `METRICS`.

## The explanation and its references

The panel on the right explains the selected metric: its formula, what the number means, how to read its map, how it treats rates of 0 and 1, and what to watch for when you use it. Under the explanation are the works it cites. Each work that has a DOI is followed by a link, such as `doi:10.1037/h0031246`, which opens the publisher's record through `https://doi.org/` in your browser. Green & Swets (1966) predates DOIs, so it is listed without a link.

| Work | Cited for | DOI |
|---|---|---|
| Green DM, Swets JA (1966) *Signal Detection Theory and Psychophysics*. New York: Wiley. | `d'` | none |
| Macmillan NA, Creelman CD (2005) *Detection Theory: A User's Guide*, 2nd ed. Mahwah, NJ: Erlbaum. | `d'`, `c`, `c'`, `ln β`, `pc` | [10.4324/9781410611147](https://doi.org/10.4324/9781410611147) |
| Grier JB (1971) Nonparametric indexes for sensitivity and bias: computing formulas. *Psychol Bull* 75(6):424–429. | `A'`, `B''` | [10.1037/h0031246](https://doi.org/10.1037/h0031246) |

The **Full guide on the EPsych wiki** link at the foot of the panel, and **Help → Metrics Explorer Guide (Wiki)**, open this page. **Help → Reference Documentation** opens the repository's copy of the full reference, which works on a rig with no network.

## From the command line

Anything the window shows can be reproduced at the prompt with the same call the window makes:

```matlab
gui.MetricsExplorer.evaluate("dprime", 0.8, 0.2, Correction="clamp")   % one value
gui.MetricsExplorer.evaluate("criterion", H, F)                         % rates broadcast

E = gui.MetricsExplorer(Metric="aprime");
E.setPoint(0.9, 0.35);            % hit rate, false-alarm rate
S = E.values();                   % every metric here, under fromCounts field names
```

`values()` uses the field names `psychophysics.Metrics.fromCounts` uses (`DPrime`, `Criterion`, `APrime`, ...), so a value from this window and the same value from a session have the same name. The programming interface is on the [[class card|gui.MetricsExplorer-Class-Reference]].

## See also

- [[Training and Online Analysis|Training-and-Online-Analysis]]: the live displays that report these metrics during a session
- [[Psychophysics Framework|Psychophysics-Framework]]: `psychophysics.Metrics` and the analysis classes behind them
- [[gui.MetricsExplorer Class Reference|gui.MetricsExplorer-Class-Reference]] · [[psychophysics.Metrics Class Reference|psychophysics.Metrics-Class-Reference]]
- [[Utilities]]: every other standalone tool, and which ones are safe mid-session
- Full reference: [documentation/gui/gui_MetricsExplorer.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_MetricsExplorer.md)
