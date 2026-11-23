# <img src="images/icons/analysis.svg" width="26" height="26" alt=""> `psychophysics.TrialWindow` Class Reference

An immutable value object naming a contiguous span of the trial record — every trial, the last N, the first N, or an explicit range: [obj/+psychophysics/TrialWindow.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bpsychophysics/TrialWindow.m).

This page is the class card. For the analyses it configures, read [[psychophysics.SessionMetrics|psychophysics.SessionMetrics-Class-Reference]] and [[psychophysics.Detection|psychophysics.Detection-Class-Reference]]; for the workflow, [[Psychophysics-Framework]].

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class TrialWindow {
        +Mode
        +N
        +Range
        +resolve(nTrials)
        +describe()
        +label(nTrials)
        +toText()
        +toStruct()
        +allTrials()$
        +lastN(n)$
        +firstN(n)$
        +range(first, last)$
        +fromStruct(s)$
        +parse(value)$
        -parseText_(txt)$
        -validateCount_(arg)$
        -validateRange_(arg)$
    }

    class SessionMetrics {
        +TrialWindow
        +Results
    }
    class Detection {
        +TrialWindow
        +Results
    }
    class SessionPerformance {
        +TrialWindow
    }

    SessionMetrics "1" o-- "1" TrialWindow : the window results are computed over
    Detection "1" o-- "1" TrialWindow : the window results are computed over
    SessionPerformance ..> TrialWindow : parse, from a right-click menu or a preference
    SessionPerformance --> SessionMetrics : displays

    note for TrialWindow "A VALUE class with immutable properties: assigning one hands over a copy, so a window cannot be mutated behind an analysis that holds it."
