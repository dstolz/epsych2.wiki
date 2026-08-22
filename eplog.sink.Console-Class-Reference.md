# `eplog.sink.Console` Class Reference

The sink that writes log records to the MATLAB command window, and the one place `GVerbosity` is applied: [obj/+eplog/+sink/Console.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/Console.m).

This page is the class card. For the destination contract it implements, read [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]]; for the package as a whole, [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] and the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class Sink {
        <<abstract>>
        +Enabled
        +MaxLevel
        +write(rec)*
        +accepts(rec)
        +flush()
        +close()
    }

    class Console {
        +ShowTimestamp
        +Stream
        +accepts(rec)
        +write(rec)
    }

    class Logger {
        +Sinks
    }

    Sink <|-- Console
    Logger "1" o-- "1" Console : attached by default

    note for Console "The only sink that reads GVerbosity. Records below level 0 are log-only and never reach it."
```

`Console` and `Sink` are in `eplog.sink`, `Logger` in `eplog`; the diagram drops the prefixes.

## Inheritance

`classdef Console < eplog.sink.Sink`. It inherits `Enabled` and `MaxLevel`, overrides `accepts` to add the console gate, and implements `write`. `flush` and `close` stay the inherited no-ops — there is nothing to make durable and nothing to release.

## Properties

| Property | Type | Role |
|---|---|---|
| `ShowTimestamp` | `(1,1) logical = true` | Prefix each line with `HH:mm:ss.SSS` |
| `Stream` | `(1,1) double = 1` | `1` for stdout, `2` for stderr. **A red record always uses `2` regardless** |

## Methods

| Method | Role |
|---|---|
| `accepts(rec)` | The base gate, plus `rec.Level >= 0`, plus `eplog.isEnabled(rec.Level,'console')` |
| `write(rec)` | Print one line, `'%s'` throughout — `rec.Text` is finished text, never a format |

Output is byte-for-byte what `vprintf` has always produced:

```text
18:51:35.958: This is a level 2 message
```

## Defaults that are decisions

- **This is where `GVerbosity` is applied.** The logger's own gate ([`eplog.isEnabled`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/isEnabled.m) with `'any'`) asks only whether a record is wanted *anywhere*, and the error log wants everything by default — so a record above the console level still arrives here and is dropped **here**. That is what decouples a readable command window from the record of what happened.
- **A negative level never reaches the console.** `accepts` tests `rec.Level >= 0` before it consults `GVerbosity` at all, which is what makes `vprintf(-1,…)` the "record it but do not bother the operator" level that `epsych.SelfTest` relies on. It is a property of the level, not of the verbosity setting: no value of `GVerbosity` brings a `LogOnly` record to the screen.
- **`Red` overrides `Stream`.** A record flagged red goes to `fid = 2` whatever `Stream` says, so a critical message is coloured in the command window even on a sink deliberately pointed at stdout.
- **`'%s'` throughout.** `rec.Text` was already rendered by [`eplog.format`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/format.m); printing it as a format string a second time would reinterpret the `%` and backslashes that the no-values literal path exists to protect.
- **The line shape is fixed, not configurable beyond the timestamp.** It is what every existing rig log and every screenshot in the documentation shows; `ShowTimestamp = false` is the one supported deviation.

## Usage

The console sink is attached by default — `eplog.Logger()` with no arguments builds `{Console, TextFile}` — so ordinary code never constructs one. Reach for it to change what the command window does:

```matlab
L = eplog.Logger.instance();
c = L.sinkOfType('eplog.sink.Console');

c.ShowTimestamp = false;   % bare messages
c.MaxLevel      = 1;       % cap the console without touching GVerbosity
c.Enabled       = false;   % silence the command window; the log is unaffected
```

Turning the console down globally, which is the usual way:

```matlab
global GVerbosity
GVerbosity = 0;            % critical only on screen
disp(eplog.isEnabled(2,'console'))   % false
disp(eplog.isEnabled(2,'log'))       % true — still recorded
```

A second console sink pointed at stderr, for a wrapper that separates streams:

```matlab
c2 = eplog.sink.Console();
c2.Stream = 2;
eplog.Logger.instance().addSink(c2);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]] — the base class and the `accepts` contract
- [[eplog.sink.TextFile Class Reference|eplog.sink.TextFile-Class-Reference]] — the other default sink, gated by `GLogVerbosity`
- [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] · [[eplog.Level Class Reference|eplog.Level-Class-Reference]]
- [[Programmers-Toolkit]] · [[Troubleshooting]]
- Repo docs: [eplog_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/eplog/eplog_Logging.md), [helpers_vprintf.md](https://github.com/dstolz/epsych2/blob/master/documentation/helpers/helpers_vprintf.md)
