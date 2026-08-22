# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.Helper` Class Reference

Small static GUI utilities — highlighting, timed colour changes, and three signal-detection forwarders: [obj/+gui/@Helper/Helper.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40Helper/Helper.m).

This page is the class card. It is a utility namespace rather than a widget.

## Class diagram

```mermaid
classDiagram
    direction LR

    class Helper {
        <<sealed>>
        +update_highlight(tableH, row, highlightColor)$
        +timed_color_change(obj, newColor, options)$
        +dprime2AFC(HR)$
        +criterion(HR, FR)$
        +percent_correct(HR, FR)$
    }

    class Metrics {
        +dprime(...)$
        +criterion(...)$
        +proportionCorrect(...)$
    }

    Helper ..> Metrics : the three SDT statics forward here

    note for Helper "Sealed handle class with only static methods — a namespace, not something to instantiate. Unrelated to epsych.EventHub, which was called epsych.Helper until August 2026."
```

`Helper` is in the `gui` package, `Metrics` in `psychophysics`.

## Methods

All static.

| Method | Role |
|---|---|
| `update_highlight(tableH, row, highlightColor)` | Recompute a table's alternating row colours and highlight the given rows |
| `timed_color_change(obj, newColor, Duration=)` | Temporarily set a colour-like property, then reset it — the confirmation flash several components use |
| `dprime2AFC(HR)` | d′ for a two-alternative forced choice |
| `criterion(HR, FR)` | Decision criterion |
| `percent_correct(HR, FR)` | Proportion correct |

## Defaults that are decisions

- **The three SDT methods are forwarders to `psychophysics.Metrics`**, kept because they are public API and an inherited mixin. New analysis code should call `psychophysics.Metrics` directly — that is where the correction policy for rates of 0 and 1 is named at the call site, which is the whole point of that class.
- **`timed_color_change` resets by restoring the previous value**, not by assuming a default, so a component with a themed background flashes and returns to *its* colour.
- **The class is `Sealed`** and has no constructor worth calling: it is a namespace.

> 🔑 **This is not the class `epsych.EventHub` used to be.** That one was named `epsych.Helper` until August 2026, and the collision with this unrelated utility class is part of why it was renamed.

## Usage

```matlab
gui.Helper.update_highlight(tbl, [3 7], [1 0.9 0.6]);
gui.Helper.timed_color_change(btn, [0.2 0.75 0.2], Duration=0.8);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [psychophysics_Metrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Metrics.md) — where the SDT formulas actually live
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] — the class that used to carry this name
- [[Behavior-GUI-Components]] · [[Psychophysics-Framework]]
