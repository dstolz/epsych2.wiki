# Troubleshooting

How to diagnose problems with an EPsych installation or session: the built-in Self-Test pre-flight diagnostics, the log files, common failure modes, and how to report issues. For anyone whose rig is not doing what they expect.

## Table of contents

- [First stop: the Self-Test](#first-stop-the-self-test)
- [Reading the logs](#reading-the-logs)
  - [Verbosity levels](#verbosity-levels)
- [Common problems](#common-problems)
  - [MATLAB cannot find EPsych functions](#matlab-cannot-find-epsych-functions)
  - [stimgen submodule missing](#stimgen-submodule-missing)
  - [`epsych_startup` stops: the granary logging package was not found](#epsych_startup-stops-the-granary-logging-package-was-not-found)
  - [The GUI opens, but TDT hardware control does not work](#the-gui-opens-but-tdt-hardware-control-does-not-work)
  - [Teensy, Bpod, or Intan RHX misbehaves 🚧](#teensy-bpod-or-intan-rhx-misbehaves-)
  - [The NE-1000 pump will not connect, or dispenses nothing](#the-ne-1000-pump-will-not-connect-or-dispenses-nothing)
  - [A parameter is not the value you set](#a-parameter-is-not-the-value-you-set)
  - [Session fails right after pressing Run](#session-fails-right-after-pressing-run)
  - [The webcam will not record](#the-webcam-will-not-record)
  - [The first trials of a session are slower than the rest](#the-first-trials-of-a-session-are-slower-than-the-rest)
  - [Isolating installation problems](#isolating-installation-problems)
- [Reporting issues](#reporting-issues)
- [See also](#see-also)

## First stop: the Self-Test

Almost every way a session can fail is normally discovered only after the session has started — a protocol missing a trigger parameter aborts inside the timer's start callback, an unwritable data directory trips an assertion after the hardware is already in run mode. The self-test moves those discoveries to *before* you press Run. It runs real checks against whatever is currently loaded in `epsych.RunExpt`: compiling the protocol, exercising the trial selector, writing and reading back data files, probing hardware.

Open it from the session GUI: **Help > Diagnostics > Run Self-Test...** (Ctrl+D). The tree on the left lists the **nine check groups** (all ticked by default); **Run All** runs everything, **Run Selected** runs the ticked groups. Each check produces a row tinted by status, and selecting a row shows details plus a **What to do** remedy line for anything that failed or warned. **Copy Report** / **Save Report...** produce a plain-text report to send to whoever maintains the rig.

![The Self-Test window](images/SelfTest.png)

*Groups on the left, one row per check on the right, and the detail pane below showing why the selected row failed and what to do about it. This run caught a subject sitting in box 2 with a protocol that only defines box-1 triggers — a run that would have aborted seconds after Run.*

The nine groups:

| Group | What it verifies |
|---|---|
| Environment & installation | Path resolution, stimgen submodule checked out and in sync with the stimbridge contract, logging reaches the log file, no stale windows/timers, and — only if the lab has one set up — the subject registry's state (it can warn, never fail: a registry that is down costs records waiting to be sent, not a session) |
| Callback functions | Every configured function resolves with the right signature; timer period in range |
| Timer | Runs a throwaway timer and reports the period actually delivered, jitter, dropped ticks |
| Config & subjects | Subject records complete, box IDs unique, names filename-safe, protocol files on disk |
| Protocol | `validate()` findings; compiles a copy and reports trial count and duration; required trigger parameters exist per box |
| Trial selection | Drives the selector for up to 500 selections; checks IDs, coverage, balance, speed |
| Hardware & connections | Interface inventory; each backend's own `selfTest` checks |
| Data saving | Proves data and crash-recovery directories writable by actually writing; replicates the per-trial append pattern |
| GUI wiring & state | Handles, tags, the state machine cycle, the event broadcaster reaching listeners, the behavior GUI constructing and tearing down |

> 🔑 **The Self-Test runs real checks against what is actually loaded.** It compiles the protocol, drives the selector, and writes and reads back probe files — it is not a static lint. Read-only groups stay available mid-session, which is exactly what you want when a running rig behaves oddly.

Statuses: `PASS`, `FAIL` (would break a run; always carries a remedy), `WARN` (degraded but runnable), `SKIP` (precondition unmet or opt-in check not enabled), `INFO` (inventory, never counts against you).

Three groups are **opt-in** (marked `[!]`) because they cause side effects: connecting every hardware interface, launching the behavior GUI, and cycling the live GUI state. All three are refused while a session is RUNNING; the read-only checks remain available mid-session and are exactly what you want when something behaves oddly mid-experiment.

You can also run it headlessly:

```matlab
st  = epsych.SelfTest;          % binds to the open session, if any
res = st.run();                 % all groups, or st.run(["Protocol" "TrialSelection"])
disp(st.formatReport(res))
```

Full reference: [RunExpt_SelfTest.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/RunExpt_SelfTest.md).

## Reading the logs

All EPsych messages go through `vprintf` — a thin façade over `granary.printf`, from the [granary](https://github.com/dstolz/granary) package, which timestamps each message, filters console output by verbosity, and writes everything to a daily log file:

```text
<epsych root>\.error_logs\error_log_ddMMMyyyy.txt      % e.g. error_log_09Aug2026.txt
```

That path is the default; the directory is configurable in **Customize → Customize... → Error Log Path** (it must be absolute).

The quickest way to the file is **Help → Diagnostics → Open Current Error Log**, which flushes the logger first — so the run you just finished is on disk rather than still in a buffer — and creates the file if nothing has been logged yet. On machines where MATLAB owns the `.txt` association, use **Help → Diagnostics → Open Current Error Log (External Viewer)** instead; it hands the file to the application named in **Customize → Customize... → Error Log Viewer** (`notepad.exe` by default). In code, `granary.Logger.instance().LogFile` names the current file — never rebuild the path by hand.

> 🔑 **The log records everything, whatever the console shows.** Console verbosity (`GVerbosity`) and log verbosity are separate gates, and the log's default is "log everything" — so a quiet command window costs you nothing. Reach the file through **Help → Diagnostics → Open Current Error Log** (it flushes first) or `granary.Logger.instance().LogFile`; never rebuild the path by hand.

Each log entry includes the timestamp, the calling function, and the line number — so the log reconstructs what happened even when the console showed nothing. Caught exceptions are logged with identifier, message, and the full stack.

**stimgen messages land in the same log.** `epsych_startup` installs `stimbridge.LogBridge`, so messages from the stimulus-generation submodule are routed into the EPsych session log, attributed to their own stimgen call sites. Only when stimgen runs standalone — without an EPsych host — does it fall back to `fullfile(tempdir, 'stimgen_error_logs')`. Self-Test check A4 round-trips a marker through `stimgen.util.vprintf` to prove the bridge works end to end; if it warns that no bridge is installed, that fallback directory is where the stimulus messages went.

### Verbosity levels

Console output is gated by the global `GVerbosity`:

```matlab
global GVerbosity
GVerbosity = 4;    % show everything
```

| Level | Meaning |
|---|---|
| -1 | Log only; never printed to the console |
| 0 | Critical, high-priority messages |
| 1 | General information (the default) |
| 2 | Detailed debugging |
| 3 | Verbose — detailed process tracing |
| 4 | Trace — per-trial detail |

In the session window, `Ctrl+0` through `Ctrl+4` set the level directly.

The Self-Test window has its own **Verbosity** dropdown that forces a level for the duration of a run (level 3 is its default) and restores yours afterwards. Self-test details are always logged regardless of verbosity.

## Common problems

### MATLAB cannot find EPsych functions

Causes: the repository root is not on the MATLAB path, `epsych_startup` was not run, or the repository was moved after setup. Fix:

```matlab
addpath('C:\path\to\epsych2')
epsych_startup
which epsych_startup
which epsych.RunExpt
```

See [[Installation-and-Setup]].

### stimgen submodule missing

If you cloned without `--recurse-submodules` (or copied the folder), the stimgen submodule is absent. `epsych_startup` warns about this — **do not skip the warning**: without stimgen, protocols containing stimulus parameters load with silently degraded values instead of failing outright. Fix:

```bash
cd epsych2
git submodule update --init --recursive
```

The Self-Test's Environment group also verifies the submodule is checked out and reports its pinned commit.

### `epsych_startup` stops: the granary logging package was not found

The logging package lives in its own repository, [dstolz/granary](https://github.com/dstolz/granary), attached as a submodule at `obj/granary/` — so, like stimgen, it arrives only with `--recurse-submodules`. `vprintf` is a thin facade over `granary.printf`, so nothing in the toolbox can log without it and startup stops rather than continuing. Fix by fetching the submodules:

```bash
cd epsych2
git submodule update --init --recursive
```

To run against a copy kept elsewhere — one shared by several checkouts — say so once:

```matlab
setpref('EPsych','GranaryPath','D:\shared\granary')   % the folder holding +granary
```

`epsych_startup` looks in this order: already on the MATLAB path (a checked-out submodule is, since the path takes `obj/granary` with the rest of the tree), that preference, `obj/granary`, a sibling of the checkout, then a sibling one level up. The sibling fallbacks exist for a `git worktree`, which `git worktree add` leaves with its submodules unpopulated.

> 🔑 **This failure is loud, unlike the stimgen one above.** A missing stimgen degrades silently and gives you wrong stimulus values; a missing granary stops startup naming the command that fixes it. The two are deliberately opposite: silence is dangerous when the numbers are still plausible, and pointless when nothing can log at all.

### The GUI opens, but TDT hardware control does not work

Causes: missing TDT software components, ActiveX registration or connectivity issues, or a mismatch between your experiment mode and installed TDT software (behavioral-only rigs need TDT ActiveX Controls; OpenEx workflows need TDT OpenEx plus OpenDeveloper Controls). Fix, in order:

1. Confirm whether your protocol expects OpenEx or a direct RPvds workflow.
2. Confirm the matching TDT software is installed.
3. Test the TDT side independently before debugging EPsych.
4. Run the Self-Test's Hardware group; enabling the opt-in **Connect hardware interfaces** check is the only way to verify parameters on hardware that discovers them at connect (such as TDT RPvds — it loads circuits and reports sample rate and parameter count per module).

### Teensy, Bpod, or Intan RHX misbehaves 🚧

These backends (`hw.Teensy`, `hw.Bpod`, `hw.Intan_RHX`) are **under development and may not be fully functional yet**, so a failure here is as likely to be an unfinished feature as a misconfiguration. Before spending long on it:

1. Confirm the same protocol runs against `hw.Software` — that separates a protocol/runtime problem from a backend problem.
2. Check the backend's reference doc for what is actually implemented: [hw_Teensy.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy.md), [hw_Bpod.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Bpod.md), [hw_Intan_RHX.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Intan_RHX.md).
3. Raise the verbosity level (2 or higher) and re-read the log. These backends report failed commands with the reply they got back, plus short reads and timeouts on the serial/TCP link — usually enough to tell "the device never answered" from "the device answered something unexpected".
4. On the serial devices, rule out the two dull causes first: a baud rate that does not match the device's own setting, and a port another program (or a stale MATLAB session) still holds open.
5. If it looks like a genuine gap rather than a bug, say so in the issue; these integrations are actively being built and reports shape them.

### The NE-1000 pump will not connect, or dispenses nothing

The port is the part of a pump setup that goes wrong: a USB-RS232 adapter renumbers when it moves sockets, and a pump switched on after MATLAB started is not in the port list the session began with. `hw.NE1000` implements the connection-recovery hooks, so a failed connect at session start offers **Select Serial Port...** rather than ending the run.

1. In that picker, **Refresh** re-scans (a pump powered on while the dialog is open just appears) and **Find Pump** queries each available port — the only thing that tells a wrong port from a pump that is off. Ports another program (or a stale MATLAB session) still holds open are listed but not selectable. Headlessly, `hw.NE1000('', AutoDetect=true)` runs the same sweep.
2. Picking a port by hand clears `AutoDetect`, and it applies to *this session only*. Correct the port in the **Protocol Designer** to make it stick.
3. A baud rate that does not match the pump's own Setup value looks identical to a wrong port. Check the keypad menu.
4. **Continue Without It** leaves the interface in the session but offline: its transactions no-op, so trials dispatch normally and no reward is delivered. If a session ran dry, check whether that is what happened — the choice is logged at level 0 and shown in the status bar.
5. A connected pump that dispenses the wrong amount is usually a `Diameter` that does not match the loaded syringe: the pump computes volume from diameter, so every reward scales. Changing diameter also zeroes the dispensed-volume accumulators.

### A parameter is not the value you set

Open **Help > Parameter Debugger...** (`Ctrl+E`). It lists every parameter the loaded protocol defines — including the ones no behavior GUI exposes — and reads or writes any of them on demand. It polls nothing, so it is safe to leave open beside a running session.

Press **Read All** (`F5`) and read the answer off the colours and the **Last Read** column:

- **`(offline)` timestamps** mean that interface was never asked, because it is not connected. The values on screen are the design-time defaults the host holds, not what any device contains — the single most common reason a whole table looks like it is stuck at the protocol's values.
- **An uncoloured row** was never read. That is deliberately distinct from a read that came back empty.
- **Amber on a value you wrote** means it went in and read back as something else. Clamping to `Min`/`Max`, an `Expression`, or a coarse hardware quantiser all do this legitimately; the note column shows both numbers.
- **The `expr` flag** means the parameter has an `Expression`, which `set.Value` re-evaluates on every dispatch and which overrides anything you assign. **`per-trial`** means the trial dispatcher rewrites it at the start of each trial. Between them these explain most writes that appear not to stick — and the fix is in the protocol, not in the hardware.
- **Pale red** is a read or write that threw; the status line quotes the first failure and the exception itself is in the log.

> ⚠️ **Most "the value did not stick" reports are `expr` or `per-trial`, and the fix is in the protocol.** A non-empty `Expression` is re-evaluated on every dispatch and overrides what you assigned; a per-trial parameter is rewritten by the dispatcher at the start of each trial. Neither is a hardware fault.

If a value differs from the protocol **for one animal only**, look for [[per-subject parameter defaults|Subjects-and-Projects#parameter-defaults-for-one-animal]]: they are applied at every Run, a row carrying them reads `+ N defaults` in the Subjects window's **Settings** column, and the session notes list what was applied (and anything skipped because the protocol no longer fits it). A phase loaded mid-session replaces them for the rest of that session.

If the value is not wrong so much as *moving* — a level that drifts, a staircase you are not sure is stepping, an ITI you expect to be redrawn every trial — select the rows and press **Track Selected** (`Ctrl+T`). That opens `gui.ParameterTracker`, which plots scalar parameters against time in a window of its own. It polls, at a rate you set (0.1–20 Hz) and with a Pause button, which is why it is separate from the debugger; a failed read is drawn as a break in the line rather than as a value, and the failure is logged once per parameter instead of once per sample.

Full reference: [documentation/gui/gui_ParameterDebugger.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDebugger.md) and [documentation/gui/gui_ParameterTracker.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterTracker.md).

### Session fails right after pressing Run

Run the Self-Test. The Protocol group checks the exact things the runtime asserts at start — including that the `x_NewTrial_<BoxID>`, `x_ResetTrig_<BoxID>`, and `x_TrialComplete_<BoxID>` trigger parameters exist for every subject's box — and the Data saving group proves the data directories are writable. Every failure comes with a remedy line.

When a trial-loop callback itself fails mid-session, the log carries the callback's own error message and identifier — read it there rather than guessing from the status bar.

### The webcam will not record

When VLC reports *"VLC is unable to open the MRL 'dshow://'"* (or *"Capture failed"*), the camera name the recorder was given does not match any camera attached to this machine — one was unplugged or swapped, or the name came from another rig. Open **Utilities → Video → Webcam Recorder Setup...**, pick the camera from the list, and press **Apply**; the name is remembered for every later session. A recorder with no camera named uses the first one Windows reports, which on a rig with several cameras may not be the one aimed at the subject. A recording with no sound usually means the microphone is VLC's default (often a laptop's built-in one) rather than the webcam's own — choose it in the same window's **Audio** section. See [[Video-and-Peripherals]].

### The first trials of a session are slower than the rest

Expected after MATLAB starts: code runs slowly the first time. RunExpt rehearses the trial loop for about two seconds at the first Run or Preview to absorb most of it, but the paradigm's own GUI and the hardware backend cannot be rehearsed, so the very first trial is still the slowest. Sessions run at **High** process priority; to see what talking to the hardware costs on your rig, use **Utilities → Hardware → I/O Benchmark...** ([[Utilities|Utilities#hardware-io-benchmark]]). The measurements and the settings that trade speed for what a trial record holds are in [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md).

### Isolating installation problems

Validate in this order — it separates MATLAB path problems from hardware problems:

1. `epsych_startup` completes without errors.
2. `epsych.RunExpt` opens the session window.
3. `epsych.ProtocolDesigner` opens the designer.
4. Only then connect and test hardware.

## Reporting issues

> 🔑 **Reproduce at `GVerbosity = 3` before collecting the log.** A report with version metadata, a detailed log, and a saved Self-Test report is usually diagnosable without a second round trip; one without them rarely is.

**Use the session window: Help → GitHub → Report an Issue...** It composes the report for you — the toolbox version, the commit, the MATLAB release, the host, and this session's state, subjects, interfaces, and callbacks, plus the tail of the day's error log — and **shows it for review before anything opens**. Both sections are editable and the log excerpt can be dropped entirely, because the tracker is public and a log line can name a subject or a data path. Pressing **Open Issue** opens GitHub's bug-report form with those sections already filled in, puts the full log on the clipboard, and shows the log file in the file browser so you can drag it onto the issue as an attachment.

**Help → GitHub → Request a Feature...** goes straight to the browser with no preview, because the only thing prefilled is a version line — no paths, no subject names, no log. Requests about *stimulus generation* belong in [dstolz/stimgen](https://github.com/dstolz/stimgen/issues) instead; its code is a pinned submodule here.

Reference: [documentation/epsych/RunExpt_ReportIssue.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/RunExpt_ReportIssue.md).

To file by hand instead, go to [https://github.com/dstolz/epsych2/issues](https://github.com/dstolz/epsych2/issues) and include:

1. **Version metadata**, so the report ties to an exact commit:

   ```matlab
   E = EPsychInfo;
   disp(E.meta)
   ```

2. **The daily log** — grab it with **Help → Diagnostics → Open Current Error Log**, which flushes the logger first. Stimgen messages are in the same file. Set `GVerbosity = 3` (or 4) and reproduce the problem before collecting it, so the log has detail.
3. **A Self-Test report** — **Save Report...** writes it beside the daily log; **Copy Report** puts it on the clipboard.
4. What you did, what you expected, and what happened instead.

## See also

- [[Installation-and-Setup]] — clean install and validation steps
- [[Running-a-Session]] — the session GUI the Self-Test binds to
- [[Writing-a-Hardware-Backend]] — the `hw.Interface.selfTest` hook backends implement
- [vprintf reference](https://github.com/dstolz/epsych2/blob/master/documentation/helpers/helpers_vprintf.md) and the [granary logging seam](https://github.com/dstolz/epsych2/blob/master/documentation/granary/granary_Logging.md) behind it, plus the package's own repository, [dstolz/granary](https://github.com/dstolz/granary)
