# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.PopOut` Class Reference

The abstract mixin giving a display component an independent pop-out window: [obj/+gui/@PopOut/PopOut.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40PopOut/PopOut.m).

This page is the class card. For the components that adopt it, read [[Behavior-GUI-Components]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction TB

    class PopOut {
        <<abstract>>
        +PopOutComponent
        +PopOutFigure
        +PopOutStateChanged
        #PopOutSize
        #PopOutLabel
        +popOut()
        +closePopOut()
        +hasPopOut()
        +makeContentPanel(fig)$
        +markStandaloneWindow(fig, prefTag)$
        +isAlwaysOnTop(fig)$
        +setAlwaysOnTop(fig, tf)$
        #createPopOut_(container)*
        #popOutHostContainer_()
        #addPopOutMenu_(cm, options)
        #addAlwaysOnTopMenu_(cm, options)
        #popOutPreferenceTag_()
        #popOutBaseTag_()
        #popOutWindowName_()
        #defaultPopOutPosition_()
    }

    class ParameterScatter
    class History
    class SessionPerformance
    class NextTrial
    class Parameter_Monitor
    class SyringePump
    class PsychPlot
    class OnlinePlot
    class BufferPlot
    class Notes
    class NAFC
    class Staircase

    class BehaviorGUI {
        +RestorePopOuts
        +OpenPopOuts
    }

    PopOut <|-- ParameterScatter
    PopOut <|-- History
    PopOut <|-- SessionPerformance
    PopOut <|-- NextTrial
    PopOut <|-- Parameter_Monitor
    PopOut <|-- SyringePump
    PopOut <|-- PsychPlot
    PopOut <|-- OnlinePlot
    PopOut <|-- BufferPlot
    PopOut <|-- Notes
    PopOut <|-- NAFC
    PopOut <|-- Staircase
    BehaviorGUI ..> PopOut : listens to PopOutStateChanged

    note for PopOut "A pop-out is a SECOND INSTANCE over the same data source — separate graphics, listeners, and preference key. The embedded component is never reparented, resized, or touched."
```

Everything except `NAFC` and `Staircase` (`psychophysics.NAFC`, `psychophysics.Staircase`) is in the `gui` package; the diagram drops the prefixes. `$` marks the statics, `*` the one abstract member.

## What a pop-out is

Choosing **Open in Separate Window** constructs a **new instance of the same class over the same data source** in a window of its own. The embedded component is never reparented, resized, or otherwise touched: the two are separate objects with separate graphics, listeners, and saved preferences, so re-selecting parameters, resorting, restyling, or closing the pop-out cannot disturb the GUI it came from.

Closing the **host GUI** does close the pop-out, so no orphan window is left listening to the runtime.

Popping out a pop-out is allowed and yields a third independent window — which is how a second view of the same data is obtained.

## Adopting the mixin

Three steps:

1. `classdef MyComponent < gui.PopOut`
2. implement `createPopOut_(container)` — construct and return a sibling instance parented to `container`, seeded from this object's current settings
3. call `obj.addPopOutMenu_(cm)` where the context menu is built, and override `popOutHostContainer_` so the pop-out inherits this GUI's preference scoping

## Properties

| Property | Attributes | Role |
|---|---|---|
| `PopOutComponent` | `SetAccess = private, Transient` | The sibling instance while its window is open, else `[]` |
| `PopOutFigure` | `SetAccess = private, Transient` | The window hosting it, else `[]` |
| `PopOutSize` | `Access = protected` | Default window `[width height]`, default `[780 560]` |
| `PopOutLabel` | `Access = protected` | Window title; empty derives one from the class name |

## Methods

| Method | Role |
|---|---|
| `popOut()` | Open the window, or **raise it** if already open |
| `closePopOut()` | Close it. The host component is unaffected |
| `hasPopOut()` | True while a window is open |
| `markStandaloneWindow(fig, prefTag)` | **Static.** Declare a one-component window, for windows built outside this mixin. Call it after the figure is made and **before** the component is built into it; it also restores the pinned state that window was last left in |
| `isAlwaysOnTop(fig)` / `setAlwaysOnTop(fig, tf)` | **Static.** The pin |
| `makeContentPanel(fig)` | **Static.** A borderless panel filling `fig`, for a window built to hold one component — `gui.components.ComponentToolbar` builds its own windows the same way. A panel *parented to a 1×1 layout*, not one positioned `[0 0 1 1]` in normalized units: a `uipanel` positioned that way in a uifigure keeps the pixel size it was created at, so shrinking the window clips the component's rows off the top |

### Protected interface

| Member | Role |
|---|---|
| `createPopOut_(container)` | **Required.** Return a sibling instance |
| `popOutHostContainer_()` | The container this component was built into |
| `addPopOutMenu_(cm)` | Append the menu item to a `uicontextmenu` — and the always-on-top item, in a window the component has to itself |
| `popOutPreferenceTag_()` | The preference key given to the sibling: the hosting figure's key, the component class, and a `_PopOut` suffix |
| `popOutBaseTag_()` | The hosting figure's `Tag` (else `Name`), which is what scopes that key |
| `popOutWindowName_()` | The window title — `PopOutLabel`, else the class name spaced out, qualified by the hosting figure's name |
| `defaultPopOutPosition_()` | The centered `[x y w h]` used the first time this pop-out opens, from `PopOutSize` |

## Events

| Event | Fired when |
|---|---|
| `PopOutStateChanged` | The window opened or closed |

**Raising an already-open window is not a change and does not notify**, and neither does the teardown that follows the host component's own destruction. That second exclusion is what keeps closing a GUI from reading as the operator closing its windows.

This event is what lets a `gui.BehaviorGUI` with `RestorePopOuts` remember which displays were open without polling for them. The list is rewritten at each change rather than at teardown, so a killed MATLAB still remembers.

## Keep Window on Top

In its own window a component also offers **Keep Window on Top**, which pins that window above everything else (`WindowStyle = 'alwaysontop'`) so a plot stays readable while the operator works in another application.

The item appears **only in a window holding a single component** — a pop-out, or one `gui.components.ComponentToolbar` opened for a lazy entry — never on the embedded copy, whose window belongs to the behavior GUI and everything else on it. The choice is remembered per window alongside its position, so a pinned pop-out reopens pinned.

## Defaults that are decisions

- **A second instance, not a reparented one.** Reparenting would make the embedded copy disappear from the GUI while the window was open, and would tie the two views' settings together. Two objects over one data source is what makes them independent.
- **The pop-out's preference key is the host's plus the class name and `_PopOut`.** Same component, different window, different remembered layout.
- **Raising is not a state change.** A GUI restoring its open pop-outs must not be told that a click which merely brought a window forward was an operator opening one.
- **Restoring records only the list**, not the layout. How each window looks — position, font, columns, pinned — was already the component's own pop-out preference key, which is why "restore the configuration" needed no new persistence.
- **An entry a GUI cannot resolve is skipped but KEPT in the list.** A protocol showing fewer displays than another must not erase the fuller layout.
- **Identity is the component-toolbar label** — the register name, else the class name spaced out, uniquified by registration order. `register(comp, name)` is what pins it when a GUI holds two of a class.

## Usage

Adopting it:

```matlab
classdef MyPlot < gui.PopOut
    methods (Access = protected)
        function h = createPopOut_(obj, container)
            h = MyPlot(obj.Source, container, PreferenceTag=obj.popOutPreferenceTag_());
        end
        function c = popOutHostContainer_(obj)
            c = obj.Parent;
        end
    end
end
```

Opening one from a button, or from a behavior GUI:

```matlab
obj.addPopOutButton(row, myPlot, Text='Plot');
myPlot.popOut();
myPlot.hasPopOut()
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — `RestorePopOuts`
- [[gui.components.ComponentToolbar Class Reference|gui.components.ComponentToolbar-Class-Reference]] — one toolbar over all of them
- Adopters: [[gui.components.ParameterScatter|gui.components.ParameterScatter-Class-Reference]] · [[gui.components.History|gui.components.History-Class-Reference]] · [[gui.components.SessionPerformance|gui.components.SessionPerformance-Class-Reference]] · [[gui.components.NextTrial|gui.components.NextTrial-Class-Reference]] · [[gui.components.Parameter_Monitor|gui.components.Parameter_Monitor-Class-Reference]] · [[gui.components.SyringePump|gui.components.SyringePump-Class-Reference]] · [[gui.components.PsychPlot|gui.components.PsychPlot-Class-Reference]] · [[gui.components.OnlinePlot|gui.components.OnlinePlot-Class-Reference]] · [[gui.components.BufferPlot|gui.components.BufferPlot-Class-Reference]] · [[gui.components.Notes|gui.components.Notes-Class-Reference]] · [[psychophysics.NAFC|psychophysics.NAFC-Class-Reference]] · [[psychophysics.Staircase|psychophysics.Staircase-Class-Reference]]
- [[Behavior-GUI-Components]] · [[GUI-Framework-Internals]]
- Repo doc: [gui_PopOut.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_PopOut.md)
