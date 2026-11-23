# `epsych.SubjectRoster` Class Reference

The shared, file-backed roster of subjects organized by project — and the headless engine behind the Subjects & Projects window: [obj/+epsych/@SubjectRoster/SubjectRoster.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40SubjectRoster/SubjectRoster.m).

This page is the class card. For the operator's side, read [[Subjects-and-Projects]]; for the data model at length, [[Subject-Roster-Internals]] and the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [The data model](#the-data-model)
- [Properties](#properties)
- [Methods](#methods)
- [Session settings travel on the membership](#session-settings-travel-on-the-membership)
- [Per-subject settings that are not session settings](#per-subject-settings-that-are-not-session-settings)
- [The lab's subject registry](#the-labs-subject-registry)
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
        +IsBound
        +Subjects
        +Projects
        +Memberships
        +IsWritable
        +IsReadOnly
        +LoadError
        +LastRead
        +SESSION_FIELDS$
        +SESSION_FLAG_FIELDS$
        +addSubject(S)
        +findByRegistryID(registryId)
        +importSubjects(records, ProjectID)
        +addProject(name)
        +copyProject(id, newName)
        +assign(subjectId, projectId)
        +updateMembership(subjectId, projectId, M)
        +reapplyTemplate(subjectIds, projectId)
        +parameterDefaults(subjectId, projectId)
        +setParameterDefaults(subjectId, projectId, D)
        +setRecordVideo(subjectIds, projectId, value)
        +rememberProtocol(subjectId, projectId, protocolFile, boxID)
        +protocolStatus(subjectIds, projectId)
        +updateProtocol(subjectIds, projectId)
        +revertProtocol(subjectId, projectId)
        +toSubject(subjectId)
        +assignToSession(runExpt, subjectIds)
        +exportTable()
        +reload()
        +configuredFile()$
        +setConfiguredFile(filePath)$
        +sessionFlagValue(field, value)$
        +recordVideoSetting(value)$
        +isSafeUrl(candidate)$
        +openLink(url)$
        -mutate_(fcn)
        -refuseLinked_(registryId, exceptSubjectId)
    }

    class Subject {
        <<abstract>>
    }

    class RunExpt {
        +CONFIG
        +FUNCS
        +PATHS
    }

    class SubjectManager {
    }

    class ParameterDefaults {
    }

    class SubjectRegistry {
    }

    SubjectRoster ..> Subject : toSubject materializes one per assignment
    SubjectRoster ..> RunExpt : assignToSession commits into CONFIG
    SubjectRoster ..> ParameterDefaults : membership records, applied at Run
    SubjectRoster ..> SubjectRegistry : notifyWeight, sessionWarnings
    SubjectManager --> SubjectRoster : every callback ends in refresh

    note for SubjectRoster "Handle class over a -mat .esub file. Every mutation goes through mutate_: reload-if-stale, apply, atomic temp+movefile write. That is what lets two rigs share one file on a network drive."
```

`SubjectRoster`, `Subject`, `RunExpt`, `ParameterDefaults` and `SubjectRegistry` are in the `epsych` package; `SubjectManager` is `gui.SubjectManager`. The diagram drops the prefixes.

## The data model

Three flat arrays plus a join table, in a `-mat` `.esub` file:

| Array | Holds |
|---|---|
| `Subjects` | Subject records, keyed by a minted `SubjectID` — never by `Name`, which is a filesystem path component and may be reused across projects |
| `Projects` | Project records: the Session Defaults template, plus `Investigator`, `IACUCProtocol`, `Archived`, `Links` and `RegistryID` |
| `Memberships` | The subject-to-project join, **carrying its own attributes** |

Membership is **many-to-many** and carries a per-project active/retired flag, the protocol that subject last ran in that project (with its version and history), the session settings it runs under, its parameter defaults, and its webcam-recording choice. Nesting subjects under projects would duplicate any two-project subject and leave no authoritative copy.

**MAT rather than JSON**, because `jsonencode(NaN)` would destroy the "not measured" `Weight` — and the tri-state settings below, whose `NaN` means "not stated".

## Properties

| Property | Attributes | Role |
|---|---|---|
| `FilePath` | `SetAccess = private` | The backing `.esub`, or `''` |
| `IsBound` | `Dependent, SetAccess = private` | False until a file has been chosen. **Mutations throw while unbound** |
| `Subjects`, `Projects`, `Memberships` | `SetAccess = private` | The three record arrays |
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
| `SESSION_FIELDS` | 13 names | The session-level settings a membership carries and a project template stamps |
| `SESSION_FLAG_FIELDS` | `RecordBuffers`, `RecordStimulusSettings` | The yes/no members of `SESSION_FIELDS`, stored tri-state |
| `SESSION_FLAG_DEFAULTS` | `RecordBuffers = true`, `RecordStimulusSettings = false` | What each flag means when nobody states it — the same as `epsych.Runtime`'s own defaults |

## Methods

### Records

| Group | Methods |
|---|---|
| Subjects | `addSubject`, `updateSubject`, `deleteSubject`, `findSubject`, `findByRegistryID`, `importSubjects` |
| Projects | `addProject`, `copyProject`, `updateProject`, `deleteProject`, `findProject` |
| Membership | `assign`, `unassign`, `setActive`, `updateMembership`, `reapplyTemplate` |
| Per-membership values | `parameterDefaults`, `setParameterDefaults`, `setRecordVideo` |
| Queries | `subjectsInProject`, `projectsForSubject`, `findMembership`, `exportTable` (flattened for `writetable`; RecordVideo reads `on`/`off`/`rig` rather than `1`/`0`/`NaN`, which a spreadsheet would take for missing) |

### Projects as templates

| Method | Role |
|---|---|
| `copyProject(id, newName, ...)` | Clone a project's whole configuration for the study that follows it. Members' parameter defaults and webcam setting come along by default (`CopyParameterDefaults`, `CopyRecordVideo`); the override options carry no `arguments` defaults, so "not stated" stays distinguishable from "stated as empty" |
| `reapplyTemplate(subjectIds, projectId)` | Push the project's current Session Defaults onto existing memberships |

### Committing into a session

| Method | Role |
|---|---|
| `assignToSession(runExpt, subjectIds, ...)` | The batch commit into `RunExpt.CONFIG` — all-or-nothing on a bad protocol or box exhaustion. Returns a report with `aborted`, `mismatch`, notes, and `registryWarnings` |
| `toSubject(subjectId, ...)` / `fromSubject(S, ...)` | Materialize an `epsych.Subject` from a record, and the reverse |

### The file

`reload`, `save`, and the statics `configuredFile`, `setConfiguredFile`, `isConfigured`; privately `mutate_`, `saveAtomic_`, `reloadIfStale_`, `acquireLock_` / `releaseLock_`, `renameBlocker_`, `refuseLinked_`, `normalize_`.

### Static helpers

| Method | Role |
|---|---|
| `newId(prefix)` | Mint an ID |
| `isNameSafe(name)` | Whether a name is usable as a directory component |
| `sessionFlag(value)` / `sessionFlagValue(field, value)` | The stored tri-state form of a yes/no session setting (`1`, `0`, `NaN`) / what it **means** — `NaN` resolved to `SESSION_FLAG_DEFAULTS`. Neither throws |
| `recordVideoSetting(value)` | Canonical `RecordVideo`: `true`/`"on"` → 1, `false`/`"off"` → 0, `NaN`/`"rig"` → NaN. Never throws |
| `emptySubject`, `emptyProject`, `emptyMembership`, `emptyLink` | Typed empty record arrays |
| `makeLink(label, url)` / `isSafeUrl(candidate)` / `openLink(url)` | Project links. `isSafeUrl` allows only `http`/`https`/`mailto`/`file` (plus local and UNC paths, normalized to `file:///`); `openLink` re-checks at the click |

## Session settings travel on the membership

`SESSION_FIELDS` — `DefaultDataPath`, `SavingFcn`, `BehaviorGUI`, `TimerPeriod`, the four `Timer*Fcn` callbacks, `VideoRootDir`, `IntanRootDir`, `IntanSettingsFile`, `RecordBuffers` and `RecordStimulusSettings` — are the settings **a paradigm decides**, so selecting a subject selects all the configuration required to run it.

The project's Session Defaults are a **template**, stamped verbatim at `assign`; later template edits reach existing members only through `reapplyTemplate`, and one subject diverges with `updateMembership`.

`assignToSession` resolves the planned subjects' memberships **before any side effect** and **refuses the batch when they disagree** on a session-level field — `report.aborted` plus a machine-readable `report.mismatch`. The agreed membership then lands on the session: `BehaviorGUI` → `FUNCS.BehaviorGUI`, `SavingFcn` → `FUNCS.SavingFcn`, `Timer*Fcn` → `FUNCS.TIMERfcn.*`, `TimerPeriod` → `FUNCS.TimerPeriod`, `DefaultDataPath` → `RunExpt.DefaultDataPath`, the recording roots → `RunExpt.PATHS`, and the two flags → `FUNCS.RecordBuffers` / `FUNCS.RecordStimulusSettings`, which `ExptDispatch` hands to the runtime.

Two rules for the text settings: **empty means inherit the BUILT-IN default** (`NaN` for `TimerPeriod`), which is the only reading an older roster can have; and **nothing is written back to the preferences** — closing the session persists nothing.

The two **flags** differ in two ways, because they decide what a saved data file contains:

- **`NaN` means the built-in default at every commit**, never "leave the session as the last batch left it". They are written even with no project context, so one study's choice cannot ride into the next study's files.
- **They are compared as what they mean** (`sessionFlagValue`), so a membership stating the default and one stating nothing agree in the mismatch check and in the manager's Settings column.

## Per-subject settings that are not session settings

Two membership fields are per-animal by nature, so a batch never has to agree on them and no template stamps them:

- **`ParameterDefaults`** — values that replace the protocol's for that subject alone (`parameterDefaults` / `setParameterDefaults`, which replaces the whole set and checks shape, not the protocol). They are read from the roster **at Run**: `assignToSession` puts a link on each `CONFIG(i).ROSTER`, so an edit made after the commit still counts. See [[epsych.ParameterDefaults|epsych.ParameterDefaults-Class-Reference]].
- **`RecordVideo`** — whether that animal's sessions are filmed: `1`, `0`, or `NaN` to follow the rig's Record Video toggle (`setRecordVideo`, with `AllMembers=true` resolved inside the mutation so a subject another rig just enrolled is covered). One camera films the whole rig, so `assignToSession` combines rather than refuses: **any subject asking to be filmed wins, else any refusing wins, else the rig preference comes back**. Only the session is changed (`RunExpt.applyRecordVideo_`), never the preference.

## The lab's subject registry

A subject and a project may be linked to the lab's subject registry through `RegistryID` (`''` = not linked, which is what an older file means). The registry owns identity — sex, species, birth, endpoint — and the roster owns how an animal is run. Nothing here contacts a registry directly; see [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]].

- **One registry id links at most one subject.** `addSubject`/`updateSubject` throw `epsych:SubjectRoster:DuplicateRegistryID` otherwise, since two records sharing a link would send each one's sessions and weighings to the same animal.
- **`findSubject` does not resolve registry ids; `findByRegistryID` does.** Folding them together would let a new subject's name collide with another subject's link.
- **`importSubjects(records, ProjectID=)` is one roster write.** Each record links by `RegistryID`, else by name to an *unlinked* subject, else is added; it updates `Sex`/`Species` only and never revives a retired member. The report gives each record's `Action` (`added`, `linked`, `updated`, `unchanged`, `skipped`).
- **A weight is a weighing.** A finite weight given to `addSubject`, or a *changed* one given to `updateSubject`, goes to `epsych.SubjectRegistry.notifyWeight` (a no-op with no registry). An unchanged one does not, because the subject editor mirrors every edit with the weight it already had.
- **`assignToSession` reports, never refuses, on registry state.** `report.registryWarnings` (an endpoint, a low weight) comes from the registry's cache and is logged; `gui.SubjectManager` asks the operator before it gets that far.

## Protocol versions

A membership records `LastProtocolVersion` alongside the path, because a subject carries no version of its own — the roster is the only thing that can notice a protocol edited between sessions.

| Method | Role |
|---|---|
| `protocolStatus(subjectIds, projectId)` | Reports `current` / `outdated` / `pinned` / `differs` / `unknown` / `missing` / `none` |
| `updateProtocol(subjectIds, projectId, ...)` | Record the version now in the file |
| `revertProtocol(subjectId, projectId, ...)` | Restore an entry from `ProtocolHistory`, reporting `Source = disk\|archive\|none` |
| `rememberProtocol(subjectId, projectId, protocolFile, boxID, ...)` | Record what a session actually loaded |
| `lastProtocol(subjectId, projectId)` / `protocolHistory(subjectId, projectId)` | The current memory / the remembered entries |

An `archive` revert that does **not** rewrite the file **pins** the membership (`ProtocolPinned`), and `assignToSession` then loads that version out of the archive instead of the file's content — so the subject runs what was restored while the shared file keeps serving everyone else. Without the pin, adding the subject to a session silently undid the revert.

`pinned` is deliberately kept out of `IsOutdated`, the manager's banner, and Update All: it is a decision, not a problem.

## Defaults that are decisions

- **There is no default file location and no fallback.** `configuredFile` returns `''` until an operator names one, and an unbound roster is empty, not writable, and throws `epsych:SubjectRoster:NoFile` from `mutate_`. It **throws** rather than returning false because the CRUD methods mint an ID and report success without consulting that return. Until August 2026 it fell back to `<prefdir>/epsych/subjects.esub`, which put a lab's only copy somewhere release-specific — silently empty after a MATLAB upgrade — that nobody chose. Constructing an unbound roster never throws, so a background reader can ask one a question on a workstation that has none.
- **`setConfiguredFile` validates at the moment of choosing**, not at the first save: it absolute-izes the path, refuses a folder, appends `.esub`, and makes the parent.
- **Every mutation goes through `mutate_`**: reload-if-stale → apply → atomic temp + `movefile`. That is what lets two rigs share one file on a network drive.
- **Roster records carry no `BoxID`.** A box belongs to a session, so `toSubject` materializes an `epsych.Subject` at assignment time — which is why `epsych.Subject` needs no subclassing to be rostered.
- **`ReplaceExisting` makes the batch the session's WHOLE subject list.** The clear happens *after* every refusal check and *after* every protocol has loaded, so an aborted batch leaves the session intact — and the outgoing subjects' boxes and names are not "taken", or re-ticking an animal already in the session would skip as a duplicate and commit nothing.
- **Renaming a subject is refused once `<DataPath>/<Name>/` exists**, because nothing downstream knows about `NameHistory`.
- **Link addresses go through `isSafeUrl`.** A roster is a **shared** file, so `matlab:` in one would make an `.esub` executable on every rig that clicks it. Validation is on the way in only — `reload` deliberately does not validate, or one typo would make the roster unreadable for the lab. Parameter defaults are treated the same way on reload: normalized, never validated.
- **Fields stay additive, so `FORMAT_VERSION` stays 1**, and `normalize_` handles old files — which means **every default must mean what a file written before the field meant**. That is why `RecordVideo`, `RecordBuffers` and `RecordStimulusSettings` are tri-state with `NaN` = "not stated", and `ParameterDefaults` and `RegistryID` default to empty.

> ⚠️ **Adding a project field means four edits**: `blankProject_`, `addProject`, `updateProject`'s field list (which coerces with `char(string(...))`, so a non-char field needs its own branch), and `copyProject`'s carry list.

Standing proofs: [tmp/smoke_test_protocol_versioning.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_protocol_versioning.m), [tmp/smoke_test_session_record_settings.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_session_record_settings.m), [tmp/smoke_test_subject_registry.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_subject_registry.m).

## Usage

```matlab
R = epsych.SubjectRoster;                       % the configured file, or unbound
p = R.addProject('Tone Detection');
s = R.addSubject(struct('Name','M001','Sex','Male','Species','Mouse'));
R.assign(s, p);

R.setRecordVideo({'M001'}, 'Tone Detection', true);
ids = {R.subjectsInProject(p).SubjectID};
report = R.assignToSession(rx, ids, ReplaceExisting=true);
if report.aborted, disp(report.mismatch), end
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.SubjectManager Class Reference|gui.SubjectManager-Class-Reference]] — the window over it
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] — what it commits into
- [[epsych.ParameterDefaults Class Reference|epsych.ParameterDefaults-Class-Reference]] · [[epsych.SubjectRegistry Class Reference|epsych.SubjectRegistry-Class-Reference]]
- [[epsych.Subject Class Reference|epsych.Subject-Class-Reference]] · [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]]
- [[Subjects-and-Projects]] · [[Subject-Roster-Internals]]
- Repo doc: [epsych_SubjectRoster.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRoster.md)
