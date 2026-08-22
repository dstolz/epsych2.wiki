# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Channel` Class Reference

🚧 The logical binding between a name used in a trial program and a board pin — **the only place a pin number appears** in a [[teensy.Program|teensy.Program-Class-Reference]]: [obj/+teensy/Channel.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/Channel.m). **Under development.**

This page is the class card. For the model as a whole, read [[Teensy-Program-Model]]; for wiring a template to a real box, [[Teensy-Trial-Designer]].

## Class diagram

Everything below is in the `teensy` package; the diagram drops the prefix. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Channel {
        +Name
        +Direction
        +Kind
        +Pin
        +ActiveHigh
        +DebounceMs
        +PullMode
        +ThresholdHigh
        +ThresholdLow
        +Units
        +Scale
        +Offset
        +SampleRateHz
        +Oversample
        +IdleState
        +AnalogOutMode
        +PwmFrequencyHz
        +PwmResolutionBits
        +Notes
        +describe()
        +validate(context, options)
        +toStruct()
        +digitalIn(name, pin, options)$
        +digitalOut(name, pin, options)$
        +analogIn(name, pin, options)$
        +analogOut(name, pin, options)$
        +defaultSet()$
        +fromStruct(S)$
    }

    class Program
    class BoardProfile {
        +supports(capability, pin)
    }
    class Condition
    class Action

    Program "1" o-- "0..*" Channel : owns
    Channel ..> BoardProfile : validate checks the pin
    Condition --> Channel : by Name
    Action --> Channel : by Name

    note for Channel "VALUE class. States, conditions and actions refer to a channel by Name, so re-wiring a box is one edit here and nothing else in the program changes."
```

## Properties

| Property | Default | Applies to | Role |
|---|---|---|---|
| `Name` | `""` | all | MATLAB identifier, at most 23 characters |
| `Direction` | `"Input"` | all | `"Input"` or `"Output"` |
| `Kind` | `"Digital"` | all | `"Digital"` or `"Analog"` |
| `Pin` | `-1` | all | Board pin. **`-1` is unassigned** — `0` is a real Teensy pin and cannot be the sentinel |
| `ActiveHigh` | `true` | digital | Polarity. False for a switch that pulls the pin low |
| `DebounceMs` | `5` | digital in | Stability window before a level change is accepted |
| `PullMode` | `"None"` | digital in | `"None"`, `"PullUp"`, `"PullDown"` |
| `ThresholdHigh` | `2.5` | analog in | Trip level, in `Units` |
| `ThresholdLow` | `2.0` | analog in | Release level — the hysteresis floor |
| `Units` | `"V"` | analog in | Engineering unit label |
| `Scale`, `Offset` | `1`, `0` | analog in | `units = counts*Scale + Offset` |
| `SampleRateHz` | `1000` | analog in | Sampling rate |
| `Oversample` | `1` | analog in | Samples averaged per reported value |
| `IdleState` | `0` | digital out | Level held outside a trial |
| `AnalogOutMode` | `"PWM"` | analog out | `"PWM"`, `"MQS"`, or `"SPI_DAC"` |
| `PwmFrequencyHz` | `1000` | analog out | Carrier frequency |
| `PwmResolutionBits` | `12` | analog out | Duty resolution |
| `Notes` | `""` | all | Free text shown in the channel table |

## Methods

| Method | Role |
|---|---|
| `describe()` | One line for the table or a tooltip — `"Poke: digital in on pin 2 (active low, pull-up, 5 ms debounce)"` |
| `validate(context, Where=...)` | Checks the channel against a [[teensy.BoardProfile\|teensy.BoardProfile-Class-Reference]], or a `teensy.Program`'s `Board`. Defaults to the Teensy 4.1 profile |
| `toStruct()` / `fromStruct(S)` | Exact round trip |

Static constructors, one per shape — use these rather than setting `Direction` and `Kind` by hand:

```matlab
teensy.Channel.digitalIn("Poke", 2, PullMode="PullUp", ActiveHigh=false, DebounceMs=5)
teensy.Channel.digitalOut("Reward", 4, IdleState=0)
teensy.Channel.analogIn("Piezo", 14, ThresholdHigh=2.5, ThresholdLow=2.0, Scale=3.3/4095)
teensy.Channel.analogOut("Tone", 10, AnalogOutMode="MQS")
```

`teensy.Channel.defaultSet()` returns the six-channel generic operant box: `Poke`, `Lick`, `Reward`, `HouseLight`, `Sync`, `Piezo`.

## Defaults that are decisions

- **`Pin = -1` means unassigned.** Pin 0 is a real pin on a Teensy 4.x, so `0` could not carry that meaning; the compiler treats an unresolved index as an error rather than emitting it.
- **Two analog thresholds, not one.** `ThresholdHigh` trips and `ThresholdLow` releases, so a sensor sitting right at the threshold does not emit a burst of spurious events. Both are given in **engineering units** and converted on the board with `Scale`/`Offset`, which makes recalibrating a sensor a channel edit rather than a firmware change.
- **`defaultSet` pins are valid on both the Teensy 4.0 and the 4.1**, so the starter set loads cleanly whichever board profile a program selects.
- **`HouseLight` in `defaultSet` idles at 1.** A house light is on between trials and *extinguished* as a time-out; `IdleState` is what expresses that.
- **`AnalogOutMode` exists because Teensy 4.x has no true DAC.** Analog output is PWM, MQS on pins 10 and 12, or an external SPI DAC — the class cannot assume a DAC is there.
- **`fromStruct` replaces an unrecognized enumeration value with the default** instead of erroring, so a program written by a newer version still loads with the rest of its channels intact.
- **Renaming is not done here.** `Program.renameChannel` rewrites every condition, action, and counter that names the channel; setting `Name` on the value object alone would leave those references dangling.

## Usage

```matlab
ch = teensy.Channel.digitalIn("Poke", 2, PullMode = "PullUp", ActiveHigh = false);
disp(ch.describe())

iss = ch.validate(teensy.BoardProfile.teensy41());
if ~isempty(iss), disp(string({iss.Message})'); end

p = teensy.Program(Name = "Detect");
p.Channels = teensy.Channel.defaultSet();
p.renameChannel("Poke", "NosePoke");     % cascades through the whole program
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — the owner
- [[teensy.BoardProfile Class Reference|teensy.BoardProfile-Class-Reference]] — what a pin can do
- [[teensy.Condition Class Reference|teensy.Condition-Class-Reference]] · [[teensy.Action Class Reference|teensy.Action-Class-Reference]] — the two things that name a channel
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]]
- Repo doc: [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
