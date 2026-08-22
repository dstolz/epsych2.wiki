# `eplog.Logger` Class Reference

The session-wide log dispatcher behind `vprintf`: it turns one call into one record and hands that record to every configured sink — [obj/+eplog/@Logger/Logger.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%40Logger/Logger.m).

This page is the class card. **Almost nothing should call this class directly** — [`vprintf`](https://github.com/dstolz/epsych2/blob/master/helpers/vprintf.m) is the front door, and it is the only logging API most code needs. Reach for `eplog.Logger` when you need to know *where* the log is, make it durable, or add a destination. For the developer-facing summary see [[Programmers-Toolkit]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [The path a message takes](#the-path-a-message-takes)
- [Properties](#properties)
- [Methods](#methods)
- [The record](#the-record)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Caller attribution — the one real trap](#caller-attribution--the-one-real-trap)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Logger {
        +Enabled
        +Sinks
        +LogFile
        +instance(cmd)$
        +emit(level, red, msg, args)
        +log(rec)
        +flush()
        +close()
        +addSink(s)
        +removeSink(s)
        +sinkOfType(cls)
    }

    class Sink {
        <<abstract>>
        +Enabled
        +MaxLevel
        +write(rec)*
        +accepts(rec)
    }

    class Console {
        +ShowTimestamp
        +Stream
    }

    class FileSink {
        <<abstract>>
        +Dir
        +BaseName
        +PerProcess
        +FlushLevel
        +Path
        +Failed
        +expectedPath()
        +reset()
    }

    class TextFile
    class JsonLines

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

    Logger "1" o-- "1..*" Sink : Sinks
    Sink <|-- Console
    Sink <|-- FileSink
    FileSink <|-- TextFile
    FileSink <|-- JsonLines
    Logger ..> record : emit builds one per message
    Sink ..> record : write consumes one

    note for Logger "One per MATLAB session, reached through instance(). Nothing on the message path throws — EPsych logs from inside catch blocks."
```

Everything above is in the `eplog` package, the four sinks in `eplog.sink`; the diagram drops the prefixes. `record` is not a class — it is the plain struct built by [`eplog.record`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/record.m), drawn here because it is the contract between the logger and every sink.

## The path a message takes

```text
vprintf(level,[red],msg,values...)                      EPsych call sites
stimgen.util.vprintf(...) -> stimbridge.LogBridge.emit  stimgen call sites
  └─ eplog.isEnabled(level,'any')   gate — a message no destination wants stops here
       └─ eplog.Logger.instance()
            ├─ eplog.format / eplog.formatException   text, once
            ├─ eplog.callerFrame                      who logged it
            ├─ eplog.record                           one struct
            └─ sink.write(rec) for each sink, each gating on its own level
```

**Verbosity filtering is not done in this class.** [`eplog.isEnabled`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/isEnabled.m) gates before a logger is even fetched, and it is the only interpreter of the two globals: `GVerbosity` for the command window (default `1`) and `GLogVerbosity` for the error log (default `Inf` — log everything). That gate answers for the session as a whole — "would this reach **any** destination" — so each sink applies its own level again in `accepts(rec)`. The two are decoupled deliberately: a quiet command window no longer costs the record of what happened.

## Inheritance

`classdef Logger < handle` — reference semantics, so every call site reaches the same dispatcher and the same open file handle.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Enabled` | `(1,1) logical = true` | Master switch. `emit` returns immediately when false; sinks are not consulted |
| `Sinks` | `(1,:) cell`, `SetAccess = protected` | The destinations, in dispatch order. Default `{eplog.sink.Console(), eplog.sink.TextFile()}` |
| `LogFile` | `Dependent`, `SetAccess = private` | Path of the first `eplog.sink.FileSink`'s **next** file, or `''` when no file sink is attached |

`LogFile` reads `expectedPath()`, not `Path`. `Path` names the file currently open, which is empty before the first record and stale on a rig left running past midnight; consumers that offer to open "the current log" — RunExpt's Help ▸ Diagnostics, the self-test window's *Open Log* button, self-test check A4 — want today's file whether or not anything has been written to it yet.

## Methods

| Method | Role |
|---|---|
| `instance()` | **Static.** The session logger, constructed on first call |
| `instance('-reset')` | **Static.** Close, delete, and rebuild it — the way back to default sinks |
| `Logger(sinks)` | Constructor. Omitting `sinks` gives console + daily text file |
| `emit(level, red, msg, args)` | Build one record from a `vprintf`-style call and dispatch it |
| `log(rec)` | Dispatch an already-built record — the entry point for a bridge that formats its own text |
| `flush()` | Ask every sink to make what it has written durable |
| `close()` | Release every sink's resources. Also called from `delete` |
| `addSink(s)` | Append a destination. Validated `(1,1) eplog.sink.Sink` |
| `removeSink(s)` | Remove it and close it |
| `sinkOfType(cls)` | First sink `isa(cls)`, else `[]` — how you reach the file sink to read `Path` or call `reset()` |

`emit` does the work: it takes the clock, renders the text (through `eplog.formatException` when `msg` is an `MException` or any struct carrying `.message`, otherwise through `eplog.format`), resolves the caller frame, and builds the record. Its entire body sits inside a `try`; a failure there prints one line on stderr and the message is dropped.

## The record

Every sink reads the same struct. The fields are the sink contract, so a custom sink can rely on all of them being present:

| Field | Meaning |
|---|---|
| `Clock` | `clock` vector `[y mo d h mi s]` the event was raised |
| `Stamp` | `'HH:mm:ss.SSS'` rendering of `Clock`, formatted **once** and shared by every sink |
| `Level` | Verbosity level, always a scalar double |
| `Red` | True to route console output to stderr |
| `Text` | Fully formatted message, no trailing newline |
| `Caller` | Name of the function that called `vprintf` |
| `Line` | Line number within it |
| `File` | Full path of that function's file |
| `Identifier` | Error identifier when the event came from an exception, else `''` |
| `Stack` | Exception stack, an empty `struct('file',{},'name',{},'line',{})` otherwise |

`Level` is normalized in `eplog.record`, not in the sinks. A malformed level — `vprintf('oops','bad level')` — is recorded as `0` rather than passed through: as a char it made `rec.Level <= X` return an *array* and took a sink's whole `&&` chain down with it. Critical is the loud end of the scale, which matches `eplog.isEnabled` letting a malformed call site through rather than silencing it forever.

## Defaults that are decisions

- **Default sinks are console + daily text file.** Structured logging is opt-in: `L.addSink(eplog.sink.JsonLines())`. Nothing writes a `.jsonl` unless someone asked for one.
- **Filtering is not here.** `emit` does not consult a level at all — the gate ran before `instance()` was fetched, and each sink re-gates for its own destination. Adding a level test to this class would give the package a third opinion about verbosity.
- **`clock`, not `datetime('now')`.** The Code Analyzer prefers `datetime`, but rendering one to `'HH:mm:ss.SSS'` costs ~275 µs against ~1 µs for `eplog.stamp` on a clock vector, and this runs on every emitted message.
- **The record is a plain struct, not a class.** Sinks read six or seven fields per record, and `classdef` property access costs roughly 5–10 µs per read against ~0.1 µs for a struct field — enough, across the console and file sinks, to dominate the whole logging path.
- **One broken sink must not stop the others.** `log` wraps each `write` in its own `try`: the failure is reported on stderr, the remaining sinks still receive the record, and it never propagates into the caller's `catch` block — which is usually reporting something more important.
- **Nothing on the message path throws.** EPsych logs from inside `catch` blocks, and an exception raised while reporting an exception replaces the failure the operator actually needed to see. The last resort in `emit` is `fprintf(2,'eplog: dropped a log message (…)')`. The one deliberate exception in the package is [`eplog.setLogDir`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/setLogDir.m), which *is* configuration: a rejected setting must be visible to the operator typing it.
- **`LogFile` names where the next record will land**, not where the last one went. Never rebuild that path by hand: the directory is overridable per rig and the file rotates daily. Call `flush()` first if something is about to open it.
- **Format policy lives in [`eplog.format`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/format.m), and it is the rule to remember:** with values the message is a `printf` format string; **with no values it is literal text**. Nothing is interpreted, so `'C:\new\data.mat'` and `'ffmpeg reported 90% at frame 12'` survive intact — runtime-built strings are exactly the ones carrying stray `%` and Windows backslashes. Trailing newlines are stripped; the sinks add their own line ending.
- **An exception becomes ONE record, attributed to the catch site.** [`eplog.formatException`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/formatException.m) accepts an `MException`, a `lasterror`-style struct such as `RUNTIME.ERROR`, or a timer `ErrorFcn` event (which names its identifier `messageID`), and folds the identifier, message, stack and any nested causes into one multi-line `Text`. The previous implementation recursed into `vprintf` once per frame, which made `dbstack` report `vprintf` itself as the caller — so every `catch ME; vprintf(0,1,ME); end` site lost the location that mattered.

## Caller attribution — the one real trap

[`eplog.callerFrame`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/callerFrame.m) fills `rec.Caller`, `rec.Line` and `rec.File` by walking `dbstack` and returning the **first frame belonging to neither the `+eplog` package nor `vprintf` itself**. Scanning by filename rather than by a fixed frame index is what makes the depth irrelevant — the old logger hardcoded index 3 and mis-attributed exception logging, call sites inside anonymous functions or `cellfun` bodies, and anything typed at the command window.

The skip list is three markers: the `+eplog` package path, `vprintf.m`, and `LogBridge.m`. That last one is the standing warning:

> ⚠️ **A new wrapper in the call chain must be added to `callerFrame`'s skip list, or it silently claims every message routed through it.** [[stimbridge.LogBridge|stimbridge.LogBridge-Class-Reference]] sits between `stimgen.util.vprintf` and `Logger.emit`; without its marker all of stimgen's call sites would be attributed to `LogBridge.emit` at one fixed line — the whole caller column, lost, with nothing failing.

When every frame belongs to the logger — a call typed at the command window — the outermost logger frame is reported rather than nothing.

## Usage

Naming and opening the current log:

```matlab
L = eplog.Logger.instance();
L.flush();          % the file sink buffers; MATLAB has no fflush
disp(L.LogFile)     % today's file, even before a record has been written
```

Adding a structured destination beside the human-readable one:

```matlab
L = eplog.Logger.instance();
L.addSink(eplog.sink.JsonLines());

lines = strsplit(strtrim(fileread(L.sinkOfType('eplog.sink.JsonLines').Path)),newline);
recs  = cellfun(@jsondecode,lines);
errs  = recs([recs.level] == 0);
```

Clearing a latched file-open failure, and getting back to a default configuration:

```matlab
L.sinkOfType('eplog.sink.FileSink').reset();
eplog.Logger.instance('-reset');
```

Everything else goes through the front door:

```matlab
vprintf(1,'box %d of %d',i,n);           % with values: a format string
vprintf(0,1,'C:\new\data.mat is gone');  % no values: literal, red

try
    ...
catch ME
    vprintf(0,1,ME)                      % one record, attributed here
end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[eplog.Level Class Reference|eplog.Level-Class-Reference]] — the named levels
- [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]] — the destination contract · [[Console|eplog.sink.Console-Class-Reference]] · [[FileSink|eplog.sink.FileSink-Class-Reference]] · [[TextFile|eplog.sink.TextFile-Class-Reference]] · [[JsonLines|eplog.sink.JsonLines-Class-Reference]]
- [[stimbridge.LogBridge Class Reference|stimbridge.LogBridge-Class-Reference]] — how stimgen's messages arrive here
- [[Programmers-Toolkit]] · [[Troubleshooting]] · [[RunExpt-SelfTest]] — check A4 verifies logging reaches disk
- Repo docs: [eplog_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/eplog/eplog_Logging.md), [helpers_vprintf.md](https://github.com/dstolz/epsych2/blob/master/documentation/helpers/helpers_vprintf.md)
