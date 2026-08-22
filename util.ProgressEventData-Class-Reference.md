# `util.ProgressEventData` Class Reference

The payload of `util.VideoConverter`'s `Progress` event — one snapshot of a conversion batch, carrying both batch-level and per-job numbers: [obj/+util/ProgressEventData.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Butil/ProgressEventData.m).

This page is the class card. For the converter that fires it, read [[util.VideoConverter|util.VideoConverter-Class-Reference]]; for the window that listens to it, [[gui.VideoConverterSetup|gui.VideoConverterSetup-Class-Reference]].

## Class diagram

A payload class alone on a canvas says nothing, so here it is with what makes it and what consumes it:

```mermaid
classDiagram
    direction LR

    class EventData {
        <<abstract>>
    }

    class ProgressEventData {
        +Stage
        +JobIndex
        +NumJobs
        +NumDone
        +NumFailed
        +NumRunning
        +SourceFile
        +OutputFile
        +Percent
        +OverallPercent
        +Fps
        +Speed
        +ElapsedSeconds
        +EtaSeconds
        +Status
        +Message
        +ProgressEventData(s)
    }

    class VideoConverter {
        +Results
        +IsRunning
        +ProgressFcn
        +Progress
        +scan()
        +convert()
        +cancel()
    }

    class VideoConverterSetup {
        +Converter
    }

    EventData <|-- ProgressEventData
    VideoConverter ..> ProgressEventData : builds one per notify, ProgressFcn gets the same object
    VideoConverterSetup ..> ProgressEventData : listens, never polls

    note for ProgressEventData "A handle class only because event EventData is one — it is used as a one-shot value, built per notify and never retained. Every property carries a default, so an unset field reads as NaN or an empty string rather than missing."
```

`ProgressEventData` and `VideoConverter` are in the `util` package, `VideoConverterSetup` in `gui`; `EventData` is `event.EventData`.

## Inheritance

```matlab
classdef ProgressEventData < event.EventData
```

Deriving from `event.EventData` is what lets it ride a `notify` — the same object then reaches both a `listener(c,'Progress',...)` and the `ProgressFcn` callback, so a caller never has to know which route it registered through.

## Properties

Every property is a scalar with a default, which is the point: an unset field reads as `NaN` or `""`, never as a missing field a consumer has to test for.

### What happened

| Property | Default | Meaning |
|---|---|---|
| `Stage` | `""` | `"scanned"`, `"started"`, `"progress"`, `"jobdone"`, `"finished"`, `"cancelled"` |
| `JobIndex` | `NaN` | Row index into `Results`, or `NaN` for a batch-level stage. **This is the field that says whether the job-level fields mean anything** |

### Batch counts and timing

| Property | Default | Meaning |
|---|---|---|
| `NumJobs`, `NumDone`, `NumFailed`, `NumRunning` | `0` | Counts over the batch |
| `OverallPercent` | `NaN` | 0–100, **duration-weighted** across all jobs |
| `ElapsedSeconds` | `NaN` | Since `convert()` started |
| `EtaSeconds` | `NaN` | Estimated from `OverallPercent` |

### The job this snapshot is about

Meaningful only when `JobIndex` is set.

| Property | Default | Meaning |
|---|---|---|
| `SourceFile`, `OutputFile` | `""` | This job's paths |
| `Percent` | `NaN` | 0–100 for this file |
| `Fps`, `Speed` | `NaN` | ffmpeg's own `fps=` and `speed=` for this job |
| `Status`, `Message` | `""` | This job's row status and any message |

## Methods

`ProgressEventData(s)` takes an optional scalar struct and copies across every field that is a property, ignoring the rest. There is nothing else — no validation, no computation. The converter builds the struct; this class only carries it.

## Defaults that are decisions

- **`Percent` and `OverallPercent` default to `NaN`, not `0`.** A file whose duration could not be determined has *unknown* progress, and a consumer that cannot tell the two apart draws a progress bar that lies. `gui.VideoConverterSetup` shows "—" for `NaN`.

- **`JobIndex = NaN` is the discriminator**, rather than a separate `IsJobLevel` flag or two event classes. `"started"`, `"finished"`, and `"cancelled"` are batch-level and carry no job; `"progress"` and `"jobdone"` carry one.

- **The constructor ignores struct fields that are not properties.** The converter can add a field to its internal progress struct without breaking construction, and a field renamed on this class simply stops being populated rather than raising mid-batch — inside a scheduler timer, where a raise would take the whole batch down.

- **Weighted, not counted.** `OverallPercent` is duration-weighted across jobs, so a batch of one 4-hour file and twenty 30-second clips does not read 95% complete while the long one has barely started.

- **One object per notify, never retained.** It is a handle class only because `event.EventData` is; the converter constructs a fresh one for each notification, so a listener may read it freely but must copy anything it wants to keep.

## Usage

Listening, which is what the GUI does:

```matlab
c = util.VideoConverter(RootFolder="D:\data");
lh = listener(c, 'Progress', @(src,evt) onProgress(src,evt));

function onProgress(~, evt)
    if isnan(evt.JobIndex)
        fprintf('[%s] %d/%d done\n', evt.Stage, evt.NumDone, evt.NumJobs);
        return
    end
    if isnan(evt.Percent)
        fprintf('%s: -- (duration unknown)\n', evt.SourceFile);
    else
        fprintf('%s: %.0f%% (%.1fx)\n', evt.SourceFile, evt.Percent, evt.Speed);
    end
end
```

The callback route receives the identical object:

```matlab
c.ProgressFcn = @(src,evt) fprintf('%s: %.0f%%\n', evt.SourceFile, evt.Percent);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[util.VideoConverter Class Reference|util.VideoConverter-Class-Reference]] — what fires this, and when
- [[gui.VideoConverterSetup Class Reference|gui.VideoConverterSetup-Class-Reference]] — the window driven entirely by this event
- [[Video-and-Peripherals]] · [[Utilities]]
- Repo doc: [VideoConverter.md](https://github.com/dstolz/epsych2/blob/master/documentation/util/VideoConverter.md)
