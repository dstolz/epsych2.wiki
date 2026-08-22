# `epsych.SubjectRoster` Class Reference

The shared, file-backed roster of subjects organized by project — and the headless engine behind the Subjects & Projects window: [obj/+epsych/@SubjectRoster/SubjectRoster.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SubjectRoster/SubjectRoster.m).

This page is the class card. For the operator's side, read [[Subjects-and-Projects]]; for the data model at length, [[Subject-Roster-Internals]] and the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [The data model](#the-data-model)
- [Properties](#properties)
- [Methods](#methods)
- [Session settings travel on the membership](#session-settings-travel-on-the-membership)
- [Protocol versions](#protocol-versions)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class SubjectRoster {
        +FilePath
        +Subjects
        +Projects
        +Memberships
        +IsBound
        +IsWritable
        +IsReadOnly
        +LoadError
        +LastRead
        +FORMAT_VERSION$
        +FILE_EXTENSION$
        +BEHAVIORGUI_NONE$
        +PROTOCOL_HISTORY_LIMIT$
        +SESSION_FIELDS$
        +addSubject(S)
        +addProject(name, options)
        +assign(subjectId, projectId)
        +unassign(...)
        +setActive(...)
        +updateSubject(...)
        +updateProject(...)
        +updateMembership(...)
        +copyProject(id, newName, options)
        +reapplyTemplate(subjectIds, projectId)
        +assignToSession(runExpt, subjectIds, options)
        +toSubject(...)
        +fromSubject(S, options)
        +protocolStatus(subjectIds, projectId)
        +rememberProtocol(...)
        +updateProtocol(...)
        +revertProtocol(...)
        +protocolHistory(...)
        +reload()
        +save()
        +exportTable()
        +configuredFile()$
        +setConfiguredFile(f)$
        +isConfigured()$
        +isSafeUrl(candidate)$
        +isNameSafe(name)$
        +openLink(url)$
        -mutate_(fcn)
        -saveAtomic_()
        -reloadIfStale_()
        -acquireLock_()
        -normalize_(rec, template)
    }

    class Subject {
        <<abstract>>
        +BoxID
        +Name
    }

    class RunExpt {
        +CONFIG
        +FUNCS
        +PATHS
    }

    class SubjectManager {
        +the window over it
    }

    SubjectRoster ..> Subject : toSubject materializes one per assignment
    SubjectRoster ..> RunExpt : assignToSession commits into CONFIG
    SubjectManager --> SubjectRoster : every callback ends in refresh

    note for SubjectRoster "Handle class over a -mat .esub file. Every mutation goes through mutate_: reload-if-stale, apply, atomic temp+movefile write — which is what lets two rigs share one file on a network drive."
```

`SubjectRoster`, `Subject` and `RunExpt` are in the `epsych` package; `SubjectManager` is `gui.SubjectManager`.

## The data model

Three flat arrays plus a join table, in a `-mat` `.esub` file:

| Array | Holds |
|---|---|
| `Subjects` | Subject records |
| `Projects` | Project records |
| `Memberships` | The subject-to-project join, **carrying its own attributes** |

Membership is **many-to-many** and carries a per-project active/retired flag, the protocol that subject last ran in that project, and the session settings it runs under. Nesting subjects under projects would duplicate any two-project subject and leave no authoritative copy.

**MAT rather than JSON**, because `jsonencode(NaN)` would destroy the "not measured" `Weight`.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `FilePath` | `SetAccess = private` | The backing `.esub`, or `''` |
| `Subjects`, `Projects`, `Memberships` | `SetAccess = private` | The three record arrays |
| `IsBound` | `Dependent, SetAccess = private` | False until a file has been chosen. **Mutations throw while unbound** |
| `IsWritable` | `SetAccess = private` | False once a write has failed |
| `IsReadOnly` | `SetAccess = private` | True when the file came from a newer build |
| `LoadError`, `LastRead` | `SetAccess = private` | The last failed read's message; the last successful read's time |

### Constants

| Constant | Value | Meaning |
|---|---|---|
| `FORMAT_VERSION` | `1` | Bumped only alongside a documented migration. A file exceeding it opens **read-only** rather than being silently rewritten without the fields a newer build added |
| `FILE_EXTENSION` | `.esub` | |
| `BEHAVIORGUI_NONE` | `'none'` | "Launch nothing" needs a word of its own, because empty already means "inherit the built-in default" — the only meaning an existing roster could have |
| `PROTOCOL_HISTORY_LIMIT` | `10` | Enough to undo a run of mistaken updates, small enough that the join table stays a table rather than an audit log. A "put it back" affordance, not a provenance record |
| `SESSION_FIELDS` | 11 names | The session-level settings a membership carries and a project template stamps |

## Methods

### Records

`addSubject`, `addProject`, `deleteSubject`, `deleteProject`, `updateSubject`, `updateProject`, `assign`, `unassign`, `updateMembership`, `setActive`, `findSubject`, `findProject`, `findMembership`, `subjectsInProject`, `projectsForSubject`, `exportTable`.

### Projects as templates

| Method | Role |
|---|---|
| `copyProject(id, newName, options)` | Clone a project's whole configuration for the study that follows it |
| `reapplyTemplate(subjectIds, projectId)` | Push the project's current Session Defaults onto existing memberships |

### Committing into a session

| Method | Role |
|---|---|
| `assignToSession(runExpt, subjectIds, options)` | The batch commit into `RunExpt.CONFIG` — all-or-nothing on a bad protocol or box exhaustion |
| `toSubject(...)` / `fromSubject(S, options)` | Materialize an `epsych.Subject` from a record, and the reverse |

### The file

`reload`, `save`, `configuredFile`, `setConfiguredFile`, `isConfigured`, and the private `mutate_` / `saveAtomic_` / `reloadIfStale_` / `acquireLock_` / `normalize_`.

### Safety statics

| Method | Role |
|---|---|
| `isSafeUrl(candidate)` | Allows only `http`/`https`/`mailto`/`file` (plus local and UNC paths, normalized to `file:///`) |
| `isNameSafe(name)` | Whether a name is usable as a directory component |
| `openLink(url)` | Re-checks at the click before navigating |

## Session settings travel on the membership

`SESSION_FIELDS` — `DefaultDataPath`, `SavingFcn`, `BehaviorGUI`, `TimerPeriod`, the four `Timer*Fcn` callbacks, and the three recording roots — are the settings **a paradigm decides**, so selecting a subject selects all the configuration required to run it.

The project's Session Defaults are a **template**, stamped verbatim at `assign`; later template edits reach existing members only through `reapplyTemplate`, and one subject diverges with `updateMembership`.

`assignToSession` resolves the planned subjects' memberships **before any side effect** and **refuses the batch when they disagree** on a session-level field — `report.aborted` plus a machine-readable `report.mismatch`. The agreed membership then lands on the session: `BehaviorGUI` → `FUNCS.BehaviorGUI`, `SavingFcn` → `FUNCS.SavingFcn`, `Timer*Fcn` → `FUNCS.TIMERfcn.*`, `TimerPeriod` → `FUNCS.TimerPeriod`, `DefaultDataPath` → `RunExpt.DefaultDataPath`, and the recording roots → `RunExpt.PATHS`.

Two rules: **empty means inherit the BUILT-IN default** (`NaN` for `TimerPeriod`), which is the only reading an older roster can have; and **nothing is written back to the preferences** — closing the session persists nothing.

## Protocol versions

A membership records `LastProtocolVersion` alongside the path, because a subject carries no version of its own — the roster is the only thing that can notice a protocol edited between sessions.

| Method | Role |
|---|---|
| `protocolStatus(subjectIds, projectId)` | Reports `current` / `outdated` / `pinned` / `differs` / `unknown` / `missing` / `none` |
| `updateProtocol(...)` | Record the version now in the file |
| `revertProtocol(...)` | Restore an entry from `ProtocolHistory`, reporting `Source = disk\|archive\|none` |
| `rememberProtocol(...)` | Record what a session actually loaded |
| `protocolHistory(...)` | The remembered entries |

An `archive` revert that does **not** rewrite the file **pins** the membership (`ProtocolPinned`), and `assignToSession` then loads that version out of the archive instead of the file's content — so the subject runs what was restored while the shared file keeps serving everyone else. Without the pin, adding the subject to a session silently undid the revert.

`pinned` is deliberately kept out of `IsOutdated`, the manager's banner, and Update All: it is a decision, not a problem.

## Defaults that are decisions

- **There is no default file location and no fallback.** `configuredFile` returns `''` until an operator names one, and an unbound roster is empty, not writable, and throws `epsych:SubjectRoster:NoFile` from `mutate_`. It **throws** rather than returning false because the CRUD methods mint an ID and report success without consulting that return. Until August 2026 it fell back to `<prefdir>/epsych/subjects.esub`, which put a lab's only copy somewhere release-specific — silently empty after a MATLAB upgrade — that nobody chose.
- **`setConfiguredFile` validates at the moment of choosing**, not at the first save: it absolute-izes the path, refuses a folder, appends `.esub`, and makes the parent.
- **Every mutation goes through `mutate_`**: reload-if-stale → apply → atomic temp + `movefile`. That is what lets two rigs share one file on a network drive.
- **Roster records carry no `BoxID`.** A box belongs to a session, so `toSubject` materializes an `epsych.Subject` at assignment time — which is why `epsych.Subject` needs no subclassing to be rostered.
- **`ReplaceExisting` makes the batch the session's WHOLE subject list.** The clear happens *after* every refusal check and *after* every protocol has loaded, so an aborted batch leaves the session intact — and the outgoing subjects' boxes and names are not "taken", or re-ticking an animal already in the session would skip as a duplicate and commit nothing.
- **Renaming a subject is refused once `<DataPath>/<Name>/` exists**, because nothing downstream knows about `NameHistory`.
- **Link addresses go through `isSafeUrl`.** A roster is a **shared** file, so `matlab:` in one would make an `.esub` executable on every rig that clicks it. Validation is on the way in only — `reload` deliberately does not validate, or one typo would make the roster unreadable for the lab.
- **Fields stay additive, so `FORMAT_VERSION` stays 1**, and `normalize_` handles old files — which means **every default must mean what a file written before the field meant**.

> ⚠️ **Adding a project field means four edits**: `blankProject_`, `addProject`, `updateProject`'s field list (which coerces with `char(string(...))`, so a non-char field needs its own branch), and `copyProject`'s carry list.

Standing proof: [tmp/smoke_test_protocol_versioning.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_protocol_versioning.m).

## Usage

```matlab
R = epsych.SubjectRoster(epsych.SubjectRoster.configuredFile());
R.IsBound

pid = R.addProject('Tone detection 2026');
sid = R.addSubject(epsych.DefaultSubject.open());
R.assign(sid, pid);

report = R.assignToSession(runExpt, sid, ReplaceExisting=true);
if report.aborted, disp(report.mismatch), end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.SubjectManager Class Reference|gui.SubjectManager-Class-Reference]] — the window over it
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — what it commits into
- [[epsych.Subject Class Reference|epsych.Subject-Class-Reference]] · [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]]
- [[Subjects-and-Projects]] · [[Subject-Roster-Internals]]
- Repo doc: [epsych_SubjectRoster.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRoster.md)
