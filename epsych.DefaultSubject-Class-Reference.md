# `epsych.DefaultSubject` Class Reference

The concrete subject implementation, with a built-in data-entry dialog: [obj/+epsych/@DefaultSubject/DefaultSubject.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40DefaultSubject/DefaultSubject.m).

This page is the class card. For managing subjects in practice, read [[Subjects-and-Projects]].

## Class diagram

```mermaid
classDiagram
    direction LR

    class Subject {
        <<abstract>>
        +BoxID*
        +Name*
        +Sex*
        +Species*
        +Weight
        +Notes
        +isValid()
        +validate()
        +toStruct()
    }

    class DefaultSubject {
        +BoxID
        +Name
        +Sex
        +Species
        +DefaultSubject(S)
        +open(S, boxids, ReservedNames)$
        -fig_
        -ddBoxID_
        -efName_
        -ddSex_
        -ddSpecies_
        -efWeight_
        -taNotes_
        -reservedNames_
        -confirmed_
        -buildUI_(boxids)
        -onOK_()
        -onCancel_()
        -collectFromUI_()
        -fromStruct_(S)
    }

    Subject <|-- DefaultSubject

    note for DefaultSubject "The four required properties are declared WITHOUT size or validation constraints: MATLAB does not allow them on a property declared abstract in the superclass. isValid() enforces them instead."
```

Both classes are in the `epsych` package; the diagram drops the prefix.

## Properties

| Property | Default | Role |
|---|---|---|
| `BoxID` | `1` | Apparatus/box index |
| `Name` | `''` | Subject identifier |
| `Sex` | `''` | `'Male'`, `'Female'`, `'Unknown'` |
| `Species` | `''` | e.g. `'Mouse'`, `'Rat'` |

`Weight` (default `NaN`) and `Notes` are inherited from [[epsych.Subject|epsych.Subject-Class-Reference]].

None of the four carries a validation attribute, because MATLAB does not permit size or validation constraints on a property declared abstract in the superclass. `isValid()` is where the constraint actually lives.

## Methods

| Method | Role |
|---|---|
| `DefaultSubject()` / `DefaultSubject(S)` | Empty, or from a plain struct — the legacy-config reload path |
| `open(S, boxids, ReservedNames=)` | **Static.** The modal data-entry dialog; returns the subject, or empty on cancel |

## The dialog

| Behaviour | Why |
|---|---|
| Modal, centred, with **Edit/Add mode detection** | The same window serves both, titled and labelled to match |
| **All 16 boxes always selectable**, box 1 the default; boxes the session already holds are never removed from the list | An operator moving an animal between boxes needs to pick one that is currently taken |
| **Species dropdown is editable** — type a new species to add it; the list and the last-used value persist in preferences | A lab's species list is a lab's business, not a hardcoded enumeration |
| **Duplicate names rejected live**, via `ReservedNames` | Two animals with one name would collide in the data directory |
| **Blank weight is stored as `NaN`**, never coerced to `0` g | "Not measured" and "weighs nothing" are different claims |
| `Ctrl+Enter` = OK, `Escape` = Cancel | |

`confirmed_` is what distinguishes OK from a closed window, so cancelling returns empty rather than a half-filled subject.

## Defaults that are decisions

- **`BoxID` defaults to `1` while the other three default to empty.** A box has a sensible default; a name, a sex, and a species do not — and leaving them blank is what makes `isValid()` say so.
- **The dialog is `open`, a static, rather than a constructor flag.** Constructing a subject and asking a human to describe one are different operations with different failure modes (a cancel is not an error).
- **`ReservedNames` is passed in rather than read from the session.** The class knows nothing about `RunExpt`, so the caller that *does* know which names are taken supplies them — which is also what lets `gui.SubjectManager` reuse the same dialog against a roster.

A lab that wants a different intake form points **Customize → Add Subject Function** at its own; `epsych.RunExpt.dispatchAddSubjectFcn_` routes through whatever is named there, so the Subjects window honours it too.

## Usage

```matlab
% Programmatic
s = epsych.DefaultSubject;
s.BoxID = 1; s.Name = 'M001'; s.Sex = 'Male'; s.Species = 'Mouse';

% From a struct
s = epsych.DefaultSubject(struct('BoxID',1,'Name','M001','Sex','Male','Species','Mouse'));

% Interactive
s = epsych.DefaultSubject.open();
s = epsych.DefaultSubject.open(existingSubject, availableBoxIDs);
s = epsych.DefaultSubject.open([], 1:16, 'ReservedNames', {'M001','M002'});
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.Subject Class Reference|epsych.Subject-Class-Reference]] — the contract it implements
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — the persistent record
- [[gui.SubjectManager Class Reference|gui.SubjectManager-Class-Reference]] — the window that opens this dialog
- [[Subjects-and-Projects]]
