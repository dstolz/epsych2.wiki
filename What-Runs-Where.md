# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> What Runs Where

Every behavioral rig is split across two machines: a piece of hardware wired to the animal, and MATLAB running EPsych. Knowing which half owns what is the single most useful thing to understand before you design a protocol — it explains why protocols look the way they do, why a paradigm is written as *parameters* rather than as a script, and why a task that "works fine" in a demo can misbehave with an animal.

The rule is short:

> 🔑 **Anything with a deadline lives in hardware. Everything else lives in MATLAB.**
>
> Real-time responsiveness and communication with the physical world — stimulus timing, response detection, reward delivery, TTL sync — must run on the device. Experiment design, session control, parameterization, and analysis all run in MATLAB.

## Table of contents

- [Why MATLAB is not in the timing path](#why-matlab-is-not-in-the-timing-path)
- [The seam: three triggers and a set of parameters](#the-seam-three-triggers-and-a-set-of-parameters)
- [What goes where](#what-goes-where)
- [What "hardware" means on your rig](#what-hardware-means-on-your-rig)
- [Designing with the split](#designing-with-the-split)
- [When MATLAB *is* the timing path](#when-matlab-is-the-timing-path)
- [Where to go next](#where-to-go-next)

## Why MATLAB is not in the timing path

MATLAB runs on a general-purpose operating system, in one interpreter thread, alongside your figures, your plots, and everything else on the machine. EPsych's trial loop is an ordinary MATLAB `timer`:

- Its default period is **10 ms** (configurable 1 ms – 1 s), and that period is a *request*, not a guarantee.
- It is created with `BusyMode='drop'` and `ExecutionMode='fixedSpacing'`: if one tick's work runs long, the next tick is **dropped** and the spacing restarts after the callback returns. The loop is deliberately built to fall behind rather than to pile up.
- A figure redraw, a garbage collection, or another application grabbing the CPU delays the next tick by however long it takes. Starting a session raises the MATLAB process to High priority on Windows to reduce this, but it cannot eliminate it.
- Every parameter read or write is a round trip to the device over USB, serial, or TCP.

Hardware has none of those problems, because it is doing nothing else:

| | Its clock | What that means |
|---|---|---|
| MATLAB trial loop | 10 ms, best effort, ticks may be dropped | Fine for *noticing* that a trial ended |
| TDT RPvds circuit | The device sample clock (tens of kHz) | Every gate, timer, and counter re-evaluated every sample |
| Teensy firmware | 10 kHz scheduler (100 µs tick) | A lick opens the reward valve within one tick, whatever the host is doing |
| Bpod state machine | 100 µs tick | The board owns the trial; MATLAB builds the matrix and listens |

A response window enforced by hardware is accurate to the device's tick. The same window enforced from a MATLAB timer is accurate to "10 ms, usually" — and *usually* is not a specification you can put in a methods section.

> ⚠️ **Timer jitter is invisible until it bites.** The Self-Test's **Timer** check (**Help → Diagnostics → Run Self-Test...**, `Ctrl+D`) runs a throwaway timer configured exactly like the session timer and reports the period your machine actually delivers, its jitter, and any dropped ticks. Run it on any rig you are about to trust with millisecond claims — see [[RunExpt-SelfTest]].

## The seam: three triggers and a set of parameters

The two halves meet at a deliberately narrow interface. Every protocol must define three trigger parameters per box — `x_NewTrial_<BoxID>`, `x_ResetTrig_<BoxID>`, and `x_TrialComplete_<BoxID>`; the runtime refuses to start without them ([[Trial-Lifecycle]]). Around those three, one trial looks like this:

```mermaid
sequenceDiagram
    participant M as MATLAB (EPsych)
    participant H as Hardware

    M->>H: ResetTrig — return to a known state
    M->>H: write this trial's parameters (level, duration, ITI, ...)
    M->>H: NewTrial — go
    Note over H: The trial runs here.<br/>Gate the stimulus, watch the sensor,<br/>score the response, open the valve,<br/>pulse the ephys sync line.
    Note over M: MATLAB polls TrialComplete every ~10 ms<br/>and does nothing else to this trial.
    H-->>M: TrialComplete goes high
    M->>H: read every Read parameter (response code, RT, counts)
    Note over M: Save the trial, update the plots,<br/>choose the next condition, repeat.
```

MATLAB says *what* the trial should be and *when it may start*. Hardware decides everything that happens between the go signal and the completion flag, on its own clock. MATLAB then reads the outcome back in one sweep — **once per trial**, not continuously.

That is why an EPsych paradigm is expressed as a table of parameters rather than as a script: the numbers in the trial table are the instructions handed to the device, and the device is the thing that acts on them in real time.

## What goes where

| Job | Lives in | Why |
|---|---|---|
| Stimulus onset, duration, gating, ramps | **Hardware** | Sample-accurate; a stimulus edge cannot wait for a timer tick |
| Detecting a lick, poke, lever press, or bar release | **Hardware** | Needs debouncing and a timestamp the host cannot provide |
| Response-window and hold-time enforcement | **Hardware** | These are deadlines; missing one changes the animal's contingency |
| Reward and punishment delivery | **Hardware** | The valve or pump must open *now*, not next tick |
| TTL sync pulses to an ephys or imaging system | **Hardware** | The alignment of your neural data depends on it |
| The trial contingency itself (if → then → reward) | **Hardware** | An RPvds circuit, a Teensy program, or a Bpod state matrix |
| Which parameters exist, their ranges, units, and defaults | **MATLAB** | [[Designing-Protocols]] |
| The trial list — conditions, repeats, randomization | **MATLAB** | Compiled once from the protocol |
| Choosing the next trial, including adaptively | **MATLAB** | Runs between trials, where a few milliseconds cost nothing — [[Trial-Selectors]] |
| Stimulus *waveform* computation and calibration | **MATLAB** | `stimgen` builds the signal; it is uploaded to the device, which plays it from its own clock — [[Stimuli-and-Calibration]] |
| Operator controls, training phases, staircases | **MATLAB** | [[Parameter-Files-and-Phases]], [[Training-and-Online-Analysis]] |
| Live plots, performance, d′, history tables | **MATLAB** | [[Behavior-GUI-Components]] |
| Saving data, decoding outcomes, offline analysis | **MATLAB** | [[Data-and-Save-Functions]] |
| Subjects, projects, protocol bookkeeping | **MATLAB** | [[Subjects-and-Projects]] |

Read the left column as a checklist for your own paradigm: for every row in the top half, ask *where would this actually execute on my rig?* If the answer is "in a MATLAB callback", the design needs another look.

## What "hardware" means on your rig

The split is the same shape on every backend; only the device changes ([[Hardware-Abstraction-Layer]]).

| Rig | The real-time half is | You author it in |
|---|---|---|
| **TDT** (`hw.TDT_RPcox`, or `hw.TDT_Synapse` 🚧 with the processor in legacy mode) | An RPvds circuit running on an RZ/RP device | TDT's RPvds; EPsych discovers the circuit's parameter tags on connect. The same circuit runs under either backend, and a phase library saved under one loads into the other |
| **Teensy** 🚧 (`hw.Teensy`) | A state table executed by the board's firmware | [[Teensy-Trial-Designer]] — draw the states, upload the table |
| **Bpod** 🚧 (`hw.Bpod`) | A state matrix executed on the Bpod board | A per-trial state-matrix function |
| **Syringe pump** (`hw.NE1000`) | The pump's TTL trigger input, gated by a digital line from the rig | Wiring, plus the `TTLTrigger` parameter — reward with no host round trip |
| **No hardware** (`hw.Software`) | Nothing — MATLAB holds the values in memory | Your behavior GUI or trial selector plays the hardware's part |

> 🔑 **The parameter names are the contract, not where they are set.** A trial ends when `x_TrialComplete_<BoxID>` reads back high. Whether that flag was raised by an RPvds circuit, a Teensy, or a MATLAB button callback, the rest of EPsych behaves identically — which is exactly why you can build and rehearse a whole paradigm on a laptop and then move it to a rack.

## Designing with the split

Most paradigm-design mistakes are one mistake: putting a deadline in MATLAB. The fix is almost always to turn the behavior into a *parameter the hardware enforces*.

| Instead of... | Do this |
|---|---|
| Timing a response window in a behavior GUI callback | Give the circuit a response-window duration parameter and write it per trial |
| Ending a trial from MATLAB when time is up | Let the hardware raise `TrialComplete`; MATLAB only polls it |
| Triggering reward from a `NewData` listener | Wire reward to the contingency in hardware; MATLAB sets `Volume`/`Rate` beforehand |
| Randomizing an ITI with `pause` or a `tic`/`toc` loop | Randomize the ITI *value* in the trial table and hand it to the device |
| Reading a sensor every timer tick to catch a lick | Have the device count and timestamp licks, and report them at trial end |

Two consequences worth internalizing:

- **A slow MATLAB tick costs you latency, not correctness.** If the machine stalls for 200 ms, the trial still ran correctly — stimulus, window, and reward were all on the device's clock. MATLAB simply notices the completed trial late and starts the next one late. That is a far better failure mode than a shifted response window, and it is the reason the split is drawn where it is.
- **Between trials is where MATLAB's time budget is — and the subject is waiting through it.** Trial selection, recompiles, and phase changes all happen at the trial boundary precisely because nothing there can shift a response window. A trial selector that takes 250 ms logs a warning ([[Trial-Lifecycle]]), but it cannot corrupt a contingency. What it does do is lengthen the dead time between one trial ending and the next starting: reading the trial record, the analysis, any display redrawn there, and every parameter write all land in it. On the lab's RZ6 rig that boundary was 390 ms before the 2026-11 performance work and is about 64 ms now; a stimulus re-uploaded every trial or a buffer read into every record costs hundreds of milliseconds on its own. [[Runtime Performance|Runtime-Performance]] lists what costs what and how to measure your rig.

Displays follow the same logic. `gui.components.Parameter_Monitor` and `gui.components.OnlinePlot` poll hardware to *show* you something, at display rates; the Parameter Debugger deliberately never polls at all, which is what makes it safe to leave open beside a running session ([[Running-a-Session]]). Polling for a picture is fine. Polling for control is not.

## When MATLAB *is* the timing path

There are legitimate cases, and EPsych supports them fully:

- **Learning the toolbox.** [[Quick-Start]] and [[Your First Experiment|Your-First-Experiment]] run entirely on `hw.Software`, with the behavior GUI running the trial's timeline and raising `TrialComplete` itself. Nothing is plugged in, and nothing needs to be.
- **Human subjects and self-paced tasks**, where the meaningful deadlines are seconds rather than milliseconds and the response is read by the same computer that draws the screen.
- **Rehearsing a paradigm** — trial structure, GUI layout, save format, analysis — before the rig exists.

The caveat is the same in all three: those sessions inherit MATLAB's timing. Reaction times are quantized to the timer period and stretched by whatever else the machine is doing. Use them to develop and to demonstrate; move the deadlines onto hardware before the data counts.

## Where to go next

- [[Designing-Protocols]] — expressing an experiment as parameters and conditions, which is what the hardware ultimately receives
- [[Hardware-Abstraction-Layer]] — the `hw.Interface` / `hw.Module` / `hw.Parameter` model, and the per-backend status table
- [[Trial-Lifecycle]] — the full handshake, tick by tick, for programmers
- [[Runtime Performance|Runtime-Performance]] — what MATLAB's side of the trial boundary costs, and the settings that shorten it
- [[Teensy-Trial-Designer]] 🚧 — building the hardware half without writing firmware
- [[Stimuli-and-Calibration]] — where a waveform is computed, and where it is played
- [[RunExpt-SelfTest]] — measuring what your machine's timer actually delivers
