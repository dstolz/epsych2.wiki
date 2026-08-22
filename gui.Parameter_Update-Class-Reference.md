# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.Parameter_Update` Class Reference

The commit button for staged parameter edits: [obj/+gui/Parameter_Update.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/Parameter_Update.m).

This page is the class card. For the operator's view of the staged/committed workflow, read [[Parameter-Files-and-Phases]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class Parameter_Update {
        +Button
        +Figure
        +watchedHandles
        +color_needToUpdate
        +color_nothingToUpdate
        +color_updateImmediately
        +color_resetChanges
        +commit_changes(src, event)
        +reset_changes(src, event)
        +value_changed(src, event)
        +key_press(src, event)
        +key_release(src, event)
        -RUNTIME
        -updateImmediately
        -resetPending
        -hl_values
    }

    class Parameter_Control {
        +ValueUpdated
        +autoCommit
    }

    class BehaviorGUI {
        +addUpdateButton(parent)
    }

    Parameter_Update --> Parameter_Control : watchedHandles, listens to ValueUpdated
    BehaviorGUI ..> Parameter_Update : addUpdateButton

    note for Parameter_Update "Handle class owning one uibutton. Its label, colour and enabled state are all derived from whether any watched control has an uncommitted edit."
```

All three classes are in the `gui` package; the diagram drops the prefix.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Button`, `Figure` | `SetAccess = immutable` | The `uibutton` and the figure whose key events it watches |
| `watchedHandles` | public | The `gui.Parameter_Control` handles to watch. **Its setter wires the listeners** |
| `color_needToUpdate` | | Green — edits are pending |
| `color_nothingToUpdate` | | Grey — nothing staged |
| `color_updateImmediately` | | Orange — the modifier is held |
| `color_resetChanges` | | Red — armed to discard |

## Methods

| Method | Role |
|---|---|
| `commit_changes` | Push every staged edit to the runtime and the trial table |
| `reset_changes` | **Discard** pending edits — hold `Ctrl` and click |
| `value_changed` | The `ValueUpdated` listener |
| `key_press` / `key_release` / `modifiers_changed` | Track the modifier keys that re-arm the button |

## Defaults that are decisions

- **The button is the only thing that commits.** Controls stage by default, so an operator typing a number is not writing it to hardware keystroke by keystroke — the edit reaches the animal when they say so.
- **Discard is `Ctrl`-click, not a second button.** Discarding is rare and destructive, so it shares the button that is already under the cursor and announces itself by turning red before the click lands.
- **The colour is the state.** Green means there is something to commit; grey means there is not. An operator can tell from across the room whether an edit is still pending.
- **`watchedHandles` is populated automatically after `build`** by `gui.BehaviorGUI` — every registered non-trigger, non-`autoCommit` control. A GUI does not list them by hand, so a control added later cannot be forgotten.

## Usage

```matlab
u = gui.Parameter_Update(RUNTIME, parent);
u.watchedHandles = [c1 c2 c3];
```

From a behavior GUI, one line: `obj.addUpdateButton(col)` — and the watched list fills itself in.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.Parameter_Control Class Reference|gui.Parameter_Control-Class-Reference]] — what it commits
- [[gui.BehaviorGUI Class Reference|gui.BehaviorGUI-Class-Reference]] — fills `watchedHandles`
- [[Parameter-Files-and-Phases]] · [[Behavior-GUI-Components]]
- Repo doc: [Parameter_Update.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/Parameter_Update.md)
