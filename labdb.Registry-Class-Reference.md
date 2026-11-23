# `labdb.Registry` Class Reference

The Caras lab's [CarasLabDB](https://github.com/dstolz/CarasLabDB) as EPsych's subject registry, over the shared client package `labclient` that ships with CarasLabDB: [obj/+labdb/Registry.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Blabdb/Registry.m).

This page is the class card. The seam it implements is [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]]; setup and what gets recorded, for an operator, is the repo's [labdb_Registry.md](https://github.com/dstolz/epsych2/blob/master/documentation/labdb/labdb_Registry.md).

## Class diagram

The diagram drops the package prefixes: `Registry` and `SessionBundle` are in `labdb`, `SubjectRegistry` and `SessionRecord` in `epsych`. `labclient` classes live in the CarasLabDB checkout, not this repository. `$` marks a static member, `-` a private one.

```mermaid
classDiagram
    direction LR

    class SubjectRegistry {
    }

    class Registry {
        +REQUIRED_CLASSES
        +CLIENT_VERSION
        -Suspension_
        -Weighings_
        +adapterLabel()$
        +isAvailable()$
        +enable()$
        +disable()$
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
        +openSettings()
    }

    class SessionBundle {
    }

    class SessionRecord {
    }

    class labclient {
        Settings
        Outbox
        Sync
        DB
        SubjectCache
        Bundles
    }

    SubjectRegistry <|-- Registry
    Registry ..> SessionBundle : builds records with
    Registry ..> SessionRecord : sessionSaved receives
    Registry --> labclient : records and reads through

    note for SubjectRegistry "A concrete base: on its own it is the none registry"
    note for labclient "A package in the CarasLabDB checkout, drawn as one box"
```

## Optional twice over

EPsych never needs this class, and it switches itself off unless the CarasLabDB checkout — its `@CarasLabDB` class and `+labclient` package — is on the MATLAB path, recent enough for what the adapter calls. Core names it only as a string, in `epsych.SubjectRegistry.KNOWN_ADAPTERS`, so nothing in this repository depends on it.

It records through `labclient`, which every lab toolbox on the computer shares: one settings struct (server, login, storage roots), one password in the MATLAB vault, one outbox, one sender. A computer already set up for ephys_analysis is already set up here.

## Constants

| Constant | Value | Role |
|---|---|---|
| `REQUIRED_CLASSES` | `CarasLabDB`, `labclient.Settings`, `labclient.Bundles`, `labclient.Outbox`, `labclient.Sync`, `labclient.DB`, `labclient.SubjectCache` | What `isAvailable` checks for |
| `CLIENT_VERSION` | `3` | The version of labclient's interface (`labclient.Api.Version`) this adapter is written for. From 3, a session saved a third time replaces the **second** file: the adapter names the first file at every save, and an older labclient left the second marked present. Raise it when the adapter starts to use something a later labclient added |

## Static methods

| Method | Behavior |
|---|---|
| `adapterLabel()` | `"Lab DB (CarasLabDB)"` — what the Customize dropdown shows |
| `[ok, why] = isAvailable()` | False, with `why` naming what to do, when a required class is missing, when the checkout predates `labclient.Api`, or when `labclient.Api.Version < CLIENT_VERSION` ("update the CarasLabDB checkout (git pull)") |
| `enable()`, `disable()` | `epsych.SubjectRegistry.setConfiguredClass('labdb.Registry')` / `('')` |

## Instance methods

The constructor throws `labdb:Registry:Unavailable` when `isAvailable` is false — `epsych.SubjectRegistry.current` catches that and falls back to "none". Otherwise it starts labclient's shared sender once per MATLAB (`labclient.Sync.start(IfEnabled=true)`, only when the lab database is turned on in labclient's settings).

