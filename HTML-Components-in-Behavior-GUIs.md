# HTML Components in Behavior GUIs

Guidance on MATLAB's [`uihtml`](https://www.mathworks.com/help/matlab/ref/uihtml.html) component, which puts an HTML/CSS/JavaScript page inside a uifigure. This page covers when a `uihtml` view is worth building into a `gui.BehaviorGUI` and when it is not. Nothing in EPsych uses `uihtml` yet, so read this as advice rather than a description of existing code. For how the native components work, see [[GUI Framework Internals|GUI-Framework-Internals]].

## What changes when you use one

A `uihtml` page is an iframe. MATLAB and the page do not share variables. They exchange messages through `Data`/`DataChangedFcn` and `sendEventToHTMLSource`/`HTMLEventReceivedFcn`. Four consequences matter here:

- **The bridge is asynchronous.** MATLAB cannot read what the page is showing. MATLAB has to hold the real state, and the page only draws it.
- **Messages are JSON.** `NaN`, `Inf` and `-Inf` arrive as `null`, and you must encode them explicitly. `hw.Parameter.Min`/`Max` default to ±Inf, and `NaN` means "not measured" throughout the toolbox.
- **Key presses stay in the page.** While the page has focus, the figure receives no window key events. That already happens with edit fields ([`gui.KeyBindings`](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40KeyBindings/KeyBindings.m)). Shortcuts, the held-modifier `ModifierActions` on buttons, and the Ctrl+Alt+Shift gate on `gui.components.RegenerateTrial` do not work while the page has focus.
- **MATLAB cannot inspect or click inside the page.** Smoke tests find native widgets by `Tag` and set their `Value`, which is not possible for anything inside the page.

## When it is a good idea

Use it for a view that is **read-mostly, shows many items, and needs styling that native components cannot give**:

- **Tables that change often or need a different style per row.** A `uitable` property write costs about 30–40 ms, which is why `gui.components.History` pads its rows in blocks. Adding a row to an HTML table costs almost nothing. `uitable` also cannot give one row a different dropdown or cell format from another.
- **Text with links or formatting.** A `uitextarea` cannot contain a hyperlink, so `gui.MetricsExplorer` builds its citations as a separate grid of `uihyperlink`s.
- **Clocks and animations.** A session clock or a color flash can run in the page's JavaScript instead of a MATLAB `timer`.
- **Dense status displays.** One page can hold dozens of lamps, badges or tiles for less cost than dozens of native widgets. Examples are a per-trial outcome strip, a multi-box overview, a digital I/O lamp panel, and an operator checklist.

## When it is not a good idea

- **Controls that write hardware.** `gui.components.Parameter_Control` is valuable for its binding behavior, not its widgets:
  - `PostSet` listeners on the parameter and on the interface `mode`;
  - two separate enable gates;
  - staging for `Parameter_Update`;
  - trial-table write-back;
  - `RUNTIME.NOTES` logging.

  All of this relies on reading and writing widget state synchronously and on figure key events. Keep `Parameter_Control`, `Parameter_Update`, `RegenerateTrial`, `SessionGate`, `Triggers`, and the pump and commutator panels native.
- **Plots.** MATLAB axes provide `exportgraphics`/`copygraphics`, duration rulers, and the same figures you get in offline analysis. A JavaScript plot would send every sample through JSON and add a second plotting stack for the lab to maintain.
- **Small single widgets.** Each `uihtml` is its own iframe. One for a whole panel is reasonable. Forty, one per parameter, is not.
- **Anything that needs its right-click menu or a screenshot** until those are checked (see below). "Open in Separate Window", "Keep Window on Top", and most component settings live on MATLAB context menus, and `gui.components.ScreenCapture` relies on `exportapp`.

## If you build one

- Use one `uihtml` per panel, with MATLAB as the only owner of the state. The page renders what it is sent and reports back what the operator did.
- Put the page into text with `textContent`, never `innerHTML`. Roster and protocol files are shared, and their text should be treated as untrusted.
- Send links through `epsych.SubjectRoster.isSafeUrl`/`openLink` rather than a bare `<a href>`.
- In the MATLAB event handler, accept only a fixed list of event names, and never `feval` anything that came from the page.
- Forward JavaScript errors to MATLAB as an event and log them with `vprintf`. Otherwise they disappear.
- Include any library in the repository instead of loading it from a CDN, because rigs may be offline.
- Match the uifigure fonts and colors in CSS. The page does not inherit them.
- Give the component a `gui.ComponentSpec` as usual. `gui.BehaviorGUI.add`, component teardown, `gui.PopOut` and `gui.BehaviorBuilder` discovery all work with any handle class.

## Not yet verified

These behaviors decide whether a `uihtml` view can replace an existing display. Check them on R2024b before building one:

- whether a right-click inside the page opens the component's MATLAB `ContextMenu`;
- whether `exportapp` captures the page's content;
- whether a message sent before the page fires `ViewReady` is queued or lost.
