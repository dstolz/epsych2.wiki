# Subject Roster Internals

`epsych.SubjectRoster` is the file-backed store behind [[Subjects-and-Projects]]. This page is for someone writing MATLAB against it — automating the morning setup, adding a field, or working out why a shared file behaves the way it does. The operator's guide to the window is the other page.

## Table of contents

- [Three arrays and a join table](#three-arrays-and-a-join-table)
  - [No `BoxID` on a roster record](#no-boxid-on-a-roster-record)
- [The file](#the-file)
- [One file, several rigs](#one-file-several-rigs)
- [Committing to a session](#committing-to-a-session)
  - [Session settings a membership applies](#session-settings-a-membership-applies)
- [Protocol versions](#protocol-versions)
- [Adding a field](#adding-a-field)
- [The rename rule](#the-rename-rule)
- [Preferences](#preferences)
- [Testing](#testing)
- [See also](#see-also)

## Three arrays and a join table

Membership is many-to-many — one animal can be in several studies — **and** it carries data of its own, which is what forces a join table rather than a list of IDs on either side.

| Array | Holds |
|---|---|
| `Subjects` | `SubjectID`, `Name`, `Sex`, `Species`, `Weight`, `Notes`, `NameHistory`, `Retired`, `ImportedFrom`, `Created`, `Modified` |
| `Projects` | `ProjectID`, `Name`, `Notes`, `Investigator`, `IACUCProtocol`, `DefaultProtocol`, `DefaultDataPath`, `SavingFcn`, `TimerStartFcn`, `TimerRunTimeFcn`, `TimerStopFcn`, `TimerErrorFcn`, `TimerPeriod`, `VideoRootDir`, `IntanRootDir`, `IntanSettingsFile`, `BehaviorGUI`, `Links`, `Archived`, `Created`, `Modified` |
| `Memberships` | `SubjectID`, `ProjectID`, `Active`, `LastProtocol`, `LastProtocolVersion`, `ProtocolPinned`, `LastBoxID`, `ProtocolHistory`, `Added`, `Modified`, plus the `SESSION_FIELDS` |

`Active` is the **per-project** archive flag, which is what makes retiring reversible in one click and `deleteSubject` a last resort: `setActive(s, p, false)` retires a subject from that project only, leaving it active elsewhere with its protocol memory intact.

Records are keyed by a minted `SubjectID` — `S_20260814T143012_7f3a9c`, a timestamp plus six hex characters, so it sorts chronologically and stays readable in a debug dump — never by `Name`, since two projects may legitimately reuse a short animal code.

### No `BoxID` on a roster record

A box belongs to a *session*, not to an animal, so nothing in the roster stores one. `toSubject` materializes an `epsych.Subject` at assignment time instead:

```matlab
S = R.toSubject(subjectId, BoxID=4);   % an epsych.DefaultSubject
```

That seam is why `epsych.Subject` needs no subclassing, and why a roster record can never violate its `isValid()` contract (`BoxID >= 1`). `fromSubject` is the reverse, and drops the box.

## The file

`-mat`, extension **`.esub`**, holding `formatVersion`, `subjects`, `projects`, `memberships`, `meta`.

MAT rather than JSON for one decisive reason: `jsonencode(NaN)` emits `null` and `jsondecode` returns `[]`, which would silently destroy `Weight = NaN` — the documented "not measured" value. `datetime` also round-trips natively, and `.eprot`/`.epj` are `-mat` already. `exportTable` writes a CSV for reading outside MATLAB; it is a one-way snapshot and is never imported back, because a round trip through a spreadsheet mangles both `NaN` and datetimes.

> ⚠️ **MAT, not JSON, and the reason is `Weight = NaN`.** `jsonencode(NaN)` emits `null` and `jsondecode` returns `[]`, which would silently destroy the documented "not measured" value. Any future serialization change has to keep that property — and `exportTable`'s CSV stays one-way for the same reason.

`formatVersion` is a gate rather than a label: a file written by a newer build opens **read-only**, so this build cannot save it back having dropped fields it does not understand.

There is **no default location and no fallback** — `configuredFile` returns `''` until an operator answers, and a roster built with no path is *unbound*: empty, `IsBound` false, `IsWritable` false, and `mutate_` **throws** `epsych:SubjectRoster:NoFile`. It throws rather than returning false because the CRUD methods mint an ID and report success without consulting a return value. See [[Subjects and Projects|Subjects-and-Projects]] for what the window does about it.

`setConfiguredFile` validates at the moment of choosing rather than at the first save: the path is made absolute, one naming a folder is refused, a missing extension gains `.esub`, and the parent folder is created. A **stale** path — one whose folder has since gone — is a state of its own, because `saveAtomic_` creates a missing folder and would otherwise resurrect a dead share and save into it. `gui.SubjectManager` marks it `(folder not found)`, refuses to write, and prompts for a new path at the first mutation.

## One file, several rigs

Every mutation goes through `mutate_`, which is the whole concurrency story:

```
reload if the file changed underneath  →  apply the change  →  write temp + movefile
```

> 🔑 **Every mutation goes through `mutate_` — reload-if-stale, apply, atomic write.** That single path is the whole concurrency story, and it is what lets several rigs share one file on a network drive. Code that writes the arrays without going through it breaks the guarantee.

The write is atomic, so a rig reading while another writes never sees a half-written roster, and rig A adding an animal while rig B adds a different one cannot lose either. The one genuinely lossy case is two rigs editing the **same record** between reloads: last writer wins, and the loss is logged.

| Situation | Behaviour |
|---|---|
| No file chosen | Empty, `IsBound` false, not writable, `LoadError` **empty** — nothing failed, the question was never answered |
| File does not exist | Empty, writable; created on the first mutation, so merely opening the window leaves nothing on disk |
| File unparseable | Empty, **not** writable, `LoadError` set — a corrupt file is never overwritten with what little was recovered |
| Path names a folder | Rejected on read and on write, since `movefile` onto a directory *succeeds* by moving the file inside it |
| Written by a newer build | Read-only |

There is no file watcher: the roster re-reads on construction, on `reload`, and inside every mutation.

## Committing to a session

`assignToSession(runExpt, subjectIds, ...)` is the batch commit. It resolves a box and a protocol for each subject, validates **everything** up front, writes into `CONFIG` through `epsych.RunExpt.appendSubjectToConfig_` (which owns the slot-1-reuse rule shared with `AddSubject`), and finally applies the committed memberships' session settings.

`ReplaceExisting` — which `gui.SubjectManager`'s button passes and a script does not — makes the batch the session's **whole** subject list. The clear happens after every refusal check and after every protocol has loaded, so an aborted batch leaves the session intact; and the outgoing subjects' boxes and names do not count as taken, or re-ticking an animal already in the session would skip as a duplicate and commit nothing.

```matlab
R = epsych.SubjectRoster;                        % the configured roster
p = R.addProject('Tone Detection', ...
                 DefaultProtocol='D:\protocols\tone.eprot', ...
                 BehaviorGUI='cl_ToneDetect_BehaviorGUI');
s = R.addSubject(struct('Name','M001','Sex','Male','Species','Gerbil'));
R.assign(s, p);

ids = {R.subjectsInProject(p).SubjectID};
report = R.assignToSession(runExpt, ids, ProjectID=p);
```

It is all-or-nothing exactly where partial success would be worse than none:

| Outcome | Trigger |
|---|---|
| **Abort**, nothing committed | a named protocol is missing or fails to load; more than 16 boxes needed; a session is running; no session open; the planned memberships disagree on a session-level field |
| **Skip** that row, commit the rest | subject not in the roster; already in the session (unless `ReplaceExisting`); its explicit box is taken; no protocol resolvable at all |

The distinction is intent: having *no* protocol means the subject is not ready, while a protocol that was named and cannot be used means the caller's intent cannot be honoured. The report carries `ok`, `aborted`, `added` (Name/BoxID/Protocol), `skipped` (Name/reason), and a one-line `message` — which is what the window displays.

The mismatch refusal is resolved **before any side effect**: `assignToSession` resolves every planned subject's membership first, and a disagreement aborts with a machine-readable `report.mismatch` naming the field, the values, and who carries which. One session has one `FUNCS.SavingFcn` and one `FUNCS.BehaviorGUI`, so there is no reading of two answers that is not a guess. The manager's **Settings** column shows `template` or `edited` per row, which is what makes the refusal predictable rather than a surprise at the click.

> ⚠️ Committing more than one subject logs a level-1 note. `ExptDispatch` takes hardware interfaces from `CONFIG(1).PROTOCOL` only, so subjects 2+ can dispatch into orphan objects. The roster does not cause this, but it makes multi-subject sessions a two-click operation.

### Session settings a membership applies

The settings ride the **membership**, not the project: `assign` stamps the project's Session Defaults onto the membership verbatim when a subject joins, and later template edits reach existing members only through `reapplyTemplate` (one subject diverges with `updateMembership`). `copyProject`'s member copies are stamped from the **new** project's template rather than the source memberships, so a study's next phase starts on agreed settings. Applied by `assignToSession` **after** the subjects are committed:

| Membership field | Applied to |
|---|---|
| `DefaultDataPath` | `RunExpt.DefaultDataPath` |
| `SavingFcn` | `RunExpt.FUNCS.SavingFcn` |
| `TimerStartFcn` … `TimerErrorFcn` | `RunExpt.FUNCS.TIMERfcn.*` — the trial loop itself; `''` runs the `ep_TimerFcn_*` built-ins |
| `TimerPeriod` | `RunExpt.FUNCS.TimerPeriod` (`NaN` inherits; read by `CreateTimer` at run start) |
| `VideoRootDir` / `IntanRootDir` / `IntanSettingsFile` | `RunExpt.PATHS` |
| `BehaviorGUI` | `RunExpt.FUNCS.BehaviorGUI` — `''` inherits, `BEHAVIORGUI_NONE` runs none, a name is `feval`'d at run start |

> 🔑 **Empty means inherit, and nothing is written back to the preferences.** Both invariants hold across every one of these settings: a membership that names nothing leaves the session's value alone, and a session follows its study while the rig keeps its own defaults. `RunExpt.PATHS` exists to serve the second rule.

Two invariants hold across all of them. **Empty means inherit**, so a membership that names nothing leaves the session's own value alone. And **nothing is written back to the preferences**: a session follows its study, the rig keeps its own defaults. `RunExpt.PATHS` exists for that second rule — a session-level struct seeded from the video and Intan preferences, so a project can override a recording root for one session without the reader having to `getpref` at the point of use.

The four timer callbacks are the one group with no dialog behind them. They name the trial loop itself, which belongs to a paradigm's code rather than to an operator, so `gui.SubjectManager`'s Session Defaults grid leaves them out and a project or membership written there carries `''` for all four — the built-in `ep_TimerFcn_*` loop. `addProject`, `updateProject`, `updateMembership`, and `copyProject` all still take them, which is how a lab attaches a custom loop to a study:

```matlab
R.updateProject(p, struct('TimerRunTimeFcn','cl_TimerFcn_RunTime'));
ids = {R.subjectsInProject(p).SubjectID};
R.reapplyTemplate(ids, p);       % memberships stamped before the edit
```

The manager's info card reports such a project as `custom timer functions` on its `Template` row, which is the only surface that shows a hand-set loop. Every other Session Defaults field is filled in from a per-field MRU before the operator sees it and refused if blanked on OK, so an empty one of *those* means a roster written by a script or before the field existed.

## Protocol versions

`Protocol.save` overwrites an `.eprot` in place, so the roster is the only thing in EPsych that can notice a protocol edited between sessions — it recorded the version each membership last ran, in `LastProtocolVersion`.

| Method | Does |
|---|---|
| `protocolStatus(ids, project)` | `current` / `outdated` / `pinned` / `differs` / `unknown` / `missing` / `none` |
| `rememberProtocol(id, project, file)` | Records the file and the version now in it |
| `updateProtocol(ids, project)` | Re-records the version on disk for several at once |
| `protocolHistory(id, project)` | The history with `OnDiskVersion`, `Source`, and `Recoverable` resolved |
| `revertProtocol(...)` | Restores an entry from `ProtocolHistory` |

`outdated` means the file has moved on; `differs` means it is not the project's default; `pinned` means a revert is holding this membership on an earlier version deliberately, and is kept out of `IsOutdated`, the banner, and Update All because there is nothing for the operator to put right. Version reads go through `epsych.Protocol.versionOnDisk`/`versionNumber`, shared with `RunExpt.UpdateSubjectList`; both selectively load the one MAT variable, so a file's version archive costs readers nothing. An unparseable version is `NaN`, which compares false against everything — an unknown version is never reported as outdated.

### What a revert can give back

Since [protocol files archive the version each save replaces](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Protocol.md#4-version-history), a revert is no longer pointer-only. `Source` in the report names where the recorded version was found:

| `Source` | Situation | Result |
|---|---|---|
| `disk` | The entry names an `.eprot` that still holds its version | Exact; re-pointing is enough |
| `archive` | The file was saved over, but the version is in its embedded archive | Exact either way — see below |
| `none` | The file predates archiving, or is missing | Pointer and version only; `Recoverable` is false |

`RestoreContent` defaults to **false** for the `archive` case, because rewriting a shared `.eprot` gives the restored content to every subject on it — `OthersOnFile` lists who that is, so a caller can warn first. Left false, the membership is instead **pinned** (`ProtocolPinned`), and `assignToSession` loads `LastProtocolVersion` out of the archive at commit time rather than the file's content.

That pin is load-bearing, not cosmetic. Before it, declining the rewrite recorded a version nothing downstream honoured: the session loaded the file and `rememberProtocol` wrote the file's version straight back over the revert, so **adding the subject to a session silently undid it**. Three rules keep it coherent:

- A pin is set only where the file disagrees and the content is still reachable.
- `rememberProtocol` clears it whenever the file or version it records differs from what is on record. Honouring a hold hands back the pinned version, so only a move forward ends it.
- A hold whose version has left the archive **aborts the batch**, rather than quietly running the file.

`RunExpt.UpdateSubjectList` infers the pin with no new CONFIG field: `Protocol.load` always yields current content, so loaded ≠ disk but present in the archive can only be a honoured hold. Those rows show `vN (held)`, unflagged.

**Retired members are outside all of this.** They are skipped by every update, the banner, the tooltip, and Check Protocol Versions, and their Version cell is greyed rather than flagged — a finished animal's recorded protocol is the record of what it ran.

## Adding a field

Four sites, plus one rule that is easy to get wrong:

1. `blankProject_` — the template and its default.
2. `addProject` — the `arguments` block.
3. `updateProject`'s field list — which coerces with `char(string(...))`, so a non-char field needs its own branch (`TimerPeriod` is the worked example).
4. `copyProject`'s carry list — a field missing here is silently dropped from every copied project, and only from copies, which is the hardest of the four to notice.

> ⚠️ **A new field's default must be a correct reading of every older file.** `normalize_` fills missing fields from the template on read, so "no investigator", "no links", and "not archived" all have to mean what a roster written before those fields meant. A default that changes behaviour silently rewrites the past on first read. Keep fields additive and leave `FORMAT_VERSION` at 1 — bumping it opens every new file read-only on every rig not yet updated.

**Every default must mean what a file written without the field meant.** `normalize_` fills new fields in from the template when a file lacking them is read, so no investigator, no links, and not archived all have to be correct readings of such a roster — exactly as `BehaviorGUI = ''` means "inherit". A default that changed behaviour would silently rewrite the past on first read.

Keep new fields **additive** and `FORMAT_VERSION` at 1. A rig running a build without the field writes the file back and drops it — losing a version memory the next commit re-records, rather than losing data. Bumping the format instead opens every new file read-only on every rig not yet updated, which for a shared network roster is much the worse failure.

> ⚠️ **Validate on the way in, never on read.** A roster is a shared file: validating at `reload` would let one operator's typo make it unreadable for the whole lab. Addresses are checked by `isSafeUrl` when entered and again at the click in `openLink` — and only `http`, `https`, `mailto`, and `file` are allowed, because a `matlab:` address would make an `.esub` executable on every rig that clicked it.

`normalize_` shapes the outer record only, so `reload` gives a project's nested `Links` array its own pass — deliberately **without** validation, because one operator's typo must never make the shared file unreadable for the whole lab. Addresses are checked on the way in (`isSafeUrl`: `http`, `https`, `mailto`, `file`, plus local and UNC paths) and again at the click, in `openLink`. A roster is a shared file, so a `matlab:` address in one would make an `.esub` executable on every rig that clicked it.

## The rename rule

`Name` is a filesystem path component — `ExptDispatch` saves into `<DataPath>/<Name>/` and the crash journal embeds it in filenames — and nothing downstream consults `NameHistory`. So `updateSubject` looks for `<root>/<oldName>` under the session data root and every `DefaultDataPath` of a project the subject belongs to, and raises `epsych:SubjectRoster:RenameBlocked` naming the folder it found. Nothing on disk is ever moved: reconciling experiment data is out of this class's remit, and the alternative silently orphans it.

## Preferences

Group **`ep_RunExpt_Subjects`**:

| Key | Meaning |
|---|---|
| `RosterFile` | Full path, always absolute. **Unset means no roster**, not a default one |
| `LastProject` | Struct **keyed by roster path** → project ID, so re-pointing the file cannot restore a project belonging to a different roster |
| `ShowRetired`, `ShowArchived` | The manager's two visibility toggles |
| `Recent<Field>` | Per-field MRU seeding the project dialog's Session Defaults, capped at 12, written only on OK |

## Testing

```
matlab -batch "cd('tmp'); smoke_test_subject_roster"
matlab -batch "cd('tmp'); smoke_test_subject_manager"
```

The roster test covers the file round trip (including that a `NaN` weight stays `NaN`), many-to-many membership, per-project retire, the protocol fallback chain, the rename block, two rosters writing one file concurrently, an unwritable target leaving the good file byte-identical, the `BoxID` seam, the batch commit passing self-test group D, both all-or-nothing refusals, a repeated import linking rather than duplicating, and all three `BehaviorGUI` states reaching `FUNCS.BehaviorGUI`.

## See also

- [[Subjects and Projects|Subjects-and-Projects]] — the operator's guide to the window
- [[Runtime-and-Events]] — what a committed session does next
- [[Protocol-Internals]] — the `.eprot` files whose versions this tracks
- [epsych_SubjectRoster.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_SubjectRoster.md) — the full API reference
- [gui_SubjectManager.md](https://github.com/dstolz/epsych2/blob/master/documentation/gui/gui_SubjectManager.md) — the window reference
