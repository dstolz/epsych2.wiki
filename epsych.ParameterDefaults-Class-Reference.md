# `epsych.ParameterDefaults` Class Reference

Per-subject parameter values — a start depth, a reward volume, a delay range — that replace the protocol's for one subject and are applied every time Run or Preview is pressed: [obj/+epsych/@ParameterDefaults/ParameterDefaults.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ParameterDefaults/ParameterDefaults.m).

This page is the class card for the headless half: the record shape, eligibility, validation, applying and undoing, and reading values back. The window over it is [[gui.ParameterDefaultsEditor|gui.ParameterDefaultsEditor-Class-Reference]]; the roster stores the records ([[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]]). The long-form account is the repo's [epsych_ParameterDefaults.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ParameterDefaults.md).

## Table of contents

- [Class diagram](#class-diagram)
- [A record](#a-record)
- [Where it lives, and when it applies](#where-it-lives-and-when-it-applies)
- [Methods](#methods)
- [Which parameters qualify](#which-parameters-qualify)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `epsych` package except `Parameter` (`hw`) and `ParameterDefaultsEditor` (`gui`); the diagram drops the prefixes. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class ParameterDefaults {
        +VALUE_TYPES
        +BOUND_TYPES
        +empty()$
        +blank()$
        +normalize(D)$
        +validate(D)$
        +key(d)$
        +label(d)$
        +summary(D)$
        +describe(d, unit)$
        +parameters(protocol, options)$
        +eligibility(P)$
        +resolve(protocol, d)$
        +check(d, P)$
        +levels(value, type)$
        +parseValue(text, P)$
        +formatValue(value)$
        +formatLevels(P)$
        +apply(protocol, D, state)$
        +emptyState()$
        +emptyReport()$
        +rosterLink(file, subjectId, projectId, D)$
        +lookup(link, Roster)$
        +applyToConfigEntry(C, Roster)$
        +readSession(runExpt, subjectName, T)$
        +latestDataFile(subjectName, options)$
        +readDataFile(file, T)$
    }

    class SubjectRoster {
        +setParameterDefaults()
        +parameterDefaults()
    }

    class Protocol {
    }

    class Parameter {
    }

    class RunExpt {
    }

    class ParameterDefaultsEditor {
    }

    SubjectRoster "1" o-- "0..*" ParameterDefaults : records on each membership
    ParameterDefaults ..> Protocol : apply edits in place
    ParameterDefaults ..> Parameter : resolve, check, write
    RunExpt ..> ParameterDefaults : applyToConfigEntry at every Run
    ParameterDefaultsEditor ..> ParameterDefaults : edits with

    note for ParameterDefaults "Static only - not constructible. A record is a plain struct"
```

The diagram's `ParameterDefaults` box stands for both the static namespace and the plain record struct it defines; the class itself is never instantiated (the constructor throws `epsych:ParameterDefaults:Static`).

## A record

| Field | Meaning | "Leave the protocol alone" |
|---|---|---|
| `Interface` | The owning interface's `Type` (`'Software'`, `'TDT_RPcox'`, ...) | — |
| `Module` | The owning module's `Name` | — |
| `Name` | The parameter's `Name` | — |
| `Value` | The replacement. A numeric vector is a list of trial levels — a roved parameter's own set for this subject | `[]` |
| `Min`, `Max` | Replacement bounds | `NaN` |

A record can set a value, bounds, or both; one that sets nothing is refused by `validate`.

## Where it lives, and when it applies

The defaults belong to the **membership** — a subject in a project — because parameter names come from the project's protocol: the same animal in two studies keeps two sets. They are not part of the project template, are never stamped, and a batch commit never has to agree on them.

They are read **at Run, not at commit**. `SubjectRoster.assignToSession` puts a `rosterLink` on each CONFIG entry (`CONFIG(i).ROSTER`: roster file, SubjectID, ProjectID, and a copy of the defaults as they stood), and `epsych.RunExpt.ExptDispatch` calls `applyToConfigEntry` for every subject before it validates and compiles. `lookup` re-reads the roster then, so a default edited after the subject was added still counts; if the roster cannot be read, the commit-time copy is used (`source = 'snapshot'`) and the log, status bar and session notes say so. `RunExpt.ViewTrials` applies the same defaults to the copy it compiles.

## Methods

All static.

### The record

| Method | Returns |
|---|---|
| `empty()` | A 1x0 record array — what a membership with no defaults holds |
| `blank()` | One record with every field at "leave the protocol alone"; the single authority for the field set |
| `normalize(D)` | Whatever a roster file holds, reshaped into records. **Never throws and never validates**: a roster is a shared file, and one malformed record must not make it unreadable for the lab. A record that cannot name a parameter is dropped |
| `[ok, message] = validate(D)` | Structural check with no protocol: names a parameter, sets something, finite values, finite and ordered bounds, no parameter named twice |
| `key(d)`, `label(d)` | `'Interface\|Module\|Name'`; `'Module.Name'` as an operator reads it |
| `summary(D)`, `describe(d, unit)` | One line of text: `'Depth = -10; StimDelay: Min 1000, Max 3000'` |

### Against a protocol

| Method | Returns |
|---|---|
| `parameters(protocol, IncludeHidden=true, IncludeIneligible=false)` | One row per parameter a default can be given, in protocol order — the editor's rows: `Interface`, `Module`, `Name`, `Key`, `Label`, `Param`, `Eligibility`. Hidden parameters are in by default, because `resetSession` returns them to `Values{1}` at every run start |
| `eligibility(P)` | `CanSetValue`, `CanSetBounds`, `Reason` |
| `[P, how] = resolve(protocol, d)` | The `hw.Parameter` a record names; `how` is `'exact'` (interface, module, name), `'name'` (interface and name — the module was renamed), or `''` |
| `[ok, message] = check(d, P)` | Whether the record can be applied as it stands: eligibility, type, finite, whole numbers for Integer, every level inside the **effective** bounds (the record's own `Min`/`Max` first), finite bounds on a randomized parameter, and a paired parameter's level count |
| `levels(value, type)` | A record's `Value` as the cell of trial levels `hw.Parameter.Values` holds; text is one level |

### Text in the editor

| Method | Behavior |
|---|---|
| `[value, ok, message] = parseValue(text, P)` | Blank is `[]` with `ok` true ("no default"). Numbers are read **without eval** — each comma/semicolon/space-separated token through `str2double`, optionally inside `[ ]` — so a cell whose value ends up on the hardware can never run code. Booleans accept `true/false`, `1/0`, `on/off`, `yes/no` |
| `formatValue(value)` | `%g` numbers, comma-separated lists, `true`/`false`, text as is; `parseValue` reads it back |
| `formatLevels(P)` | A parameter's design-time `Values` as text — the editor's Protocol column |

### On Run

| Method | Behavior |
|---|---|
| `[state, report] = apply(protocol, D, state)` | **Restore**, then **apply** (below). `report`: `Applied` (`Key`, `Label`, `Text`), `Skipped` (`Key`, `Label`, `Reason`), `Restored` (count), `Changed`. Nothing here compiles — the caller recompiles when `report.Changed` |
| `emptyState()` | `Protocol` plus `Originals` (`Param`, `Values`, `Min`, `Max`, `SeatValue`) |
| `emptyReport()` | `apply`'s report when nothing happened |

`apply` in order:

1. **Restore.** Everything the state says an earlier call replaced **on this same protocol object** is put back. A default removed between runs therefore returns the protocol's value, and one still there is applied to the protocol's value rather than on top of the last run's. A state recorded against a different protocol object is ignored — a reloaded protocol is pristine.
2. **Apply.** Each record is resolved and checked, what it will replace is captured, and then `Min`/`Max` are written, then `Values`, then `Value` when there is exactly one level.

### The CONFIG seam

| Method | Behavior |
|---|---|
| `rosterLink(file, subjectId, projectId, D)` | The `CONFIG(i).ROSTER` struct: `File`, `SubjectID`, `ProjectID`, `ParameterDefaults` (the commit-time copy), `State` |
| `[D, source, message] = lookup(link, Roster=)` | The subject's defaults **now**; `source` is `'roster'`, `'snapshot'` or `'none'`. Passing an open roster whose `FilePath` is `link.File` reads a multi-subject session's file once |
| `[C, report] = applyToConfigEntry(C, Roster=)` | `lookup` + `apply` for one CONFIG entry, carrying `ROSTER.State` between runs. An entry with no `ROSTER` field (a hand-added subject, a scripted CONFIG) is left alone |

### Capture

| Method | Reads | Bounds? |
|---|---|---|
| `[vals, report] = readSession(runExpt, subjectName, T)` | What the session holds now for one subject: the committed trial-table value for a dispatched parameter, the live `Value` otherwise (the phase-save rule) — except a column that varies across the trial table (a staircase's), where the live `Value` is what "start where this one is" wants. `vals`: `Found`, `Value`, `Levels`, `Min`, `Max`, `Source`, `Error` | Yes |
| `[file, row, message] = latestDataFile(subjectName, Roster=, RunExpt=)` | The newest saved, non-Preview session with at least one trial, through `epsych.SessionFiles` | — |
| `[vals, report] = readDataFile(file, T)` | The last filled `Data` record, fields by `validName`. A hidden or write-only parameter is never in `Data`, so it is simply not `Found` | No — only values are recorded per trial |

`readSession` reads live values, which is a device round trip on a connected backend, so it is a button's action, never a poll.

| Constant | Value |
|---|---|
| `VALUE_TYPES` | `{'Float','Integer','Boolean','String','File'}` — types a default can carry a value for |
| `BOUND_TYPES` | `{'Float','Integer'}` — types with meaningful numeric bounds |

## Which parameters qualify

| Parameter | Value | Min/Max |
|---|---|---|
| Float, Integer | yes | yes |
| Boolean, String, File | yes | no |
| randomized (`isRandom`) | no — redrawn every dispatch | yes |
| read-only (`Access = 'Read'`), trigger | no | no |
| momentary control (`hw.Parameter.isTransientControl`) | no | no |
| has an `Expression` | no — recomputed every dispatch | no |
| Buffer, Coefficient Buffer, StimType, Undefined | no | no |

## Defaults that are decisions

- **A default replaces the design-time `Values`, not just `Value`.** `compile()` builds the trial table from `Values`, and `hw.Interface.resetSession` returns an undispatched parameter to `Values{1}`; a `Value` written alone would be overwritten by the first dispatch. `Protocol.needsCompile` cannot see an in-memory change, so `ExptDispatch` recompiles whatever changed.
- **Bounds go on before the value**, because `hw.Parameter` clamps a value into `[Min Max]` on write. `check` refuses a value still out of range rather than letting the clamp change it silently.
- **Nothing is thrown for a default that no longer fits.** A record whose parameter is gone, or that fails `check`, is skipped and listed in `report.Skipped`: a protocol revision must not stop a subject from running.
- **Writing `Value` reaches the hardware** on a connected backend through `hw.Parameter.set.Value`, as a phase load does. A write that throws is logged and reported; the `Values` still stand.
- **A paired parameter must keep its level count** (`UserData.Pair`), or the paired expansion in `compile()` produces no trials.
- **Precedence during a run**: a phase loaded mid-session overwrites the defaults for the rest of that session; the next Run applies them again.

## Usage

```matlab
R = epsych.SubjectRoster;
d = epsych.ParameterDefaults.blank();
d.Interface = 'TDT_RPcox'; d.Module = 'Behavior'; d.Name = 'Depth';
d.Value = -12;                          % start this animal's staircase at -12 dB
R.setParameterDefaults('M001', 'Tone Detection', d);

R.parameterDefaults('M001', 'Tone Detection')   % what M001 overrides there
```

Applying by hand, outside RunExpt:

```matlab
[state, report] = epsych.ParameterDefaults.apply(protocol, d);
if report.Changed, protocol.compile(); end
```

What was applied goes into the subject's `RUNTIME.NOTES` (one note per subject, stamped trial 0). Standing proof: `tmp/smoke_test_parameter_defaults.m` (headless; `readSession` needs a live RunExpt and is not covered).

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[gui.ParameterDefaultsEditor|gui.ParameterDefaultsEditor-Class-Reference]] — the window over it
- [[epsych.SubjectRoster|epsych.SubjectRoster-Class-Reference]] — `setParameterDefaults`, `parameterDefaults`, `copyProject`'s `CopyParameterDefaults`
- [[epsych.RunExpt|epsych.RunExpt-Class-Reference]] — applies them at Run
- [[epsych.SessionFiles|epsych.SessionFiles-Class-Reference]] — what `latestDataFile` searches with
- [[hw.Parameter|hw.Parameter-Class-Reference]] — `Values`, `Value`, clamping
- [[Subjects-and-Projects]]
- Repo docs: [epsych_ParameterDefaults.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_ParameterDefaults.md), [gui_ParameterDefaultsEditor.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_ParameterDefaultsEditor.md)
