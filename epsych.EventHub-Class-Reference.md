# `epsych.EventHub` Class Reference

The event broadcaster shared by the components of one session, and the queue that lets a display hand its drawing past the trial boundary: [obj/+epsych/@EventHub/EventHub.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40EventHub/EventHub.m).

This page is the class card. For what each event means and when to listen for it, read [[Runtime-and-Events]] and the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class EventHub {
        +DeferralEnabled
        +Deferring
        -queue_
        +NewData
        +NewTrial
        +ModeChange
        +beginDeferral()
        +defer(owner, tag, fcn)
        +flushDeferred()
        +deferFor(source, owner, tag, fcn)$
        +valid_psych_obj(obj)$
    }

    class Runtime {
        +EVENTS
        +TRIALS
        +dispatchNextTrial(i)
    }

    class TrialsData {
        +Data
        +Subject
        +BoxID
    }

    class eventModeChange {
        +NewMode
    }

    class BehaviorGUI {
        #onNewTrial()
        #onNewData()
        #onModeChange()
    }

    class Psych {
        +update_data(src, event)
    }

    Runtime "1" o-- "1" EventHub : EVENTS
    Runtime ..> EventHub : flushDeferred after the NewTrial pulse
    EventHub ..> TrialsData : NewData, NewTrial carry
    EventHub ..> eventModeChange : ModeChange carries
    EventHub <.. BehaviorGUI : listens, may enable deferral
    EventHub <.. Psych : listens

    note for EventHub "Handle class. Events are NotifyAccess public, which is what lets epsych.ReviewSession drive real components from a saved file."
```

`EventHub`, `Runtime`, `TrialsData` and `eventModeChange` are in the `epsych` package, `BehaviorGUI` is `gui.BehaviorGUI` and `Psych` is `psychophysics.Psych`; the diagram drops the prefixes. `NewData`, `NewTrial` and `ModeChange` are events, drawn as members because Mermaid has no event compartment.

## Events

| Event | Fired when | Payload |
|---|---|---|
| `NewData` | A trial has completed and `RUNTIME.TRIALS(i).DATA` has been updated — after parameters are read back from the interfaces and the trial is journalled | `epsych.TrialsData` |
| `NewTrial` | A new trial has begun — after the NewTrial pulse and after any deferred display work has run | `epsych.TrialsData` |
| `ModeChange` | The session's device mode changed | `epsych.eventModeChange` |

`ep_TimerFcn_RunTime` is the primary emit site for `NewData`; `epsych.Runtime.dispatchNextTrial` fires `NewTrial`.

## Properties

| Property | Type | Role |
|---|---|---|
| `DeferralEnabled` | `(1,1) logical = false` | Whether `beginDeferral` opens a boundary at all. Turned on by a `gui.BehaviorGUI` whose `deferDisplayWork` says so, or by RunExpt at Run when preference `EPsych/DeferDisplays` is true |
| `Deferring` | `(1,1) logical`, `SetAccess = private` | True while a trial boundary is open and `defer` is queueing |

## Methods

| Method | Role |
|---|---|
| `beginDeferral()` | Open a trial boundary — called by `ep_TimerFcn_RunTime` at trial completion. A no-op unless `DeferralEnabled`; harmless to call twice |
| `defer(owner, tag, fcn)` | Run `fcn()` now, or — while `Deferring` — queue it. A second request under the same `owner` and `tag` before a flush **replaces** the first, so two boxes finishing in one tick redraw a shared display once. Queued work whose `owner` has been deleted is dropped |
| `flushDeferred()` | Close the boundary and run the queue oldest first. Called by `epsych.Runtime.dispatchNextTrial` the moment the NewTrial pulse has gone out. Work that throws is logged and does not stop the rest, as a throwing event listener would not |
| `deferFor(source, owner, tag, fcn)` | Static. `defer` through whichever hub `source` leads to: an `EventHub` itself, an `epsych.Runtime`'s `EVENTS`, or a `psychophysics.Psych`'s runtime's `EVENTS`. With no hub (an offline analysis, `[]`) `fcn` runs at once |
| `valid_psych_obj(obj)` | True when `obj` belongs to the `psychophysics` package — the guard components use before treating a source as an analysis object |

## Deferred display work

`NewData` is delivered between one trial ending and the next being dispatched, and every listener runs to completion before the dispatcher can start — so a table rewrite and three plot redraws were time the subject waited through on every trial. A display no longer has to do that work there:

```matlab
epsych.EventHub.deferFor(obj.Psych, obj, "redraw", @() obj.redraw_());
```

The hub runs the work **at once** unless a boundary is open, and then right after the NewTrial pulse, before the `NewTrial` event, in the same timer tick and in the order asked. A boundary opens only when the trial loop calls `beginDeferral` **and** the session opted in (`DeferralEnabled`) — so a hub nobody opted in, an offline analysis, a component on its own, and an `epsych.ReviewSession` (which notifies `NewData` with no dispatch to follow) all behave as if `defer` were a plain call.

## Defaults that are decisions

- **Analysis is never deferred.** What the next trial may depend on — a `psychophysics` object's `Results`, an adaptive step, a paradigm's `onNewData` hook — still runs inside `NewData`, before the trial is selected. Only drawing is handed over. The consequence when deferral is on: a `NewData` listener that reads a *display* sees the previous trial's drawing.
- **`DeferralEnabled` defaults to `false`.** A session that has not asked for deferral behaves exactly as it always did.
- **The events are declared `NotifyAccess = 'public'`.** That is load-bearing: it lets code outside the runtime fire a real event into a real hub. [[Offline session review|Running-a-Session]] is built on it — `epsych.ReviewSession` replays a saved file through the same hub, and no display component can tell the difference, so none needed a replay code path.
- **Listeners subscribe rather than poll.** Consumers recompute from the **whole** `DATA` array in the payload rather than accumulating — which is what makes one notify carrying `DATA(1:k)` worth k notifies, and why seeking backwards in a review costs what seeking forwards does.
- **It was named `epsych.Helper` until August 2026.** The old name said nothing about what the class does and collided with the unrelated `gui.Helper`.

## Usage

```matlab
hl = addlistener(RUNTIME.EVENTS, 'NewData', @(src, event) onNewData(src, event));

function onNewData(~, event)
    trials = event.Data;
    fprintf('Box %d now has %d completed trials\n', ...
        trials.BoxID, numel(trials.Data.DATA));
end
```

A `gui.BehaviorGUI` subclass does not wire this by hand — the base class subscribes and calls the `onNewTrial` / `onNewData` / `onModeChange` hooks, and unhooks them on teardown.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — the session state the hub belongs to, and `dispatchNextTrial`, which flushes deferred work
- [[epsych.TrialsData Class Reference|epsych.TrialsData-Class-Reference]] and [[epsych.eventModeChange Class Reference|epsych.eventModeChange-Class-Reference]] — the payloads
- [[Runtime-and-Events]] — the events in workflow terms
- [[Trial-Lifecycle]] — where in a trial each one is fired
- Repo docs: [Event_Notifications.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/Event_Notifications.md), [Runtime_Performance.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/Runtime_Performance.md)
