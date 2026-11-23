# `epsych.Protocol` Class Reference

The data model for an experiment — the interfaces, their parameters, and the compiled trial table: [obj/+epsych/@Protocol/Protocol.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Protocol/Protocol.m).

This page is the class card. For designing one, read [[Designing-Protocols]]; for what happens inside compile and save, [[Protocol-Internals]] and the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Properties](#properties)
- [Methods](#methods)
- [Version history](#version-history)
- [Bringing a phase up to a protocol version](#bringing-a-phase-up-to-a-protocol-version)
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
        +addInterface(interface)
        +removeInterface(identifier)
        +replaceInterface(identifier, interface)
        +findInterface(name)
        +addParameter(interfaceName, name, value)
        +removeParameter(interfaceName, name)
        +setOption(name, value)
        +compile()
        +needsCompile()
        +validate()
        +analyzeExpressions()
        +dryRunExpressions(NumTrials)
        +sweepExpressions()
        +dependencyGraph(analysis)
        +estimateDuration()
        +save(filename, IncrementVersion)
        +toStruct()
        +fromStruct(struct_in)
        +toJSON(filename)
        +linkInterfacesForValueRestore(extraInterfaces)
        +load(filename)$
        +fromJSON(filename)$
        +versionOnDisk(filename)$
        +versionNumber(versionString)$
        +listVersions(filename)$
        +hasVersion(filename, version)$
        +loadVersion(filename, version)$
        +restoreVersion(filename, version, Mode)$
        +diffStructs(A, B)$
        +compareVersions(fileA, versionA, fileB, versionB)$
        +updatePhase(phaseFile, protocolFile, version)$
        +writeProtocolFile(filename, protocolStruct, Origin)$
    }

    class Interface {
        <<abstract>>
        +Module
    }

    class Software {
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
    Protocol --> Software : SoftwareModule, the design-time store
    Interface <|-- Software
    Interface "1" o-- "1..*" Module
    Module "1" o-- "0..*" Parameter

    note for Protocol "handle and matlab.mixin.SetGet. compile() is the cross-product of parameter Values and their paired groups; COMPILED is its output, not a source of truth. writeProtocolFile is Hidden, not private."
```

`Protocol` is in the `epsych` package; `Interface`, `Software`, `Module` and `Parameter` are in `hw`. The diagram drops the prefixes.

## Properties

| Property | Attributes | Role |
|---|---|---|
| `Interfaces` | `(1,:) hw.Interface`, `SetAccess = protected` | The `hw.Interface` instances this protocol owns. A new protocol contains an `hw.Software` as its design-time parameter store |
| `Options` | struct | `trialFunc` (the trial selector class, `''`), `compileAtRuntime` (`false`), `IncludeWAVBuffers` (`true`), `ConnectionType` (`'GB'`) |
| `Info` | char | The user's description |
| `COMPILED` | struct | `compile()`'s output: `parameters`, `trials`, `writeparams`, `OPTIONS`, `ntrials`, `compiledAt` |
| `meta` | struct | `formatVersion`, `epsychVersion`, `createdDate`, `lastModified`, and `protocolVersion` (`vN.YYMMDD`, incremented on each save) |
| `SoftwareModule` | `(1,1) hw.Software`, `SetAccess = private` | The default `hw.Software` store |

The constructor takes only name-value options — `epsych.Protocol(Name=..., Info=...)`. `Name` is accepted but not stored; the file name is what identifies a protocol.

## Methods

### Building

| Method | Role |
|---|---|
| `addInterface(interface)` / `removeInterface(identifier)` / `replaceInterface(identifier, interface)` | Manage the owned backends. `identifier` is an index or a type |
| `findInterface(name)` | An interface by `Name`, falling back to `Type` (`'Software'`, `'TDT_RPcox'`, ...); `[]` when none matches |
| `addParameter(interfaceName='Software', name, value, ...)` | Add an `hw.Parameter` to the named interface through `hw.Interface.add_parameter`. Takes the `hw.Parameter` options (`Unit`, `Type`, `Access`, `Min`, `Max`, `isRandom`, ...); `UpdateEveryTrial` and `SetOnce` have no default here and are forwarded only when given, so the parameter constructor's own defaulting still applies. Returns `[]` and logs when the interface is not found |
| `removeParameter(interfaceName, name)` | Remove one |
| `setOption(name, value)` | Update one `Options` field |
| `linkInterfacesForValueRestore(extraInterfaces)` | Temporarily present this protocol as the `Runtime` of every interface that has none, so restoring a `Value` can resolve a cross-interface `Expression` at design time, before any `epsych.Runtime` exists. Keep the returned handle alive for the whole restore pass; clearing it detaches the link, even on error |

### Compiling and checking

| Method | Role |
|---|---|
| `compile()` | Generate `COMPILED` — the cross-product of parameter `Values` and their paired groups |
| `needsCompile()` | Whether the compiled table is stale relative to the parameters |
| `validate()` | Check for errors **without modifying state**; returns a report |
| `analyzeExpressions()` | Static analysis of every `Expression` — references, self-references, assignments. A dot followed by a letter makes a token someone else's (`Name.Prop`); a dot *operator* (`Name.*2`) does not, matching `hw.Parameter.resolveExpressionContext` |
| `dryRunExpressions(NumTrials=20)` / `sweepExpressions(...)` | Simulate runtime evaluation per trial / exhaustively over the input cross-products, so an error surfaces in the designer rather than mid-session |
| `dependencyGraph(analysis)` | The parameter dependency graph implied by `Expression`s |
| `estimateDuration()` | Estimated total trial duration in seconds |

### Serializing

| Method | Role |
|---|---|
| `save(filename, IncrementVersion=true)` | Write the `.eprot` (or `.json`, through `toJSON`). An `.eprot` goes through `writeProtocolFile`, so it **archives the version it replaces**; JSON keeps no history |
| `load(filename)` | **Static factory.** Deserialize an `.eprot` or `.json` |
| `toStruct()` / `fromStruct(struct_in)` / `toJSON(filename)` / `fromJSON(filename)` | The serialization primitives; `fromJSON` is static |
| `writeProtocolFile(filename, protocolStruct, Origin=...)` | **Static, Hidden.** The one writer every `.eprot` write routes through: archives the superseded version, writes atomically, clears the phase cache. Hidden rather than private because `epsych.Runtime.writeParametersProtocol` uses it for phase saves, which is what stops a phase save from dropping the archive. `Origin` (`'save'`, `'phase'`, `'restore'`, `'update'`) is recorded on the archived entry |

## Version history

Every `save` archives the version it replaces **inside** the `.eprot`, as four MAT variables: `protocol` (unchanged), `history`, `historyIndex`, `historyFormat`.

| Method | Role |
|---|---|
| `listVersions(filename)` | Every version the file holds — current entry first, then the archive newest-first — with `Version`, `SavedAt`, `Origin` (`save`/`phase`/`restore`/`update`) and `IsCurrent` |
| `hasVersion(filename, version)` | Whether the file's content or archive holds it |
| `loadVersion(filename, version)` | Load one version (current or archived) as a `Protocol`, plus its struct |
| `restoreVersion(filename, version, Mode='newversion')` | Rewrite the file back to an archived version. `'newversion'` mints a new version past everything the file has held (like `git revert`), so a subject on the superseded version reads as behind; `'exact'` restores the old version string verbatim, which is what a roster revert needs, at the cost of rewinding the counter. The replaced content is archived first either way |
| `compareVersions(fileA, versionA, fileB, versionB, IncludeTimestamps=false)` | What changed between two versions — a file **and** a version per side, so a subject's history can compare across the two files a protocol revised under a new name leaves behind |
| `diffStructs(A, B, IncludeTimestamps=false)` | Differences between two `toStruct` payloads |
| `versionOnDisk(filename)` / `versionNumber(versionString)` | Peek at a file's `protocolVersion` without loading it / the comparable integer `N` of `vN.YYMMDD`. Shared with `RunExpt.UpdateSubjectList` |

`compareVersions` reads the stored `toStruct` payloads and **never rebuilds the object graph** — cheap enough for a dialog's selection change, and able to compare a version naming a backend class this installation cannot construct. It never throws, because every caller is a dialog that has to say why instead. `restoreVersion` reports expected failures the same way, as `ok = false` with a message.

## Bringing a phase up to a protocol version

A phase file is a complete protocol snapshot frozen at the version it was saved from, and loading one applies every field of every parameter it names — so a phase saved under an older protocol quietly reverts whatever the protocol changed since: a unit, a visibility, an `UpdateEveryTrial`, an expression. `updatePhase` rewrites the phase so it is the *target* protocol version carrying the phase's own settings:

```matlab
r = epsych.Protocol.updatePhase(phaseFile, protocolFile);                  % dry run: what would change
r = epsych.Protocol.updatePhase(phaseFile, protocolFile, DryRun = false);  % write it
r = epsych.Protocol.updatePhase(phaseFile, protocolFile, v2, DryRun = false); % an archived version
```

- Parameters both name keep the phase's `hw.Parameter.PHASE_OWNED_FIELDS` (`Value`, `Values`, `Min`, `Max`, `isRandom`); every other field is the protocol's.
- Where the protocol changed what a value *means* (`PHASE_VALUE_DEFINING_FIELDS`: `Type`, `Unit`, `isArray`), the protocol's values are taken and the parameter is reported in `Dropped` with the reason.
- Parameters only the protocol has are added; ones only the phase has are removed. Interfaces, modules, options and the trial selector are the protocol's; the phase's `Info` is kept.
- Matching is by owning interface `Type` and `Name`, preferring the same module, with `epsych.Runtime.INTERCHANGEABLE_PARENT_TYPES` as the fallback exactly as a phase load uses it.

The report carries `ok`, `message`, `Written`, `HasChanges`, `PhaseVersion`, `TargetVersion`, `Kept`, `Added`, `Removed`, `Dropped` and `Restructured`. `AllowForeign=false` refuses to write when fewer than half of the phase's parameters exist in the protocol — the phase most likely belongs to another one. `epsych.Runtime.updatePhase` and `gui.components.PhaseSelector`'s **Update Selected** / **Update All** are the callers.

## Defaults that are decisions

- **A new protocol comes with an `hw.Software` instance.** Parameters need somewhere to live at design time, before any real backend is attached.
- **`compile()` is a cross-product, and `COMPILED` is output rather than truth.** The parameters are the source; a compiled table can always be regenerated, which is why a mid-session recompile is a supported operation.
- **`validate()` does not modify state.** It is called from the designer and from the self-test, neither of which may leave the protocol changed by having been checked.
- **Version minting reconciles with the disk** — `max(memory, disk) + 1` — so two stale objects cannot coin one version number for different content.
- **Version reads selectively load one MAT variable**, as does the phase fast parse, so the embedded archive costs readers nothing. MAT v7 compresses per variable, so asking for `protocol` never decompresses the archive.
- **`lastModified` is excluded from comparisons** (every save rewrites it, so it would appear in every diff saying nothing), and `protocolVersion` always is — it is the identity of the sides, not a difference between them. Matching is by name, so a rename reads as one add and one remove, because nothing in the file records otherwise.
- **`updatePhase` reads its target from the file, never from a live `Protocol`.** A session's protocol object carries the operator's edits, the subject's parameter defaults and — if an old phase was loaded into it — the very structure the update exists to correct. It is a dry run by default and never throws.
- **An updated phase archives its old content as `<old version>+pre-update.<yyMMddTHHmmss>`**, not under the version alone: a phase already stamped with the target version can still carry stale structure, and one file must not hold one version string twice. `restoreVersion` undoes the update.
- **A literal constant belongs in `Values`, never in an `Expression`.** A non-empty `Expression` is re-evaluated by `set.Value` on every dispatch and overrides the assigned value; the ProtocolDesigner converts literal-constant entries to fixed `Values` on edit and on load.

## Usage

```matlab
P = epsych.Protocol(Info='autoCommit trial sync');
P.addParameter('Software', 'StepOnHit', 0.03, Type='Float');
P.addParameter('Software', 'TrialType', [0 1], Type='Integer');
P.compile();
P.save('MyProtocol.eprot');
```

Reading and comparing versions:

```matlab
v    = epsych.Protocol.listVersions('MyProtocol.eprot');
d    = epsych.Protocol.compareVersions('MyProtocol.eprot', v(end).Version, 'MyProtocol.eprot', v(1).Version);
Pold = epsych.Protocol.loadVersion('MyProtocol.eprot', v(end).Version);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.ProtocolDesigner Class Reference|epsych.ProtocolDesigner-Class-Reference]] — the GUI over it
- [[epsych.Runtime Class Reference|epsych.Runtime-Class-Reference]] — borrows its interfaces, and loads and updates phases
- [[epsych.SubjectRoster Class Reference|epsych.SubjectRoster-Class-Reference]] — records the version each subject is on, and reverts through `restoreVersion`
- [[hw.Interface Class Reference|hw.Interface-Class-Reference]] · [[hw.Parameter Class Reference|hw.Parameter-Class-Reference]]
- [[Designing-Protocols]] · [[Protocol-Internals]] · [[Parameter-Files-and-Phases]]
- Repo doc: [epsych_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Protocol.md)
