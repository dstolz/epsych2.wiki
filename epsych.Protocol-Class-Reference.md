# `epsych.Protocol` Class Reference

The data model for an experiment — the interfaces, their parameters, and the compiled trial table: [obj/+epsych/@Protocol/Protocol.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Protocol/Protocol.m).

This page is the class card. For designing one, read [[Designing-Protocols]]; for what happens inside compile and save, [[Protocol-Internals]] and the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [Version history](#version-history)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

```mermaid
classDiagram
    direction TB

    class Protocol {
        +Interfaces
        +Options
        +Info
        +COMPILED
        +meta
        +SoftwareModule
        +addInterface(iface)
        +removeInterface(name)
        +findInterface(name)
        +replaceInterface(...)
        +addParameter(module, name, values, ...)
        +removeParameter(...)
        +setOption(...)
        +compile()
        +needsCompile()
        +validate()
        +dependencyGraph()
        +estimateDuration()
        +analyzeExpressions()
        +sweepExpressions()
        +dryRunExpressions()
        +save(filepath)
        +toStruct()
        +toJSON()
        +load(filepath)$
        +fromStruct(s)$
        +listVersions(filepath)$
        +hasVersion(filepath, v)$
        +loadVersion(filepath, v)$
        +restoreVersion(filepath, v)$
        +compareVersions(...)$
        +diffStructs(a, b)$
        +versionOnDisk(filepath)$
        +versionNumber(v)$
        +writeProtocolFile(...)$
    }

    class Interface {
        <<abstract>>
        +Modules
    }

    class Software {
        +design-time parameter store
    }

    class Module {
        +Parameters
    }

    class Parameter {
        +Values
        +Value
        +Expression
    }

    Protocol "1" o-- "1..*" Interface : Interfaces
    Protocol --> Software : SoftwareModule, the default store
    Interface <|-- Software
    Interface "1" o-- "0..*" Module
    Module "1" o-- "0..*" Parameter

    note for Protocol "handle & matlab.mixin.SetGet. compile() is the cross-product of parameter Values and their paired groups; COMPILED is its output, not a source of truth."
```

`Protocol` is in the `epsych` package; `Interface`, `Software`, `Module` and `Parameter` are in `hw`. The diagram drops the prefixes.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Interfaces` | `SetAccess = protected` | The `hw.Interface` instances this protocol owns. A new protocol contains an `hw.Software` as its design-time parameter store |
| `Options` | struct | `trialFunc` (the trial selector class), `compileAtRuntime`, `IncludeWAVBuffers`, `ConnectionType` (default `'GB'`) |
| `Info` | char | The user's description |
| `COMPILED` | struct | `compile()`'s output: `parameters`, `trials`, `writeparams`, `OPTIONS`, `ntrials`, `compiledAt` |
| `meta` | struct | `formatVersion`, `epsychVersion`, `createdDate`, `lastModified`, and `protocolVersion` (`vN.YYMMDD`, incremented on each save) |
| `SoftwareModule` | `SetAccess = private` | The default `hw.Software` store |

## Methods

### Building

| Method | Role |
|---|---|
| `addInterface` / `removeInterface(name)` / `findInterface(name)` / `replaceInterface` | Manage the owned backends |
| `addParameter(module, name, values, ...)` / `removeParameter` | Manage parameters on a named interface |
| `setOption(...)` | Update `Options` |

### Compiling and checking

| Method | Role |
|---|---|
| `compile()` | Generate `COMPILED` — the cross-product of parameter `Values` and their paired groups |
| `needsCompile()` | Whether the compiled table is stale relative to the parameters |
| `validate()` | Check for errors **without modifying state** |
| `dependencyGraph()` | The parameter dependency graph implied by `Expression`s |
| `estimateDuration()` | Estimated trial duration in seconds |
| `analyzeExpressions()` / `sweepExpressions()` / `dryRunExpressions()` | Evaluate expressions ahead of a run, so an error surfaces in the designer rather than mid-session |

### Serializing

| Method | Role |
|---|---|
| `save(filepath)` | Write the `.eprot`. **Also archives the version it replaces** |
| `load(filepath)` | **Static factory.** Deserialize |
| `toStruct()` / `fromStruct(s)` / `toJSON()` / `fromJSON(s)` | The serialization primitives |
| `writeProtocolFile(...)` | **Static.** The one writer — atomic, and shared with phase saves so they cannot drop the archive |

## Version history

Every `save` archives the version it replaces **inside** the `.eprot`, as four MAT variables: `protocol` (unchanged), `history`, `historyIndex`, `historyFormat`.

| Method | Role |
|---|---|
| `listVersions(filepath)` | Every version the file holds — current plus embedded archive |
| `hasVersion(filepath, v)` | Whether one is present |
| `loadVersion(filepath, v)` | Load an archived version as a `Protocol` |
| `restoreVersion(filepath, v)` | Rewrite the file back to an archived version |
| `compareVersions(...)` | What changed between two versions — takes a file **and** a version per side, so a subject's history can compare across the two files a protocol revised under a new name leaves behind |
| `diffStructs(a, b)` | Differences between two serialized protocols |
| `versionOnDisk(filepath)` / `versionNumber(v)` | The version reads, shared with `RunExpt.UpdateSubjectList` |

`compareVersions` reads the stored `toStruct` payloads and **never rebuilds the object graph** — cheap enough for a dialog's selection change, and able to compare a version naming a backend class this installation cannot construct. It never throws, because every caller is a dialog that has to say why instead.

## Defaults that are decisions

- **A new protocol comes with an `hw.Software` instance.** Parameters need somewhere to live at design time, before any real backend is attached.
- **`compile()` is a cross-product, and `COMPILED` is output rather than truth.** The parameters are the source; a compiled table can always be regenerated, which is why a mid-session recompile is a supported operation.
- **`validate()` does not modify state.** It is called from the designer and from the self-test, neither of which may leave the protocol changed by having been checked.
- **Version minting reconciles with the disk** — `max(memory, disk) + 1` — so two stale objects cannot coin one version number for different content.
- **Version reads selectively load one MAT variable**, as does the phase fast parse, so the embedded archive costs readers nothing.
- **`lastModified` is excluded from comparisons** (every save rewrites it, so it would appear in every diff saying nothing), and `protocolVersion` always is — it is the identity of the sides, not a difference between them. Matching is by name, so a rename reads as one add and one remove, because nothing in the file records otherwise.
- **A literal constant belongs in `Values`, never in an `Expression`.** A non-empty `Expression` is re-evaluated by `set.Value` on every dispatch and overrides the assigned value; the ProtocolDesigner converts literal-constant entries to fixed `Values` on edit and on load.

## Usage

```matlab
P = epsych.Protocol('MyProtocol');
P.addParameter('SoftwareModule', 'ToneFreq', [1000 2000 4000], Unit='Hz', Type='Float');
P.compile();
P.save('MyProtocol.eprot');
```

Reading and comparing versions:

```matlab
v = epsych.Protocol.listVersions('MyProtocol.eprot');
d = epsych.Protocol.compareVersions('MyProtocol.eprot', 3, 'MyProtocol.eprot', 5);
Pold = epsych.Protocol.loadVersion('MyProtocol.eprot', 3);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.ProtocolDesigner Class Reference|epsych.ProtocolDesigner-Class-Reference]] — the GUI over it
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — borrows its interfaces
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] · [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]]
- [[Designing-Protocols]] · [[Protocol-Internals]] · [[Parameter-Files-and-Phases]]
- Repo doc: [epsych_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Protocol.md)
