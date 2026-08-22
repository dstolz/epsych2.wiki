# `eplog.sink.Sink` Class Reference

The abstract destination for log records — a sink receives fully formatted records and is responsible only for getting them somewhere: [obj/+eplog/+sink/Sink.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/Sink.m).

This page is the class card — what a subclass must define, and why every sink filters a second time. For the package as a whole, read [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [What a subclass must define](#what-a-subclass-must-define)
- [Properties](#properties)
- [Methods](#methods)
- [Why a sink filters again](#why-a-sink-filters-again)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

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

    class Logger {
        +Sinks
        +log(rec)
        +addSink(s)
        +removeSink(s)
        +sinkOfType(cls)
    }

    class record {
        <<struct>>
        Clock
        Stamp
        Level
        Red
        Text
        Caller
        Line
        File
        Identifier
        Stack
    }

    Logger "1" o-- "1..*" Sink : Sinks, dispatched in order
    Sink ..> record : write consumes one

    note for Sink "handle class. write must start by consulting accepts — the logger gate answers for the session as a whole, not for this destination."
```

`Sink` is `eplog.sink.Sink` and `Logger` is `eplog.Logger`; the diagram drops the prefixes. `record` is the plain struct built by [`eplog.record`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/record.m).

The shipped hierarchy is two levels deep, because the two file sinks share a whole lifecycle — rotation, flush, handle recovery, failure latching — and differ only in how one record renders:

```mermaid
classDiagram
    direction TB

    class Sink {
        <<abstract>>
    }
    class FileSink {
        <<abstract>>
    }

    Sink <|-- Console
    Sink <|-- FileSink
    FileSink <|-- TextFile
    FileSink <|-- JsonLines
```

| Subclass | Destination | Gated by | Default |
|---|---|---|---|
| [[Console|eplog.sink.Console-Class-Reference]] | MATLAB command window | `GVerbosity` | attached |
| [[FileSink|eplog.sink.FileSink-Class-Reference]] | abstract — daily-file lifecycle | `GLogVerbosity` | — |
| [[TextFile|eplog.sink.TextFile-Class-Reference]] | `.error_logs/error_log_ddmmmyyyy.txt` | `GLogVerbosity` | attached |
| [[JsonLines|eplog.sink.JsonLines-Class-Reference]] | `.error_logs/error_log_ddmmmyyyy.jsonl` | `GLogVerbosity` | opt-in |

## What a subclass must define

| Member | Kind | Contract |
|---|---|---|
| `write(obj, rec)` | method, `Abstract` | Emit one record. **Must start by consulting `accepts(rec)`** and return without writing when it says no |

That is the whole abstract surface. `flush()` and `close()` are concrete no-ops, so a sink with nothing to make durable and nothing to release implements one method. `accepts` is concrete too and is meant to be *extended* rather than replaced — a subclass calls the superclass form and adds the gate for its own destination.

A sink writing to a daily file should subclass [[eplog.sink.FileSink|eplog.sink.FileSink-Class-Reference]] instead, which supplies `write` and asks for `formatLine` and `extension`.

## Properties

| Property | Type | Role |
|---|---|---|
| `Enabled` | `(1,1) logical = true` | Master switch for **this** sink. Turning one off leaves the others dispatching |
| `MaxLevel` | `(1,1) double = Inf` | Sink-local ceiling, applied on top of the global gate. `Inf` means no ceiling of its own |

`MaxLevel` is the way to cap one destination without touching either global — a `JsonLines` sink kept at `MaxLevel = 1` records the session's shape without its per-trial traces, while the text log keeps everything.

## Methods

| Method | Role |
|---|---|
| `write(rec)` | **Abstract.** Emit one record |
| `accepts(rec)` | `Enabled && rec.Level <= MaxLevel`. Subclasses extend it with their destination's gate |
| `flush()` | No-op. Override to make previously written records durable |
| `close()` | No-op. Override to release resources |

## Why a sink filters again

[`eplog.isEnabled`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/isEnabled.m) runs before the logger is even fetched, but it answers for the session as a whole: *would this record reach **any** destination*. It cannot decide for an individual sink, because the command window and the error log now have separate levels — `GVerbosity` (default `1`) and `GLogVerbosity` (default `Inf`).

So the same function is asked again, per destination, inside each sink's `accepts`:

```matlab
% eplog.sink.Console
tf = accepts@eplog.sink.Sink(obj,rec) && rec.Level >= 0 && eplog.isEnabled(rec.Level,'console');

% eplog.sink.FileSink
tf = accepts@eplog.sink.Sink(obj,rec) && ~obj.Failed && eplog.isEnabled(rec.Level,'log');
```

With the default `GLogVerbosity` the log wants everything, so a record above the console level still arrives at the console sink — and is dropped **there**, which is exactly the point: a quiet command window no longer costs the record of what happened.

## Defaults that are decisions

- **`MaxLevel = Inf` — no sink-local ceiling.** The globals are the operator's control; a sink that quietly capped them would make verbosity settings look broken. `MaxLevel` exists for the case where one destination should differ, and is opt-in.
- **`accepts` is concrete, and `write` is the only abstract member.** A gate that a subclass had to reimplement would be a gate some subclass got wrong. Extending it is one line; forgetting to call it is a sink that ignores verbosity entirely.
- **`rec.Level` is guaranteed a scalar double**, normalized in `eplog.record`, so these tests stay scalar even for a malformed call site. Before that normalization a char level made `rec.Level <= MaxLevel` return an array and took the whole `&&` chain down with it.
- **A sink that throws is contained by the logger.** `eplog.Logger.log` wraps each `write` in its own `try`, reports the failure once on stderr, and carries on to the remaining sinks — the caller, usually inside a `catch` block reporting something more important, never sees it. That containment is what lets a sink be written without defensive plumbing, not a licence to throw.
- **Sinks are dispatched in `Sinks` order**, and the record is shared, not copied per sink — `rec.Stamp` is rendered once by the logger for exactly this reason. A sink must therefore treat the record as read-only.

## Usage

A minimal custom sink — everything that is not `write` is inherited:

```matlab
classdef Memory < eplog.sink.Sink
    properties (SetAccess = protected)
        Records = struct('Stamp',{},'Level',{},'Text',{})
    end
    methods
        function write(obj,rec)
            if ~obj.accepts(rec), return; end
            obj.Records(end+1) = struct('Stamp',rec.Stamp, ...
                                        'Level',rec.Level, ...
                                        'Text', rec.Text);
        end
    end
end
```

Attaching it, capping it, and taking it away again:

```matlab
L = eplog.Logger.instance();
m = Memory();
m.MaxLevel = 1;            % this destination keeps info and critical only
L.addSink(m);

vprintf(1,'hello')
disp({m.Records.Text})

L.removeSink(m);           % removed and closed
```

Adding a gate of your own is an extension, never a replacement:

```matlab
function tf = accepts(obj,rec)
    tf = accepts@eplog.sink.Sink(obj,rec) && ~isempty(rec.Identifier);   % exceptions only
end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] — what dispatches to a sink, and the record's fields
- [[eplog.sink.Console Class Reference|eplog.sink.Console-Class-Reference]] · [[eplog.sink.FileSink Class Reference|eplog.sink.FileSink-Class-Reference]] · [[eplog.sink.TextFile Class Reference|eplog.sink.TextFile-Class-Reference]] · [[eplog.sink.JsonLines Class Reference|eplog.sink.JsonLines-Class-Reference]]
- [[eplog.Level Class Reference|eplog.Level-Class-Reference]] — the scale `MaxLevel` is on
- [[Programmers-Toolkit]] · [[Contributing-and-Conventions]]
- Repo doc: [eplog_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/eplog/eplog_Logging.md)
