# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.StatusBar` Class Reference

The footer status-label component for `uifigure`-based GUIs: [obj/+gui/+components/@StatusBar/StatusBar.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40StatusBar/StatusBar.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class StatusBar {
        +ErrorPatterns
        +Label
        +StatusBar(parent, Position, InitialText)
        +setStatus(text, hint)
    }

    class RunExpt {
        +setStatus(text)
    }

    class ProtocolDesigner {
        +StatusBar
    }

    RunExpt ..> StatusBar
    ProtocolDesigner "1" o-- "1" StatusBar

    note for StatusBar "Handle class. The colour is inferred FROM THE MESSAGE — no severity argument — so a caller says what happened and the bar decides how to show it."
```

`StatusBar`, `RunExpt` and `ProtocolDesigner`: the last two are in `epsych`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `ErrorPatterns` | public, cell | Case-insensitive substrings that trigger the error colour scheme. **Extend it** to add domain-specific terms |
| `Label` | `SetAccess = protected` | The underlying `uilabel` |

The default patterns are `error`, `failed`, `not found`, `invalid`, `mismatch`, `cannot`, `must `, `not accessible`, `fix the `, `resolve the `, `outside bounds`, `read-only`.

## Methods

| Method | Role |
|---|---|
| `StatusBar(parent, Position=, InitialText=)` | Build into a figure or panel |
| `setStatus(text)` / `setStatus(text, hint)` | Post a message, optionally with a follow-on hint |

## Defaults that are decisions

- **Severity is inferred from the message, not passed in.** A caller says what happened in one string and the bar decides whether it reads as a failure — which means no call site can post a red message with cheerful text, or a green one that says "failed".
- **`ErrorPatterns` is public and extensible** rather than a fixed list, so a paradigm or a dialog can teach the bar its own vocabulary without touching the class.
- **`must ` carries a trailing space** on purpose: it matches "must be positive" without matching "mustard" or a subject named "Must".
- **Double-clicking the label copies its text to the clipboard**, because a status message is often the thing someone needs to paste into a bug report.
- **`Position` is optional and unsized in the `arguments` block**, checked below it instead. Declaring it `(1,4) double = []` makes the default itself invalid, and MATLAB validates a default at the moment it is used — so `gui.components.StatusBar(parent)`, the span-the-parent form, threw. Every caller in the toolbox passes a `Position` it does not want for exactly that reason. Omitted, the bar now spans the bottom of its parent; a wrong-length one is refused with `gui:StatusBar:badPosition`.
- **A `uigridlayout` parent still needs an explicit `Position`.** The fallback reads `parent.Position(3)`, which a grid layout does not have; `RunExpt` and `teensy.TrialDesigner` both pass a throwaway value and then set `Label.Layout.Row`, which is what actually places it.

## Usage

```matlab
sb = gui.components.StatusBar(fig);
sb = gui.components.StatusBar(fig, Position=[20 14 1340 34]);
sb = gui.components.StatusBar(panel, InitialText='Loading...');

sb.setStatus('File saved.');                    % green
sb.setStatus('Error: file not found');          % red
sb.setStatus('Saved protocol.', 'Load another file to continue.');
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.components.ModeIndicator Class Reference|gui.components.ModeIndicator-Class-Reference]] — the lamp counterpart
- [[epsych.ProtocolDesigner Class Reference|epsych.ProtocolDesigner-Class-Reference]] · [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]]
- [[Behavior-GUI-Components]]
