# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `gui.MetricsExplorer` Class Reference

Maps one signal-detection metric over the whole hit-rate/false-alarm plane: [obj/+gui/@MetricsExplorer/MetricsExplorer.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40MetricsExplorer/MetricsExplorer.m).

This page is the class card. For using the window, read [[Metrics-Explorer]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class MetricsExplorer {
        +Metric
        +HitRate
        +FalseAlarmRate
        +Correction
        +Bounds
        +NSignal
        +NNoise
        +H
        +FIGURE_TAG
        +WIKI_URL
        +setMetric(key)
        +setPoint(hitRate, falseAlarmRate)
        +values()
        +surface()
        +assignToBase()
        +catalog()$
        +metric(key)$
        +citations(keys)$
        +doiUrl(doi)$
        +evaluate(key, H, F)$
        +formatValue(v)$
        +divergingMap(n)$
        +openGuide()$
    }

    class Metrics {
        <<static>>
        +dprime()
        +criterion()
        +criterionRelative()
        +lnBeta()
        +aprime()
        +bprimeprime()
        +percentCorrect()
        +correctRates()
    }

    class RunExpt {
        +OpenMetricsExplorer()
    }

    RunExpt ..> MetricsExplorer : View menu, Ctrl+M
    MetricsExplorer --> Metrics : every value, via catalog Fcn

    note for MetricsExplorer "Handle class, one window at a time. No runtime, no hardware, no listeners: nothing to poll, so it is safe beside a running session."
```

`MetricsExplorer` is in the `gui` package, `Metrics` in `psychophysics`, and `RunExpt` in `epsych`; the diagram drops the prefixes.

## Properties

All read-only; the setters below change them.

| Property | Role |
|---|---|
| `Metric` | Catalog key of the displayed metric — `"dprime"` by default |
| `HitRate`, `FalseAlarmRate` | The probe point, default `0.8` and `0.2` |
| `Correction` | `"none"`, `"clamp"` (default), `"halfcell"`, or `"loglinear"` — see `psychophysics.Metrics.correctRates` |
| `Bounds` | `[lo hi]` for `"clamp"`, default `[0.01 0.99]` |
| `NSignal`, `NNoise` | Trial counts the N-dependent corrections use, default 100 each |
| `H` | Graphics handles, including `references` (the citation grid), `guideLink`, and `menuGuide` |
| `FIGURE_TAG` (Constant) | `'EPsychMetricsExplorer'` — how a second window finds the first |
| `WIKI_URL` (Constant) | The [[Metrics-Explorer]] page, which the Help menu and the panel link open |

The constructor takes each of `Metric`, `HitRate`, `FalseAlarmRate`, `Correction`, `Bounds`, `NSignal`, and `NNoise` as a name-value option, plus `Visible` (default `true`).

## Methods

| Method | Role |
|---|---|
| `setMetric(key)` | Show a different metric. The colour range resets to that metric's own default |
| `setPoint(H, F)` | Move the probe. Rates outside `[0 1]` are clamped, not refused; `NaN` leaves the probe where it was |
| `values()` | Every metric at the probe, under `psychophysics.Metrics.fromCounts` field names, plus the corrected rates the z-transform saw |
| `surface()` | The displayed surface and its rate vectors; rows are hit rate, columns false-alarm rate |
| `assignToBase()` | `values()` and `surface()` into the base workspace as `METRICS` — the map's right-click **Assign Surface to Command Window** |
| `delete()` | Save the window position and close the figure |

### Static

| Method | Role |
|---|---|
| `catalog()` | The metrics on offer, in display order — each names a `psychophysics.Metrics` method in `Fcn` rather than carrying a formula |
| `metric(key)` | One catalog entry by key, case-insensitively; an unknown key throws `gui:MetricsExplorer:UnknownMetric` |
| `citations(keys)` | The works the explanations cite — `Key`, `Short`, `Full`, `DOI` — all of them with no argument; an unknown key throws `gui:MetricsExplorer:UnknownCitation` |
| `doiUrl(doi)` | `https://doi.org/<doi>` |
| `evaluate(key, H, F, ...)` | One metric over any rates, exactly as the window computes it; rates broadcast |
| `formatValue(v)` | A value as readout text — `n/a` for `NaN`, `Inf` as itself |
| `divergingMap(n)` | The blue-white-red map (ColorBrewer RdBu, reversed) |
| `openGuide()` | The wiki page, in the system browser |

## The catalog entry

Each element of `catalog()` has `Key`, `Field` (the `fromCounts` name), `Label`, `Symbol`, `Fcn`, `UsesCorrection`, `Neutral`, `NeutralMeaning`, `Range`, `LowWord`, `HighWord`, `Formula`, `Summary`, `Reading`, `Caution`, `Reference`, and `Citations`. The explanation panel is assembled from these fields. `Reference` is the short in-text form (`"Grier (1971)"`); `Citations` is the matching `citations()` entries, whose DOIs become the panel's links.

## Defaults that are decisions

- **It computes nothing of its own.** Every surface and readout value is a `psychophysics.Metrics` call, so the window shows the arithmetic a session runs, not a second implementation that could drift from it. Adding a metric means adding a catalog entry that names a `Metrics` method.
- **The correction is a control, not a hidden default**, because the plane's edges are where `z(0)` and `z(1)` are infinite. `A'`, `B''`, and the balanced proportion correct are defined there (`UsesCorrection = false`), so they get the observed rates, as `Metrics.fromCounts` does. Choosing one greys the controls rather than leaving a setting on screen that has no effect.
- **Colour limits are symmetric about the neutral value**, and only the half-width is adjustable, so white always means chance or no bias. A clipped scale marks its end ticks `<=`/`>=`.
- **Infinities stay infinite** in the surface. They saturate the colour scale, which is what they mean, and are dropped only from the contour input.
- **Citations are keys into one table**, so a DOI is written once however many metrics cite the work, and a mistyped key fails when the catalog is built rather than appearing as a missing link. A work with no DOI is shown without a link rather than given an invented one.
- **The grid is 201 × 201**, odd so that 0.5 and every tenth land exactly on a grid point.
- **One window at a time.** Constructing a second finds the first by `FIGURE_TAG`, saves its position, and closes it before building the new one, so `gui.MetricsExplorer(Metric=...)` from the command line always shows what was asked for rather than raising a window on some other metric.

## Usage

```matlab
gui.MetricsExplorer(Metric="criterion", HitRate=0.635, FalseAlarmRate=0.738)

E = gui.MetricsExplorer(Metric="aprime", Visible=false);
E.setPoint(0.9, 0.35);
S = E.values();                          % S.APrime, S.DPrime, ...
[Z, hitRates, faRates] = E.surface();

gui.MetricsExplorer.evaluate("dprime", 0.8, 0.2, Correction="none")
gui.MetricsExplorer.citations("Grier1971").DOI     % '10.1037/h0031246'
```

Standing proof: [tmp/smoke_test_metrics_explorer.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_metrics_explorer.m), which cross-checks every surface against `psychophysics.Metrics` and every readout against `Metrics.fromCounts`.

## See also

- [[Class-Reference]]: every other class in the toolbox, indexed by topic
- [[Metrics-Explorer]]: the guide to the window
- [[psychophysics.Metrics Class Reference|psychophysics.Metrics-Class-Reference]]: the arithmetic
- [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]]: the same metrics over a real session
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]]: what opens it
- Repo doc: [gui_MetricsExplorer.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_MetricsExplorer.md)
