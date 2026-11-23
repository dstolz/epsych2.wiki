# Protocol Internals

This page describes `epsych.Protocol` — the data model behind every `.eprot` file — for programmers who build protocols in code, extend the compiler or validator, or add hardware backends that must survive serialization. For the GUI workflow, see [[Designing-Protocols]].

Sources: [`obj/+epsych/@Protocol/`](https://github.com/dstolz/epsych2/tree/master/obj/+epsych/@Protocol), [epsych_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Protocol.md), [ProtocolDesigner.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/ProtocolDesigner.md).

## Table of contents

- [What a Protocol owns](#what-a-protocol-owns)
- [Parameters and trial levels](#parameters-and-trial-levels)
- [Compilation](#compilation)
  - [The COMPILED structure and its stability contract](#the-compiled-structure-and-its-stability-contract)
- [Validation](#validation)
- [Serialization](#serialization)
  - [The version archive inside the file](#the-version-archive-inside-the-file)
  - [The createInterfaceFromStruct_ registry](#the-createinterfacefromstruct_-registry)
- [Phases are protocols](#phases-are-protocols)
- [How the pieces connect](#how-the-pieces-connect)

## What a Protocol owns

| Property | Contents |
|---|---|
| `Interfaces` | Ordered `hw.Interface` array. A new protocol **always starts with one `hw.Software` interface** (also held as `SoftwareModule`) that serves as the design-time parameter store; hardware backends are added alongside it. |
| `Options` | Struct: `trialFunc` (name of an `epsych.TrialSelector` subclass; empty means `epsych.DefaultTrialSelector`), `compileAtRuntime`, `IncludeWAVBuffers`, `ConnectionType` (default `'GB'`). Mutate via `setOption(name, value)`. |
| `Info` | Free-text description. |
| `COMPILED` | Output of `compile()` — see below. |
| `meta` | `formatVersion`, `epsychVersion`, `createdDate`, `lastModified`, and `protocolVersion` (`vN.YYMMDD`). |

Interface lifecycle methods — `addInterface`, `removeInterface`, `replaceInterface`, `findInterface` — are the foundation `epsych.ProtocolDesigner` builds on. Parameters are added per interface with `addParameter(interfaceName, name, value, ...)` / `removeParameter`.

```matlab
P = epsych.Protocol(Name='MyProtocol', Info='Example protocol');
P.addParameter('Software', 'ToneFreq', [1000 2000 4000], Type='Float', Unit='Hz', Access='Any');
P.setOption('trialFunc', 'cl_AppetitiveStimDetect');
P.compile();
P.save('MyProtocol.eprot');
```

## Parameters and trial levels

Design-time trial levels live on each parameter's `hw.Parameter.Values` (a set of levels), distinct from its live `Value`. `compile()` turns those levels into the trial table. Parameters also carry `Access` (`'Write'`/`'Read'`/`'Any'`), `Visible`, `UpdateEveryTrial`, and optional `Expression` strings that reference other parameters — the designer's expression tooling (`analyzeExpressions`, `dryRunExpressions`, `sweepExpressions`, `dependencyGraph`) statically checks these. See [[Hardware-Abstraction-Layer]] for parameter semantics.

> 🔑 **`Values` are the design-time levels; `Value` is the live one.** `compile()` reads the first and `dispatchNextTrial` writes the second. That separation is why a constant belongs in `Values` and never in an `Expression`, which is re-evaluated on every dispatch.

**Pairing:** a parameter's pair-group name is read from `UserData.Pair` (or `UserData.Buddy`) by `getParameterPairName_`. Parameters sharing a pair name advance **together** through their value lists instead of being cross-multiplied; all members of a group must have the same number of levels or compile fails with `epsych:Protocol:PairMismatch`.

## Compilation

`compile()` first runs `validate()`; any severity-2 issue blocks compilation (it logs the errors and returns without touching `COMPILED`). `compile_internal` then:

1. Walks every interface → module → parameter, collecting parameters that are `Visible` and not `Access == 'Read'`. These become the trial-table columns, in encounter order.
2. Seeds one column per parameter with its `Values`, and records each column's fully qualified name — bare `Name` on the Software interface, `Module.Param` elsewhere (`getCompiledParameterName_`). A `String` or `StimType` parameter carrying an `Expression` is the exception: its `Values` is a lookup table the expression indexes into rather than a set of levels, so it seeds a single placeholder and does not multiply the cross-product. The selected item is substituted when `dispatchNextTrial` writes the parameter.
3. Calls `expand_cross_product`: unpaired columns are independent axes of an `ndgrid` cross-product; paired columns collapse into a single axis indexed together. The result is an M-by-N cell matrix, one row per unique condition.
4. Asserts invariants — column count matches parameter count, no duplicate parameter names — and stamps the result.

### The COMPILED structure and its stability contract

```matlab
COMPILED.parameters   % hw.Parameter handle array, one per column (NOT serialized)
COMPILED.trials       % M-by-N cell matrix: rows = conditions, cols = parameter values
COMPILED.writeparams  % cell array of column-ordered valid parameter names
COMPILED.OPTIONS      % snapshot of Options at compile time
COMPILED.ntrials      % M
COMPILED.compiledAt   % datetime (NaT when empty/invalid)
```

Many consumers depend on this shape staying stable: `ep_TimerFcn_Start` copies `parameters`/`trials`/`writeparams` into `RUNTIME.TRIALS` and builds `writeParamIdx` from `writeparams` order; `Runtime.updateTrialsFromParameters`, `gui.components.Parameter_Update`, and paradigm training code all map names to columns through it; the operator recompile path in `ep_TimerFcn_RunTime` swaps `parameters`/`trials` mid-session. Treat changes to `COMPILED`'s fields or column ordering as breaking changes with repository-wide impact ([[Trial-Lifecycle]], [[Runtime-and-Events]]).

> ⚠️ **`COMPILED`'s field set and column order are a repository-wide contract.** `ep_TimerFcn_Start`, `Runtime.updateTrialsFromParameters`, `gui.components.Parameter_Update`, the mid-session recompile path, and paradigm training code all map names to columns through it. Changing its shape or ordering is a breaking change, not a refactor.

`needsCompile()` reports whether a compile is required; `estimateDuration()` estimates total trial time; `Options.compileAtRuntime` defers compilation to run start.

## Validation

`validate()` (implemented in `validate_internal`) returns a report struct array with `field`, `message`, and `severity` (0 = info, 1 = warning, 2 = error). Checks include: at least one interface, at least one visible writable parameter, `Options.trialFunc` resolvable on the path (unresolvable name = error; anonymous/unresolved function handle = warning), per-parameter issues, pair-group consistency, and expression problems mapped in via `expressionIssues_`. Severity 2 blocks `compile()`.

## Serialization

- **`save(filename)`** — `.eprot` is a MAT file whose `protocol` variable is the struct produced by `toStruct()`; a `.json` extension delegates to `toJSON`. Saving updates `meta.lastModified` and, unless `IncrementVersion=false`, bumps `meta.protocolVersion` to `v(N+1).YYMMDD`. `epsych.RunExpt` compares this version against the file on disk to flag subjects running an out-of-date protocol. Version minting **reconciles with the disk** — `max(in-memory N, on-disk N) + 1` — so a stale object saved over a file that has moved on cannot coin a version the file already holds.
- **`toStruct()`** — emits meta fields, `Options`, `Info`, `COMPILED` **with the `parameters` handle array removed** (handles cannot be serialized), and `InterfaceData`: one struct per interface with `Type`, `ClassName`, backend-specific connection fields (`Server`, `ConnectionType`, `Host`, `Port`, `BaudRate`, `AutoDetect`, ...), and nested module/parameter structs.
- **`epsych.Protocol.load(filename)`** (static) — accepts a MAT protocol file whatever its extension, or `.json`. It handles three MAT layouts: a `protocol` struct, a `protocol_struct`, and a file storing a live `epsych.Protocol` handle object directly. It selectively loads only the `protocol` variable, so the version archive below costs readers nothing.

### The version archive inside the file

A save that changes `protocolVersion` archives the version it replaces **inside the same `.eprot`**, which now holds four MAT variables:

| Variable | Content |
|---|---|
| `protocol` | the current version, in the unchanged `toStruct` layout — `formatVersion` stays 1.0, so the phase fast-parse and every legacy reader are unaffected |
| `history` | full superseded protocol structs, newest first (`Version`, `SavedAt`, `Origin`, `Protocol`) |
| `historyIndex` | `Version`/`SavedAt`/`Origin` only, so listing versions never decompresses the payloads |
| `historyFormat` | container format version (`1`) |

`epsych.Protocol.writeProtocolFile` is the **one writer**, atomic, and shared with phase saves so they cannot drop the archive. The statics over it are `listVersions`, `hasVersion`, `loadVersion`, and `restoreVersion(file, v, Mode='newversion'|'exact')` — `'newversion'` brings archived content back as a freshly minted version, git-revert style; `'exact'` rewinds the file verbatim, which is what [[a roster revert|Subject-Roster-Internals]] needs. Either way the replaced content is archived first, so a restore is itself undoable, and the phase cache entry for the path is dropped.

Retention is **keep-all** — a heavily saved file grows without bound, and a warning is logged past ~200 MB. Protocols embedding WAV or calibration buffers are the case to watch. JSON files keep no history.

**What changed** between two versions is `compareVersions(fileA, vA, fileB, vB)` over `diffStructs`, which reads the stored payloads and never rebuilds the object graph — cheap enough for a dialog's selection change, and able to compare a version naming a backend class this installation cannot construct. It takes a file *and* a version per side, which is the shape a subject's history takes when a protocol was revised under a new name. `lastModified` is excluded (every save rewrites it, so it would appear in every comparison saying nothing) and `protocolVersion` always is (it is the identity of the sides, not a difference). Matching is by name, so a rename reads as one add and one remove — nothing in the file records otherwise. It **never throws**: every caller is a dialog that has to say why instead. `gui.compareProtocolVersions` is the one window over it, modal because both callers open it from a modal dialog of their own.
- **`fromStruct(struct_in)`** — restores options/info/meta, resets `COMPILED.parameters` to empty, then rebuilds interfaces (below). Parameter `Values` are restored in a **second pass** after every interface exists, because value assignment evaluates `Expression`s that may reference parameters on other interfaces; expression-bearing parameters are re-evaluated to a fixpoint (bounded passes, so cycles terminate). During this pass each interface's `Runtime` back-reference temporarily points at the Protocol itself (which also exposes `.Interfaces`) and is detached afterward, even on error.
- Missing `COMPILED.parameters` after load are rebuilt by `resolveCompiledParameters_`, which resolves `COMPILED.writeparams` names against the restored interfaces' writable parameters.

> 🔑 **`Values` are restored in a second pass, after every interface exists.** Assignment evaluates `Expression`s that may reference parameters on *other* interfaces, so a single-pass restore would evaluate against parameters that do not exist yet. Expression-bearing parameters are then re-evaluated to a fixpoint over bounded passes, so a cycle terminates instead of hanging.

### The createInterfaceFromStruct_ registry

[`createInterfaceFromStruct_`](https://github.com/dstolz/epsych2/blob/master/obj/+epsych/@Protocol/createInterfaceFromStruct_.m) reconstructs each interface from its serialized struct via an explicit `switch` on `ifaceStruct.Type`:

```matlab
switch ifaceType
    case 'Software',    interface = hw.Software();
    case 'TDT_Synapse', interface = hw.TDT_Synapse(server, Connect=false);
    case 'TDT_RPcox',   interface = hw.TDT_RPcox({}, {}, {}, Interface=connectionType, Connect=false);
    case 'Intan_RHX',   ...
    case 'Teensy',      ...
    case 'Bpod',        ...
    otherwise,          interface = hw.Software();   % <-- silent fallback
end
```

> ⚠️ **Omitting a backend's `case` here fails silently.** A saved protocol containing your interface reloads as an `hw.Software` stub — no error, just a protocol whose hardware never connects. This is one of four hardcoded registries with no reflection; work the full checklist in [[Writing-a-Hardware-Backend]].

This is one of the **hardcoded backend registries**: there is no reflection. If you add a hardware backend and omit its `case` here, saved protocols containing it will *silently reload as `hw.Software` stubs* — no error, just a protocol whose hardware never connects. Machine-specific fields (serial ports for Teensy/Bpod) are restored as-authored and corrected at connect time. The full registry checklist is in [[Writing-a-Hardware-Backend]] and the [hw.Interface tutorial](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md).

## Phases are protocols

A phase file is a whole protocol snapshot (`Runtime.writeParametersProtocol`), stamped with the version it was saved from, and it opens anywhere a protocol does. Three things follow that a programmer touching either side needs to know.

**Loading one applies every field it names, and schedules a recompile.** `Runtime.readParameters` matches each saved parameter to a live interface by `ParentType` and `Name` and restores metadata, design-time `Values` and `Value`; then the session recompiles at the next trial boundary, rebuilding *every* trial-table column from `Values`. Reading goes through one chokepoint, `Runtime.phaseParameterData`, which reads the saved `toStruct` entries straight out of the MAT file (falling back to a full `Protocol.load` when the shape is not recognized) and is memoized by `Runtime.phaseCache` on path + mtime + size. A `ParentType` the session holds no interface of is tried against `epsych.Runtime.INTERCHANGEABLE_PARENT_TYPES` — the `TDT_RPcox`/`TDT_Synapse` pair, which drive the same RPvdsEx circuit — so a phase library saved under RPcox loads into a Synapse legacy-mode session; the crossing is logged once per load.

**A load can leave parameters out, or replace their values.** `Exclude=params` skips them entirely — but because the recompile would rebuild their columns from design-time `Values` that no runtime edit updated, each excluded single-level parameter first has `Values = {what it runs now}`, by the same rule a phase save applies (`@Runtime/private/effectiveDesignValue.m` and `committedTrialValues.m`, shared so the two cannot drift). `Override=O` writes a value into the loader's *own copy* of the parsed entry (`Value` and `Values = {v}`) before `fromStruct`, so neither the file nor the cache changes; `epsych.Runtime.phaseValueOverridable` is the one rule for what can take one, shared with `gui.components.PhaseSelector`'s editable cells. `Runtime.holdCommittedValues` closes the remaining gap: an operator commit made between a load and the next boundary would otherwise be rebuilt away by that recompile, so while `RECOMPILE_REQUESTED` is set each committed single-level parameter's `Values` is brought up to it.

**A phase can be brought up to a protocol version.** Loading a phase saved under `v3` into a session running `v7` puts back whatever `v4`–`v7` changed about the parameters both name. `epsych.Protocol.updatePhase(phaseFile, protocolFile, version)` rewrites it:

| From the phase | From the protocol |
|---|---|
| `hw.Parameter.PHASE_OWNED_FIELDS`: `Value`, `Values`, `Min`, `Max`, `isRandom` | every other parameter field — `Type`, `Unit`, `Expression`, `Visible`, `UpdateEveryTrial`, ... |
| `Info` (the phase's description) | interfaces, modules, `Options`, `COMPILED`, `protocolVersion` |

A parameter only the protocol has is added; one only the phase has is removed; where the protocol changed what a value *means* (`PHASE_VALUE_DEFINING_FIELDS`: `Type`, `Unit`, `isArray`) the phase's values are dropped and reported. It reads stored structs only, **never throws**, and is a dry run by default; a phase whose parameters mostly do not exist in the protocol (`LooksForeign`) or that is stamped newer than the target is refused. `DryRun=false` overwrites in place with the old content archived as `<ver>+pre-update.<stamp>` — not under its own version, because a same-version stale phase must not put one version string in the file twice — so `restoreVersion` undoes it. The session's door is `epsych.Runtime.updatePhase(phaseFile)`, which targets `Runtime.ProtocolFile` at the loaded version, read from the **file**, never from the live object that carries the session's edits. Standing proofs `tmp/smoke_test_phase_update.m`, `tmp/smoke_test_phase_fastparse.m`, `tmp/smoke_test_phase_parent_type_fallback.m`.

## How the pieces connect

- `epsych.ProtocolDesigner` directly mutates a bound `Protocol` instance and drives interface creation through each backend's static `getCreationSpec()` ([[Designing-Protocols]]).
- `epsych.Runtime` borrows `Interfaces` and consumes `COMPILED` at run start, and holds the session `Protocol` handle that the safe-boundary recompile operates on. Two things reach that path mid-session: an operator recompile, and a phase load — `readParameters` reads an `.eprot` and requests a recompile, so a phase can change the trial structure and not merely the values ([[Runtime-and-Events]], [[Trial-Lifecycle]], [[Parameter-Files-and-Phases]]).
- `Options.trialFunc` is the hook for pluggable trial selection ([[Trial-Selectors]]).
- Per-subject parameter defaults (`epsych.ParameterDefaults`) are applied to the session's protocol at **every** Run and Preview, before `validate` and `compile`, and what a Run replaced is restored before the next Run applies anything — so a default removed between runs returns the protocol's value ([[Subject-Roster-Internals]]).
