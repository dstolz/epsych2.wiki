# <img src="images/icons/install.svg" width="26" height="26" alt=""> Installation and Setup

This page walks you through installing EPsych v2 on a Windows MATLAB workstation, from cloning the repository to validating that the main GUIs open. It is written for experimenters setting up a new rig or analysis machine.

## Table of contents

- [Requirements](#requirements)
  - [MATLAB](#matlab)
  - [TDT software (only if you use TDT hardware)](#tdt-software-only-if-you-use-tdt-hardware)
- [Install EPsych](#install-epsych)
  - [1. Clone with submodules](#1-clone-with-submodules)
  - [2. Clone granary, the logging package](#2-clone-granary-the-logging-package)
  - [3. Set up the MATLAB path](#3-set-up-the-matlab-path)
- [First-run validation](#first-run-validation)
  - [Step 1: startup runs cleanly](#step-1-startup-runs-cleanly)
  - [Step 2: the session GUI opens](#step-2-the-session-gui-opens)
  - [Step 3: the Protocol Designer opens](#step-3-the-protocol-designer-opens)
  - [Step 4 (optional): repository metadata](#step-4-optional-repository-metadata)
- [Recommended sequence for a new lab machine](#recommended-sequence-for-a-new-lab-machine)
- [Common setup issues](#common-setup-issues)
- [Where to go next](#where-to-go-next)

## Requirements

### MATLAB

- **Minimum**: MATLAB R2014b
- **Recommended**: R2018b or later
- **Current development** is done on MATLAB R2024b

EPsych uses toolboxes where available (Signal Processing, Statistics and Machine Learning, DSP System, and others), but the core protocol-design and session workflow runs on base MATLAB.

### TDT software (only if you use TDT hardware)

Decide which experiment mode you need *before* installing TDT components:

| Experiment mode | Install |
| --- | --- |
| Behavioral control with TDT hardware, no electrophysiology | **TDT ActiveX Controls** |
| Electrophysiology with OpenEx | **TDT OpenEx** and **TDT OpenDeveloper Controls** |
| Direct RPvds circuits without OpenEx or Synapse | A working MATLAB-to-TDT ActiveX path (so EPsych can talk to RPco.x devices and load RPvds circuits) |

If you have no TDT hardware, you can skip this entirely — EPsych runs protocols against a software-only backend (`hw.Software`), and other backends have their own requirements. See [[Hardware-Abstraction-Layer]].

> 🚧 The **Intan RHX**, **Teensy**, and **Bpod** backends are still under development and may not be fully functional yet — treat setup instructions for them as provisional, and validate on your own rig before collecting data.

## Install EPsych

### 1. Clone with submodules

EPsych's stimulus-generation package, [stimgen](https://github.com/dstolz/stimgen), lives in a separate repository attached as a git submodule at `obj/stimgen/`. **The clone must include it:**

```bash
git clone --recurse-submodules https://github.com/dstolz/epsych2.git
```

If you already cloned without `--recurse-submodules`, or copied the folder instead of cloning:

```bash
cd epsych2
git submodule update --init --recursive
```

Do not skip this step. Without stimgen, protocols containing stimulus parameters load with **silently degraded values** instead of failing outright. `epsych_startup` checks for the submodule and prints an actionable warning if it is missing — heed it.

> ⚠️ **The submodule failure is silent, not loud.** A missing `obj/stimgen/` does not raise an error when a protocol loads — the stimulus values are simply wrong. If you copied the folder instead of cloning it, or cloned without `--recurse-submodules`, run `git submodule update --init --recursive` before you trust any stimulus parameter.

Clone to a stable folder (for example `C:\src\epsych2`); moving the repository later means redoing the path setup.

### 2. Clone granary, the logging package

EPsych's logging package, [granary](https://github.com/dstolz/granary), also lives in a separate repository — but unlike stimgen it is **not** a submodule, so the clone above does not bring it. Clone it beside your EPsych checkout:

```bash
git clone https://github.com/dstolz/granary.git
```

That gives you `C:\src\epsych2` and `C:\src\granary` side by side, which is where `epsych_startup` looks. To keep it somewhere else — a shared drive, one copy for several projects — say so once and EPsych remembers:

```matlab
setpref('EPsych','GranaryPath','D:\shared\granary')   % the folder holding +granary
```

`vprintf` is a thin facade over `granary.printf`, so nothing in EPsych can log without it.

> 🔑 **This one fails loudly, and that is the point.** A missing stimgen degrades silently and hands you wrong stimulus values; a missing granary stops `epsych_startup` with clone instructions. Silence is dangerous when the numbers still look plausible, and pointless when nothing can write a log at all.

### 3. Set up the MATLAB path

In MATLAB:

```matlab
addpath('C:\path\to\epsych2')
epsych_startup
```

`epsych_startup` finds the repository root, rebuilds the EPsych path entries, adds visible subdirectories to the MATLAB path, locates granary, and verifies the stimgen submodule is present. Run it once each time you open MATLAB (or add it to your `startup.m`).

> 🔑 **`epsych_startup` runs once per MATLAB session, and the repository must stay put.** The path entries are built from wherever the repo currently sits, so moving or renaming the folder after setup means redoing `addpath` — clone somewhere stable such as `C:\src\epsych2`.

## First-run validation

Validate the MATLAB side in this order — it separates path problems from hardware problems.

> 🔑 **Prove the MATLAB side works before connecting hardware.** Every GUI opens and every protocol compiles with no hardware attached, because a new protocol ships with an `hw.Software` backend. Doing it in this order means a failure at step 2 is a path problem and a failure after step 6 is a hardware problem — never both at once.

### Step 1: startup runs cleanly

```matlab
epsych_startup
```

Expect no errors, and EPsych functions become discoverable (`which epsych_startup`, `which epsych.RunExpt`).

### Step 2: the session GUI opens

```matlab
epsych.RunExpt
```

The main session window should open with menus and buttons rendering correctly. If this works, EPsych itself is available even with no hardware connected. See [[Running-a-Session]].

### Step 3: the Protocol Designer opens

```matlab
epsych.ProtocolDesigner
```

You should be able to create or inspect a protocol (`.eprot`) file. See [[Designing-Protocols]].

### Step 4 (optional): repository metadata

```matlab
E = EPsychInfo;
disp(E.meta)
```

This confirms the toolbox can report its version and git commit — the same metadata that gets stamped into saved data.

Once a session config is loaded in RunExpt, the built-in Self-Test (**Help → Diagnostics → Run Self-Test...**) runs a much deeper validation, including an "Environment & installation" group that checks the path, the stimgen submodule, and logging — including a round-trip proving stimgen's own messages reach the session log. See [[Running-a-Session]].

The other tools install alongside the session window rather than separately: once RunExpt opens, its **Utilities** menu launches the Protocol Designer (`Ctrl+P`), Stimulus Player, Stimulus Inspector, Calibration GUI, and the rest, so there is nothing else to add to the path.

## Recommended sequence for a new lab machine

1. Install MATLAB and confirm it launches cleanly.
2. Install the TDT software your workflow needs (if any).
3. Clone EPsych with `--recurse-submodules`.
4. Clone granary beside it.
5. Run `epsych_startup`.
6. Open `epsych.RunExpt`, then `epsych.ProtocolDesigner`.
7. Only after the MATLAB-side flow is stable, connect and test hardware.

## Common setup issues

**MATLAB cannot find EPsych functions.** The repository root is not on the path, `epsych_startup` was not run, or the repo was moved after setup. Re-run `addpath(...)` and `epsych_startup`, then verify with `which epsych.RunExpt`.

**GUIs open but hardware control does not work.** Usually missing TDT software, ActiveX registration issues, or a mismatch between your experiment mode and the installed TDT components. Confirm what your protocol expects (OpenEx vs. direct RPvds), and test the TDT side independently before debugging EPsych. See [[Troubleshooting]].

**Protocols load with wrong or empty stimulus values.** Almost always a missing stimgen submodule — run `git submodule update --init --recursive` and restart MATLAB.

**`epsych_startup` stops, saying granary was not found.** The logging package is a separate repository and not a submodule. Clone it beside your checkout (`git clone https://github.com/dstolz/granary.git`), or point at an existing copy with `setpref('EPsych','GranaryPath',...)`.

**A MEX component is missing.** Configure `mex -setup` and build only the specific missing component.

## Where to go next

- [[Quick-Start]] — a condensed first session, end to end
- [[Designing-Protocols]] — building `.eprot` protocol files
- [[Running-a-Session]] — the RunExpt session GUI in detail
- [[Stimuli-and-Calibration]] — stimgen and speaker calibration
- Full installation reference: [documentation/overviews/Installation_Guide.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Installation_Guide.md)
