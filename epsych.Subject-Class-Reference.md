# `epsych.Subject` Class Reference

The abstract base class for an experiment subject: [obj/+epsych/@Subject/Subject.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Subject/Subject.m).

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
        +toStruct()
        +isValid()
        +validate()
        +fromStruct(S)$
    }

    class DefaultSubject {
        +BoxID
        +Name
        +Sex
        +Species
        +open(...)$
    }

    class SubjectRoster {
        +toSubject(...)
    }

    class RunExpt {
        +CONFIG
    }

    Subject <|-- DefaultSubject
    SubjectRoster ..> DefaultSubject : toSubject materializes one at assignment
    RunExpt "1" o-- "0..*" Subject : CONFIG(i).SUBJECT

    note for Subject "Handle class. Four abstract properties, two concrete ones — a subclass supplies identity, the base supplies what is optional."
```

All classes shown are in the `epsych` package; the diagram drops the prefix.

## What a subclass must define

Four abstract properties:

| Property | Role |
|---|---|
| `BoxID` | Apparatus/box index (positive integer) |
| `Name` | Subject identifier string |
| `Sex` | Sex descriptor |
| `Species` | Species designation |

They are abstract rather than concrete-with-defaults because a subject with no name or no box is not a subject a session can run — there is no sensible default for identity.

## Concrete properties

| Property | Default | Role |
|---|---|---|
| `Weight` | `NaN` | Body weight in grams. **`NaN` means "not measured"**, which is a different statement from `0` |
| `Notes` | `''` | Freeform notes |

## Methods

| Method | Role |
|---|---|
| `toStruct()` | A plain struct, for serialization and backward compatibility |
| `isValid()` | True when every required field is populated |
| `validate()` | Throws when it is not |
| `fromStruct(S)` | **Static.** Construct an `epsych.DefaultSubject` from a plain struct |

`isValid` and `validate` are the same check with two contracts — one for a caller that wants to branch, one for a caller that wants to stop. GUIs use the first, the session assembly the second.

## Defaults that are decisions

- **`Weight` defaults to `NaN`, never `0`.** "Not measured" and "weighs nothing" are different claims, and the distinction survives into the roster file — it is the reason `epsych.SubjectRoster` stores its `.esub` as MAT rather than JSON, since `jsonencode(NaN)` would destroy it.
- **`fromStruct` returns a `DefaultSubject`.** A struct carries no class, so the static has to pick one, and the concrete implementation the toolbox ships is the only answer that works without configuration.
- **A subject carries a `BoxID` but the roster does not.** A box belongs to a *session*, not to an animal, which is why `epsych.SubjectRoster.toSubject` materializes a subject at assignment time — and why nothing needs to subclass this to be rostered.

## Usage

```matlab
S = epsych.Subject.fromStruct( ...
        struct('BoxID',1,'Name','M001','Sex','M','Species','Mouse'));
S.isValid()       % true
raw = S.toStruct();
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.DefaultSubject Class Reference|epsych.DefaultSubject-Class-Reference]] — the concrete implementation, with its dialog
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — the persistent record subjects come from
- [[Subjects-and-Projects]] · [[Running-a-Session]]
