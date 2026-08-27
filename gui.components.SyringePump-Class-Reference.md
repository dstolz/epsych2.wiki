# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.components.SyringePump` Class Reference

The operator panel for a New Era NE-1000 reward pump: [obj/+gui/+components/@SyringePump/SyringePump.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%2Bcomponents/%40SyringePump/SyringePump.m).

This page is the class card. For setting a pump up at the rig, read [[Video-and-Peripherals]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class PopOut {
        <<abstract>>
        +popOut()
        #createPopOut_(container)*
    }

    class SyringePump {
        +Diameter
        +Rate
        +Direction
        +RateUnits
        +VolumeUnits
        +UpdatePeriod
        +Port
        +Sections
        +show(section)
        +hide(section)
    }

    class NE1000 {
        +Rate
        +Diameter
        +TTLTrigger
        +trigger(name)
    }

    class Runtime {
        +Interfaces
    }

    PopOut <|-- SyringePump
    SyringePump --> NE1000 : drives the session's, or one it constructs
    Runtime "1" o-- "0..1" NE1000

    note for SyringePump "Handle class, and the ONLY component here that can own a hardware connection of its own — given no pump it constructs an offline interface, so the GUI still opens."
```

`PopOut` and `SyringePump` are in the `gui` package, `NE1000` in `hw`, `Runtime` in `epsych`.

## What it shows

Dispensed volume, refreshed on its own timer (~4 Hz), plus the four settings a reward pump actually needs at the rig: the **serial port**, the **syringe inside diameter**, the **rate**, and whether the pusher **Infuses** (default) or **Withdraws**. Start / Stop / Zero drive it by hand.

Every setting is also a settable property, so a paradigm can drive the panel programmatically: `obj.Rate = 1.2` both writes the pump and moves the control, exactly as a keystroke would.

## Units

| | Default | Note |
|---|---|---|
| `RateUnits` | mL/min | The interface is **switched to these units on attach**, so the value goes on the wire unrounded — the pump's command grammar allows only 4 digits, and 0.7 mL/min expressed in µL/hr would overflow it. The change is logged; pass `RateUnits='MH'` to keep a protocol's own units |
| `VolumeUnits` | mL | Converted from whatever the pump reports — it picks µL below a 14 mm syringe diameter and mL at or above, so its resolution at 21.59 mm is 1 µL |

Both are operator-facing on the right-click **Units** menu. **Changing the rate units converts `Rate` with them**, so the pump never changes speed underneath the operator — and a units change is refused while the pump is running, because the pump rejects a units-bearing `RAT` mid-dispense and `hw.NE1000`'s bare-value fallback would land in the *old* units.

## Defaults that are decisions

- **It works with or without a pump.** Given an `epsych.Runtime` it adopts that session's `hw.NE1000`; given nothing — or a runtime with no pump — it **constructs an offline interface of its own** and offers a port to connect on. That is what keeps a behavior GUI opening against a hardware-free runtime (the self-test launches it that way), and what makes the panel usable standalone for priming a line. A panel only deletes the interface on teardown when it created it.
- **The panel puts the interface into the units it displays**, rather than converting into them — and relabels the `Rate` parameter to match, so a protocol column writing `Rate` means those units too, and any monitor showing it stays honest.
- **Every part is individually hideable** through `Sections`/`show`/`hide` or the right-click menu, and **a hidden control still works** — it keeps its bindings and is settable from the menu. Hiding is hiding, not disabling.
- **Operator changes persist by `PreferenceTag`; programmatic ones do not.** What a paradigm sets from code is the paradigm's to reassert. Which is why the value options carry **no `arguments` defaults**: an option nobody passed is *absent*, so the saved configuration can fill it in.
- **A write the pump refuses** — a diameter change while running, a rate out of range for the syringe — tints the control and explains itself on the status line rather than throwing out of a callback.

## Usage

```matlab
obj.add('gui.components.SyringePump', pnl);                                    % finds the session's pump
obj.add('gui.components.SyringePump', pnl, Sections=["Volume" "Status" "Triggers"], Rate=1.5);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[hw.NE1000 Class Reference|hw.NE1000-Class-Reference]] — the backend it drives
- [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]] · [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]]
- [[Video-and-Peripherals]] · [[Behavior-GUI-Components]]
- Repo doc: [gui_SyringePump.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SyringePump.md)
