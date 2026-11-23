# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> Generating a Behavior GUI with AI

A behavior GUI is one of the best things in this toolbox to hand to an AI assistant. The contract is tiny — subclass `gui.BehaviorGUI`, write one `build(fig)` method — the helpers are documented in one file, there are two working reference implementations in the repository, and the whole thing can be verified headlessly in about ten seconds. This page is the recipe: what context to give the model, what to ask for, what good output looks like, and how to check it before it ever runs an animal.

This is the AI-assisted route to the same destination as [[Building a Behavior GUI|Building-a-Behavior-GUI]] — read that page first if you have not built one by hand. You still need to know what the widgets do; the model writes the layout, not the experiment.

> 🖱️ If the layout is all you want, [[Behavior GUI Builder|Behavior-GUI-Builder]] gets there without a model in the loop: drag the components onto a grid and export the subclass. Come back here when you need hooks, custom scoring, or a component the palette does not carry.

> ⚠️ **The rule that makes this safe:** a generated GUI is *reviewed code that drives real hardware*. Every button on it can open a valve, deliver a shock, or start a session. Read what the model wrote, run the headless check below, then run a simulated session — before you put a subject in the box.

## Table of contents

- [Why this works well](#why-this-works-well)
- [Step 1 — Give the model the right context](#step-1--give-the-model-the-right-context)
- [Step 2 — Dump your protocol's parameter inventory](#step-2--dump-your-protocols-parameter-inventory)
- [Step 3 — Write the prompt](#step-3--write-the-prompt)
- [Step 4 — What good output looks like](#step-4--what-good-output-looks-like)
- [Step 5 — Verify before it touches an animal](#step-5--verify-before-it-touches-an-animal)
  - [The headless check](#the-headless-check)
  - [Then run it for real](#then-run-it-for-real)
- [Step 6 — Iterating](#step-6--iterating)
- [Review checklist](#review-checklist)
- [Prompt recipes for common additions](#prompt-recipes-for-common-additions)
- [What to write yourself](#what-to-write-yourself)
- [See also](#see-also)

## Why this works well

`gui.BehaviorGUI` was designed with a small surface, and that surface happens to be what an AI assistant needs:

- **One required method.** Everything else — the figure, listeners, teardown, position persistence, update-button wiring — is the base class's job. The model cannot get those wrong because it does not write them.
- **Wrong guesses fail loudly but harmlessly.** `addControl`/`addButton` skip parameter names that do not resolve, and `add` returns `[]` for a component the session cannot support, so a hallucinated `ToneLevl` produces a missing widget and a debug-level log line, not a crash and not a wrong value written to hardware.
- **Verification is cheap.** The check in [Step 4](#step-4--what-good-output-looks-like) constructs the GUI against your real protocol, fires a trial's worth of events, and tears it down — headless, in one `matlab -batch` call.
- **There are two worked examples in the repo** for the model to imitate, one minimal and one that uses every hook.

## Step 1 — Give the model the right context

The single biggest determinant of output quality is what the model reads before it writes. In [Claude Code](https://claude.com/claude-code) (or any assistant with filesystem access) point it at these paths; in a browser chat, paste their contents.

| Path | What it supplies |
|---|---|
| [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md) | The API reference — every helper, every hook, every constructor option |
| [examples/customgui/ExampleBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/customgui/ExampleBehaviorGUI.m) | The minimal template to imitate |
| [examples/detection_task/DetectionBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/DetectionBehaviorGUI.m) | A worked subclass using every hook, an online analysis, and a live plot |
| [documentation/design/Customized_GUI_Instructions.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/Customized_GUI_Instructions.md) | The surrounding concepts — parameters, events, layout strategy |
| [CLAUDE.md](https://github.com/dstolz/epsych2/blob/master/CLAUDE.md) (repo root) | House conventions: `vprintf` not `fprintf`, `arguments` blocks, naming, no compiler directives. Claude Code reads this automatically |
| **Your protocol's parameter list** | See Step 2 — this is the one thing not already in the repo |

Two of those are load-bearing and often skipped. `CLAUDE.md` is what keeps the generated file looking like the rest of the toolbox instead of like generic MATLAB. And the parameter list is what stops the model from inventing names.

## Step 2 — Dump your protocol's parameter inventory

Models are good at MATLAB and good at layout. They are not psychic about your `.eprot` file, and an invented parameter name produces a control that silently never appears. Give them the real list:

```matlab
P = epsych.Protocol.load('D:\epsych_files\protocols\MyTask.eprot');
for hIdx = 1:numel(P.Interfaces)
    H = P.Interfaces(hIdx);
    for mIdx = 1:numel(H.Module)
        for p = H.Module(mIdx).Parameters
            fprintf('%-18s %-9s %-6s %-8s %s\n', p.Name, p.Type, ...
                string(p.isTrigger), p.Access, p.Unit);
        end
    end
end
```

For the worked-example detection protocol that prints:

```text
TrialType          Integer   false  Any
ToneLevel          Float     false  Any      dB SPL
ToneFreq           Float     false  Any      Hz
ToneDur            Float     false  Any      ms
RewardVol          Float     false  Any      uL
ITI                Float     false  Any      ms
RespWinDelay       Float     false  Any      ms
RespCode           Integer   false  Read
InTrial            Boolean   false  Read
x_NewTrial_1       Float     true   Any
x_ResetTrig_1      Float     true   Any
x_TrialComplete_1  Float     true   Any
Reward             Float     true   Any
```

> ⚠️ **An invented parameter name is a control that silently never appears.** The helpers skip names that do not resolve — safe, but invisible. The real inventory is the one thing the model cannot get from the repository, so paste it into the prompt and check every name in the output against it.

Four columns, and each one tells the model something it needs: `isTrigger` decides button versus control, `Access = Read` decides monitor versus control, `Unit` writes the label, and `Type` decides the widget. Paste the whole block into the prompt.

## Step 3 — Write the prompt

A good prompt names the parameters, states the layout intent, and says which hooks matter. Everything else the model should get from the reference files.

````text
Write a gui.BehaviorGUI subclass named ToneDetectBehaviorGUI for my tone-detection
protocol. Read documentation/gui/gui_BehaviorGUI.md for the API,
examples/customgui/ExampleBehaviorGUI.m for the template, and
examples/detection_task/DetectionBehaviorGUI.m for a worked example with hooks.
Follow the conventions in CLAUDE.md.

The protocol's parameters:

  TrialType          Integer   trigger=false  Any
  ToneLevel          Float     trigger=false  Any    dB SPL
  ToneFreq           Float     trigger=false  Any    Hz
  ToneDur            Float     trigger=false  Any    ms
  RewardVol          Float     trigger=false  Any    uL
  RespCode           Integer   trigger=false  Read
  InTrial            Boolean   trigger=false  Read
  Reward             Float     trigger=true   Any

Layout: a header line showing the upcoming trial and a running tally; a
manual-reward button; a left column of editable session controls
(ToneFreq, ToneDur, RewardVol) with an update button; a live monitor of
InTrial and RespCode on the right.

createPsych should return a psychophysics.Detection tracking ToneLevel on
go trials. Use onNewTrial to announce the trial and onNewData to update the
tally. Do not write a destructor.
````

Things worth stating explicitly, because the default is otherwise:

- **"Do not write a destructor."** Left to itself a model will often add one out of habit. The registry already handles teardown, and a hand-written destructor that forgets `delete@gui.BehaviorGUI(obj)` leaks listeners.
- **"Do not create the figure yourself."** The base class owns the `uifigure`; `build` receives it.
- **The hooks you actually want.** Asking for all six when you need two produces empty stubs.
- **Which plots.** `gui.components.PsychPlot` needs a classic `axes`, not a `uiaxes` — say so, or point at `DetectionBehaviorGUI`, which comments the reason.

## Step 4 — What good output looks like

This is real output for the prompt above, and it passes every check in the next section:

```matlab
classdef ToneDetectBehaviorGUI < gui.BehaviorGUI
    % ToneDetectBehaviorGUI  Behavior GUI for the tone-detection protocol.

    properties (SetAccess = private)
        TrialLabel matlab.ui.control.Label
        TallyLabel matlab.ui.control.Label
    end

    methods
        function obj = ToneDetectBehaviorGUI(RUNTIME)
            obj@gui.BehaviorGUI(RUNTIME, Name = 'Tone Detection', ...
                DefaultPosition = [100 100 1000 620]);
            if nargout == 0, clear obj; end
        end
    end

    methods (Access = protected)
        function p = createPsych(obj, R)
            p = [];   % the self-test opens this GUI against a runtime with no parameters
            if isfield(obj.P, 'ToneLevel')
                p = psychophysics.Detection(R, obj.P.ToneLevel, ...
                    StimulusTrialType = epsych.BitMask.TrialType_0);
            end
        end

        function build(obj, fig)
            g = uigridlayout(fig, [3 2]);
            g.RowHeight   = {26, 60, '1x'};
            g.ColumnWidth = {300, '1x'};

            obj.TrialLabel = uilabel(g, Text = 'Waiting for first trial...');
            obj.TrialLabel.Layout.Row = 1; obj.TrialLabel.Layout.Column = 1;
            obj.TallyLabel = uilabel(g, Text = '', HorizontalAlignment = 'right');
            obj.TallyLabel.Layout.Row = 1; obj.TallyLabel.Layout.Column = 2;

            row = uigridlayout(g, [1 3]);
            row.Layout.Row = 2; row.Layout.Column = [1 2];
            obj.addButton(row, 'Reward', Text = 'Manual Reward');

            col = obj.controlColumn(g, Title = 'Session Controls', Row = 3, Column = 1);
            obj.addControl(col, 'ToneFreq',  Text = 'Tone Frequency (Hz)');
            obj.addControl(col, 'ToneDur',   Text = 'Tone Duration (ms)');
            obj.addControl(col, 'RewardVol', Text = 'Reward Volume (uL)');
            obj.addUpdateButton(col);

            pnl = uipanel(g, 'Title', 'Live Values');
            pnl.Layout.Row = 3; pnl.Layout.Column = 2;
            obj.add('gui.components.Parameter_Monitor', pnl, {'InTrial', 'RespCode'}, pollPeriod = 0.5);
        end

        function onNewTrial(obj, ~, event)
            T = event.Data;
            lvl = T.trials{T.NextTrialID, T.writeParamIdx.ToneLevel};
            obj.TrialLabel.Text = sprintf('Trial %d: %g dB SPL', T.TrialIndex, lvl);
        end

        function onNewData(obj, ~, ~)
            P = obj.Psych;
            if isempty(P) || isempty(P.DATA), return; end
            R = P.Results;
            obj.TallyLabel.Text = sprintf('%d trials | %d hits | %d false alarms', ...
                P.trialCount, sum(R.N.Hit), R.Catch.FalseAlarm);
        end
    end
end
```

Note the `isfield` guard in `createPsych` — the pre-flight self-test opens every behavior GUI against a runtime with **no** parameters, and `obj.P.ToneLevel` would error there. The helper methods need no such guard; only code that touches `obj.P` directly does.

## Step 5 — Verify before it touches an animal

### The headless check

Save this as `check_behaviorgui.m` somewhere on your path. It loads your real protocol, builds a runtime from it, constructs the GUI, broadcasts a trial's worth of events with the payloads the runtime actually sends, tears everything down, and then repeats the empty-runtime launch that the pre-flight self-test performs.

```matlab
function check_behaviorgui(className, protocolFile)
% check_behaviorgui(className, protocolFile)
% Headless check for a gui.BehaviorGUI subclass.
%
%   matlab -batch "check_behaviorgui('MyTaskGUI','D:\protocols\MyTask.eprot')"

global GVerbosity
GVerbosity = 2;   % level 2 names every parameter the GUI asked for and missed

P = epsych.Protocol.load(protocolFile);
if P.needsCompile, P.compile(); end

RUNTIME = epsych.Runtime;
RUNTIME.isTest = true;
RUNTIME.EVENTS = epsych.EventHub;
RUNTIME.Interfaces = P.Interfaces;   % connects the protocol's own interfaces

% Dispatch normally assigns a live Value to every parameter before the GUI
% opens; do it here from the design-time Values.
for p = RUNTIME.all_parameters(Access='All', includeTriggers=true)
    v = p.Values; if iscell(v), v = v{1}; end
    if ~ischar(v) && ~isscalar(v), v = v(1); end
    ac = p.Access; p.Access = 'Any'; p.Value = v; p.Access = ac;
end

g = feval(className, RUNTIME);
assert(isvalid(g) && isvalid(g.h_figure), 'GUI did not open');
fprintf('PASS: %s constructed against %d parameters\n', className, numel(fieldnames(g.P)));

% One trial's worth of events, with the payloads the real runtime sends
C = P.COMPILED;
T = struct('protocol', P, 'Subject', epsych.DefaultSubject(struct('Name','Test','BoxID',1)), ...
    'BoxID', 1, 'parameters', C.parameters, 'trials', {C.trials}, ...
    'writeparams', {C.writeparams}, 'TrialIndex', 1, 'NextTrialID', 1);
T.writeParamIdx = cell2struct(num2cell(1:numel(C.writeparams)), C.writeparams, 2);
T.DATA = RUNTIME.all_parameters(Access='Read', asStruct=true, valueOnly=true);
T.DATA.TrialIndex = 1; T.DATA.TrialID = 1;

RUNTIME.EVENTS.notify('NewTrial',   epsych.TrialsData(T));
RUNTIME.EVENTS.notify('NewData',    epsych.TrialsData(T));
RUNTIME.EVENTS.notify('ModeChange', epsych.eventModeChange(hw.DeviceState.Stop));
fprintf('PASS: event hooks ran\n');

fig = g.h_figure;
delete(g);
assert(~isvalid(fig), 'figure survived teardown');
t = timerfindall;
assert(isempty(t) || ~any(startsWith({t.Name}, 'Parameter_Monitor_Timer')), ...
    'a monitor timer leaked');
fprintf('PASS: teardown clean\n');

% The pre-flight self-test opens the behavior GUI against a runtime with no
% interfaces; nothing in build() may assume a parameter exists.
bare = epsych.Runtime; bare.isTest = true; bare.EVENTS = epsych.EventHub;
g = feval(className, bare);
assert(isvalid(g) && isvalid(g.h_figure), 'GUI did not open without parameters');
delete(g);
fprintf('PASS: opens against an empty runtime\n');
end
```

Run it — this takes seconds, and in Claude Code you can simply ask the assistant to run it and fix what it finds:

```text
matlab -batch "check_behaviorgui('ToneDetectBehaviorGUI','D:\protocols\MyTask.eprot')"
```

A clean pass looks like this:

```text
PASS: ToneDetectBehaviorGUI constructed against 13 parameters
PASS: event hooks ran
PASS: teardown clean
PASS: opens against an empty runtime
```

Each line rules out a specific class of generated-code bug: construction catches layout errors and bad helper arguments, the event pass catches hooks that misread `event.Data`, teardown catches leaked timers and components, and the empty-runtime launch catches unguarded `obj.P.Whatever` in `createPsych`.

The `GVerbosity = 2` at the top is the trick that catches hallucinated parameter names. Level 2 is where `gui.BehaviorGUI` logs skipped controls, so a typo shows up as a line naming it:

```text
gui.BehaviorGUI: parameter "ToneLevl" not available; control skipped
```

In the empty-runtime section every name is reported skipped — that is expected, and the list is a useful audit of exactly which parameters the GUI asked for.

### Then run it for real

> ⚠️ **A clean headless pass proves the class is well-formed, not that the GUI is correct.** It cannot know that a button is wired to the wrong valve or that a label lies. Run it interactively against a software runtime, then run a full simulated session, before an animal is in the box.

The headless check proves the class is well-formed. It does not prove the GUI is *right*. Two more steps, in order:

1. **Launch it interactively against a software runtime.** Copy [examples/customgui/run_example.m](https://github.com/dstolz/epsych2/blob/master/examples/customgui/run_example.m), swap in your parameter names and class, and click every control. This is where you notice that a label is wrong or a column is too narrow.
2. **Run a full simulated session.** [examples/detection_task/run_detection_session.m](https://github.com/dstolz/epsych2/blob/master/examples/detection_task/run_detection_session.m) is the pattern: it stands up a runtime, dispatches real trials, and drives a simulated observer for 120 trials. Plots, tallies, and per-trial hooks only reveal their bugs under a real trial sequence.

Finally, `epsych.RunExpt`'s **Help > Self Test** exercises the configured behavior GUI as check I6 — a free confirmation that your class survives the session's own pre-flight.

## Step 6 — Iterating

- **Paste errors back verbatim,** including the stack. MATLAB errors name the file and line; that is usually enough for a one-shot fix.
- **Screenshot the window** and paste it in for layout problems. "The controls column is too narrow and the plot is squashed" is much easier to act on with the picture attached.
- **Ask for the smallest change.** "Change only `build`; leave the hooks alone" prevents an unrelated rewrite of code you already reviewed.
- **Re-run the headless check after every change.** It costs seconds and it catches the regression the model did not mention.

## Review checklist

Skim the generated file against this list before running it. These are the mistakes that actually recur, not generic MATLAB advice.

| Check | Why |
|---|---|
| Constructor's first line is `obj@gui.BehaviorGUI(RUNTIME, ...)` | The base must run before anything else touches `obj` |
| `if nargout == 0, clear obj; end` at the end of the constructor | Keeps `feval(FUNCS.BehaviorGUI, RUNTIME)` from dumping the object to the command window |
| No destructor, no `closeGUI` override, no `CloseRequestFcn` | The registry handles teardown; a partial override leaks listeners and timers |
| No `uifigure`/`figure` call in `build` | The base class owns the figure and hands it to you |
| No `addlistener(RUNTIME.EVENTS, ...)` | Use the `onNewTrial`/`onNewData`/`onModeChange` hooks; hand-rolled listeners are not torn down |
| Every parameter name matches the Step 2 inventory | An invented name is a control that silently never appears |
| `obj.P.Foo` accesses in `createPsych` are guarded with `isfield` | The self-test opens the GUI against a runtime with no parameters |
| `vprintf`, never `fprintf` | House convention; `fprintf` bypasses the session log |
| No `%#ok<...>` compiler directives | House convention |
| `gui.components.PsychPlot` gets a classic `axes(panel)`, not a `uiaxes` | `PsychPlot` needs a classic axes; `uiaxes` fails at draw time |
| Components built with their native API are passed to `obj.register(...)` | Otherwise they leak when the window closes |
| Session-control toggles are `addButton`, not `addControl` | Buttons deliberately skip the trial-table sync that toggles rely on to self-clear |

## Prompt recipes for common additions

Short follow-ups, each assuming the model still has the reference files in context:

- **Staircase plot** — *"Add a `psychophysics.Staircase` on `Depth` in `createPsych` and plot it into a `uiaxes` in the right column."*
- **Trial history table** — *"Add a `gui.components.History` over `obj.Psych` in a new panel; register it for teardown."*
- **Parameter scatter** — *"Add a `gui.components.ParameterScatter` with X = Trial Number and Y = ToneLevel below the monitor."*
- **Phase selector** — *"Add a `gui.components.PhaseSelector` pointed at `D:\epsych_files\phases` so the operator can switch training stages mid-session."*
- **Deferred setup** — *"Move the plot setup into `obj.defer(...)` so it runs at the first trial, when the trial table exists."*

## What to write yourself

Models are strong on layout and boilerplate and weak on things that live in your rig rather than in the repository. Write these by hand, or at minimum check them line by line:

> 🔑 **A GUI displays state; it must not implement the task.** Contingency and timing belong in a [[trial selector|Trial-Selectors]] or in the rig. If a generated `onNewData` starts deciding trial outcomes, that is the line to move, not to review.

- **Which `epsych.BitMask` bits your rig actually sets.** The model will guess `Hit`/`Miss` conventions from the examples; whether your RPvds circuit or Teensy program sets them is a fact about your hardware.
- **RPvds tag names and hardware-specific parameter semantics.** Nothing in the repo tells the model what `x_Speaker_2` does in your circuit.
- **Timing and contingency.** A GUI displays state; it should not implement the task. If a generated `onNewData` starts deciding trial outcomes, that logic belongs in a [[trial selector|Trial-Selectors]] or the rig.
- **Anything that triggers on its own.** Review every `addButton` and every `PostUpdateFcn` before the first live session.

## See also

- [[Building a Behavior GUI|Building-a-Behavior-GUI]] — the hand-written route, and the reference for every helper mentioned here
- [[Behavior GUI Builder|Behavior-GUI-Builder]] — the drag-and-drop route, which emits the same helper calls a good model would
- [[GUI Framework Internals|GUI-Framework-Internals]] — how the registry, listeners, and lifecycle work
- [[Runtime and Events|Runtime-and-Events]] — the event system the hooks subscribe to
- [[RunExpt Self-Test|RunExpt-SelfTest]] — the pre-flight that launches your behavior GUI against an empty runtime
- [documentation/gui/gui_BehaviorGUI.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorGUI.md) — full API reference (give this to the model)
- [Claude Code documentation](https://docs.claude.com/en/docs/claude-code) — installing and running the CLI, and how `CLAUDE.md` is loaded
