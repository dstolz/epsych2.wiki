# <img src="images/icons/run-session.svg" width="26" height="26" alt=""> `PRGMSTATE` Class Reference

The program state enumeration for [[epsych.RunExpt|epsych.RunExpt-Class-Reference]] — the seven states a session GUI can be in: [obj/PRGMSTATE.m](https://github.com/dstolz/epsych2/blob/master/obj/PRGMSTATE.m).

This page is the class card. For what an operator sees in each state, read [[RunExpt-GUI-Overview]] and [[Running-a-Session]]; for where the states sit in the toolbox, [[Architecture-Overview]].

## Table of contents

- [Class diagram](#class-diagram)
- [Members](#members)
- [The state machine](#the-state-machine)
- [Methods](#methods)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`RunExpt` is `epsych.RunExpt` and `DeviceState` is `hw.DeviceState`; the diagram drops the package prefixes. `$` marks a static method.

```mermaid
classDiagram
    direction LR

    class PRGMSTATE {
        <<enumeration>>
        ERROR
        NOCONFIG
        CONFIGLOADED
        STOP
        READY
        RUNNING
        POSTRUN
        +asString()
        +isTerminal()
        +fromString(s)$
    }

    class RunExpt {
        +STATE
        +UpdateGUIstate()
    }

    class DeviceState {
        <<enumeration>>
    }

    RunExpt --> PRGMSTATE : STATE
    RunExpt ..> DeviceState : mode shown by the ModeIndicator

    note for PRGMSTATE "An enumeration derived from int32, so relational comparison against a member is defined — and epsych.RunExpt uses it as a guard"
```

`PRGMSTATE` describes the **session GUI's** program state. It is not the same thing as `hw.DeviceState`, which describes one backend's mode (`Idle`, `Standby`, `Record`, ...); `epsych.RunExpt.UpdateGUIstate` maps one onto the other for the mode indicator.

## Members

| Member | Code | Meaning |
|---|---|---|
| `ERROR` | `-1` | The session ended with an error. Reachable from any state |
| `NOCONFIG` | `0` | No subjects in the session |
| `CONFIGLOADED` | `1` | Subjects and protocols are committed. **Transient** — see below |
| `STOP` | `2` | The session stopped. Data can still be saved, and another run started |
| `READY` | `3` | Ready to start; Run and Preview are enabled |
| `RUNNING` | `4` | A session (or a preview) is running |
| `POSTRUN` | `5` | The session is finishing |

The codes mirror the legacy `STATEID` values this enumeration replaced, which is why they are not in transition order. That ordering is not vestigial — see [Defaults that are decisions](#defaults-that-are-decisions).

## The state machine

```mermaid
stateDiagram-v2
    [*] --> NOCONFIG
    NOCONFIG --> CONFIGLOADED : subjects committed
    CONFIGLOADED --> READY : UpdateGUIstate promotes immediately
    READY --> RUNNING : Run / Preview
    RUNNING --> POSTRUN : session finishing
    POSTRUN --> STOP
    STOP --> READY : Run again
    NOCONFIG --> ERROR
    READY --> ERROR
    RUNNING --> ERROR
    POSTRUN --> ERROR
    STOP --> ERROR
```

`ERROR` is reachable from every state, which is what makes it a state rather than a transition.

## Methods

| Method | Kind | Role |
|---|---|---|
| `asString()` | instance | The member name as a scalar string. `epsych.RunExpt.UpdateGUIstate` uses it as the **fallback** status-bar message: every state it has written prose for is a `case`, and `asString` is what a state added later renders as until someone writes that prose |
| `isTerminal()` | instance | True for `ERROR`, `STOP`, and `POSTRUN` — the three states from which no trial is running |
| `fromString(s)` | static | Convert a legacy char or string label back to a member. Throws `PRGMSTATE:InvalidType` for a non-char input and `PRGMSTATE:InvalidString` for an unknown name — an unrecognized label is never silently mapped to `NOCONFIG` |

## Defaults that are decisions

- **The numeric codes are ordered by liveness, not by transition order**, and `epsych.RunExpt` reads them that way. `classdef PRGMSTATE < int32` makes relational comparison against a member legal, and `if self.STATE >= PRGMSTATE.RUNNING, return, end` is the guard on nearly every configuration action — adding a subject, clearing the config, locating a protocol, opening the Customize dialog. `RUNNING (4)` and `POSTRUN (5)` sit above the line; `NOCONFIG (0)`, `CONFIGLOADED (1)`, `STOP (2)` and `READY (3)` sit below it. Renumbering a member to put the enumeration in transition order would silently invert those guards.
- **`ERROR` is `-1`, below everything.** It is the one state that is not a stage of a session, and it compares below `RUNNING`, so the configuration actions those guards protect become available again after a failure rather than staying locked out.
- **`CONFIGLOADED` is transient.** `UpdateGUIstate`'s `case PRGMSTATE.CONFIGLOADED` sets `STATE = READY`, enables **View Trials**, and re-enters itself. Nothing else in the GUI is written against `CONFIGLOADED`, so a state read a moment after the commit sees `READY`. The member exists so `CheckReady` has something to say other than "ready" when it has only established that a configuration is present.
- **The enumeration types the property, not just its values.** `RunExpt.STATE` is declared `(1,1) PRGMSTATE`, so an assignment of a stray number or a misspelled label fails at the assignment rather than at the `switch` that later reads it.

## Usage

Guarding an action that must not run mid-session — the pattern used throughout `epsych.RunExpt`:

```matlab
if self.STATE >= PRGMSTATE.RUNNING, return, end
```

Setting and reading:

```matlab
self.STATE = PRGMSTATE.STOP;
disp(self.STATE.asString())      % "STOP"
self.STATE.isTerminal()          % true

s = PRGMSTATE.fromString('running');   % case-insensitive, trims whitespace
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — the class whose `STATE` property this types
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] · [[epsych.SelfTest Class Reference|epsych.SelfTest-Class-Reference]]
- [[gui.components.ModeIndicator Class Reference|gui.components.ModeIndicator-Class-Reference]] — shows `hw.DeviceState`, which `UpdateGUIstate` derives from this
- [[RunExpt-GUI-Overview]] · [[Running-a-Session]] · [[Architecture-Overview]]
