# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.ComponentToolbar` Class Reference

The icon toolbar that opens a GUI's displays in windows of their own: [obj/+gui/+components/@ComponentToolbar/ComponentToolbar.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40ComponentToolbar/ComponentToolbar.m).

This page is the class card. For it in a GUI, with a screenshot, see [[Behavior-GUI-Components]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class ComponentToolbar {
        +ToolbarH
        +ParentGUI
        +Style
        +Names
        +ComponentToolbar(parentGUI, fig, options)
        +addLazyComponent(name, factory, options)
        +delete()
        -Entries_
        -Exclude_
        -AutoDiscover_
        -AutoAdded_
        -populateAuto_(comps, labels)
        -makeTool_(i)
        -onClicked_(name)
        -openLazy_(i)
        -closeLazy_(name)
        -syncTool_(i)
    }

    class BehaviorGUI {
        +add(cls, parent, options)
    }

    class PopOut {
        <<abstract>>
        +popOut()
        +hasPopOut()
    }

    class toolbarIcon {
        +glyph by name
    }

    BehaviorGUI ..> ComponentToolbar : the only creator
    ComponentToolbar --> PopOut : automatic entries call popOut
    ComponentToolbar ..> toolbarIcon : one glyph per tool

    note for ComponentToolbar "Handle class. Automatic entries are collected AFTER build returns, which is why a GUI can ask for the toolbar on its first line and still list everything built later."
```

All are in the `gui` package; `toolbarIcon` is a function rather than a class.

## Two kinds of entry

They differ in **who owns the window**.

| | automatic | lazy |
|---|---|---|
| Comes from | any `gui.PopOut` component `register`ed in `build` | `addLazyComponent(name, factory, ...)` |
| Exists before the first click | yes, embedded in the GUI | **no** — the factory runs on the click |
| Clicking | calls the component's `popOut` | the toolbar makes the window and calls the factory into it |
| Closing the window | the component keeps ownership | **deletes the component**; the next click builds a fresh one |
| Position remembered under | `<GUITag>_<Class>_PopOut` | `<GUITag>_<Name>_Tool` |

A lazy entry is what you want for a display that is only occasionally wanted: constructing a `gui.components.Parameter_Monitor` starts a polling timer and a `gui.components.ParameterScatter` attaches listeners the moment they exist, while a *declared* one costs nothing until it is clicked.

**Order is declaration order**: lazy entries as they are declared, then the automatic ones after a separator — because those are not known until `build` has returned.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `ToolbarH` | `SetAccess = private` | The `uitoolbar` holding the tools |
| `ParentGUI` | `SetAccess = private` | The `gui.BehaviorGUI` it belongs to |
| `Style` | `SetAccess = private` | `"push"` (default) or `"toggle"` |
| `Names` | `Dependent` | Entry names, in toolbar order |

## Methods

| Method | Role |
|---|---|
| `ComponentToolbar(parentGUI, fig, Style=, Exclude=, AutoDiscover=)` | Constructed through `gui.BehaviorGUI.add`, which registers it for teardown and feeds it the automatic entries |
| `addLazyComponent(name, factory, Icon=, WindowSize=, Style=)` | Declare a display the GUI does not show |
| `delete()` | Closes the lazy windows it owns |

## Defaults that are decisions

- **Automatic entries are collected once, after `build` returns** (`AutoAdded_` guards it). That is what lets a GUI add the toolbar on its first line and still get a tool for every component registered afterwards.
- **A `toggle` reads the component, not its own button state.** When clicked it asks `hasPopOut` / window validity rather than trusting the state the click just set — so a window opened from a **right-click menu**, which the toolbar is never told about, still closes on the first click.
- **Closing a lazy window deletes the component.** Clicking again builds a fresh one, which is why a component that remembers itself by `PreferenceTag` reopens looking exactly as it was.
- **Both kinds take part in `RestorePopOuts`.** A lazy window reports itself to the parent GUI as it opens and closes and is reopened by name next session — so a display the GUI never shows can still be one the operator always has up.
- **Tool labels come from `register`'s `name` argument**, else the class name split at camelCase.
- **A missing icon is not an error here.** Names are computed from a class name (`gui.components.Parameter_Monitor` → `parametermonitor`), and `gui.toolbarIcon` falls back to a generic component glyph — so a new `gui.PopOut` adopter gets a tool before anyone draws for it.

> ⚠️ **A lazy factory gets a `uipanel`, not a layout cell.** Components that place themselves with normalized `Units` warn inside a `uigridlayout`, so the container handed to the factory is a borderless panel filling the new window. Give the component its own `PreferenceTag` there too, or it falls back to the window's `Tag` and reads as a different component each session.

## Usage

```matlab
function build(obj, fig)
    tb = obj.add('gui.components.ComponentToolbar', fig);                      % first, before anything else
    tb.addLazyComponent('Performance', ...
        @(c) gui.components.SessionPerformance(obj.RUNTIME, c), ...
        Icon='sessionperformance', WindowSize=[420 260]);
    ...
    obj.register(gui.components.ParameterScatter(obj.RUNTIME, uipanel(g)));       % -> "Parameter Scatter"
    obj.register(gui.components.NextTrial(obj.RUNTIME, uipanel(g)), 'Upcoming');  % -> "Upcoming"
end
```

Showing which windows are open:

```matlab
tb = obj.add('gui.components.ComponentToolbar', fig, Style="toggle");
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the only creator
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] — the automatic entries
- [[Behavior-GUI-Components]] · [[Building-a-Behavior-GUI]]
- Repo doc: [gui_ComponentToolbar.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ComponentToolbar.md)
