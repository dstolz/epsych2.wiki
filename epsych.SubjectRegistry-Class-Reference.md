# `epsych.SubjectRegistry` Class Reference

The seam between EPsych and a lab's subject registry — the database that owns each animal's identity and keeps the lab's record of what was done to it: [obj/+epsych/@SubjectRegistry/SubjectRegistry.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SubjectRegistry/SubjectRegistry.m).

This page is the class card. For the roster the registry links to, see [[Subjects-and-Projects]] and [[Subject-Roster-Internals]]; the long-form contract is the repo's [epsych_SubjectRegistry.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRegistry.md).

## Table of contents

- [Class diagram](#class-diagram)
- [EPsych needs no registry](#epsych-needs-no-registry)
- [What an adapter must do](#what-an-adapter-must-do)
- [Constants](#constants)
- [Instance methods and their defaults](#instance-methods-and-their-defaults)
- [Static methods](#static-methods)
- [When core code calls it](#when-core-code-calls-it)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

The diagram drops the package prefixes: `SubjectRegistry`, `SessionRecord` and `SubjectRoster` are in `epsych`, `Registry` and `SessionBundle` in `labdb`. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class SubjectRegistry {
        +PREF_GROUP
        +PREF_NAME
        +KNOWN_ADAPTERS
        +LOW_WEIGHT_PERCENT
        +isEnabled()
        +label()
        +status()
        +sessionRunning(tf)
        +sessionSaved(records)
        +weightMeasured(subject, grams, when)
        +subjectStatus(registryIds)
        +findSubjects(filter)
        +projects()
        +refreshStatus(registryIds)
        +sessionWarnings(subjects)
        +openSettings()
        +current(Use, Reset)$
        +configuredClass()$
        +setConfiguredClass(cls)$
        +availableAdapters()$
        +notifySessionRunning(tf)$
        +notifySessionSaved(RUNTIME, CONFIG, FUNCS)$
        +notifyWeight(subject, grams, when)$
        +blankStatus()$
        +emptyStatus(registryIds)$
        +emptySubjects()$
        +emptyProjects()$
    }

    class Registry {
    }

    class SessionRecord {
    }

    class SubjectRoster {
    }

    SubjectRegistry <|-- Registry : the one shipped adapter
    SubjectRegistry ..> SessionRecord : notifySessionSaved builds one per subject
    SubjectRoster ..> SubjectRegistry : notifyWeight, sessionWarnings
    SubjectRoster --> SubjectRegistry : RegistryID links

    note for SubjectRegistry "handle class - the base IS the none registry"
```

## EPsych needs no registry

This class **is** the "none" registry: every instance method is a no-op or returns an empty answer, and `current()` hands it out until a computer is configured otherwise. A fresh installation therefore runs exactly as it did before the seam existed:

- no preference is read into existence — `ispref` before `getpref`;
- nothing outside this repository is loaded;
- every surface that shows registry state (the Customize tab, the Subjects window's lamp, menu and column) asks `isEnabled()` first and stays hidden.

The registry and the roster divide the animal between them: the **registry** owns who it is (id, sex, species, birth, endpoint, weight history); the **roster** ([[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]]) owns how it is run. They are joined by `RegistryID` on each roster subject and project.

## What an adapter must do

An adapter subclasses `epsych.SubjectRegistry` and overrides what it supports. EPsych calls it from places where a wait or a failure would cost an experiment, so the contract is strict:

| Rule | Why |
|---|---|
| **No network during a run.** Between `sessionRunning(true)` and `sessionRunning(false)` EPsych calls nothing else, and the adapter must not send in the background | The trial loop is a MATLAB timer on the same thread as anything the adapter does |
| **`sessionSaved` and `weightMeasured` record locally and return.** Sending happens later; a record that cannot be sent waits rather than fails | A database that is down must cost a record waiting on the rig, never a session |
| **`subjectStatus` answers from what the adapter already holds** — a cache, with an `AsOf` time per entry | It feeds `sessionWarnings`, which runs at commit time and must work offline |
| **`refreshStatus` is the one call allowed to go and look** | EPsych never makes it during a run; the manager refuses it then |
| **`findSubjects(filter)` honours `filter.CacheOnly`** (the manager sets it during a run) and `filter.Project` | Same reason |
| **Nothing throws** | Core calls the `notify*` wrappers, which catch anyway — a broken adapter costs a log line |
| **A method added to the base later must be concrete with a safe default** | Otherwise every existing adapter becomes unconstructable — the stimbridge rule |

An adapter also provides two statics that `availableAdapters` calls by name: `adapterLabel()` (the name the Customize dropdown shows) and `[ok, why] = isAvailable()` (whether its own dependencies are present). They are not declared on the base.

## Constants

| Constant | Value | Role |
|---|---|---|
| `PREF_GROUP`, `PREF_NAME` | `'EPsych'`, `'SubjectRegistry'` | The preference naming this computer's adapter class |
| `KNOWN_ADAPTERS` | `{'labdb.Registry'}` | Adapters this repository ships. Core names them only as strings, so nothing here depends on them |
| `LOW_WEIGHT_PERCENT` | `85` | Below this percentage of baseline weight, `sessionWarnings` warns — the lab database's own default for the same check |

## Instance methods and their defaults

| Method | "None" default | An adapter's job |
|---|---|---|
| `isEnabled()` | `false` | `true`; every surface keys on it |
| `label()` | `"none"` | A short name for the UI, e.g. `"Lab DB"` |
| `status()` | `blankStatus()`: `State "off"`, `Message ""`, `Pending 0`, `NeedYou 0` | `State` is `"off"`, `"connected"`, `"offline"` or `"attention"`; `Pending` records waiting, `NeedYou` records a person must act on |
| `sessionRunning(tf)` | no-op | Suspend sending on `true`, resume on `false` |
| `sessionSaved(records)` | no-op | Keep one [[epsych.SessionRecord|epsych.SessionRecord-Class-Reference]] per subject |
| `weightMeasured(subject, grams, when)` | no-op | Keep a weighing; `subject` is a roster subject record |
| `subjectStatus(registryIds)` | `emptyStatus(ids)` — one row per id, nothing known | Cached status in the same table shape |
| `findSubjects(filter)` | `emptySubjects()` | Registry animals; `table2struct` of the result feeds `SubjectRoster.importSubjects` |
| `projects()` | `emptyProjects()` | Registry projects/studies |
| `refreshStatus(registryIds)` | `struct('OK', false, 'Message', "No subject registry is set up on this computer.")` | Refresh the cache; may contact the server |
| `openSettings()` | no-op | Open the adapter's settings window |
| `sessionWarnings(subjects)` | **concrete — not meant to be overridden** | — |

`sessionWarnings(subjects)` is concrete in the base so every adapter warns alike. Given roster subject records (`Name`, `RegistryID`), it reads `subjectStatus` for the linked ones — the cache only, so no network — and returns a struct array (`Name`, `RegistryID`, `Kind`, `Message`, `AsOf`) with a warning of `Kind` `"endpoint"` when an endpoint is recorded and `"low_weight"` when the latest weight is under `LOW_WEIGHT_PERCENT` of a positive baseline. Each message says how old its knowledge is. It returns nothing when the registry is not enabled.

The table shapes are fixed by the statics:

| Shape | Columns |
|---|---|
| `emptyStatus(ids)` | `RegistryID`, `Known`, `Endpointed`, `EndpointAt`, `WeightG`, `WeightAt`, `BaselineG`, `AsOf` (times zoned to local) |
| `emptySubjects()` | `RegistryID`, `Project`, `ProjectRegistryID`, `Sex`, `Species`, `DateOfBirth`, `Endpointed` |
| `emptyProjects()` | `RegistryID`, `Name`, `IsActive` |

## Static methods

| Method | Behavior |
|---|---|
| `current(Use=, Reset=)` | This MATLAB's registry, cached per configured class. Falls back to the "none" registry when nothing is configured, the class is not on the path, is not a `SubjectRegistry`, or will not construct — each logged once. `Use=reg` injects one for tests until `Reset=true`. Never throws |
| `configuredClass()` | The adapter class named by the preference, `''` for none |
| `setConfiguredClass(cls)` | Sets the preference (`''` removes it, turning the registry off) and resets `current`. Throws `epsych:SubjectRegistry:NotAnAdapter` for a class that is not an `epsych.SubjectRegistry` subclass on the path |
| `availableAdapters()` | One row per `KNOWN_ADAPTERS` entry: `Class`, `Label`, `Available`, `Why` — what the Customize dialog offers |
| `notifySessionRunning(tf)` | Never-throwing call for core code |
| `notifySessionSaved(RUNTIME, CONFIG, FUNCS)` | Builds a `SessionRecord` per subject with `SessionRecord.fromRun` and hands them to `sessionSaved`. Skipped when the registry is off, the run was a Preview (`RUNTIME.isTest`), or `RUNTIME.TRIALS` is empty. Never throws |
| `notifyWeight(subject, grams, when)` | Never-throwing call for the roster |
| `blankStatus()`, `emptyStatus(ids)`, `emptySubjects()`, `emptyProjects()` | The "none" answers, and the shapes every adapter returns |

## When core code calls it

| Call | From | When |
|---|---|---|
| `notifySessionRunning(true)` | `RunExpt.PsychTimerStart` | The trial loop starts |
| `notifySessionSaved(...)` | `RunExpt.SaveDataCallback` | After the saving function returned — never for a Preview |
| `notifySessionRunning(false)` | `RunExpt.SaveDataCallback` | After the save, whether or not it worked |
| `notifyWeight(...)` | `SubjectRoster.addSubject` with a finite weight; `updateSubject` when the weight **changes** | `RunExpt.EditSubjectDetails` mirrors every edit with the weight it already had, which is why an unchanged weight is not a weighing |
| `sessionWarnings(...)` | `gui.SubjectManager`'s Add Checked to Session (asks), `SubjectRoster.assignToSession` (reports in `report.registryWarnings` and logs; a script is never refused) | Before subjects are committed to a session |

Self-test check A7 passes with no registry, and only ever warns when one is set up.

## Usage

```matlab
r = epsych.SubjectRegistry.current();        % the "none" registry on a fresh install
r.isEnabled()                                % false

A = epsych.SubjectRegistry.availableAdapters();   % what Customize offers
epsych.SubjectRegistry.setConfiguredClass('labdb.Registry');
epsych.SubjectRegistry.setConfiguredClass('');    % off again

% tests: inject a fake until Reset
epsych.SubjectRegistry.current(Use = FakeSubjectRegistry());
epsych.SubjectRegistry.current(Reset = true);
```

`tmp/smoke_test_subject_registry.m` (headless) and `tmp/smoke_test_subject_registry_gui.m` (opens windows) are the standing proofs, over `tmp/FakeSubjectRegistry.m`.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[labdb.Registry|labdb.Registry-Class-Reference]] — the adapter this repository ships
- [[epsych.SessionRecord|epsych.SessionRecord-Class-Reference]] — what `sessionSaved` receives
- [[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]] — `RegistryID`, `importSubjects`, `findByRegistryID`
- [[gui.SubjectManager|gui.SubjectManager-Class-Reference]] — the lamp, the Lab DB menu and column
- [[Subjects-and-Projects]], [[Subject-Roster-Internals]]
- Repo docs: [epsych_SubjectRegistry.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRegistry.md), [labdb_Registry.md](https://github.com/dstolz/epsych2/blob/master/documentation/labdb/labdb_Registry.md)
