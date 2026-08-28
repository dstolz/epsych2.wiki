# `stimbridge.LogBridge` Class Reference

The sink that routes stimgen's log messages into the EPsych session log, so one session leaves one log file rather than two: [obj/+stimbridge/LogBridge.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bstimbridge/LogBridge.m).

This page is the class card. For the seam as a whole, read [[Stimgen-Integration]]; for the logging stack it forwards into, [[Programmers-Toolkit]] and the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Inheritance](#inheritance)
- [Methods](#methods)
- [Installation](#installation)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class LogSink {
        <<abstract>>
        +emit(level, red, msg, args)*
        +isEnabled(level)
    }

    class LogBridge {
        +emit(level, red, msg, args)
        +isEnabled(level)
    }

    class Logger {
        +instance()$
        +emit(level, red, msg, args)
        +LogFile
        +addSink(sink)
    }

    class isEnabledFcn {
        +isEnabled(level, destination)$
    }

    class FileSink
    class Console

    LogSink <|-- LogBridge
    LogBridge ..> Logger : emit forwards to instance()
    LogBridge ..> isEnabledFcn : gate defers to
    Logger "1" o-- "1..*" FileSink : sinks
    Logger "1" o-- "0..*" Console : sinks

    note for LogBridge "Handle class, three lines of logic. The abstract emit was GIVEN the signature of granary Logger emit, so there is nothing to translate and nothing to keep in sync."
```

`LogSink` is `stimgen.LogSink`; `LogBridge` is in `stimbridge`; `Logger`, `isEnabledFcn` (`granary.isEnabled`), `FileSink`, and `Console` are in `granary`. `*` marks an abstract member, `$` a static one.

## Inheritance

```matlab
classdef LogBridge < stimgen.LogSink
```

stimgen ships its own logger so it can run standalone. Without this bridge, a StimPlayer or calibration failure was written to `fullfile(tempdir,'stimgen_error_logs')` and never reached `.error_logs/` — diagnosing one session meant opening two files. Installing the bridge makes stimgen **forward instead of writing**: same format policy, same sinks, same daily file.

> ⚠️ **A method added to `stimgen.LogSink` must be concrete, with a safe default**, or this class becomes unconstructable. `isEnabled` is the worked example: added concrete, deferring to stimgen's own gate, so a sink written before it kept working. `epsych.SelfTest` check A3 is the tripwire — see [[stimbridge.RuntimeHost|stimbridge.RuntimeHost-Class-Reference]].

## Methods

| Method | Behavior |
|---|---|
| `emit(level, red, msg, args)` | `granary.Logger.instance().emit(level, logical(red), msg, args)`. Nothing else |
| `isEnabled(level)` | `granary.isEnabled(level, 'any')` |

That is the whole class. `stimgen.LogSink.emit` was given the signature of `granary.Logger.emit` precisely so that the bridge is a pass-through with nothing to translate and nothing to keep in sync as either side changes.

## Installation

`epsych_startup` installs it, guarded:

```matlab
stimgen.util.logSink(stimbridge.LogBridge());   % done by epsych_startup
stimgen.util.logSink([]);                       % back to stimgen's own log
```

Three properties of that install are load-bearing:

- **It probes for `stimgen.LogSink`, never for `stimbridge.LogBridge`.** `LogBridge` derives from `stimgen.LogSink`, so under a stimgen pinned before the seam MATLAB cannot resolve its superclass and *merely naming the class* raises. `which` is used rather than `exist(...,'file')` because it is unambiguous for package members.
- **It is idempotent.** `epsych_startup` is routinely re-run; re-installing would discard a bridge that is working perfectly well, so an existing valid `LogBridge` is left in place.
- **Failure is not fatal.** The install sits in a `try`, and a failure logs at level 0 and continues — losing the bridge costs a unified log, not a working session.

Under an older pin, stimgen keeps writing to `fullfile(tempdir,'stimgen_error_logs')` and `epsych.SelfTest` check **A6** degrades to a warning naming that path. With the bridge installed, A6 proves the path end to end by round-tripping a marker through `stimgen.util.vprintf` and reading it back out of `.error_logs/`.

## Defaults that are decisions

The class comment names three things `emit` must **not** do, each with its own failure mode:

- **It must not cache the logger in a property.** `granary.Logger.instance('-reset')` deletes the logger — `epsych_startup` calls it on every run — and a cached handle then goes stale, so every stimgen message disappears into a caught error. `instance()` is a persistent read and costs nothing.
- **It must not call the `vprintf` façade.** That would re-run `granary.isEnabled`, which stimgen has already run, and add a stack frame `granary.callerFrame` would then have to skip.
- **It must not reformat, expand, or stringify `msg`.** An `MException` arrives *unexpanded* so that `emit` can make it ONE record carrying the identifier, stack, and nested causes, attributed to the catch site. Flattening it here would throw that away.

Two more:

- **The gate is `'any'`, not `'console'`.** The console and the log have separate levels (`GVerbosity` and `GLogVerbosity`, the latter defaulting to `Inf`), so a stimgen message the command window is too quiet for still reaches the error log. stimgen's own gate is single-destination and would otherwise drop it before this bridge ever saw it. Deferring here is also what makes `granary.isEnabled` the **single reader** of the verbosity globals across both code bases — stimgen inherits its repair of `NaN`/`Inf`/`[]`/non-scalar values for free, instead of two gates that can disagree about the same global.

- **`granary.callerFrame` knows about this file by name.** `LogBridge.m` is named in `granary.config`'s `FacadeFiles` — set by `epsych_startup` as `{'vprintf.m','LogBridge.m'}` — because the bridge sits between `stimgen.util.vprintf` and `granary.Logger.emit`. The package skips its own `+granary/` frames automatically; a host's wrappers it cannot guess, which is why the list is configuration rather than something the library hardcodes. Without that entry every one of stimgen's ~100 call sites would be attributed to `LogBridge.emit` at a fixed line — the whole caller column, silently lost. Any new wrapper inserted into this chain has to be added there too.

## Usage

Inside `obj/stimgen/`, code calls `stimgen.util.vprintf`, never the bare `vprintf` — stimgen cannot name an EPsych function. With the bridge installed, that call lands in the same daily file as everything else:

```matlab
stimgen.util.vprintf(1, 'calibration sweep %d of %d', k, n);

L = granary.Logger.instance();
L.flush();
disp(L.LogFile)          % never rebuild this path by hand
```

Checking or replacing the sink:

```matlab
current = stimgen.util.logSink();                   % [] when none installed
isa(current, 'stimbridge.LogBridge')
stimgen.util.logSink(stimbridge.LogBridge());       % reinstall
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[stimbridge.RuntimeHost Class Reference|stimbridge.RuntimeHost-Class-Reference]] — the versioning rule for all three contracts, and check A3
- [[stimbridge.InterfaceAdapter Class Reference|stimbridge.InterfaceAdapter-Class-Reference]] — the third contract over the same boundary
- [[Stimgen-Integration]] · [[Programmers-Toolkit]] · [[RunExpt-SelfTest]] · [[Troubleshooting]]
- stimgen itself: <https://github.com/dstolz/stimgen>
- Repo docs: [granary_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/granary/granary_Logging.md), [helpers_vprintf.md](https://github.com/dstolz/epsych2/blob/master/documentation/helpers/helpers_vprintf.md), [stimgen.md](https://github.com/dstolz/epsych2/blob/master/documentation/stimgen.md)
- The package itself: [dstolz/granary](https://github.com/dstolz/granary)
