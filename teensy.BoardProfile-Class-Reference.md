# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.BoardProfile` Class Reference

🚧 The pin capability table for a Teensy board — the design-time authority on what a pin can do: [obj/+teensy/BoardProfile.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/BoardProfile.m). **Under development.**

This page is the class card. For the model as a whole, read [[Teensy-Program-Model]]; for the pin picker it feeds, [[Teensy-Trial-Designer]].

## Class diagram

Everything below is in the `teensy` package; the diagram drops the prefix. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class BoardProfile {
        +Name
        +NumPins
        +DigitalPins
        +AnalogInPins
        +PwmPins
        +MqsPins
        +ReservedPins
        +Notes
        +supports(capability, pin)
        +isReserved(pin)
        +analogLabel(pin)
        +describe()
        +toStruct()
        +teensy40()$
        +teensy41()$
        +list()$
        +byName(name)$
        +fromStruct(S)$
        +notes40()$
        +notes41()$
    }

    class Program
    class Channel {
        +Pin
        +validate(context)
    }

    Program "1" o-- "1" BoardProfile : the board a program targets
    Channel ..> BoardProfile : validate asks supports and isReserved

    note for BoardProfile "VALUE class: pure data plus one query. Default construction yields the Teensy 4.1 profile."
```

## Properties

| Property | Teensy 4.1 default | Role |
|---|---|---|
| `Name` | `"Teensy 4.1"` | Board name |
| `NumPins` | `55` | Valid pins are `0..NumPins-1` |
| `DigitalPins` | `0:54` | Usable for digital input or output |
| `AnalogInPins` | `[14:27, 38:41]` | Wired to the ADC, in `A0..An` order |
| `PwmPins` | `[0:15, 18, 19, 22:25, 28, 29, 33:39, 42:47, 51, 54]` | `analogWrite` can drive these |
| `MqsPins` | `[10, 12]` | Medium Quality Sound sigma-delta output; needs an RC filter |
| `ReservedPins` | `[13, 42:47]` | Pin 13 is the on-board LED; 42–47 are the SD socket |
| `Notes` | `notes41()` | Board facts shown in the pin picker |

The Teensy 4.0 profile differs: 40 pins (`0:39`), analog in on `14:27` only, a smaller PWM set, and pin 13 the only reserved pin.

## Methods

| Method | Role |
|---|---|
| `supports(capability, pin)` | `"digital"`, `"analogIn"`, `"pwm"`, or `"mqs"`. Accepts a vector; **false** for pins outside `0..NumPins-1`, non-integers, and `NaN` |
| `isReserved(pin)` | Whether the pin has an on-board function |
| `analogLabel(pin)` | The `"A0".."A17"` label the pinout card prints, or `""` |
| `describe()` | One line for a status bar or a picker list |
| `toStruct()` / `fromStruct(S)` | Exact round trip; stored pin lists are coerced back to `1xN` doubles |
| `teensy40()`, `teensy41()` (static) | The two shipped profiles |
| `list()` (static) | Both. With no output argument it prints them through `vprintf` instead |
| `byName(name)` (static) | Look one up, **ignoring case, spaces and punctuation** — `"Teensy 4.1"`, `"teensy41"`, and `"4.1"` all select the same profile |

## Defaults that are decisions

- **Default construction is the Teensy 4.1.** It is the superset board, so a program authored against the default and later retargeted at a 4.0 fails *validation* on the pins that do not exist, rather than silently working on one rig and not another.
- **`ReservedPins` is advisory, not a refusal.** A reserved pin stays electrically usable, so [[teensy.Channel|teensy.Channel-Class-Reference]]'s validation **warns** rather than rejecting — someone who genuinely wants pin 13 should be able to have it, knowing what else it drives.
- **`supports` returns false outside the pin range, for non-integers, and for `NaN`.** The unassigned-pin sentinel is `-1`, and a half-edited pin field can hold anything; the query has to answer rather than throw.
- **There is no `dac` capability**, because Teensy 4.x has no true DAC. Analog output is PWM, MQS on pins 10 and 12, or an external SPI DAC — which is why `teensy.Channel` carries an `AnalogOutMode` instead of assuming one exists.
- **`Notes` is a property, not a constant.** It travels with the profile into the file and into the pin picker, so a custom profile can explain itself — and the shipped text says the thing that ruins hardware quietly: **logic is 3.3 V and is NOT 5 V tolerant.**
- **`byName` normalizes aggressively.** The name is what a saved program records, and a profile chosen from a dropdown two versions ago should still resolve.

## Usage

```matlab
B = teensy.BoardProfile.teensy41();
B.supports("analogIn", 14)     % true  (A0)
B.supports("mqs", 10)          % true
B.supports("analogIn", 2)      % false
B.analogLabel(38)              % "A14"

disp(B.describe())
teensy.BoardProfile.list()     % prints both profiles
```

Retargeting a program and finding what no longer fits:

```matlab
p.Board = teensy.BoardProfile.byName("teensy40");
iss = p.validate();
disp(string({iss.Where})')
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Channel Class Reference|teensy.Channel-Class-Reference]] — the class whose pins this checks
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — the owner
- [[hw.Teensy Class Reference|hw.Teensy-Class-Reference]] — the board at run time
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]]
- Repo doc: [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
