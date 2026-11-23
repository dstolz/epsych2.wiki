# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> Behavior GUI

The **behavior GUI** is the window an operator actually watches while a subject
is working. It is the paradigm's own window: the knobs for *this* task, the
plots that say whether *this* animal is learning, and the buttons that drop a
pellet or arm a trial. Every paradigm has one, and it is the one part of EPsych
a lab is expected to write for itself.

This page is the introduction and the map. The how-to pages are linked
throughout and gathered again [at the bottom](#where-to-go-next).

![DetectionBehaviorGUI at the end of a simulated session](images/DetectionBehaviorGUI.png)

*A behavior GUI for a tone-detection task, at the end of a 150-trial session:
staged parameter controls with a commit button, a running trial log, a
psychometric d′ plot and per-level table that update themselves, and a response
latency scatter. Everything on it is assembled from stock components — this
particular GUI is about 150 lines of layout code
([examples/detection_task/DetectionBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/DetectionBehaviorGUI.m)).*

## Table of contents

- [What it is, and what it is not](#what-it-is-and-what-it-is-not)
- [Knobs and signals](#knobs-and-signals)
- [What you actually write](#what-you-actually-write)
- [Three routes to the same file](#three-routes-to-the-same-file)
- [Telling a session to launch it](#telling-a-session-to-launch-it)
- [It works offline too](#it-works-offline-too)
- [Where to go next](#where-to-go-next)

## What it is, and what it is not

Two windows are open during a session, and they belong to different owners:

| Window | Owns | Changes when |
|---|---|---|
| [[epsych.RunExpt\|Running-a-Session]] — the session console | Subjects, boxes, protocols, start/stop, saving, recording | Almost never — it is the toolbox |
| **The behavior GUI** | This paradigm's controls, feedback, and online analysis | Every time the task changes |

`epsych.RunExpt` runs *any* experiment; the behavior GUI runs *yours*. That
split is why adding a task to EPsych does not mean modifying EPsych.

![A lab's behavior GUI running on TDT hardware](images/AppetitiveDetectionBehaviorGUI_Rig.png)

*A production behavior GUI — `cl_AppetitiveDetection_BehaviorGUI`, an appetitive
tone-in-noise detection task with an adaptive depth staircase — 40 trials into a
Preview on the lab's RZ6, with a simulated animal driving the circuit. Every
panel is a stock component placed by the paradigm's `build` method: trigger
buttons, session clock, next trial, session performance, the staircase plot,
phase selector, parameter controls, a parameter scatter, a live parameter
monitor of the circuit's trial state, and the response history.*

> 🔑 **A behavior GUI is a view and a control panel — not the experiment.** The
> trial sequence, the contingency, and the data all live in the protocol,
> the trial selector, and the runtime. Close the behavior GUI mid-session and
> the session keeps running — nothing in the timer loop depends on the
> window. A GUI that *is* load-bearing — one that scores responses itself —
> is a deliberate special case, used when there is no hardware to do it
> ([[First Experiment — The Behavior GUI\|First-Experiment-Behavior-GUI]]).

## Knobs and signals

Underneath the layout, a behavior GUI only ever does two things.

- **Knobs** — the protocol's parameters (`hw.Parameter`: intertrial interval,
  tone level, reward duration, a trigger that drops a pellet). A widget bound to
  one reads it, writes it, and greys out when the session is not running. Edits
  are *staged* by default and applied together when the operator clicks
  **Update Parameters**, so a half-typed number never reaches an animal
  mid-trial ([[Parameter Files and Phases\|Parameter-Files-and-Phases]]).
- **Signals** — the runtime's events: `NewTrial` when a trial begins, `NewData`
  when one completes, `ModeChange` when the session starts or stops. Displays
  subscribe and redraw themselves; your GUI subclass gets the same events as
  optional hooks ([[Runtime and Events\|Runtime-and-Events]]).

Almost everything you would want on the window already exists as a component —
parameter controls and polled monitors, trial history tables, session
performance panels with hit rate and d′, psychometric and staircase plots,
generic X/Y scatter, phase selectors, a syringe pump panel, a notes pad whose
lines are stamped with the trial and saved into the data file, a screen-capture
button for a notebook entry. The illustrated parts list is
[[Behavior GUI Components|Behavior-GUI-Components]].

Any display can be popped out into a window of its own (right-click → **Open in
Separate Window**), pinned on top while you work in another application, and —
with `RestorePopOuts=true` — reopened next session exactly where it was.

## What you actually write

A behavior GUI is a subclass of `gui.BehaviorGUI` with **one required method**,
`build(fig)`. The base class owns the rest of the lifecycle: the window and its
remembered position, single-instance enforcement, the event listeners, the
commit-button wiring, and a teardown registry that guarantees no listener or
timer outlives the window.

```matlab
classdef MyTaskGUI < gui.BehaviorGUI
    methods
        function obj = MyTaskGUI(RUNTIME)
            obj@gui.BehaviorGUI(RUNTIME, Name='My Task');
            if nargout == 0, clear obj; end
        end
    end

    methods (Access = protected)
        function build(obj, fig)
            g = uigridlayout(fig, [1 2]);

            col = obj.controlColumn(g, Title='Trial Controls', Row=1, Column=1);
            obj.addControl(col, 'ITIDur', Text='Intertrial Interval (s)');
            obj.addButton(col, 'DropPellet', Text='Pellet');
            obj.addUpdateButton(col);

            p = uipanel(g, 'Title', 'Monitor');
            obj.add('gui.components.Parameter_Monitor', p, {'InTrial','RespCode'}, pollPeriod=0.5);
        end

        function onNewData(obj, src, event)
            % runs after every completed trial
        end
    end
end
```

That is a complete, working behavior GUI. The step-by-step version — every
helper, every hook, and a fully worked subclass — is
[[Building a Behavior GUI|Building-a-Behavior-GUI]].

## Three routes to the same file

All three produce the *same kind of file*: a `gui.BehaviorGUI` subclass calling
the same documented helpers. Start on whichever route suits you and finish on
another; nothing is trapped in one of them.

| Route | Use it when | Page |
|---|---|---|
| ✍️ **By hand** | You want hooks, custom scoring, or a component the palette does not carry — and it is the page to read first either way | [[Building a Behavior GUI\|Building-a-Behavior-GUI]] |
| 🖱️ **Drag and drop** | The layout is all you need, and you would rather not write MATLAB GUI code at all. Load a protocol, drag components onto a grid, export the class | [[Behavior GUI Builder\|Behavior-GUI-Builder]] |
| 🤖 **AI-assisted** | You want a first draft from a model — which files to give it, a worked prompt, and a headless check to run before it touches an animal | [[Generating a Behavior GUI with AI\|Generating-a-Behavior-GUI-with-AI]] |

> ⚠️ **However it was produced, it drives real hardware.** Every button on a
> behavior GUI can open a valve, deliver a stimulus, or start a session. Read
> generated code, run it against a software-only runtime, and watch a simulated
> session before a subject is in the box.

## Telling a session to launch it

`epsych.RunExpt` launches the configured GUI at session start as
`feval(FUNCS.BehaviorGUI, RUNTIME)` — one input, no outputs, opens a window.

The class is named on the **project**, not on the rig: **Subjects → Subjects &
Projects**, then **Project → Edit Project...**, and the **Behavior GUI** field
on the Session Defaults tab. Committing that project's animals into a session
is what puts the name on `FUNCS.BehaviorGUI` — so a workstation alternating
between two paradigms gets the right GUI from the animals it is running. The
field has three states: inherit the default, run none, or a named class.
See [[Subjects and Projects|Subjects-and-Projects]].

Only one behavior GUI runs per session. If none is named, the stock
`ep_GenericGUI` auto-discovers the protocol's parameters and puts up a
serviceable control panel — enough to run a session, and a useful second
reference to read.

## It works offline too

Because the components take a plain per-trial `DATA` array as readily as a live
runtime, a behavior GUI is not only a rig instrument:

- **Session review** — `epsych.ReviewSession` reopens a *finished* session in
  the paradigm's own behavior GUI, every display showing what it showed at the
  end, with a trial scrubber to step back through it. No display component had
  to be modified for this to work. See [[Running a Session|Running-a-Session]];
  to find one animal's sessions without a file browser, right-click it in
  [[Subjects and Projects|Subjects-and-Projects#a-subjects-data-files]] and
  choose **View Data Files...**.
- **The pre-flight self-test** launches the GUI against a runtime with no
  hardware attached, which is why `build` must tolerate parameters that do not
  resolve — the helpers skip them quietly. See [[RunExpt Self-Test|RunExpt-SelfTest]].

## Where to go next

**Build one**

- [[Building a Behavior GUI|Building-a-Behavior-GUI]] — the how-to: helpers, hooks, a worked subclass, and what the base class does for you
- [[Behavior GUI Components|Behavior-GUI-Components]] — the parts list: every reusable `gui.*` component, screenshotted on its own, with how it is wired
- [[Behavior GUI Builder|Behavior-GUI-Builder]] — drag the layout onto a canvas and export the class
- [[Generating a Behavior GUI with AI|Generating-a-Behavior-GUI-with-AI]] — have a model draft it, then verify it headlessly

**See one in context**

- [[First Experiment — The Behavior GUI|First-Experiment-Behavior-GUI]] — the tutorial GUI, which also plays the rig's part
- [[Next: a 2AFC task|Two-AFC-Task]] — the same pattern for a two-alternative forced choice

**What it plugs into**

- [[Runtime and Events|Runtime-and-Events]] — the events your hooks subscribe to
- [[Parameter Files and Phases|Parameter-Files-and-Phases]] — the parameter widgets in operator terms, and staged-vs-committed edits
- [[Training and Online Analysis|Training-and-Online-Analysis]] — staircases, psychometric fits, and the analysis objects the displays render
- [[Subjects and Projects|Subjects-and-Projects]] — where the GUI is named, and what else travels with a subject
- [[Running a Session|Running-a-Session]] — the session console beside it, and offline review

**Under the hood**

- [[GUI Framework Internals|GUI-Framework-Internals]] — lifecycle, registry, and how parameter widgets bind to `hw.Parameter`
- [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md) — full API reference for the base class
