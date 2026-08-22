# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.SelfTest` Class Reference

The window for running `epsych.SelfTest` against a live session: [obj/+gui/@SelfTest/SelfTest.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40SelfTest/SelfTest.m).

This page is the class card. For the checks themselves, read [[RunExpt-SelfTest]] and [[epsych.SelfTest|epsych.SelfTest-Class-Reference]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class SelfTestGui {
        +Engine
        +Results
        +H
        -FIGURE_TAG$
        -COLOR_FAIL$
        -COLOR_WARN$
    }

    class SelfTest {
        +run(groups)
        +catalog()$
        +IncludeHardwareConnect
        +IncludeBehaviorGUI
        +IncludeGuiStateCycle
    }

    class RunExpt {
        +OpenSelfTest()
    }

    SelfTestGui "1" o-- "1" SelfTest : Engine
    RunExpt ..> SelfTestGui : Help > Diagnostics

    note for SelfTestGui "Handle class. Selecting a row reveals its detail lines AND ITS REMEDY — a red row that does not say what to do about it is no more useful than a stack trace."
```

`SelfTestGui` is `gui.SelfTest`; `SelfTest` and `RunExpt` are in `epsych`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Engine` | `SetAccess = private` | The `epsych.SelfTest` driving the checks |
| `Results` | `SetAccess = private` | The most recent result struct array |
| `H` | `SetAccess = private` | UI handles |
| `FIGURE_TAG` | `Constant, private` | `'RunExptSelfTest'` — single-instance enforcement |
| `COLOR_FAIL` / `COLOR_WARN` | `Constant, private` | Pale row tints |

## What it presents

The check groups as a **checkbox tree**, one row per check colour-coded by status. Selecting a row reveals its **detail lines and its remedy** — which is the point of the window.

## Defaults that are decisions

- **A remedy is shown, not just a status.** A red row that does not say what to do about it is no more useful than a stack trace, which is why every `epsych.SelfTest.result` carries one.
- **Row tints are deliberately pale.** The status *word* carries the meaning; the colour only makes failures findable by eye. A saturated red row would be unreadable and would overstate a warning.
- **Mutating groups are opt-in via toolbar checkboxes and refused outright while a session is running.** Connecting hardware, launching the box GUI, or cycling the window's control states during a run would disturb the very session being diagnosed.
- **Group order is the engine's `catalog()` order** — cheap and safe first — so an early failure is visible before anything slow or invasive runs.

## Usage

```matlab
gui.SelfTest(RunExptInstance)
```

Normally via **Help → Diagnostics → Run Self-Test...**.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SelfTest Class Reference|epsych.SelfTest-Class-Reference]] — the checks it runs
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — what opens it
- [[RunExpt-SelfTest]] · [[Troubleshooting]]
- Repo doc: [RunExpt_SelfTest.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_SelfTest.md)
