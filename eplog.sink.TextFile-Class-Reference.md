# `eplog.sink.TextFile` Class Reference

The daily human-readable log file — the sink that writes `.error_logs/error_log_ddmmmyyyy.txt`: [obj/+eplog/+sink/TextFile.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/%2Bsink/TextFile.m).

This page is the class card. Everything about the file's lifecycle — rotation, flushing, recovery, latching — belongs to its superclass, [[eplog.sink.FileSink|eplog.sink.FileSink-Class-Reference]]; this class is the line format and nothing else. For the package as a whole, read [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]] and the repo doc linked at the bottom.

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

    class TextFile {
        #formatLine(rec)
        #extension()
    }

    class JsonLines

    Sink <|-- FileSink
    FileSink <|-- TextFile
    FileSink <|-- JsonLines

    note for TextFile "Adds only a line format. The filename and path are deliberately unchanged from every previous version of EPsych."
```

Everything above is in the `eplog.sink` package; the diagram drops the prefix. `#` marks a protected member.

## Inheritance

`classdef TextFile < eplog.sink.FileSink`. The constructor forwards an optional `logDir` and does nothing else; the two overridden methods are the two the parent declares abstract.

| Member | Returns |
|---|---|
| `formatLine(rec)` | The record as one line of `char`, terminated |
| `extension()` | `'.txt'` |

Everything else — `Dir`, `BaseName`, `PerProcess`, `FlushLevel`, `Path`, `Failed`, `write`, `expectedPath`, `flush`, `close`, `reset`, and the `GLogVerbosity` gate in `accepts` — is inherited unchanged. See [[eplog.sink.FileSink|eplog.sink.FileSink-Class-Reference]].

## The line format

```text
09:14:26.435,epsych_startup,80: EPsych Toolbox version 2
```

Comma-separated stamp, caller, and line number; then `: ` and the message. A multi-line record — an exception with its stack — keeps that header shape on its first line and **indents its continuation lines by four spaces**:

```text
18:51:35.958,onCloseRequest,42: epsych:hw:disconnectFailed: COM4 did not respond
    at hw.Teensy.disconnect (line 118) C:\src\epsych2\obj\+hw\@Teensy\Teensy.m
    at epsych.RunExpt.onCloseRequest (line 39) C:\src\epsych2\obj\+epsych\@RunExpt\onCloseRequest.m
  caused by:
    MATLAB:serialport:timeout: operation timed out
```

## Defaults that are decisions

- **The path and filename are deliberately unchanged.** RunExpt's *Open Current Error Log*, the self-test window's *Open Log* button and self-test check A4 all look for `.error_logs/error_log_<ddmmmyyyy>.txt`. That name is a contract with the consumers, not an implementation detail — which is why the date rendering lives in its own function, [`eplog.dateTag`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/dateTag.m).
- **One event stays visually one event.** Indenting a multi-line record's continuation lines, rather than repeating the timestamp per stack frame, is what keeps an exception readable as a single entry. It is the visible half of the decision in [`eplog.formatException`](https://github.com/dstolz/epsych2/blob/master/obj/%2Beplog/formatException.m) to make an exception **one** record.
- **Concatenation rather than `sprintf`.** This runs on every message, and `sprintf` costs roughly 18 µs here against 13 µs for a concat. The same reasoning gives small line numbers their own `char(48+v)` path.
- **Attached by default.** `eplog.Logger()` with no arguments builds `{Console, TextFile}`, so a fresh MATLAB session is already writing the daily log — logging is not something a rig has to be configured into.
- **The format is free to keep changing shape** precisely because nothing parses it. When a session needs to be *queried* rather than read, add [[JsonLines|eplog.sink.JsonLines-Class-Reference]] beside it rather than making this format machine-readable.

## Usage

Attached by default, so ordinary code never constructs one. Reach for it to inspect or reconfigure the log:

```matlab
L  = eplog.Logger.instance();
fs = L.sinkOfType('eplog.sink.TextFile');

disp(fs.expectedPath())   % today's file
disp(fs.Path)             % the file currently open, '' before the first record
```

A second text log somewhere else — a rig that mirrors its log to a share, keeping only what matters:

```matlab
t = eplog.sink.TextFile('D:\rig_logs');
t.BaseName = 'rig3';
t.MaxLevel = 1;                     % info and critical only in this copy
eplog.Logger.instance().addSink(t); % D:\rig_logs\rig3_09Aug2026.txt
```

Moving *the* log, rather than adding one, goes through `setLogDir` so the live sinks are re-pointed:

```matlab
eplog.setLogDir('D:\rig_logs')
eplog.setLogDir('')          % back to <epsych root>/.error_logs
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[eplog.sink.FileSink Class Reference|eplog.sink.FileSink-Class-Reference]] — rotation, flush, recovery, latching, and where the file lives
- [[eplog.sink.JsonLines Class Reference|eplog.sink.JsonLines-Class-Reference]] — the structured sibling
- [[eplog.sink.Sink Class Reference|eplog.sink.Sink-Class-Reference]] · [[eplog.Logger Class Reference|eplog.Logger-Class-Reference]]
- [[Troubleshooting]] · [[RunExpt-SelfTest]] · [[Programmers-Toolkit]]
- Repo doc: [eplog_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/eplog/eplog_Logging.md)
