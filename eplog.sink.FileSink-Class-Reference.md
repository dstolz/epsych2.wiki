# `eplog.sink.FileSink` Class Reference

The abstract sink that owns the daily log file — rotation, flushing, handle recovery, and failure latching: [obj/+eplog/+sink/FileSink.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/FileSink.m).

This page is the class card. Its two concrete subclasses differ only in how one record renders: [[TextFile|eplog.sink.TextFile-Class-Reference]] and [[JsonLines|eplog.sink.JsonLines-Class-Reference]]. For the destination contract above it, read [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [What a subclass must define](#what-a-subclass-must-define)
- [Properties](#properties)
- [Methods](#methods)
- [Where the file lives](#where-the-file-lives)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Sink {
        <<abstract>>
        +Enabled
        +MaxLevel
        +write(rec)*
        +accepts(rec)
        +flush()
        +close()
    }

    class FileSink {
        <<abstract>>
        +Dir
        +BaseName
        +PerProcess
        +FlushLevel
        +Path
        +Fid
        +Failed
        +accepts(rec)
        +write(rec)
        +expectedPath()
        +flush()
        +close()
        +reset()
        #formatLine(rec)*
        #extension()*
        -ensureOpen_(c)
        -fileName_(c)
        -closeHandle_()
        -fail_(why)
    }

    class TextFile {
        #formatLine(rec)
        #extension()
    }

    class JsonLines {
        #formatLine(rec)
        #extension()
    }

    class defaultLogDir {
        <<function>>
    }

    Sink <|-- FileSink
    FileSink <|-- TextFile
    FileSink <|-- JsonLines
    FileSink ..> defaultLogDir : constructor default for Dir

    note for FileSink "One handle, trusted until a write fails. Rotation is three integer comparisons against the day the open file belongs to."
```

`Sink`, `FileSink`, `TextFile` and `JsonLines` are in `eplog.sink`; `defaultLogDir` is the function `eplog.defaultLogDir`. The diagram drops the prefixes. `*` marks an abstract member, `#` protected, `-` private.

## What a subclass must define

Two protected methods, and nothing else. The whole file lifecycle is inherited.

| Member | Kind | Contract |
|---|---|---|
| `formatLine(obj, rec)` | method, `Abstract`, `protected` | Return the record as `char`, **including its own line ending** |
| `extension(obj)` | method, `Abstract`, `protected` | The filename extension, e.g. `'.txt'` |

`write` is implemented here, so a subclass does not re-derive the accept test, the open-on-demand, the retry, or the auto-flush. That is the reason `FileSink` exists between `Sink` and the two concrete file sinks: everything except the rendering of one line was identical.

## Properties

| Property | Type | Role |
|---|---|---|
| `Dir` | `(1,:) char = ''` | Directory holding the log files. The constructor fills it from `eplog.defaultLogDir()` when not given one |
| `BaseName` | `(1,:) char = 'error_log'` | Filename stem before the date |
| `PerProcess` | `(1,1) logical = false` | Include the process id in the filename |
| `FlushLevel` | `(1,1) double = 0` | Flush automatically after any record at or below this level |
| `Path` | `(1,:) char`, `SetAccess = protected` | The file **currently open** — empty before the first record |
| `Fid` | `(1,1) double = -1`, `SetAccess = protected` | The open file identifier, `-1` when closed |
| `Failed` | `(1,1) logical = false`, `SetAccess = protected` | True once opening failed and this sink gave up. Cleared by `reset()` |

## Methods

| Method | Role |
|---|---|
| `FileSink(logDir)` | Constructor. Omitting `logDir` uses `eplog.defaultLogDir()` |
| `accepts(rec)` | The base gate, plus `~Failed`, plus `eplog.isEnabled(rec.Level,'log')` |
| `write(rec)` | Accept, open if needed, write the formatted line, retry once on failure, auto-flush at or below `FlushLevel` |
| `expectedPath()` | Where the **next** record will be written — today's file, whether or not anything has been written to it |
| `flush()` | Close and reopen in append mode |
| `close()` | Close the handle and forget the day |
| `reset()` | Clear a latched open failure and try again on the next record |

`Path` versus `expectedPath()` is the distinction that matters to callers: `Path` is empty before the first record and stale on a rig left running past midnight, so consumers that offer to open "the current log" — RunExpt's Help ▸ Diagnostics, the self-test window's *Open Log* button, self-test check A4 — go through `expectedPath()`. [`eplog.Logger.LogFile`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%40Logger/Logger.m) is that call, and is the API to use.

## Where the file lives

```text
<epsych root>/.error_logs/error_log_ddmmmyyyy.txt
```

Three functions decide the directory, in this order:

| Function | Answers |
|---|---|
| [`eplog.defaultLogDir`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/defaultLogDir.m) | The directory in force: `getpref('eplog','LogDir')` if set and **absolute**, else the built-in |
| [`eplog.builtinLogDir`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/builtinLogDir.m) | The built-in alone, `<epsych root>/.error_logs`, ignoring any override — what the Customize dialog shows as placeholder text |
| [`eplog.setLogDir`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/setLogDir.m) | Change it, persist it, **and re-point the live sinks** |

A file sink captures `Dir` at construction, so a bare `setpref` would not take effect until the next `eplog.Logger.instance('-reset')`. `setLogDir` calls `reset()` and reassigns `Dir` on every live `FileSink`, which is also what makes moving the logs off an unwritable share restore logging immediately. A **relative** override is discarded rather than resolved against `cd`: it would follow the working directory, and "Open Current Error Log" would point at whichever copy happened to be current.

The date portion is [`eplog.dateTag`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/dateTag.m), `ddMMMyyyy`. It must keep matching what EPsych has always written, because several consumers build the same name to find the file.

## Defaults that are decisions

Every one of these replaced something in the old `logmessage` subfunction that was costing time or hiding a failure.

- **Rotation is three integer comparisons**, against the `[year month day]` the open file belongs to. The old code formatted the date to text on **every** message purely to `strcmp` it against the previous day.
- **No per-message `ftell` probe.** The handle is trusted until a write actually fails. Before that write, `ensureOpen_` confirms with `fopen(fid)` — ~1 µs, returns `''` for a dead fid — which subsumes the old probe and additionally catches a fid that was closed and *reused for a different file*, a case that would otherwise send log lines into someone else's output.
- **A failed write is retried once**, after closing and reopening, so a transient failure costs one line rather than the rest of the session.
- **`fopen` failure latches.** `Failed` is set, the reason is printed **once** on stderr, and this sink stops trying. The old code left the fid at `-1`, so every later message silently retried `epsych_path` + `isfolder` + `mkdir` + `fopen`, forever. Clear it deliberately with `reset()`.
- **`flush()` closes and reopens in append mode**, because MATLAB exposes no `fflush` — and a buffered tail is exactly what gets lost in the crash the log exists to explain.
- **`FlushLevel = 0` — critical records flush themselves.** Everything else rides the buffer, which is what keeps a per-trial trace affordable. EPsych additionally flushes at the end of a run, when a run ends in error, and when the session GUI closes.
- **`accepts` reads `GLogVerbosity`, not `GVerbosity`,** and that global defaults to `Inf`. Quieting the command window never quiets the record of what happened. Set it to a finite level on a rig where per-trial level-4 traces are too expensive to write.
- **`PerProcess = false`.** One repository, one file — which is what a person reading the log wants. Turn it on when several MATLAB instances share a repository and stop interleaving into a single file matters more.
- **The directory is created on demand, not at construction.** `ensureOpen_` calls `mkdir` on the first record; a sink that is attached but never written leaves nothing behind, and `defaultLogDir` / `builtinLogDir` are explicitly documented as not creating anything.

## Usage

Reaching the file sink and asking it where it writes:

```matlab
L  = eplog.Logger.instance();
fs = L.sinkOfType('eplog.sink.FileSink');

disp(fs.expectedPath())   % today's file, even before a record has been written
disp(L.LogFile)           % the same thing, and the API to prefer

L.flush();                % make the tail durable before something reads it
```

Recovering from an unwritable directory:

```matlab
fs.Failed                        % true — logging to file gave up
eplog.setLogDir('D:\rig_logs')   % creates it, re-points the live sinks, clears the latch
```

Separating two MATLAB instances that share this clone:

```matlab
fs.PerProcess = true;    % error_log_09Aug2026_pid12345.txt
```

Writing a new file format is two methods — see [[TextFile|eplog.sink.TextFile-Class-Reference]] for the shipped example:

```matlab
classdef Csv < eplog.sink.FileSink
    methods (Access = protected)
        function s = formatLine(~,rec)
            s = sprintf('%s,%d,%s,%d,"%s"\n', ...
                rec.Stamp, rec.Level, rec.Caller, rec.Line, rec.Text);
        end
        function e = extension(~)
            e = '.csv';
        end
    end
end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]] — the base contract and `accepts`
- [[eplog.sink.TextFile Class Reference|eplog.sink.TextFile-Class-Reference]] · [[eplog.sink.JsonLines Class Reference|eplog.sink.JsonLines-Class-Reference]] — the two concrete file sinks
- [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] — `LogFile`, `flush`, `sinkOfType`
- [[Troubleshooting]] · [[RunExpt-SelfTest]] — check A4 verifies logging reaches disk · [[RunExpt-GUI-Overview]]
- Repo doc: [eplog_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/eplog/eplog_Logging.md)
