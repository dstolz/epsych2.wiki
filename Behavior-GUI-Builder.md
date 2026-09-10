# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> Behavior GUI Builder

`gui.BehaviorBuilder` is a design-time window that produces a working experiment GUI without anyone writing MATLAB GUI code: load a protocol, pick components from a palette, drag rectangles on a snap-to-grid canvas, and export a readable [[gui.BehaviorGUI|Building-a-Behavior-GUI]] subclass.

It is the third route to the same destination. [[Building a Behavior GUI|Building-a-Behavior-GUI]] writes the subclass by hand, [[Generating a Behavior GUI with AI|Generating-a-Behavior-GUI-with-AI]] has a model draft it, and this page drags it into place. The output is the same kind of file in all three cases — a subclass calling the same documented helpers — so you can start here and finish by hand.

```matlab
gui.BehaviorBuilder                     % start a new design
gui.BehaviorBuilder('MyTask.eblt')      % re-open an existing one
```

> 🔑 **The layout is never trapped inside the generated code.** The design lives in an `.eblt` layout-spec file that the builder re-opens; the `.m` file is an artifact of it. Export again after any change and the two stay in step — which is also why hand edits to the generated file do not travel back into the spec.

## Table of contents

- [The window](#the-window)
- [The workflow](#the-workflow)
- [The component palette](#the-component-palette)
- [What comes out](#what-comes-out)
- [Attaching it to a session](#attaching-it-to-a-session)
- [Growing the GUI by hand](#growing-the-gui-by-hand)
- [When the protocol moves](#when-the-protocol-moves)
- [Driving it headlessly](#driving-it-headlessly)
- [Things that catch people](#things-that-catch-people)
- [Going deeper](#going-deeper)

## The window

![gui.BehaviorBuilder mid-design](images/BehaviorBuilder.png)

*Mid-design over the detection example protocol. The left column shows the loaded `.eprot` and its parameter census — 14 parameters, sorted into 4 triggers, 7 controls, and 3 monitors — over the component palette, where **Staircase Plot** is greyed out because the chosen analysis is Detection, not Staircase. Nine regions sit on the 4×4 canvas; the ninth, **Next Trial**, was just dropped into the free bottom-right cell and is therefore selected, so the inspector on the right carries its label, spans, pop-out checkbox, and Delete. The settings bar along the bottom holds the class name, window title, default size, grid dimensions, and the Detection-on-`ToneLevel` analysis that made the Psych Plot and Trial History regions placeable.*

## The workflow

**1. Load a protocol.** *File > Load Protocol...*, or the button in the Protocol panel. The builder flattens every interface's parameters into a snapshot and classifies them exactly as `gui.BehaviorGUI.classifyParameters` does, which is what fills the parameter pickers in the option dialogs later. A design without a protocol still works, but every picker is empty.

**2. Pick a component, then drag.** Select an entry in the palette and drag a rectangle on the canvas — a bare click takes a single cell. The component's options dialog opens immediately, and cancelling it removes the region, so nothing is ever left half-configured.

**3. Arrange.** Drag a region to move it, drag its handles to resize. Everything snaps to whole grid cells, and an overlap is refused — the drag reverts rather than silently stacking two components in one cell. The selected region's label, spans, and pop-out button are edited in the inspector; **Configure...** reopens the options dialog for types that have one. Click a row or column header to set that row's height or column's width, either a pixel count (`60`) or a weight (`1x`).

**4. Set what the class will be.** The bar along the bottom is the generated GUI's identity: class name, window title, default window size, grid dimensions, and the **psych analysis**. That last one is a gate, not a decoration — Trial History, Psych Plot, and Staircase Plot are greyed out until an analysis is chosen, and switching back to *None* is refused while regions that need one still exist.

**5. Export.** *File > Export GUI Code...* saves the `.eblt` first, so the spec and the code can never diverge, then writes `<ClassName>.m`. A file name that disagrees with the class name offers the rename, overwriting a file the builder did not generate warns loudly, and a target folder that is not on the MATLAB path gets an `addpath` hint.

## The component palette

| Category | Components |
|---|---|
| **Controls** | **Control Column** — parameter controls in a titled column, with the Update button added for you · **Button Row** — trigger and toggle buttons, optionally with a Screen Capture button |
| **Displays** | **Parameter Monitor** · **Next Trial** · **Session Performance** · **Parameter Scatter** · **Trial History**\* · **Psych Plot**\* · **Staircase Plot**\* · **Sliding Window**\* · **Online Plot** — names the parameters or bitmask bank to trace · **Buffer Plot** — buffer contents, once per completed trial · **Session Clock** · **Trial Timer** · **Mode Indicator** |
| **Add-ons** | **Session Notes** — stamp format, whether the log starts hand-editable, and **Button only** with its label · **Syringe Pump** — only `Sections` is configurable; everything else follows the rig's saved pump preferences · **Motor Control** — the commutator panel (`gui.components.NanoMotor`), discovered from its own spec; port, speed, move, sections, and **Button only** are optional, and anything left blank follows the operator's remembered configuration · **Screen Capture** · **Session Gate** — the button label · **Phase Selector** — the phase folder · **Status Bar** — its initial text · **Filename Field** — the default `.mat` name |

\* needs a psych analysis. Every component that adopts [[gui.PopOut|Behavior-GUI-Components]] can be given a pop-out button from the inspector checkbox.

**Session Gate places only the button.** The hold itself is `obj.waitForSessionGate()` in a constructor, and the builder never generates a constructor — so the emitted region carries a comment saying so, and a design that wants the session actually held needs that one line added by hand afterwards. See [[gui.components.SessionGate Class Reference|gui.components.SessionGate-Class-Reference]].

**Online Plot must name at least one source.** Left empty, `gui.components.OnlinePlot` opens a `listdlg` at construction, and a generated `build` must never block on a dialog; validation refuses a sourceless region rather than emitting one. Its dialog lists the protocol's Read parameters and takes bitmask **bank** names as free text, because a bank's `~BMid-*` parameters are invisible and so never reach the layout spec's parameter snapshot.

**`gui.ParameterTracker` is deliberately not on the palette**: it builds its own window, so there is no region for it to occupy. Open it from [[gui.ParameterDebugger|gui.ParameterDebugger-Class-Reference]], or declare it as a lazy entry on a component toolbar.

**Session Notes** is the one exception to that pop-out checkbox. In its **Button only** form the region *is* a pop-out opener — the button's whole job is to open the notes in a window — so validation clears the region's pop-out flag rather than generating a second button onto the same window, and the emitted line is `obj.add('gui.components.Notes', ..., ButtonOnly=true)` instead of `obj.add('gui.components.Notes', ...)`. Two notes regions in one design get uniqued `PreferenceTag`s like any other repeated component.

Control types default through the same scoring `gui.components.Parameter_Control` uses for `Type='auto'` — trigger becomes a momentary button, read-only or expression-driven becomes a readout, Boolean becomes a checkbox, multiple `Values` become a dropdown, everything else an edit field. The dialog offers `auto`, `editfield`, `dropdown`, `checkbox`, and `readonly`; anything beyond that (`range` pairs, `stimtype` pickers, `PostUpdateFcn` chains) is a hand edit in the generated file.

Each of these components is catalogued on its own, with a screenshot and its native API, in [[Behavior GUI Components|Behavior-GUI-Components]].

### A new component appears on the palette by itself

The catalog is no longer where a component is *declared*. It keeps the hand-written rows above and **appends whatever else it finds in the `gui.components` package**, reading each class's own [[gui.ComponentSpec|gui.ComponentSpec-Class-Reference]]. A component that declares `getComponentSpec` — or one outside the toolbox, named in a hand-written `.eblt` spec, since a catalog lookup accepts a fully-qualified class name — reaches the palette, the **Configure…** form and the code generator with no builder edit at all.

Discovery never overrides a hand-written row, and that is deliberate: those rows carry two things a spec does not — the option field names that saved `.eblt` files already use, and the flag saying which types have a bespoke configuration dialog. Making them generic would mean renaming option fields inside every saved `.eblt` on every rig, the same class of silent breakage as changing the palette's `Type` strings. So the existing components keep their exact behaviour and file compatibility, and anything new is free.

For a discovered component the **Configure…** button builds the shared form from the spec: each option becomes a field of the kind it declares, and the generator emits an `obj.add(...)` line carrying only the options that differ from the spec's declared defaults. Options that declare *no* default stay unstated, so the operator's saved preference still wins — and a `PreferenceTag` is minted for a class placed twice only when its spec declares that option, since a component that cannot accept one would fail to construct on the second placement.

Two classes in the package are marked unplaceable to keep the palette honest: the legacy `Performance`, which would collide with `SessionPerformance` over the `Performance` type, and `MicrophonePlot`, which needs a specific parameter to mean anything.

## What comes out

![The GUI exported from that design](images/BehaviorBuilder_Generated.png)

*The class that design exports, running against a software-only runtime before any trials — same panels, same cells as the canvas above. The plots and tables are empty because nothing has run yet; the reward button, the camera button, the staged controls with their idle **Nothing to Update** commit button, and the polled monitor are all live.*

The emitted class mirrors [examples/customgui/ExampleBehaviorGUI.m](https://github.com/dstolz/epsych2/blob/master/examples/customgui/ExampleBehaviorGUI.m): a constructor that forwards `Name=` and `DefaultPosition=`, an optional `createPsych`, and a `build(obj, fig)` of `uigridlayout` plus `obj.add(...)` calls and the `addControl`/`addButton` sugar. Nothing exotic — this is the file the builder wrote for the design above:

```matlab
classdef ToneDetectionGUI < gui.BehaviorGUI
    %TONEDETECTIONGUI Behavior GUI generated by gui.BehaviorBuilder.

    properties (Constant, Hidden)
        % Path of the .eblt layout spec this file was generated from.
        LayoutSpecFile = 'D:\protocols\ToneDetection.eblt'
    end

    methods
        function obj = ToneDetectionGUI(RUNTIME)
            obj@gui.BehaviorGUI(RUNTIME, Name='Tone Detection', ...
                DefaultPosition=[100 100 1180 700]);
            if nargout == 0, clear obj; end
        end
    end

    methods (Access = protected)
        function p = createPsych(obj, R)
            p = [];
            if isfield(obj.P, 'ToneLevel')
                p = psychophysics.Detection(R, obj.P.ToneLevel, epsych.BitMask.TrialType_0);
            end
        end

        function build(obj, fig)
            g = uigridlayout(fig, [4 4]);
            g.RowHeight   = {60, '1x', '1x', '1x'};
            g.ColumnWidth = {300, '1x', '1x', '1x'};

            % --- Button Row ---
            row1 = uigridlayout(g, [1 2]);
            row1.Layout.Row = 1; row1.Layout.Column = [1 3];
            obj.addButton(row1, 'Reward', Text='Give Reward');
            obj.add('gui.components.ScreenCapture', row1);

            % --- Trial Controls (Control Column) ---
            col3 = obj.controlColumn(g, Title='Trial Controls', Row=[2 4], Column=1);
            obj.addControl(col3, 'ToneFreq', Text='Tone Frequency (Hz)');
            obj.addControl(col3, 'ITI', Text='Intertrial Interval (ms)');
            obj.addUpdateButton(col3); % commits every control above

            % --- Psychometric (Psych Plot) ---
            pnl5 = uipanel(g, 'Title', 'Psychometric');
            pnl5.Layout.Row = [2 3]; pnl5.Layout.Column = 3;
            if ~isempty(obj.Psych) && isvalid(obj.Psych)
                ax5 = axes(pnl5); % classic axes: gui.components.PsychPlot requires one
                h5 = gui.components.PsychPlot(obj.Psych, ax5);
                obj.register(h5);
            end
        end
    end
end
```

Three properties of that output are deliberate, and worth knowing before you read it:

- **It never emits lifecycle code** — no destructor, no close callback, no listener plumbing. The base class owns all of that, which is what makes generated GUIs indistinguishable from hand-written ones as far as the framework is concerned.
- **Every parameter-dependent construction is guarded**, as `createPsych` is above. That is what lets the GUI survive `epsych.SelfTest` check I6, which launches it against an empty runtime with no interfaces at all. See [[RunExpt Self-Test|RunExpt-SelfTest]].
- **A component class placed more than once gets an explicit `PreferenceTag`** (`<ClassName>_<RegionId>`), so two Parameter Monitors in one window do not fight over the same saved column layout.

## Attaching it to a session

Exporting the class is not the last step — a session has to be told to launch it. Name it on the **project** that runs it: **Subjects → Subjects & Projects**, then **Project → Edit Project...**, and the **Behavior GUI** field on the Session Defaults tab. Committing that project's animals into a session is what puts the name on `FUNCS.BehaviorGUI`. See [[Subjects and Projects|Subjects-and-Projects]].

The class must be on the MATLAB path for the session to find it — this is what the builder's export-time `addpath` hint is warning about. A name that is not on the path *yet* is still accepted by the project dialog, so registering it before you have finished is fine.

## Growing the GUI by hand

The generated file is ordinary MATLAB. Once a design is close, hand editing is the normal way to finish it — a custom `onNewData` hook, a `range` control, a component the palette does not carry.

The one rule: **hand edits do not travel back into the `.eblt`**, so exporting again overwrites them. Pick a lane per class. If you expect to keep re-arranging the layout, keep the hand-written parts in a subclass of the generated class, or stop using the builder for that file once you start editing it. The `LayoutSpecFile` constant and the header comment record which spec a file came from, precisely so the next person can tell.

## When the protocol moves

If the spec's protocol file is missing when the design is opened — a renamed file, a share that moved — the builder opens in **degraded mode**: the regions still render and the parameter pickers still work, because they run off the `ParameterSnapshot` stored in the spec rather than off the file. An orange banner in the Protocol panel offers *Load Protocol...* to relocate it.

This is why the spec stores a snapshot of parameter names, access, and types instead of serialized `hw.Parameter` objects. A moved protocol is a degraded mode, not a dead design.

## Driving it headlessly

The spec model and the code generator are static methods, usable with no window at all — useful for scripting a family of similar GUIs, or for testing.

```matlab
spec = gui.BehaviorBuilder.specNew;
spec.ClassName  = 'MyTaskGUI';
spec.WindowName = 'My Task';
% ... fill spec.Regions programmatically ...
gui.BehaviorBuilder.saveSpecFile(spec, 'MyTask.eblt');
gui.BehaviorBuilder.writeCode(spec, 'MyTask.eblt');   % -> MyTaskGUI.m
```

`gui.BehaviorBuilder.specValidate` is what both paths run before anything is written; it rejects overlapping regions, spans off the grid, a psych-gated component with no analysis, and an invalid class name. The `.eblt` itself is pretty-printed JSON with `NaN` forbidden throughout, so `jsonencode`/`jsondecode` round trips it exactly.

## Things that catch people

- **The palette entry is greyed out.** Trial History, Psych Plot, and Staircase Plot need a psych analysis chosen in the settings bar; Staircase Plot needs it to be a *Staircase* specifically. A gated entry is greyed and annotated `(needs psych analysis)`; its palette description says which analysis it wants.
- **The drag snapped back.** Regions may not overlap and may not extend past the grid. Enlarge the grid in the settings bar, or move the region already there.
- **The parameter picker is empty.** No protocol is loaded, or the design is in degraded mode with an empty snapshot. Load the `.eprot`.
- **A widget is missing when the GUI runs.** Parameter names that do not resolve are skipped silently — that is what lets one GUI serve protocols with different parameter sets, and it also means a renamed parameter produces a missing widget rather than an error. Check the name against the protocol.
- **Nothing happens at session start.** The project's Behavior GUI field, not the rig's, decides which GUI launches — and only one runs per session.

## Going deeper

- [documentation/gui/gui_BehaviorBuilder.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_BehaviorBuilder.md) — the full reference: spec schema, codegen rules, validation
- [[Building a Behavior GUI|Building-a-Behavior-GUI]] — the hand-written route, and what every helper in the generated code does
- [[Behavior GUI Components|Behavior-GUI-Components]] — the parts list, each component screenshotted on its own
- [[Generating a Behavior GUI with AI|Generating-a-Behavior-GUI-with-AI]] — the third route, with a headless verification harness worth running on builder output too
- [[Subjects and Projects|Subjects-and-Projects]] — where the finished class gets named
- [[GUI Framework Internals|GUI-Framework-Internals]] — the registry, listeners, and lifecycle the generated code relies on