```

`TrialWindow`, `SessionMetrics` and `Detection` are in the `psychophysics` package and `SessionPerformance` is in `gui.components`; the diagram drops the prefixes. `$` marks a static member.

## Properties

All three are `SetAccess = immutable` — set in the constructor and never again.

| Property | Type | Default | Role |
|---|---|---|---|
| `Mode` | `string`, one of `"All"`, `"Last"`, `"First"`, `"Range"` | `"All"` | The kind of window |
| `N` | `double` | `0` | Trial count used by `"Last"` and `"First"` |
| `Range` | `(1,2) double` | `[1 Inf]` | `[first last]` used by `"Range"`; `last` may be `Inf` |

The constructor validates by mode: `"Last"`/`"First"` demand a positive integer count (`psychophysics:TrialWindow:InvalidCount`), and `"Range"` demands exactly two elements with a positive integer first and an `Inf`-or-integer last no smaller than it (`InvalidRange`). `"All"` ignores its second argument entirely.

## Methods

| Method | Role |
|---|---|
| `resolve(nTrials)` | Ascending row of 1-based trial indices, clamped to the trials that exist. **Empty** when the window falls outside them |
| `describe()` | `"Last 20 trials"` — the window alone, independent of any trial count |
| `label(nTrials)` | `"Last 20 trials (28-47)"` — the description plus the span it resolves to, for a display header |
| `toText()` | The shorthand `parse` reads back as this same window: `"all"`, `"last 20"`, `"first 10"`, `"20-100"`, or `"20+"` for a range running to the end — for an edit field or a text setting that round-trips |
| `toStruct()` | `struct('Mode',char,'N',double,'Range',double)`, for `setpref` |

### Static constructors and parsing

| Method | Role |
|---|---|
| `allTrials()`, `lastN(n)`, `firstN(n)`, `range(first, last)` | Named constructors. `range`'s `last` defaults to `Inf` — "through the end of the session" |
| `fromStruct(s)` | Rebuild from `toStruct` output, e.g. a saved preference |
| `parse(value)` | The form callers actually use — see below |

`parse` accepts every shorthand a person would naturally write, and returns a `TrialWindow` unchanged:

```matlab
psychophysics.TrialWindow.parse("all")        % every trial
psychophysics.TrialWindow.parse(50)          % the last 50 trials
psychophysics.TrialWindow.parse([20 100])    % trials 20 through 100
psychophysics.TrialWindow.parse("last 20")
psychophysics.TrialWindow.parse("first 10")
psychophysics.TrialWindow.parse("20-100")    % also "20:100"
psychophysics.TrialWindow.parse("20+")       % also "20-end", "20:inf"
psychophysics.TrialWindow.parse([])          % all trials
```

The text grammar is `parseText_`: case-insensitive after `strtrim(lower(...))`, with `""`, `"all"` and `"all trials"` all meaning every trial. Anything it cannot read raises `psychophysics:TrialWindow:InvalidSpec` naming the text.

## Defaults that are decisions

- **A scalar means the LAST N, not the first.** `parse(50)` is `lastN(50)`. "How is the subject doing *now*" is the question a number answers in a running session; a first-N window has to be asked for by name.
- **The window is resolved against the trial count every time**, never cached. `"last 20"` keeps meaning the most recent 20 as the session grows, which is the reason `resolve` takes `nTrials` rather than the object holding a trial array.
- **A window that selects nothing returns empty rather than throwing.** Downstream, `SessionMetrics` turns that into `NaN` rates, not zeros — "no trials in this window" and "the subject got none right" must not read the same.
- **`label` says so out loud.** A window with no trials in it renders `"Last 20 trials (no trials in window)"` rather than an empty span, so a GUI header cannot silently show a stale number.
- **`fromStruct` never throws.** An unrecognized or stale struct yields the all-trials window and logs at level 2, because the alternative is a saved preference that blocks a GUI from opening.
- **Immutable rather than settable.** A window handed to an analysis is a copy of a value, so nothing can mutate it behind the analysis's back; changing the window means assigning a new one, which is what triggers `SessionMetrics`' recompute.
- **`Range`'s upper bound may be `Inf`**, which is what makes `"20+"` a window rather than a range that has to be re-stated as the session grows.

## Usage

```matlab
w = psychophysics.TrialWindow.lastN(20);
idx = w.resolve(47);          % 28:47
disp(w.label(47))             % Last 20 trials (28-47)
```

Driving an analysis — the setter parses, so the shorthand is the ordinary form:

```matlab
S = psychophysics.SessionMetrics(RUNTIME, TrialWindow="last 20");
S.TrialWindow = [20 100];
S.TrialWindow = psychophysics.TrialWindow.lastN(50);
```

Sweeping windows over a saved session:

```matlab
load('SUBJ_2026-08-12.mat','Data')
S = psychophysics.SessionMetrics(Data);
for w = [10 20 50]
    S.TrialWindow = psychophysics.TrialWindow.lastN(w);
    fprintf('last %3d: d'' = %.2f\n', w, S.Results.DPrime);
end
```

Persisting one, as a struct or as the text a person would type:

```matlab
setpref('mygui', 'Window', w.toStruct());
w = psychophysics.TrialWindow.fromStruct(getpref('mygui','Window'));

txt = w.toText();                          % "last 20"
isequal(psychophysics.TrialWindow.parse(txt), w)   % true
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[psychophysics.SessionMetrics Class Reference|psychophysics.SessionMetrics-Class-Reference]] · [[psychophysics.Detection Class Reference|psychophysics.Detection-Class-Reference]] — the analyses whose `TrialWindow` property this is
- [[gui.components.SessionPerformance Class Reference|gui.components.SessionPerformance-Class-Reference]] — the panel that exposes the window on a right-click menu
- [[psychophysics.Psych Class Reference|psychophysics.Psych-Class-Reference]] — `ExcludedTrials`, which is intersected with the window rather than replaced by it
- [[Psychophysics-Framework]] · [[Training-and-Online-Analysis]]
- Repo doc: [psychophysics_SessionMetrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_SessionMetrics.md)
