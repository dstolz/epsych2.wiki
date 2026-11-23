![EPsych2 — design, run, and analyze behavioral experiments in MATLAB](images/banner.svg)

**EPsych** is a MATLAB toolbox for designing and running behavioral experiments — protocol design, session control, hardware integration (TDT and others), stimulus generation and calibration, and real-time psychophysical analysis. It is developed and used daily in working laboratories, and it is built to be extended: new paradigms, custom behavior GUIs, and new hardware backends all plug into a stable core.

[List of Publications that have used EPsych](https://github.com/dstolz/epsych2/wiki/Publications)

```matlab
addpath('C:\path\to\epsych2')
epsych_startup            % add the toolbox to the MATLAB path (run once per session)

epsych.ProtocolDesigner   % design the experiment
epsych.RunExpt            % run the session
```

![Design a protocol, configure subjects, run the session, analyze the data](images/workflow-diagram.svg)

*An experiment moves left to right: the protocol is designed once, the session is configured and run daily, and the saved data is decoded and analyzed.*

> 🔑 **Clone with `--recurse-submodules`.** Stimulus generation ([stimgen](https://github.com/dstolz/stimgen)) and logging ([granary](https://github.com/dstolz/granary)) live in separate repositories attached as submodules. Without granary, `epsych_startup` stops. Without stimgen, protocols containing stimulus parameters load with **silently degraded values** rather than failing — nothing errors, the numbers are just wrong. On an existing clone: `git submodule update --init --recursive`.

> 🔑 **You do not need hardware to learn any of this.** Every new protocol starts with an `hw.Software` backend, so protocols compile and sessions run on a laptop with nothing plugged in.

---

## 🎓 Your First Experiment

Never run an EPsych session? [[Your First Experiment|Your-First-Experiment]] is a
hands-on tutorial that builds a complete Go/No-Go experiment and runs it with
**you as the subject** — press a RESPOND button when a lamp flashes, withhold
when it stays dark. It drives the same timer chain, trial selector, crash-safe
journal, and data files a real rig does, so the only thing missing is the
hardware. No hardware needed, about half an hour.

| Step | Page | You will |
|---|---|---|
| — | [[Start Here\|Your-First-Experiment]] | See what the tutorial builds, and run the whole thing in one command |
| 1 | [[The Protocol\|First-Experiment-Protocol]] | Build the experiment's design — conditions, timing, data fields — as an `.eprot` file |
| 2 | [[The Behavior GUI\|First-Experiment-Behavior-GUI]] | Meet the GUI you'll respond in, and see how it stands in for the rig hardware |
| 3 | [[Run the Session\|First-Experiment-Running]] | Run the experiment — the one-command way, then the real way through `epsych.RunExpt` |
| 4 | [[Your Data\|First-Experiment-Data]] | Find the saved files and decode your own hit rate, d′, and reaction times |
| → | [[Two-AFC Task\|Two-AFC-Task]] | The follow-on tutorial: two-choice discrimination, choice curves, and bias |

```matlab
addpath('examples/first_experiment')
run_first_experiment            % 40 trials; saves your data automatically
explore_first_data              % decode + plot the session you just ran
```

*That is the impatient route. The pages above build the same session a piece at a time.*

Beyond the tutorial, this wiki has **two paths** through those stages. Pick the one that matches what you're here to do.

---

## 🧪 I run experiments

You use the GUIs: design protocols, run sessions, calibrate speakers, train animals — and maybe build a custom GUI for your behavior box.

| Start here | Then |
|---|---|
| [[Installation and Setup\|Installation-and-Setup]] | Get MATLAB, the toolbox, and (optionally) TDT software working |
| [[Quick Start\|Quick-Start]] | A first end-to-end session, no hardware required |
| [[What Runs Where\|What-Runs-Where]] | The split that shapes every paradigm: hardware owns the deadlines, MATLAB owns everything else |
| [[Designing Protocols\|Designing-Protocols]] | Build `.eprot` protocol files in the Protocol Designer |
| [[Running a Session\|Running-a-Session]] | Subjects from the roster, trial preview, run/pause/stop, the Parameter Debugger |
| [[Subjects and Projects\|Subjects-and-Projects]] | The shared roster: pick today's animals in two clicks, and see whose protocol changed |
| [[Stimuli and Calibration\|Stimuli-and-Calibration]] | Preview stimuli and calibrate speaker output (dB SPL → volts) |
| [[Parameter Files and Phases\|Parameter-Files-and-Phases]] | Switch training phases without editing the protocol |
| [[Training and Online Analysis\|Training-and-Online-Analysis]] | Adaptive training, history tables, performance plots |
| [[Metrics Explorer\|Metrics-Explorer]] | Map d′, criterion, A′ and the rest over every hit and false-alarm rate, to judge a session's numbers |
| [[Behavior GUI\|Behavior-GUI]] | The window your operator watches: what it is, and the three ways to build one for your box |
| [[Teensy Trial Designer\|Teensy-Trial-Designer]] 🚧 | Design operant paradigms as state machines for a Teensy board |
| [[Video and Peripherals\|Video-and-Peripherals]] | Webcam recording, syringe-pump reward delivery, motorized commutators |
| [[Utilities]] | Every standalone tool that ships with the toolbox, and which ones you can open mid-session |
| [[Data and Save Functions\|Data-and-Save-Functions]] | What gets saved, and how to decode trial outcomes |
| [[Troubleshooting]] | Self-Test diagnostics, the Parameter Debugger, logs, and common fixes |
| [[Application Notes\|Application-Notes]] | Field notes from working rigs: measurements that surprised someone, and why |

## 🔧 I extend the software

You write MATLAB code against the framework: new hardware backends, trial selectors, analysis classes, GUI components, or paradigm-specific behavior.

| Start here | Then |
|---|---|
| [[Developer Orientation\|Developer-Orientation]] | Repository map, architecture, and where to look when changing things |
| [[Class Reference\|Class-Reference]] | Every class in the toolbox, grouped by topic — diagram, members, and defaults, one page each |
| [[Runtime and Events\|Runtime-and-Events]] | `epsych.Runtime`, the timer chain, and the `NewTrial`/`NewData`/`ModeChange` event system |
| [[Trial Lifecycle\|Trial-Lifecycle]] | A trial from dispatch to data save, and where your code hooks in |
| [[Protocol Internals\|Protocol-Internals]] | The `epsych.Protocol` data model, compile, and serialization |
| [[Subject Roster Internals\|Subject-Roster-Internals]] | `epsych.SubjectRoster`: the join table, the shared-file model, and the session commit |
| [[Hardware Abstraction Layer\|Hardware-Abstraction-Layer]] | `hw.Interface`, `hw.Module`, `hw.Parameter`, and the backend roster |
| [[hw.Interface Class Reference\|hw.Interface-Class-Reference]] | Class card for `hw.Interface`: the abstract contract, the inherited helpers, and a class diagram of the layer |
| [[Writing a Hardware Backend\|Writing-a-Hardware-Backend]] | Author a new backend — including the registration gotchas |
| [[Stimgen Integration\|Stimgen-Integration]] | The `stimgen` submodule contract and the `stimbridge` seam |
| [[Trial Selectors\|Trial-Selectors]] | Pluggable trial selection, including closed-loop paradigms |
| [[Psychophysics Framework\|Psychophysics-Framework]] | Online/offline analysis classes: Detection, Staircase, BestPEST, MLP |
| [[GUI Framework Internals\|GUI-Framework-Internals]] | `gui.BehaviorGUI` internals and the reusable component library |
| [[HTML Components in Behavior GUIs\|HTML-Components-in-Behavior-GUIs]] | When a `uihtml` view suits a behavior GUI, and when native components are the better choice |
| [[Teensy Program Model\|Teensy-Program-Model]] 🚧 | State-table model, compiler, simulator, and wire protocol |
| [[Contributing and Conventions\|Contributing-and-Conventions]] | Coding standards, logging, testing, and git practices |

> 🚧 **Under development.** The **Teensy**, **Bpod**, and **Intan RHX** hardware integrations (`hw.Teensy`, `hw.Bpod`, `hw.Intan_RHX`, and the `obj/+teensy/` trial-program tooling) are still being built and validated. They are documented here because they are usable and worth experimenting with, but expect gaps, rough edges, and API changes without notice — do not depend on them for production data collection. The TDT (`hw.TDT_RPcox`), software-only (`hw.Software`), and NE-1000 pump (`hw.NE1000`) paths are the mature ones. See [[Hardware-Abstraction-Layer]] for per-backend status. The [[subject roster|Subjects-and-Projects]] carried this marker while it was being validated and no longer does — it and its window are stable.

## 📄 Reference overviews

Wiki mirrors of the repository's [documentation/overviews/](https://github.com/dstolz/epsych2/tree/master/documentation/overviews/) documents — the broader companions to the curated pages above; for those, the repository copies are the authoritative versions. The [[Class Reference\|Class-Reference]] is the exception: it lives only here, because the per-class pages it indexes do.

| Page | What it covers |
|---|---|
| [[Toolbox Overview\|Toolbox-Overview]] | Which tools matter first, organized by workflow rather than by folder |
| [[Installation Guide\|Installation-Guide]] | Full setup reference: TDT software modes, validation sequence, common setup issues |
| [[RunExpt GUI Overview\|RunExpt-GUI-Overview]] | Complete `epsych.RunExpt` reference: toolbar, menus, config files, customization, gotchas |
| [[RunExpt Self-Test\|RunExpt-SelfTest]] | The pre-flight self-test: check groups, statuses, headless use, the `selfTest` backend hook |
| [[Architecture Overview\|Architecture-Overview]] | Repository map for developers: packages, runtime flow, where to look when changing things |
| [[Class Map\|Class-Map]] | Inheritance and runtime dependency maps of the major classes — the shape |
| [[Class Reference\|Class-Reference]] | Every class by name, each with its own page: class diagram, members, defaults — the directory |
| [[Programmer's Toolkit\|Programmers-Toolkit]] | What already exists, indexed by what you are trying to do — read before writing your own |
| [[Runtime Performance\|Runtime-Performance]] | What a running session spends its time on at each trial boundary, and the settings that change it |
| [[Commit History\|Commit-History-Overview]] | The project's development history, month by month, 2019–2026 |

---

## How the pieces fit

![The GUI layer sits on the EPsych core, stimgen, and psychophysics packages, which all reach hardware through the single hw.Interface contract](images/architecture-diagram.svg)

*The GUIs drive the core; the core reaches every rig through one backend contract. Stimulus generation lives in the separate [stimgen](https://github.com/dstolz/stimgen) submodule and is wired in through the `stimbridge` seam — see [[Stimgen-Integration]]. Backend maturity varies: TDT and the software shim are stable, Teensy / Bpod / Intan RHX are 🚧 under development.*

A protocol (designed once) declares the hardware, parameters, and trial structure. A session (run daily) loads that protocol, connects the hardware, and steps through trials on a MATLAB timer, broadcasting `NewTrial` / `NewData` / `ModeChange` events that GUIs and analysis objects subscribe to rather than polling ([[Runtime-and-Events]]).

![The Protocol Designer](images/ProtocolDesigner.png)

*`epsych.ProtocolDesigner` — a toolbar over the protocol's parameter table; interfaces, options, and the compiled preview each open as their own dialog. Designed once per experiment.*

![The RunExpt session window](images/RunExpt.png)

*`epsych.RunExpt` — a toolbar of one-click actions, one row per subject, transport controls, and a status bar that says what to do next. Opened every session.*

## Facts at a glance

- **Language:** MATLAB R2024b (runs on R2014b+)
- **License:** GNU GPL v3.0
- **Stimulus engine:** [stimgen](https://github.com/dstolz/stimgen), a separate repository attached as a git submodule — clone with `--recurse-submodules`
- **Logging:** [granary](https://github.com/dstolz/granary), a second submodule, at `obj/granary`
- **In-repo reference docs:** [documentation/](https://github.com/dstolz/epsych2/tree/master/documentation) (this wiki is the curated guide; the repo docs are the exhaustive reference)
- **Published work:** [[Publications]] — peer-reviewed papers whose experiments were run with EPsych, 2013–present
- **Author:** Daniel Stolzberg, PhD — daniel.stolzberg@gmail.com
