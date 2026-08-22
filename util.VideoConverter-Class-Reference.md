# `util.VideoConverter` Class Reference

Batch video conversion with ffmpeg run as tracked child processes — true per-file progress, optional parallelism, and instant cancellation: [obj/+util/@VideoConverter/VideoConverter.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Butil/%40VideoConverter/VideoConverter.m).

This page is the class card. For converting a session's recordings in practice, read [[Video-and-Peripherals]]; for the window over it, [[gui.VideoConverterSetup|gui.VideoConverterSetup-Class-Reference]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Why it exists](#why-it-exists)
- [Properties](#properties)
- [Methods](#methods)
- [Events](#events)
- [The Results table](#the-results-table)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction LR

    class VideoConverter {
        +Results
        +IsRunning
        +RootFolder
        +FilePattern
        +ExcludePattern
        +Recursive
        +OutputFolder
        +MirrorTree
        +OutputExtension
        +NamePrefix
        +NameSuffix
        +NameReplace
        +Overwrite
        +DeleteSource
        +VerifyBeforeDelete
        +DryRun
        +MaxParallel
        +PollPeriod
        +ProgressFcn
        +FfmpegExe
        +ProbeOnScan
        +Progress
        +scan()
        +select(rows, tf)
        +convert()
        +cancel()
        +waitUntilDone(timeoutSec)
        +setupGUI(options)
        +buildArgs(src, dst, opts, extra)$
        +planOutput(src, obj)$
        +emptyResults()$
        +ensureDependencies(preferredExe)$
        +findFfmpegExe(preferredExe)$
        -jobs_
        -timer_
        -queue_
        -token_
    }

    class ProgressEventData {
        +Stage
        +JobIndex
        +Percent
        +OverallPercent
        +Fps
        +Speed
        +ElapsedSeconds
        +EtaSeconds
    }

    class VideoConverterSetup {
        +Converter
    }

    class VlcRecorder {
        +Type
    }

    class ffmpeg {
        <<external process>>
    }

    VideoConverter ..> ProgressEventData : Progress event carries one
    VideoConverter "1" o-- "0..MaxParallel" ffmpeg : launches, tracks, can Kill
    VideoConverterSetup --> VideoConverter : configures and drives, does NOT own
    VlcRecorder ..> VideoConverter : writes the .avi/.ts this converts

    note for VideoConverter "Handle class. Asynchronous — convert returns immediately and a scheduler timer drives the batch. Parallelism is N separate OS processes, so no Parallel Computing Toolbox is involved."
```

`VideoConverter` and `ProgressEventData` are in the `util` package, `VideoConverterSetup` in `gui`, `VlcRecorder` in `hw`. `$` marks a static member.

## Why it exists

MATLAB's [FFmpeg Toolbox](https://www.mathworks.com/matlabcentral/fileexchange/42296-ffmpeg-toolbox) already provides `ffmpegtranscode`, and this class deliberately keeps its option vocabulary — `VideoCodec`, `x264Crf`, `AudioCodec`, `Range`, and the rest. The problem is how `ffmpegtranscode` *runs*: a single blocking `system()` call, which freezes MATLAB's main thread — and with it the toolbox's own progress timer — for the whole encode.

`util.VideoConverter` launches `ffmpeg.exe` itself as a tracked `System.Diagnostics.Process`, the same pattern [[hw.VlcRecorder|hw.VlcRecorder-Class-Reference]] uses for VLC, draining both stdio streams asynchronously so the process can never deadlock on a full pipe. That buys four things: real per-file progress (tailed from ffmpeg's own `-progress` output), instant cancellation (`Kill()` on the actual encoder, not a wrapper shell), **N-way parallelism with no Parallel Computing Toolbox** (each job is a separate OS process), and a GUI that stays responsive because the scheduler is timer-driven.

Its immediate job is turning `hw.VlcRecorder` captures into shareable mp4 — VLC's mp4 muxer is broken for dshow capture, so the recorder writes `.avi`/`.ts` — but nothing about it is tied to VLC.

## Properties

### State

| Property | Attributes | Role |
|---|---|---|
| `Results` | `SetAccess = private`, `table` | One row per scanned file. See [The Results table](#the-results-table) |
| `IsRunning` | `SetAccess = private`, `(1,1) logical` | True between `convert()` and the batch finishing |

### Discovery

| Property | Default | Role |
|---|---|---|
| `RootFolder` | `""` | Where `scan()` looks. Unset or missing is a level-0 log and an empty result, not an error |
| `FilePattern` | see below | Regular expression matched against the **full path** |
| `ExcludePattern` | see below | Matches are dropped |
| `Recursive` | `true` | `dir(fullfile(RootFolder,"**","*"))` |

```matlab
FilePattern    = "(?i)\.(avi|mp4|mov|mkv|ts|mpg|mpeg|wmv|m4v)$"
ExcludePattern = "(?i)(_conv|\.part\w*)\.[^.\\/]+$"
```

### Output naming

| Property | Default | Role |
|---|---|---|
| `OutputFolder` | `""` | `""` writes alongside the source |
| `MirrorTree` | `true` | Reproduce the source's subfolder structure under `OutputFolder`. Only meaningful when `OutputFolder` is set |
| `OutputExtension` | `".mp4"` | A leading dot is added if omitted |
| `NamePrefix` / `NameSuffix` | `""` / `"_conv"` | Wrapped around the stem |
| `NameReplace` | `["",""]` | `regexprep(stem, NameReplace(1), NameReplace(2))`, applied before the prefix and suffix |

### Safety

| Property | Default | Role |
|---|---|---|
| `Overwrite` | `"skip"` | `"skip"`, `"overwrite"`, or `"error"` when the planned output already exists |
| `DeleteSource` | `false` | Delete the source after a verified, committed conversion |
| `VerifyBeforeDelete` | `true` | Check the output's duration is plausible first |
| `DryRun` | `false` | Compose every command line and touch nothing |

### Engine

| Property | Default | Role |
|---|---|---|
| `MaxParallel` | `2` (1–16) | Concurrent ffmpeg processes |
| `PollPeriod` | `0.5` s (0.1–5) | Scheduler tick |
| `ProgressFcn` | `[]` | `fcn(src, evt)`. The default is a no-op — nothing is displayed unless asked for |
| `FfmpegExe` | `""` | An explicit executable, ahead of every other discovery route |
| `ProbeOnScan` | `false` | Probe durations at `scan()` instead of at launch |

### Encoding vocabulary

Kept deliberately compatible with `ffmpegtranscode`. Input and range: `Range` (scalar duration or `[start end]`), `Units` (`"seconds"`, `"frames"`, `"samples"`), `FastSearch` (`"off"`), `InputFrameRate`, `InputPixelFormat`, `InputFrameSize`. Audio: `AudioCodec` (`"aac"`; also `none`, `copy`, `wav`, `mp3`), `AacBitRate`, `Mp3Quality`, `AudioSampleRate`. Video: `VideoCodec` (`"x264"`; also `none`, `copy`, `raw`, `mpeg4`, `gif`), `OutputFrameRate`, `PixelFormat`, `x264Preset` (`"medium"`), `x264Tune`, `x264Crf` (`18`, 1–51), `Mpeg4Quality` (`1`, 1–31). Filters: `VideoScale` (factor or `[num den]`), `VideoCrop` (`[left top right bottom]`, negative pads), `VideoFlip`, `VideoFillColor` (`"black"`). `ExtraArgs` is the raw escape hatch, appended to the output options.

Every public property is a constructor name–value argument, through `options.?util.VideoConverter`.

## Methods

| Method | Behavior |
|---|---|
| `scan()` | Search `RootFolder`, populate `Results`, return the matched source paths. `string.empty(0,1)` when the folder is unset, missing, or nothing matches, so callers can iterate without guarding |
| `select(rows)` / `select(rows, tf)` | Tick or untick rows: an index vector, or a logical mask with one element per row. Refused while a batch runs |
| `convert()` | **Asynchronous.** Build the queue from the selected `pending` rows and start the scheduler timer. Returns immediately |
| `cancel()` | Kill every owned process, discard the partials, stop the scheduler. Safe at any time, including when nothing is running and from `delete` |
| `waitUntilDone(timeoutSec)` | Cooperatively block via `pause` — so the scheduler can still fire — until the batch ends. Default timeout 3600 s; returns false on timeout |
| `setupGUI(...)` | Open `gui.VideoConverterSetup` on this converter |

### Static

| Method | Role |
|---|---|
| `buildArgs(src, dst, opts, ...)` | Compose the ffmpeg command line. **Pure** — no I/O, no launch, directly unit-testable. Flag order is significant: global, input, `-i INFILE`, output, `OUTFILE` |
| `planOutput(src, obj)` | The planned output path for one source, given the naming properties. Pure |
| `emptyResults()` | An empty `Results` table with the right columns, types, and `Status` categories |
| `ensureDependencies(preferredExe)` | Put the FFmpeg Toolbox on the path if it can be found, and resolve `ffmpeg.exe`/`ffprobe.exe`. Returns `ok=false` rather than throwing |
| `findFfmpegExe(preferredExe)` | `ffmpeg.exe` from an explicit path, the `ffmpeg`/`exepath` preference, a standard install location, or the system `PATH`. `""` when not found; never throws |

## Events

| Event | Fired when |
|---|---|
| `Progress` | On scan, batch start, every scheduler tick, each job's completion, and batch finish or cancel |

The payload is a [[util.ProgressEventData|util.ProgressEventData-Class-Reference]]. `ProgressFcn` receives the same object, with the same `fcn(src, evt)` signature — deliberately not the toolbox's `fcn(timerSrc, evt, progfile, N)` plus a `'delete'` sentinel string.

## The Results table

One row per scanned file:

`Index`, `Selected`, `SourceFile`, `OutputFile`, `Status`, `Percent`, `DurationSec`, `ElapsedSec`, `Fps`, `Speed`, `BytesIn`, `BytesOut`, `ExitCode`, `Message`, `Args`, `StartTime`, `EndTime`.

`Status` is categorical over `pending | running | done | failed | skipped | cancelled | dryrun`. **`Args` is the exact ffmpeg command line** — the first thing to read when a job fails.

## Defaults that are decisions

- **Commit-by-rename is the core safety mechanism.** Every job encodes to an extension-preserving sidecar beside the planned output — `rec_conv.mp4` becomes `rec_conv.part7f3a91.mp4` — and is renamed onto the final path only after ffmpeg exits 0 **and** the sidecar is non-empty. The extension is preserved because ffmpeg infers the output muxer from it, so a bare `.part` suffix would break format detection. That one mechanism is what makes in-place conversion safe (ffmpeg never writes over the source), what makes a killed or crashed job leave nothing at the final path, and what lets `DeleteSource` fire only after a rename that succeeded.

- **`Overwrite` is checked twice** — once at `scan()`, so the preview table already reads `skipped` before Convert is pressed, and again immediately before the rename, because a long encode is plenty of time for the destination to appear from somewhere else.

- **A file whose own planned output would be itself is excluded at `scan()`**, independently of `ExcludePattern`, which catches customized suffixes and extensions the pattern does not. Excluding it at scan is stronger than a runtime guard: the file never becomes a row, so it can never be touched.

- **`Percent` is `NaN`, not `0`, when a duration cannot be determined** — so a GUI can honestly show "—" instead of a progress bar that is lying.

- **Duration probing is lazy.** A file's duration is probed at launch, not at `scan()`: probing 500 files up front would block MATLAB for minutes. The cascade is `ffprobe` → `ffmpeginfo` (only if the FFmpeg Toolbox happens to be on the path) → parsing `ffmpeg -i`'s stderr, so the class works fully with the Add-On entirely absent. `ProbeOnScan=true` opts back into up-front probing.

- **Dependency discovery degrades, it does not throw.** `ensureDependencies` and `findFfmpegExe` return `ok=false`/`""`, mirroring `hw.VlcRecorder.findVlcExe`. `ffmpegpath()` is never called speculatively, because it throws when the preference is unset — the preference is read with `getpref` directly instead.

- **`scan()` proposes; `select` disposes.** Every row `scan()` finds comes back `Selected`. A deselected row is not in the batch **at all** — never queued, and left out of the progress accounting rather than sitting at 0% and holding `OverallPercent` down forever. It keeps `Status = 'pending'` when the batch ends, which is the honest record that nothing was decided about it. Selection is per scan, and cannot change while a batch runs, since the queue is built once at `convert()`.

- **`-y` is always passed to ffmpeg, and the overwrite policy is enforced by this class.** The destination ffmpeg sees is the sidecar, which the caller has already ensured does not exist. Omitting both `-y` and `-n` would make ffmpeg *prompt on stdin* — fatal for a process whose stdio is redirected.

- **Parallelism is OS processes, not workers.** `MaxParallel` concurrent `ffmpeg.exe` instances need no Parallel Computing Toolbox and no pool. A busy MATLAB main thread stalls only the *reporting*, never the encodes.

- **`buildArgs` and `planOutput` are pure and static.** They do no I/O and launch nothing, which is what makes the argument mapping and the naming rules testable without a video file.

- **Three `ffmpegtranscode` bugs are deliberately not reproduced.** `AudioSampleRate` throws there (two halves of the option plumbing never meet); `FastSearch='on'` with `Range(1)>0` seeks twice and yields a near-empty output; and `VideoCrop` is wired to a filter expecting a different coordinate convention than the documented one. Here, `Range`/`FastSearch` emit `-ss` on exactly one side, and `VideoCrop` is `[left top right bottom]`, authoritatively.

## Usage

```matlab
c = util.VideoConverter(RootFolder="D:\data", MaxParallel=2);
files = c.scan();           % populates c.Results; string.empty(0,1) if none found
c.convert();                % asynchronous -- returns immediately
c.waitUntilDone();          % block in a script; or use ProgressFcn / the Progress event
disp(c.Results(:,{'SourceFile','OutputFile','Status'}))
```

Narrowing the batch, a custom filter, and live progress:

```matlab
c = util.VideoConverter( ...
    RootFolder = "D:\data", ...
    FilePattern = "(?i)\.(avi|ts)$", ...
    OutputFolder = "D:\converted", MirrorTree = true, ...
    x264Crf = 20, x264Preset = "slow", ...
    ProgressFcn = @(src,evt) fprintf('%s: %.0f%%\n', evt.SourceFile, evt.Percent));
c.scan();
c.select(c.Results.BytesIn > 1e9);      % logical mask, one element per row
c.convert();
c.waitUntilDone();
```

Previewing without touching disk:

```matlab
c = util.VideoConverter(RootFolder="D:\data", DryRun=true);
c.scan();
c.convert();
c.waitUntilDone();
disp(c.Results.Args)        % exactly what WOULD have run
```

The GUI:

```matlab
c = util.VideoConverter();
g = c.setupGUI();           % opens gui.VideoConverterSetup
```

From the session window it is **Utilities → Video → Batch Video Converter...**, on a converter seeded for the recorder's output folder and `.ts` extension.

## Verification

[`tmp/smoke_test_videoconverter.m`](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_videoconverter.m) generates its own fixtures from ffmpeg's `lavfi testsrc`/`sine` sources — no external test files — and covers dependency bootstrap, the `buildArgs` mapping, recursive scanning, `DryRun`, genuine mid-file progress, parallel execution, cancellation, the overwrite policy, `DeleteSource` gating, and the GUI:

```matlab
matlab -batch "addpath('C:\src\epsych2'); epsych_startup; r=smoke_test_videoconverter(); exit(double(~r.allPassed))"
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[util.ProgressEventData Class Reference|util.ProgressEventData-Class-Reference]] — the `Progress` payload
- [[gui.VideoConverterSetup Class Reference|gui.VideoConverterSetup-Class-Reference]] — the window, which never polls
- [[hw.VlcRecorder Class Reference|hw.VlcRecorder-Class-Reference]] — the child-process pattern this class follows, and the source of the files it converts
- [[Video-and-Peripherals]] · [[Utilities]] · [[Programmers-Toolkit]]
- Repo doc: [VideoConverter.md](https://github.com/dstolz/epsych2/blob/master/documentation/util/VideoConverter.md)
