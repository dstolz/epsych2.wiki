# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.ScreenCapture` Class Reference

A camera button that puts a picture of the whole window on the clipboard: [obj/+gui/+components/@ScreenCapture/ScreenCapture.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40ScreenCapture/ScreenCapture.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class ScreenCapture {
        +Target
        +FlashDuration
        +Button
        +ScreenCapture(parent, options)
        +copyToClipboard()
        +delete()
    }

    class BehaviorGUI {
        +add(cls, parent, options)
    }

    class toolbarIcon {
        +camera glyph
    }

    BehaviorGUI ..> ScreenCapture : add registers one
    ScreenCapture ..> toolbarIcon : the camera glyph

    note for ScreenCapture "Handle class. exportapp is the capture because it is the ONLY one that includes UI components — print and copygraphics render the axes alone."
```

All are in the `gui` package; `toolbarIcon` is a function.

## Properties

| Property | Default | Role |
|---|---|---|
| `Target` | the button's own figure | The figure captured on click |
| `FlashDuration` | `1.5` | Seconds the confirmation icon stays up |
| `Button` | | `SetAccess = private`. The `uibutton` handle |

## Methods

| Method | Role |
|---|---|
| `copyToClipboard()` | Capture `Target` and copy it. **Also callable without a click**, so a paradigm can capture at the end of every block and log whether it worked |
| `delete()` | Stop the confirmation timer and remove the button |

## Defaults that are decisions

- **`exportapp`, not `print` or `copygraphics`.** It is the only one that includes UI components; the others render the axes alone, which is not what an operator means by a picture of the window. `exportapp` also renders **offscreen**, so an obscured, minimized, or partly offscreen window still copies correctly.
- **The image reaches the clipboard through .NET**, because MATLAB's own `clipboard()` is text-only. That last step is what makes the full-window form **Windows-only**; elsewhere the button falls back to `copygraphics` and logs which of the two happened.
- **The camera flashes a green check for `FlashDuration`**, because the clipboard gives no feedback of its own and a click that appears to do nothing reads as broken.
- **A failed capture is logged and flashes a red glyph with the reason — never thrown.** A screenshot must not take a running experiment's GUI down with it.
- **The glyph comes from `gui.toolbarIcon("camera")`**, since `uibutton`'s `Icon` accepts only four built-in names; the confirmation flash is the one place those four are used.

## Usage

```matlab
gui.components.ScreenCapture(fig);                        % icon-only button
gui.components.ScreenCapture(g, Text='Screenshot');       % in a grid cell, labeled
sc = gui.components.ScreenCapture(fig, Target=otherFig);  % capture a different window
sc.copyToClipboard();                          % from a script or a menu
```

In a `gui.BehaviorGUI` subclass use `obj.add('gui.components.ScreenCapture', parent)`, which registers it for teardown.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] · [[gui.ReviewTransport Class Reference|gui.ReviewTransport-Class-Reference]]
- [[Behavior-GUI-Components]]
- Repo doc: [gui_ScreenCapture.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ScreenCapture.md)
