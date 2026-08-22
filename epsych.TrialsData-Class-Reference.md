# `epsych.TrialsData` Class Reference

The event payload carried by `NewData` and `NewTrial`: [obj/+epsych/TrialsData.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/TrialsData.m).

This page is the class card. For what the two events mean and when to listen for them, read [[Runtime-and-Events]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class EventData {
        <<abstract>>
    }

    class TrialsData {
        +Data
        +Subject
        +BoxID
        +TrialsData(trials)
    }

    class EventHub {
        +NewData
        +NewTrial
    }

    EventData <|-- TrialsData
    EventHub ..> TrialsData : NewData and NewTrial carry one

    note for TrialsData "ConstructOnLoad, as event.EventData subclasses must be. Data is the WHOLE per-subject trials struct, not one trial — consumers recompute from it rather than accumulating."
```

`EventData` is MATLAB's `event.EventData`; `TrialsData` and `EventHub` are in the `epsych` package.

## Inheritance

| Superclass | Buys |
|---|---|
| `event.EventData` | The payload slot in MATLAB's `notify`, reaching a listener as `event` in `@(src, event)`. Declared `(ConstructOnLoad)`, which such a subclass requires |

## Properties

| Property | Role |
|---|---|
| `Data` | The trials structure for one subject — `TRIALS(i)`, protocol-specific, including its `DATA` array of completed trials |
| `Subject` | Subject identifier, copied out of the incoming struct |
| `BoxID` | Box identifier, copied out of the incoming struct |

`Subject` and `BoxID` are lifted to the top level by the constructor even though both are reachable through `Data`. A listener that only needs to know *whose* trial this was — a multi-box GUI deciding whether the event is its own — does not have to reach into a protocol-specific struct to find out.

## Defaults that are decisions

- **`Data` carries the whole trials struct, not the one trial that just finished.** This is the single most consequential decision in the event system. Consumers assign the whole array and recompute — `psychophysics.Psych.update_data` does `obj.DATA = event.Data.DATA` — so **one notify carrying `DATA(1:k)` is worth k notifies**. That is what makes [[offline review|Running-a-Session]] possible without touching a single display component, and why seeking *backward* through a session costs exactly what seeking forward costs.
- **The payload is a snapshot passed by value.** A listener that keeps it holds what the runtime looked like at that notify, not a live handle into the session.

## Usage

```matlab
function onNewData(~, event)
    trials = event.Data;          % the whole TRIALS(i) struct
    n      = numel(trials.DATA);  % completed trials so far
    fprintf('Box %d now has %d completed trials\n', event.BoxID, n);
end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.EventHub Class Reference|epsych.EventHub-Class-Reference]] — what fires it
- [[epsych.eventModeChange Class Reference|epsych.eventModeChange-Class-Reference]] — the other payload
- [[Runtime-and-Events]] · [[Trial-Lifecycle]]
- Repo doc: [Event_Notifications.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/Event_Notifications.md)
