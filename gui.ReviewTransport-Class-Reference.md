# <img src="images/icons/behavior-gui.svg" width="26" height="26" alt=""> `gui.ReviewTransport` Class Reference

The trial scrubber for an `epsych.ReviewSession`: [obj/+gui/@ReviewTransport/ReviewTransport.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bgui/%40ReviewTransport/ReviewTransport.m).

This page is the class card. For offline review as a whole, read [[Running-a-Session]] and [[epsych.ReviewSession|epsych.ReviewSession-Class-Reference]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class ReviewTransport {
        +Review
        +the slider, step, play/pause, rate
        +the elapsed-time readout
    }

    class ReviewSession {
        +seek(k)
        +step(n)
        +play(rate)
        +pause()
        +showTransport()
    }

    class ScreenCapture {
        +Target
    }

    class PopOut {
        +markStandaloneWindow(fig, tag)$
    }

    ReviewTransport --> ReviewSession : Review, drives it
    ReviewTransport "1" o-- "1" ScreenCapture : aimed at the BEHAVIOR GUI
    ReviewTransport ..> PopOut : markStandaloneWindow, for Keep Window on Top

    note for ReviewTransport "Handle class in a window of its OWN — that layout belongs to the paradigm's build, and gui.BehaviorGUI offers no seam for inserting into it."
```

`ReviewTransport`, `ScreenCapture` and `PopOut` are in the `gui` package, `ReviewSession` in `epsych`.

## What is on it

`|<` `<` **Play** `>` `>|`, a slider, a trial readout, a playback rate, and an elapsed-time readout.

Two controls at the right are **not transport at all**:

| Control | Does |
|---|---|
| **camera** | Copies a picture of the **behavior GUI** to the clipboard, not of this window. A picture of a scrubber is of no use in a notebook — and the reason the transport lives in its own window is to stay out of the paradigm's layout, which means staying out of its screenshots too. The same `gui.components.ScreenCapture` a behavior GUI would add for itself, just aimed elsewhere |
| **On Top** | Pins the window above other applications, so a review stays readable while the operator works in a notebook or a spreadsheet. The state is remembered per window through `gui.PopOut`, and the button **reports what actually happened rather than what was asked**: a platform that will not honour `WindowStyle` leaves the window unpinned and the button pops back out |

## Defaults that are decisions

- **Its own window, not a strip inside the behavior GUI.** That layout belongs to the paradigm's `build`, and `gui.BehaviorGUI` offers no seam for inserting into it. Keeping the transport separate is also why **a paradigm needs to know nothing about review to be reviewable**.
- **The slider commits on RELEASE** (`ValueChangedFcn`), since each seek re-notifies every display and each one recomputes the whole session from the `DATA` array.
- **Closing it closes only the transport.** The review and its behavior GUI carry on, and `R.showTransport()` brings it back. Closing the **behavior GUI** takes the transport with it — there is nothing left to scrub.
- **The slider row is 56 px** because a `uislider`'s tick labels hang *below* its track and ran into the buttons at the 32 px an ordinary control gets. A remembered window position is floored at `DEFAULT_SIZE` for the same reason.
- **Marked with `gui.PopOut.markStandaloneWindow`**, so it gets Keep Window on Top and remembers being pinned even though it is not itself a pop-out.

## Usage

```matlab
R = epsych.ReviewSession('session.mat');   % opens one automatically
T = gui.ReviewTransport(R);                % or make one by hand
R.showTransport();                         % bring it back after closing
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.ReviewSession Class Reference|epsych.ReviewSession-Class-Reference]] — what it drives
- [[gui.components.ScreenCapture Class Reference|gui.components.ScreenCapture-Class-Reference]] · [[gui.PopOut Class Reference|gui.PopOut-Class-Reference]]
- [[Running-a-Session]]
