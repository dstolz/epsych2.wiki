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
        -flashQueue_(cmd, ...)$
    }

    class Metrics {
        +dprime2AFC(pc, opts)$
        +criterion(H, F, opts)$
        +percentCorrect(H, F)$
    }

    Helper ..> Metrics : the three SDT statics forward here

    note for Helper "Sealed handle class with only static methods — a namespace, not something to instantiate. ONE shared timer serves every pending colour flash. Unrelated to epsych.EventHub, which was called epsych.Helper until August 2026."
```

`Helper` is in the `gui` package, `Metrics` in `psychophysics`; the diagram drops the prefixes. `$` marks a static method.

## Methods

All static.

| Method | Role |
|---|---|
| `update_highlight(tableH, row, highlightColor)` | Recompute a table's alternating white/grey row colours and paint the given rows `highlightColor` (default `[0.2 0.6 1]`) |
| `timed_color_change(obj, newColor, duration=, postColor=)` | Flash a widget: set its `BackgroundColor` — else `Color`, else `FontColor`, the first it has — now, and put it back after `duration` seconds (default `1`). `postColor` defaults to whatever the property held before the flash. A deleted, empty or non-scalar handle is ignored |
| `dprime2AFC(HR)` | d′ for a two-alternative forced choice — `psychophysics.Metrics.dprime2AFC` with `Correction="clamp"`, `Bounds=[0.01 0.99]` |
| `criterion(HR, FR)` | Decision criterion — `psychophysics.Metrics.criterion` with the same clamp |
| `percent_correct(HR, FR)` | Proportion correct — `psychophysics.Metrics.percentCorrect` |

## Defaults that are decisions

- **One timer serves every pending flash.** `timed_color_change` queues the flash in a private static (`flashQueue_`), and a single `epsych_FlashTimer` polling at 0.1 s puts each colour back when its time is up; the timer is made with the first flash and deleted when the last one clears, so a session that is not flashing anything holds no timer for it. Each flash used to make, start and delete a timer of its own — about 9 ms a time, paid inside the trial dispatch for every control whose value changed — and a widget deleted before its timer fired left an *Invalid or deleted object* error behind. A widget that goes first is now simply dropped from the queue.
- **A repeated flash keeps the original colour.** A flash asked for again before the first has cleared restarts the clock but keeps the colour from *before* the first flash, rather than taking the flash colour for the widget's own. Restoring the saved value instead of a default is also why a component with a themed background flashes and returns to *its* colour.
- **The three SDT methods are forwarders to `psychophysics.Metrics`**, kept because they are public API that lab code outside this repository calls, with the hard-coded `[0.01 0.99]` clamp preserved for the same reason. New analysis code should call `psychophysics.Metrics` directly — that is where the correction policy for rates of 0 and 1 is named at the call site, which is the whole point of that class. (`psychophysics.Detection`'s own `d_prime`/`bias`/`a_prime` forwarders went with its re-base on `psychophysics.Psych`; these three are the ones that remain.)
- **The class is `Sealed`** and has no constructor worth calling: it is a namespace.

> 🔑 **This is not the class `epsych.EventHub` used to be.** That one was named `epsych.Helper` until August 2026, and the collision with this unrelated utility class is part of why it was renamed.

## Usage

```matlab
gui.Helper.update_highlight(tbl, [3 7], [1 0.9 0.6]);
gui.Helper.timed_color_change(btn, [0.2 0.75 0.2], duration=0.8);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [psychophysics_Metrics.md](https://github.com/dstolz/epsych2/blob/master/documentation/psychophysics/psychophysics_Metrics.md) — where the SDT formulas actually live
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] — the class that used to carry this name
- [[Behavior-GUI-Components]] · [[Psychophysics-Framework]]
