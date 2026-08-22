# `eplog.Level` Class Reference

The named verbosity levels EPsych logs at, as an `int32` enumeration: [obj/+eplog/Level.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/Level.m).

This page is the class card. The levels themselves are the thing to know — they are what every `vprintf` call site chooses between. For how logging is put together, read [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]]; for the long-form rationale, the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class Level {
        <<enumeration>>
        LogOnly
        Critical
        Info
        Debug
        Verbose
        Trace
        +label(value)$
    }

    class isEnabled {
        <<function>>
        +isEnabled(level, dest)
    }

    class Logger {
        +emit(level, red, msg, args)
    }

    class Sink {
        <<abstract>>
        +MaxLevel
        +accepts(rec)
    }

    Logger ..> Level : level of every record
    isEnabled ..> Level : compares against GVerbosity / GLogVerbosity
    Sink ..> Level : MaxLevel and the per-destination gate

    note for Level "int32 enumeration, so a member passes anywhere a numeric level is accepted. Levels outside the set stay legal — pass a plain number."
```

Everything above is in the `eplog` package (`Sink` in `eplog.sink`); the diagram drops the prefixes. `isEnabled` is a function, drawn because it is the only interpreter of the verbosity globals a level is compared against.

## Inheritance

`classdef Level < int32`. Deriving from `int32` is what makes a member usable wherever a number is:

```matlab
vprintf(eplog.Level.Debug, 'connected to %s', name)
double(eplog.Level.Debug)   % 2
```

## Members

| Member | Value | Meaning |
|---|---|---|
| `LogOnly` | `-1` | Written to the log, **never** echoed to the command window |
| `Critical` | `0` | Failures and things the operator must see |
| `Info` | `1` | General session information |
| `Debug` | `2` | Useful while debugging |
| `Verbose` | `3` | Detailed process tracing |
| `Trace` | `4` | Per-trial detail |

Level `4` has a member because the codebase already uses it in trial-loop traces; the enumeration follows the numbers EPsych was already logging at rather than introducing a new scale.

## Methods

| Method | Role |
|---|---|
| `label(value)` | **Static.** Short name for **any** numeric level, including levels with no enumeration member |

`label` is used *while logging* — [`eplog.sink.JsonLines`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/JsonLines.m) writes it into every record's `levelName` — so it never errors. A non-numeric, non-scalar or non-finite input returns `"L?"`; a numeric level outside the set returns `"L" + number`, so `label(7)` is `"L7"`.

## Defaults that are decisions

- **Levels outside the enumeration remain legal.** The set is a vocabulary, not a validator: a call site may pass a plain number, and `label` is written so an unnamed level still renders. Restricting the scale would have broken existing call sites for no gain.
- **`-1` is a level, not a flag.** `LogOnly` is what makes `vprintf(-1,…)` the "record it but do not bother the operator" level — [`eplog.sink.Console.accepts`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/Console.m) drops anything below zero before it consults `GVerbosity` at all, and `epsych.SelfTest` relies on that.
- **The two destinations read the same scale but different globals.** `GVerbosity` gates the command window and defaults to `1`; `GLogVerbosity` gates the error log and defaults to `Inf`, so by default **every** level is written to `.error_logs` no matter how quiet the console is. Both are interpreted in one place, [`eplog.isEnabled`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/isEnabled.m).
- **A level is a ceiling, not a selector.** A record is wanted when `rec.Level <= v`, so raising a global adds detail rather than swapping which messages appear.

## Usage

```matlab
vprintf(eplog.Level.Info, 'Session started')
vprintf(eplog.Level.Trace, 'trial %d dispatched', n)

eplog.Level.label(2)      % "Debug"
eplog.Level.label(7)      % "L7"
```

Choosing what reaches which destination:

```matlab
global GVerbosity GLogVerbosity
GVerbosity    = 0;     % near-silent command window
GLogVerbosity = Inf;   % (the default) the log still keeps every message
```

> **Performance.** At the default `GLogVerbosity` the gate never suppresses anything, so a level-4 trace in the trial loop costs a full record and a file write (~200 µs) rather than ~4 µs. On a rig where that matters, set `GLogVerbosity` to a finite level — `3` keeps everything but per-trial traces — and the cheap suppressed path comes back. `eplog.sink.Sink.MaxLevel` caps one sink without touching either global.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] — what builds the record a level is stamped on
- [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]] · [[eplog.sink.Console Class Reference|eplog.sink.Console-Class-Reference]] · [[eplog.sink.FileSink Class Reference|eplog.sink.FileSink-Class-Reference]]
- [[Programmers-Toolkit]] · [[Contributing-and-Conventions]] — the messaging convention every call site follows
- Source: [`vprintf`](https://github.com/dstolz/epsych2/blob/master/helpers/vprintf.m), [`visenabled`](https://github.com/dstolz/epsych2/blob/master/helpers/visenabled.m), [`eplog.isEnabled`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/isEnabled.m)
- Repo docs: [eplog_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/eplog/eplog_Logging.md), [helpers_vprintf.md](https://github.com/dstolz/epsych2/blob/master/documentation/helpers/helpers_vprintf.md)
