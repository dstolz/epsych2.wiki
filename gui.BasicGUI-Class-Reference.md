# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.BasicGUI` Class Reference

A whole protocol-driven window, built automatically for development and prototyping: [obj/+gui/@BasicGUI/BasicGUI.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40BasicGUI/BasicGUI.m).

This page is the class card. For building a real paradigm window, read [[Building-a-Behavior-GUI]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class BasicGUI {
        +Controls
        +BasicGUI(Protocol, options)
    }

    class Protocol {
        +Interfaces
    }

    class Parameter_Control
    class Parameter_Monitor
    class Parameter_Update

    BasicGUI --> Protocol : builds itself from
    BasicGUI "1" o-- "0..*" Parameter_Control : one per visible writable parameter
    BasicGUI "1" o-- "0..1" Parameter_Monitor : the read-only parameters
    BasicGUI "1" o-- "0..1" Parameter_Update : only when a RUNTIME is supplied

    note for BasicGUI "Handle class. Not a gui.BehaviorGUI subclass — it builds a window from a protocol with no build() method of its own, which is what makes it useful before a paradigm has one."
```

`Protocol` is in the `epsych` package; the rest are `gui`.

## What it builds

From an `epsych.Protocol`, automatically:

| Level | Becomes |
|---|---|
| Each `hw.Interface` with visible writable parameters | One tab |
| Each `hw.Module` within a tab | One labelled panel |
| Each visible writable parameter | A `gui.components.Parameter_Control` with `type='auto'` |
| The strictly `Read`-access parameters | A `gui.components.Parameter_Monitor` table in the right-hand panel |
| A supplied `RUNTIME` | A `gui.components.Parameter_Update` button below the tabs |

## Options

| Name–value | Default | Role |
|---|---|---|
| `RUNTIME` | `[]` | Enables the Update button |
| `parent` | `[]` | Creates a `uifigure` when empty |
| `colWidth` | `200` | Approximate pixel width per parameter column |
| `monitorWidth` | `250` | Pixel width of the monitor panel |
| `pollPeriod` | `1` | Monitor poll interval |

## Defaults that are decisions

- **Read/write access decides the widget.** Writable parameters become controls, strictly-read ones become monitor rows — so the split falls out of the protocol rather than needing configuration.
- **The Update button appears only with a `RUNTIME`.** Without one there is nothing to commit *to*, and a button that did nothing would be worse than its absence.
- **Every generated control is reachable through `Controls`**, so a subclass can modify behaviour after construction rather than regenerating.
- **It is not a `gui.BehaviorGUI` subclass.** It has no `build()` to write, which is exactly what makes it useful for exercising a protocol before a paradigm has a GUI — and why `ep_GenericGUI` plays a similar role as the stock session GUI.

## Usage

```matlab
obj = gui.BasicGUI(Protocol);
obj = gui.BasicGUI(Protocol, RUNTIME=R);
obj = gui.BasicGUI(Protocol, RUNTIME=R, parent=p, colWidth=200, ...
                   monitorWidth=250, pollPeriod=1);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — what a real paradigm window subclasses
- [[gui.components.Parameter_Control Class Reference|gui.components.Parameter_Control-Class-Reference]] · [[gui.components.Parameter_Monitor Class Reference|gui.components.Parameter_Monitor-Class-Reference]]
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]]
- [[Building-a-Behavior-GUI]] · [[Behavior-GUI-Components]]
