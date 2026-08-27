# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.KeyBindings` Class Reference

The keyboard-command processor for one figure: [obj/+gui/@KeyBindings/KeyBindings.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40KeyBindings/KeyBindings.m).

This page is the class card. A MATLAB figure has exactly **one** `WindowKeyPressFcn` slot, so every component that wanted a key used to claim it and silently take it from whoever claimed it first. This class owns both key slots and hands out bindings instead. For how a paradigm uses it, see [[Building-a-Behavior-GUI]]; for the long-form rationale, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Who owns the slot](#who-owns-the-slot)
- [Properties](#properties)
- [Methods](#methods)
- [Static methods](#static-methods)
- [Events](#events)
- [Chords](#chords)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Two limits, neither fixable here](#two-limits-neither-fixable-here)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class KeyBindings {
        +Figure
        +CurrentModifiers
        +ReviewModeFcn
        +Title
        +KeyBindings(fig)
        +claimFigure()
        +bind(chord, callback, options)
        +unbind(chord)
        +isBound(chord)
        +list()
        +modifiersDown(mods)
        +showHelp()
        +getOrCreate(fig)$
        +normalize(chord)$
        +chordOf(evt)$
        +displayChord(chord)$
    }

    class BehaviorGUI {
        <<abstract>>
        +Keys
        +ReviewMode
        #build(fig)*
    }

    class Parameter_Update {
        +KeySource
    }

    class RegenerateTrial {
        +Armed
        +regenerate()
    }

    class Figure {
        +WindowKeyPressFcn
        +WindowKeyReleaseFcn
    }

    BehaviorGUI "1" o-- "1" KeyBindings : constructs before build, re-claims after
    KeyBindings --> Figure : owns BOTH key slots, chaining a foreign callback
    Parameter_Update ..> KeyBindings : ModifiersChanged
    RegenerateTrial ..> KeyBindings : ModifiersChanged

    note for KeyBindings "Handle class, ONE per figure. Registered in the figure's appdata under 'epsych_KeyBindings'; getOrCreate returns that instance. Bindings are code, never operator preference — nothing is persisted and there is no rebinding UI."
```

`KeyBindings`, `BehaviorGUI`, `Parameter_Update` and `RegenerateTrial` are in the `gui` package; `Figure` is `matlab.ui.Figure`.

## Who owns the slot

The constructor takes over `WindowKeyPressFcn` and `WindowKeyReleaseFcn`, keeping whatever it displaces in `LegacyKeyPress_`/`LegacyKeyRelease_` and calling it for every key this object has no binding for. It also registers itself on the figure's appdata, which is what makes `gui.KeyBindings.getOrCreate(fig)` able to hand the same instance to a component that was not given a `KeySource`.

`gui.BehaviorGUI` constructs one **before** `build` — so `build` can bind — and calls `claimFigure()` again **after** it, which is the first moment every component has had its turn at the slot. `claimFigure` is idempotent and chains rather than overwrites, so a component that assigned the callback during `build` keeps working.

A chained handler is called with the **figure** as its source, because that is what MATLAB itself would have passed a `WindowKeyPressFcn` — a handler reading `src` must keep working chained. The chained call is wrapped in `try`/`catch`: a neighbour that throws must not take the dispatcher down with it.

Teardown restores what was found, but **only where this object's hook is still installed**: something else may have claimed the slot since, and restoring over it would break that neighbour.

## Properties

| Property | Attributes | Default | Role |
|---|---|---|---|
| `Figure` | `SetAccess = private` | — | The figure whose key callbacks this owns |
| `CurrentModifiers` | `SetAccess = private` | `{}` | The modifiers held right now, as `evt.Modifier` reports them — e.g. `{'control','shift'}` |
| `ReviewModeFcn` | public | `[]` | `@() logical`; bindings are suppressed while it returns true. Empty means never in review. `gui.BehaviorGUI` sets it to `@() obj.ReviewMode` |
| `Title` | public | `'Keyboard Shortcuts'` | Help dialog title |

`MODIFIER_KEYS` is a private constant naming the `evt.Key` values that are modifiers in their own right (`control`, `shift`, `alt`, `command`, `ctrl`, `capslock`, `option`, `windows`).

## Methods

| Method | Role |
|---|---|
| `claimFigure()` | Install this object's key callbacks, keeping any foreign callback found in the slot. Idempotent, and meant to be called again after `build` |
| `bind(chord, callback, ...)` | Bind a canonical chord to a zero-argument callback; returns the canonical chord |
| `unbind(chord)` | Remove a binding. Silent when there was none |
| `isBound(chord)` | Whether that chord is bound, after normalization |
| `list()` | Every binding in **bind order**: `Chord`, `Display`, `Description`, `Group`, `EnableInReview` |
| `modifiersDown(mods)` | Are all of `mods` (e.g. `{'control','alt','shift'}`) held now? |
| `showHelp()` | The modal shortcut list, grouped by owner and centred on the figure the shortcuts belong to. Separate file, [showHelp.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40KeyBindings/showHelp.m) |
| `dispatchKeyPress(evt)` / `dispatchKeyRelease(evt)` | `Hidden`, not private, so a test can drive them with a synthesized event struct. These are the installed callbacks |

### `bind` options

| Option | Default | Meaning |
|---|---|---|
| `Description` | `''` | Text shown in the shortcut list |
| `Group` | the owner's class name spaced out, else `'General'` | Section of the shortcut list |
| `Owner` | `[]` | Component handle; the binding is dropped the first time the chord arrives after the owner is deleted, so a chord is never answered by a dead component |
| `EnableInReview` | `false` | Fire during an `epsych.ReviewSession` too |
| `Replace` | `false` | Overwrite an existing binding instead of erroring |

A callback that throws is logged (`vprintf(0,1,ME)`) rather than propagated: one broken command must not take the keyboard down with it.

## Static methods

| Method | Role |
|---|---|
| `getOrCreate(fig)` | The figure's registered instance, creating and registering one when it has none. **This is how a component with no `KeySource` joins the figure's keyboard** |
| `normalize(chord)` | Canonical form — modifiers in a fixed order, lowercase, `+`-joined: `'ctrl+alt+shift+r'`. Errors on an empty chord, a modifier-only chord, or one naming two keys |
| `chordOf(evt)` | The canonical chord for a figure `KeyData` event, or `''` when the event carries only a modifier key |
| `displayChord(chord)` | The chord as an operator reads it: `'Ctrl+Shift+/'` |

`isInstalled_` is private but load-bearing on a public behavior: it tests `~isempty(hook)` **before** `isequal`, because `isequal('',[])` is TRUE in MATLAB — an unset figure callback is `''` and an uninstalled hook is `[]`, both 0×0 empty. An `isequal`-only test reports the hook as installed on the bare figure every first install starts from, so nothing was ever wired up.

## Events

| Event | Fired when |
|---|---|
| `ModifiersChanged` | The held modifier set changed. `gui.components.Parameter_Update` and `gui.components.RegenerateTrial` read `CurrentModifiers` from this instead of installing hooks of their own |

## Chords

Chords are case-insensitive and `+`-joined in any modifier order: `Ctrl+Shift+R`, `shift+ctrl+r`, and `control+shift+r` are one binding. A chord is the **whole** modifier set — `ctrl+shift+r` does not fire `ctrl+r`.

The aliases fold the several names one key reports under, following what `epsych.RunExpt` and `epsych.ProtocolDesigner` already special-cased: `command`/`cmd` mean `ctrl`, `option` means `alt`, `?` and `/` are both `slash`, `enter`/`cr` is `return`, `esc` is `escape`, `del` is `delete`, and `numpad3` answers as `3`.

Helpers that ship a default chord take `KeyBinding=`; `'none'` drops one and any other chord replaces it:

| Helper | Default chord | Action |
|---|---|---|
| `addUpdateButton` | `Ctrl+Enter` | Commit pending parameter edits, through a `commitPending` that is inert when nothing is pending |
| `gui.components.ScreenCapture` | `Ctrl+Shift+C` | Copy the window to the clipboard |
| `gui.components.Notes` | `Ctrl+Shift+N` | Jump to the notes entry |

`gui.BehaviorGUI` itself binds `Ctrl+Shift+?` and `F1` to `showHelp`, both with `EnableInReview = true`.

## Defaults that are decisions

- **It owns the callback slots rather than using `addlistener`.** Figure key events *can* be taken with a listener, and listeners compose — but that leaves the `Fcn` slots a live clobber surface with no defined ordering. Owning the slot is what lets this class *notice* a foreign claim and chain it for unbound keys instead of throwing it away.
- **One per figure, registered in appdata.** Two components that each claimed the slot and chained what they found could end up chained to **each other**, and every unbound keystroke then recursed to MATLAB's recursion limit. Neither `gui.components.Parameter_Update` nor `gui.components.RegenerateTrial` keeps hook machinery of its own any more; both go through `getOrCreate`.
- **A duplicate chord is an error, not a warning.** Bindings are written in code, so a collision is a paradigm bug that should stop at the first run rather than leave one of the two commands quietly dead. `Replace=true` is the deliberate override.
- **A modifier keypress is state, never a chord.** A bare Ctrl press updates `CurrentModifiers` and looks up nothing, or holding Ctrl to arm something would also fire whatever `ctrl` was bound to. It **is** still chained to a displaced foreign handler, because a legacy handler that tracks held modifiers itself arms its Ctrl-hold gestures from exactly those presses — a release only ever reports a *smaller* held set.
- **Bindings are suppressed in a review by default**, defence in depth over the components' own gates: a review replays a finished session, and a binding that writes to hardware must not fire even if its component forgot to check. `EnableInReview=true` opts a read-only command back in, as the help list itself does.
- **No chord for the hardware-risky components.** `SessionGate` starts the session dispatching trials, `SyringePump` moves a syringe, and `RegenerateTrial` interrupts the trial in progress — its hold-Ctrl+Alt+Shift gesture *is* its key handling, and a chord that fired it outright would undo the arming it exists to impose.
- **`showHelp` is the only place the set is visible.** The operator cannot change a binding, so the list says what the paradigm decided. It is grouped by owner, in bind order, with the widest chord setting the description column.

## Two limits, neither fixable here

- **Edit fields swallow keys.** A uifigure delivers no window key event while an edit field or text area has focus. That is also what stops a shortcut firing while the operator types a note. A shortcut that seems dead is usually a focused text field — click the background first.
- **A modifier released elsewhere is not reported.** Let go of Ctrl while another window has focus and this object still believes it is held; the set corrects itself at the next keystroke in the window.

## Usage

```matlab
% From a gui.BehaviorGUI subclass's build():
obj.Keys.bind('leftarrow', @() obj.respondSide(0), ...
    Description = 'Respond LEFT', Group = 'Subject response');

% Standalone, over any figure:
kb = gui.KeyBindings(fig);
kb.bind('ctrl+r', @() refresh(), Description = 'Refresh');
kb.showHelp();

% A component joining the figure's dispatcher rather than claiming the slot:
ks = gui.KeyBindings.getOrCreate(ancestor(h, 'figure'));
```

`tmp/smoke_test_keybindings.m` is the standing proof; its group 11 is the regression itself — a key bound *before* `addUpdateButton` still firing after it, which is what `TwoAFCBehaviorGUI`'s arrow keys used to lose.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — the `Keys` property and the `add*` helpers
- [[gui.components.Parameter_Update Class Reference|gui.components.Parameter_Update-Class-Reference]] · [[gui.components.RegenerateTrial Class Reference|gui.components.RegenerateTrial-Class-Reference]] — the two components that read modifier state from here
- [[Building-a-Behavior-GUI]] · [[GUI-Framework-Internals]] · [[Behavior-GUI-Components]]
- [gui_KeyBindings.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_KeyBindings.md) — the long-form reference
