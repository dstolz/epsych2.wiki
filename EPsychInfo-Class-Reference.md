# `EPsychInfo` Class Reference

Repository and release metadata for the running EPsych installation — version strings, license, git checksums, and host diagnostics: [helpers/@EPsychInfo/EPsychInfo.m](https://github.com/dstolz/epsych2/blob/master/helpers/%40EPsychInfo/EPsychInfo.m).

This page is the class card. For where the metadata ends up, read [[Data-and-Save-Functions]]; for the long-form description, the repo doc linked at the bottom.

## Table of contents

- [Class diagram](#class-diagram)
- [Why a data file carries this](#why-a-data-file-carries-this)
- [Constant properties](#constant-properties)
- [Resolved properties](#resolved-properties)
- [Methods](#methods)
- [How the git metadata is resolved](#how-the-git-metadata-is-resolved)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

`SessionSnapshot`, `Protocol`, `RunExpt`, and `SelfTest` are in the `epsych` package; the diagram drops the prefix. `$` marks a static member, `-` a private one.

```mermaid
classDiagram
    direction LR

    class EPsychInfo {
        +Version
        +DataVersion
        +Author
        +AuthorEmail
        +License
        +LicenseURL
        +Copyright
        +RepositoryURL
        +IssuesURL
        +NewIssueURL
        +CommitHistoryURL
        +WikiURL
        +DocumentationURL
        +iconPath
        +chksum
        +stimgenChksum
        +commitTimestamp
        +latestTag
        +worktree
        +meta
        +diagnostics
        +getLatestTag()
        +icon_img(type)
        +root()$
        +last_modified_str(datens)$
        -gitDir_(checkoutPath)$
        -headLogFile_(checkoutPath)$
        -commitFromGitLog_(logfile)$
    }

    class SessionSnapshot {
        +capture(runtime, i)$
    }
    class Protocol {
        +meta
    }
    class RunExpt
    class SelfTest

    SessionSnapshot ..> EPsychInfo : EPsychMeta = meta
    Protocol ..> EPsychInfo : meta.epsychVersion from latestTag
    RunExpt ..> EPsychInfo : banner, title bar, Version Info, issue reports
    SelfTest ..> EPsychInfo : checks root and the pinned stimgen commit

    note for EPsychInfo "A handle class, but stateless — every resolved value is a get accessor that reads the checkout at the moment it is asked. Constructing one costs nothing; reading latestTag is what costs, so it is cached."
```

## Why a data file carries this

`epsych.SessionSnapshot.capture` writes `EPsychInfo().meta` into every saved session as `Info.EPsychMeta`, so a data file records **which build produced it** — version, data-format version, commit checksum, the pinned stimgen commit, the tag, and the worktree name. That is the answer to a question that otherwise cannot be answered a year later: whether a session predates a change to the toolbox.

It is nested under `EPsychMeta` rather than flattened into `Info`, so the snapshot can grow without colliding with a field name `EPsychInfo` adds later. Files written before that class exist as a flat `EPsychInfo.meta` struct, which [[epsych.SessionSnapshot|epsych.SessionSnapshot-Class-Reference]]`.fromInfo` still reads.

## Constant properties

| Property | Value / role |
|---|---|
| `Version` | `'2'` |
| `DataVersion` | `'1.2'` — the saved-data format version, moved independently of `Version` |
| `Author`, `AuthorEmail` | `'Daniel Stolzberg'`, `'daniel.stolzberg@gmail.com'` |
| `License`, `LicenseURL` | GNU GPL v3.0 and its text |
| `Copyright` | `'(C) 2016-2026  Daniel Stolzberg, PhD'` |
| `RepositoryURL` | `https://github.com/dstolz/epsych2` |
| `IssuesURL`, `NewIssueURL` | Issue list, and the issue-form entry point `epsych.RunExpt.ReportIssue` prefills |
| `CommitHistoryURL` | The commit-history overview document |
| `WikiURL`, `DocumentationURL` | This wiki |

## Resolved properties

All `SetAccess = private`, and all computed on read rather than cached in the object.

| Property | Resolves to |
|---|---|
| `iconPath` | `<root>/icons` |
| `chksum` | The commit at the head of the checkout's `logs/HEAD` reflog. `NaN` when there is no git directory (a zip download) |
| `stimgenChksum` | The same, for the `obj/stimgen` submodule — the pinned commit of the separately released [stimgen](https://github.com/dstolz/stimgen) repository |
| `commitTimestamp` | The reflog file's modification date. Warns `EPsychInfo:get:commitTimestamp` and returns `datetime(0)` when the file is missing |
| `latestTag` | `git describe --tags --abbrev=0`. `''` when git is unavailable or no tag is reachable. **Cached** — see below |
| `worktree` | The worktree name git records under `.git/worktrees`, or `''` for a repository's main working tree |
| `meta` | The struct written into saved sessions and protocol metadata |
| `diagnostics` | Host and environment snapshot: `matlabVersion`, `matlabRelease`, `javaVersion`, `platform`, `hostname`, `numLogicalCores`, `physicalMemoryGB`, `availableMemoryGB`, `screenSize`, `toolboxes`, `timestamp` |

`meta` carries `Author`, `AuthorEmail`, `Copyright`, `License`, `Version`, `DataVersion`, `Checksum`, `StimgenChecksum`, `commitTimestamp`, `LatestTag`, `Worktree`, `RepositoryURL`, `WikiURL`, and `CurrentTimestamp`.

`diagnostics` is deliberately **not** part of `meta`: it describes the machine at the moment it is asked, and belongs in an issue report rather than in every trial's info record.

## Methods

| Method | Kind | Role |
|---|---|---|
| `getLatestTag()` | instance | Shells out to `git describe`, and caches the result for the MATLAB session, keyed by checkout root |
| `icon_img(type)` | instance | Load an icon from `iconPath` by filename stem, returning RGB with zero-valued pixels mapped to `NaN` so they render transparent over a figure |
| `root()` | static | The installation root, resolved as `fileparts(which('epsych_startup'))` — so the answer follows the MATLAB path rather than a stored setting |
| `last_modified_str(datens)` | static | `'File last modifed on Sun, May 05, 2019 at 12:19 PM'` from a filename, date string, or datenum |

Three private statics do the git work: `gitDir_`, `headLogFile_`, and `commitFromGitLog_`.

## How the git metadata is resolved

No commit hash comes from a subprocess. `chksum` and `stimgenChksum` are parsed out of the checkout's `logs/HEAD` reflog directly, which is why they are cheap enough to read on every `meta` access.

Finding that file is the part that is not obvious. A plain checkout keeps its git directory in a `.git` **folder**; a linked worktree — and a submodule — keeps a one-line `.git` **file** holding `gitdir: <path>`, and the folder with `HEAD` and the reflog is elsewhere entirely. `gitDir_` reads that pointer (resolving it relative to the working tree when git wrote it relative), which is what makes both the worktree case and the submodule case work; reading `.git/logs/HEAD` directly finds nothing at all in either.

`gitDir_` also returns the **worktree name**: git's own identifier for a linked worktree is the last folder of `.git/worktrees/<name>`, so the check is that the resolved gitdir's parent folder is named `worktrees`. A submodule resolves under `modules` instead and therefore reports no worktree name — correctly, since it is not one.

## Defaults that are decisions

- **`meta.Worktree` is recorded in every saved session.** Two checkouts of the same commit can differ in uncommitted work, so the commit hash alone does not identify what ran. `epsych.RunExpt` shows the same name in its title bar and Version Info dialog whenever a session is running from a worktree.
- **`meta.StimgenChecksum` is separate from `Checksum`.** stimgen lives in its own repository and releases on its own cadence, so the parent checksum no longer identifies the code that generated a session's stimuli. `epsych.SelfTest` check A3 verifies the pinned commit still satisfies the stimbridge contract.
- **`latestTag` is cached for the MATLAB session, and the empty result is cached too.** A repository tag changes only when someone runs `git tag` in another process, which no consumer of this value can distinguish — while the subprocess it replaces costs 50–300 ms on Windows and ran on **every** `epsych.Protocol` construction, which then discarded the result. Caching the empty answer is what keeps a machine without git from paying a failing process spawn per call. `clear functions` re-queries.
- **A missing git directory is a warning and a sentinel, not an error.** `chksum` returns `NaN` and `commitTimestamp` returns `datetime(0)`, so a zip download still runs, still saves data, and still records — accurately — that it does not know which commit it is.
- **`root` is derived from the path, not stored.** `fileparts(which('epsych_startup'))` means the installation root is whichever copy of EPsych MATLAB actually resolved, which is the only answer that stays true on a machine with two checkouts.
- **`icon_img` maps zero pixels to `NaN`** rather than compositing a background: MATLAB renders `NaN` in image data as transparent, so one icon file works on any figure color.

## Usage

```matlab
E = EPsychInfo;
disp(E.meta)
disp(E.latestTag)
fprintf('%s @ %s\n', E.chksum, E.commitTimestamp)
```

Recording the build in a saving function — one line, because the snapshot carries it:

```matlab
Info = epsych.SessionSnapshot.forSubject(RUNTIME, i);   % Info.EPsychMeta
```

Environment for a bug report:

```matlab
d = EPsychInfo().diagnostics;
fprintf('%s on %s, %d cores\n', d.matlabRelease, d.hostname, d.numLogicalCores)
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[epsych.SessionSnapshot Class Reference|epsych.SessionSnapshot-Class-Reference]] — writes `meta` into every saved session
- [[epsych.Protocol Class Reference|epsych.Protocol-Class-Reference]] — stamps `meta.epsychVersion` from `latestTag`
- [[epsych.RunExpt Class Reference|epsych.RunExpt-Class-Reference]] · [[epsych.SelfTest Class Reference|epsych.SelfTest-Class-Reference]]
- [[Data-and-Save-Functions]] · [[Utilities]] · [[Troubleshooting]]
- [stimgen](https://github.com/dstolz/stimgen) — the submodule whose commit `stimgenChksum` records
- Repo doc: [EPsychInfo.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/EPsychInfo.md)
