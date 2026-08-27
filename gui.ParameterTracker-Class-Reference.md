# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.ParameterTracker` Class Reference

Plots one or more `hw.Parameter` values against time, live: [obj/+gui/@ParameterTracker/ParameterTracker.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ParameterTracker/ParameterTracker.m).

This page is the class card. For using it during a session, read [[Running-a-Session]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class ParameterTracker {
        +Parameters
        +Time
        +Values
        +Rate
        +IsRunning
        +H
        +addParameters(p)
        +removeParameters(p)
        +start()
        +stop()
        +clearData()
        +data()
    }

    class ParameterDebugger {
        +Track Selected, Ctrl+T
    }

    class Parameter {
        +Value
    }

    ParameterDebugger ..> ParameterTracker : opens one
    ParameterTracker --> Parameter : polls at Rate

    note for ParameterTracker "Handle class with its own timer. This window POLLS — the one thing gui.ParameterDebugger promises never to do — which is why it is a separate window the operator opened on purpose."
```

`ParameterTracker` and `ParameterDebugger` are in the `gui` package, `Parameter` in `hw`.

## Properties

| Property | Role |
|---|---|
| `Parameters` | The `hw.Parameter` objects being tracked, in plot order |
| `Time` | Sample times, seconds since tracking started |
| `Values` | `numel(Parameters)`-by-`numel(Time)` matrix of readings |
| `Rate` | Reads per second — 0.1–20 Hz, default 5 |
| `IsRunning` | True while the poll timer is running |
| `H` | Graphics handles |

## Methods

| Method | Role |
|---|---|
| `addParameters(p)` / `removeParameters(p)` | Track more, or stop tracking some |
| `start()` / `stop()` | Run or pause the poll timer |
| `clearData()` | Throw away the samples and restart the clock |
| `data()` | Everything recorded so far, as a struct |

## What can be tracked

**Only scalar numeric and boolean parameters.** A buffer has no single value to plot, a string has no position on an axis, and a write-only parameter cannot be read at all — those are **refused at the point of adding** rather than drawn as gaps.

## Defaults that are decisions

- **Polling is visible and adjustable, not implicit.** Reading a parameter at 5 Hz puts traffic on the same bus the experiment is using — so the rate is operator-set, there is a Pause button, and the plot is paused rather than silently running whenever nothing is tracked.
- **Samples are stamped with the clock, not the sample index.** A period the timer misses therefore *widens a gap* instead of drifting the time axis.
- **A failed or non-scalar read is `NaN`** — the line breaks, which is an honest picture of a backend that stopped answering — and is logged **once per parameter**, and again only if the message changes. Otherwise a disconnected rig would write five log records a second.
- **A parameter added mid-run gets `NaN` for what it missed** rather than invented history, and removing one takes its samples with it.

## Usage

```matlab
t = gui.ParameterTracker(params);
t.Rate = 10;
t.start();

s = t.data();     % Time, Values, Parameters
```

From the debugger: select rows and press **Track Selected** (`Ctrl+T`).

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.ParameterDebugger Class Reference|gui.ParameterDebugger-Class-Reference]] — what opens it, and what it deliberately does not do
- [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]] — the embedded polling display
- [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]]
- [[Running-a-Session]] · [[Troubleshooting]]
- Repo doc: [gui_ParameterTracker.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterTracker.md)