| Method | Behavior |
|---|---|
| `isEnabled()` | `true` |
| `label()` | `"Lab DB"` |
| `status()` | `State`/`Message` from `labclient.DB.status`; `Pending` and `NeedYou` (held + failed) from `labclient.Outbox.counts`. A failed status call reads `"attention"` |
| `sessionRunning(tf)` | `true` holds a `labclient.Sync.suspend()` handle; `false` clears it, which resumes the sender |
| `sessionSaved(records)` | One behavior event per [[epsych.SessionRecord|epsych.SessionRecord-Class-Reference]], built by `labdb.SessionBundle.behavior` and put in the outbox. Each record is caught and logged on its own |
| `weightMeasured(subject, grams, when)` | One husbandry event from `labdb.SessionBundle.weight`. Ignored for a non-finite or non-positive weight |
| `subjectStatus(registryIds)` | From `labclient.SubjectCache.status` — the cache only, zoned times |
| `findSubjects(filter)` | Connects to the database (`labclient.DB.connect`) unless `filter.CacheOnly`, in which case it returns empty; `filter.Project` narrows to one registry project. Sex is mapped from `M/F/U` to the roster's `Male/Female/Unknown`, species codes to common names, endpoints from the cache |
| `projects()` | Registry projects with `IsActive` (true when the backend has no such column) |
| `refreshStatus(registryIds)` | `labclient.SubjectCache.refresh(..., Budget=10)`; reports how many were read and which ids the database does not have |
| `openSettings()` | `labclient.Panel.open()` — the shared Database window |

## Defaults that are decisions

- **Records are kept only while labclient's `Enabled` is on**, as ephys_analysis does. With it off, `sessionSaved` and `weightMeasured` record nothing and log at debug level; the lamp reads "off" and the settings window turns it on.
- **A session saved again replaces its waiting record.** Once the record has been **sent** (`Outbox.put` refuses a sent id), the new bytes go as a `labclient.Bundles.files` replacement whose `replaces` is the artifact of the record that was sent — always the session's first file. Identical bytes (same SHA-256) send nothing. A record another MATLAB is sending that moment (`labclient:Outbox:Claimed`) is retried up to five times, 0.4 s apart.
- **A same-day weight correction reuses the waiting event's id.** A second weighing of the same animal on the same day, while the first is still pending, held or failed, takes the first one's place — a typo fix is not a second weighing. This is tracked per MATLAB session only (`Weighings_`).
- **No network during a run.** The sender is suspended from `sessionRunning(true)` to `sessionRunning(false)`; `refreshStatus` and a non-cache `findSubjects` may contact the server, bounded by its connect timeout, and EPsych never calls them during a run.

## Usage

```matlab
[ok, why] = labdb.Registry.isAvailable()
labdb.Registry.enable()                      % or disable()
r = epsych.SubjectRegistry.current();        % the labdb.Registry
r.status()                                   % State, Message, Pending, NeedYou
r.refreshStatus(["SUBJ-ID-421"])             % ask the database (not during a run)
T = r.subjectStatus(["SUBJ-ID-421"])         % what it last said, offline
T = r.findSubjects(struct('Project', pid));  % its animals, in the roster's words
R = epsych.SubjectRoster();
R.importSubjects(table2struct(T), ProjectID = 'Detection');
```

`tmp/smoke_test_labdb_registry.m` runs end to end over `labclient.FakeBackend` in a temporary prefs file, client folder and vault; it reports SKIPPED without the CarasLabDB checkout.

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SubjectRegistry|epsych.SubjectRegistry-Class-Reference]] — the contract this implements
- [[labdb.SessionBundle|labdb.SessionBundle-Class-Reference]] — the records it puts in the outbox
- [[epsych.SessionRecord|epsych.SessionRecord-Class-Reference]] — what a saved session arrives as
- [[gui.SubjectManager|gui.SubjectManager-Class-Reference]] — the Lab DB lamp, menu and column
- Repo docs: [labdb_Registry.md](https://github.com/dstolz/epsych2/blob/master/documentation/labdb/labdb_Registry.md), [epsych_SubjectRegistry.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRegistry.md)
