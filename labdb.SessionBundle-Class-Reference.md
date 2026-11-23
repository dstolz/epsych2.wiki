# `labdb.SessionBundle` Class Reference

The lab database's records of what EPsych did, built from EPsych's own plain data and nothing else — a session becomes one behavior event, a weighing one husbandry event: [obj/+labdb/SessionBundle.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Blabdb/SessionBundle.m).

This page is the class card. Its only caller is [[labdb.Registry|labdb.Registry-Class-Reference]]; what the records mean in the database is the repo's [labdb_Registry.md](https://github.com/dstolz/epsych2/blob/master/documentation/labdb/labdb_Registry.md#what-is-recorded).

## Class diagram

The diagram drops the package prefixes: `SessionBundle` and `Registry` are in `labdb`, `SessionRecord` in `epsych`; `labclient` is a package in the CarasLabDB checkout. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class SessionBundle {
        +TOOL
        +behavior(rec, s)$
        +weight(subject, grams, when, s)$
        +attributes(rec)$
        +subjectId(registryId, name)$
        +performer(s)$
        +timeOf(dt)$
        +derivedId(sessionUid, sha)$
        +isUuid(u)$
    }

    class SessionRecord {
    }

    class Registry {
    }

    class labclient {
        Bundles
        Settings
    }

    SessionBundle ..> SessionRecord : behavior maps one
    Registry ..> SessionBundle : sessionSaved, weightMeasured
    SessionBundle ..> labclient : builds and seals bundles with

    note for SessionBundle "Static only - headless and testable with no server or outbox"
```

## The mapping

Both records are `caraslabdb-bundle/1` records for labclient's outbox, with **no dataset folder**: they name the subject directly, so any MATLAB on the computer can send them, and a subject the database does not have holds the record until a person assigns it.

The class is headless and static, so the mapping is testable with no server, no Database Toolbox and no outbox.

| EPsych input | Database record |
|---|---|
| An [[epsych.SessionRecord|epsych.SessionRecord-Class-Reference]] | A **behavior** event. Its id **is** the session's `SessionUID` (lowercased). `detail` carries `task` (the protocol name), `paradigm` (the paradigm, else the behavior GUI) and `trials_completed`; the notes are the session notes; `attributes` are below. The data file, when `DataFile` exists, is the event's output (`Role="raw"`, `Kind="epsych"`, `Format="mat"`) with its SHA-256 |
| A roster subject record, grams, a time | A **husbandry** event, `detail` `measure = 'weight'`, `weight_g`; attributes carry the roster subject id and name. Its id is a fresh `labclient.Bundles.newId()` |

## Methods

All static.

| Method | Returns |
|---|---|
| `behavior(rec, s=labclient.Settings.load())` | The sealed behavior-event bundle. Throws `labdb:SessionBundle:NoId` when `rec.SessionUID` is not a UUID — nothing could then name the session twice |
| `weight(subject, grams, when, s=...)` | The sealed husbandry-event bundle; `grams` must be positive and finite |
| `attributes(rec)` | `struct('captured_by_tool', "epsych", 'epsych', e)`, where `e` holds the session uid, subject name, box, protocol file and version, paradigm, selector, behavior GUI, saving function, roster file/subject/project ids, registry project id, end time, error state, data file (actual and expected), host, OS user, code versions and `problems`. **Deterministic in `rec`**, so the digest of a record built twice from one session is the same |
| `subjectId(registryId, name)` | The roster's `RegistryID` link, else the roster name — which is the registry id whenever the animal came in through `importSubjects`, and otherwise holds the record for a person to assign |
| `performer(s)` | `person_id` and `person_email` from labclient's settings |
| `timeOf(dt)` | A zoned time as bundle text; an unzoned one is taken as this computer's; `""` for empty or `NaT` |
| `derivedId(sessionUid, sha)` | A UUID-shaped id (version and variant bits set) hashed from the session uid and the file's SHA-256 |
| `isUuid(u)` | Whether `u` is a canonical 8-4-4-4-12 hex UUID |

| Constant | Value |
|---|---|
| `TOOL` | `"epsych"` — the `captured_by_tool` attribute |

## Defaults that are decisions

- **The behavior event's id is the `SessionUID`.** Every copy of the data file carries it (`Info.SessionUID`), which is what lets a second copier — ephys_analysis's `copySessions` — find this event instead of making another; labclient's copy rule already matches the file's bytes.
- **The output's artifact id is derived from the session and the bytes** (`derivedId`), so a record rebuilt from the same file names the same artifact.

## Usage

```matlab
rec = epsych.SessionRecord.fromRun(RUNTIME, CONFIG, 1);
b = labdb.SessionBundle.behavior(rec);        % needs labclient on the path
labclient.Outbox.put(b);                      % what labdb.Registry.sessionSaved does
```

`tmp/smoke_test_labdb_registry.m` exercises both mappings over `labclient.FakeBackend`; it reports SKIPPED without the CarasLabDB checkout.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[labdb.Registry|labdb.Registry-Class-Reference]] — the adapter that puts these in the outbox
- [[epsych.SessionRecord|epsych.SessionRecord-Class-Reference]] — the input a behavior event is built from
- [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]] — the seam
- Repo doc: [labdb_Registry.md](https://github.com/dstolz/epsych2/blob/master/documentation/labdb/labdb_Registry.md)
