# `epsych.EventHub` Class Reference

The event broadcaster shared by the components of one session: [obj/+epsych/@EventHub/EventHub.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40EventHub/EventHub.m).

This page is the class card. For what each event means and when to listen for it, read [[Runtime-and-Events]] and the repo doc linked at the bottom.

## Class diagram

```mermaid
classDiagram
    direction LR

    class EventHub {
        +NewData
        +NewTrial
        +ModeChange
        +valid_psych_obj(obj)$
    }

    class Runtime {
        +EVENTS
        +TRIALS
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
    EventHub ..> TrialsData : NewData, NewTrial carry
    EventHub ..> eventModeChange : ModeChange carries
    EventHub <.. BehaviorGUI : listens
    EventHub <.. Psych : listens

    note for EventHub "Handle class, declaring events and nothing else. NotifyAccess is public, which is what lets epsych.ReviewSession drive real components from a saved file."
```

`EventHub`, `Runtime`, `TrialsData` and `eventModeChange` are in the `epsych` package, `BehaviorGUI` is `gui.BehaviorGUI` and `Psych` is `psychophysics.Psych`; the diagram drops the prefixes.

## Events

| Event | Fired when | Payload |
|---|---|---|
| `NewData` | A trial has completed and `RUNTIME.TRIALS(i).DATA` has been updated — after parameters are read back from the interfaces and the trial is journalled | `epsych.TrialsData` |
| `NewTrial` | A new trial has begun | `epsych.TrialsData` |
| `ModeChange` | The session's device mode changed | `epsych.eventModeChange` |

`ep_TimerFcn_RunTime` is the primary emit site for the two trial events.

## Methods

| Method | Role |
|---|---|
| `valid_psych_obj(obj)` | Static. True when `obj` belongs to the `psychophysics` package — the guard components use before treating a source as an analysis object |

## Defaults that are decisions

- **The events are declared `NotifyAccess = 'public'`.** That is not an oversight, and it is load-bearing: it lets code outside the runtime fire a real event into a real hub. [[Offline session review|Running-a-Session]] is built on it — `epsych.ReviewSession` replays a saved file through the same hub, and no display component can tell the difference, so none needed a replay code path.
- **The class holds no state.** It declares events and one static validator. A session's data lives on `epsych.Runtime`; the hub exists so that listeners bind to something with a stable lifetime rather than to whatever object happens to own the data.
- **Listeners subscribe rather than poll.** Every GUI, `psychophysics` object, and trial selector that needs to know about a trial listens here. The consequence worth knowing is that consumers recompute from the **whole** `DATA` array in the payload rather than accumulating — which is what makes one notify carrying `DATA(1:k)` worth k notifies, and why seeking backwards in a review costs what seeking forwards does.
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
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — the session state the hub belongs to
- [[epsych.TrialsData Class Reference|epsych.TrialsData-Class-Reference]] and [[epsych.eventModeChange Class Reference|epsych.eventModeChange-Class-Reference]] — the payloads
- [[Runtime-and-Events]] — the events in workflow terms
- [[Trial-Lifecycle]] — where in a trial each one is fired
- Repo doc: [Event_Notifications.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/Event_Notifications.md)
