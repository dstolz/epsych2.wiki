# `eplog.sink.JsonLines` Class Reference

The structured daily log — one JSON object per line, so a session can be queried instead of read: [obj/+eplog/+sink/JsonLines.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/JsonLines.m).

This page is the class card. It is **off by default**; add it to the logger when you want to filter or group a session's messages. Everything about the file's lifecycle belongs to its superclass, [[eplog.sink.FileSink|eplog.sink.FileSink-Class-Reference]]. For the package as a whole, read [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] and the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction TB

    class Sink {
        <<abstract>>
        +Enabled
        +MaxLevel
        +accepts(rec)
    }

    class FileSink {
        <<abstract>>
        +Dir
        +BaseName
        +PerProcess
        +FlushLevel
        +Path
        +Failed
        +write(rec)
        +expectedPath()
        +flush()
        +reset()
    }

    class TextFile

    class JsonLines {
        #formatLine(rec)
        #extension()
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

    Sink <|-- FileSink
    FileSink <|-- TextFile
    FileSink <|-- JsonLines
    JsonLines ..> record : serializes every field

    note for JsonLines "Opt-in. The one sink that writes the WHOLE record, including the exception stack."
```

The sinks are in the `eplog.sink` package; the diagram drops the prefix. `record` is the plain struct built by [`eplog.record`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/record.m).

## Inheritance

`classdef JsonLines < eplog.sink.FileSink`. The constructor forwards an optional `logDir`; the two overridden methods are the two the parent declares abstract.

| Member | Returns |
|---|---|
| `formatLine(rec)` | One `jsonencode` object plus a newline |
| `extension()` | `'.jsonl'` |

Everything else — `Dir`, `BaseName`, `PerProcess`, `FlushLevel`, `Path`, `Failed`, `write`, `expectedPath`, `flush`, `close`, `reset`, and the `GLogVerbosity` gate in `accepts` — is inherited unchanged.

## What each line carries

| Field | From the record | Note |
|---|---|---|
| `time` | `Clock` + `Stamp` | ISO-ish `yyyy-MM-ddTHH:mm:ss.SSS`, built from the clock vector and the already-rendered stamp |
| `level` | `Level` | numeric |
| `levelName` | `eplog.Level.label(Level)` | `"Debug"`, or `"L7"` for a level with no member |
| `red` | `Red` | logical |
| `caller`, `line`, `file` | `Caller`, `Line`, `File` | the call site, resolved by `eplog.callerFrame` |
| `identifier` | `Identifier` | error identifier, `''` for an ordinary message |
| `message` | `Text` | the formatted message |
| `stack` | `Stack` | present **only** for exceptions: an array of `{name, line, file}` |

## Defaults that are decisions

- **Off by default.** Nothing writes a `.jsonl` unless someone asked for one — `L.addSink(eplog.sink.JsonLines())`. A second file per session is a cost, and the human-readable log is what an operator opens.
- **It writes the whole record, stack included.** That is the difference from [[TextFile|eplog.sink.TextFile-Class-Reference]] and the reason both exist: the text format is free to keep changing shape because nothing parses it, and this one is the format that is parsed. Filtering or grouping a session should never mean scraping the human-readable log.
- **A record must never be able to take the logger down.** `formatLine` wraps `jsonencode` in a `try`; an unencodable record is replaced by a minimal object carrying the stamp, the level, and `error: unencodable record: …`. A line is lost, the session is not.
- **The `.jsonl` shares the daily filename and directory** with the text log — same `BaseName`, same rotation, same `PerProcess` behaviour, only the extension differs. One day's session is one pair of files, found the same way.
- **It is gated by `GLogVerbosity` like any file sink**, so by default it records everything. Cap this destination alone with `MaxLevel` when the structured copy should be coarser than the text one.

## Usage

Adding it, and reading it back:

```matlab
L = eplog.Logger.instance();
L.addSink(eplog.sink.JsonLines());   % structured log beside the human one

L.flush();
lines = strsplit(strtrim(fileread(L.sinkOfType('eplog.sink.JsonLines').Path)),newline);
recs  = cellfun(@jsondecode,lines);

errs  = recs([recs.level] == 0);              % everything critical
mine  = recs(strcmp({recs.caller},'ep_TimerFcn_RunTime'));
```

A coarser structured copy than the text log:

```matlab
j = eplog.sink.JsonLines();
j.MaxLevel = 1;          % skip debug and trace in this destination only
L.addSink(j);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[eplog.sink.FileSink Class Reference|eplog.sink.FileSink-Class-Reference]] — rotation, flush, recovery, latching, and where the file lives
- [[eplog.sink.TextFile Class Reference|eplog.sink.TextFile-Class-Reference]] — the human-readable sibling
- [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]] · [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] · [[eplog.Level Class Reference|eplog.Level-Class-Reference]]
- [[Troubleshooting]] · [[Programmers-Toolkit]]
- Repo doc: [eplog_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/eplog/eplog_Logging.md)
