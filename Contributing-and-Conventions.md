# Contributing and Conventions

Coding standards, testing practice, and git workflow for EPsych v2 contributors. Authoritative source is [CLAUDE.md](https://github.com/dstolz/epsych2/blob/master/CLAUDE.md); this page distills them for humans. For where things live, start at [[Developer-Orientation]].

## Table of contents

- [MATLAB syntax targets](#matlab-syntax-targets)
- [Naming](#naming)
- [Messaging: vprintf, not fprintf](#messaging-vprintf-not-fprintf)
- [Error handling](#error-handling)
- [Commenting](#commenting)
- [File organization](#file-organization)
- [Testing and validation](#testing-and-validation)
- [Git practices](#git-practices)
- [Extension recipes](#extension-recipes)
- [Ground rules recap](#ground-rules-recap)

## MATLAB syntax targets

- Write for **MATLAB R2024b**; the toolbox baseline is **R2014b+**. Assume the lab toolboxes are available (Audio, Curve Fitting, DSP System, Global/Optimization, Image Acquisition/Processing, Parallel Computing, Signal Processing, Statistics and Machine Learning) and **call the toolbox function** — `normcdf`, `norminv`, `binornd`, `prctile`, `chi2cdf`, `fitdist` — rather than rebuilding it from `erfc`/`erfcinv` or open-coding a percentile. A MathWorks implementation is tested and maintained by someone else; a custom one is a correctness liability the lab owns forever. This is a standing preference, and it **reversed** the older "no Statistics Toolbox" position on 2026-09-11 (`psychophysics.Metrics.z` is now `norminv`); do not add source-scanning guards against toolbox names. The reverse still holds where a dependency is genuinely optional: nothing in the hot trial-loop path should acquire a licence it does not need, and the independently released `obj/stimgen` and `obj/granary` must not gain toolbox dependencies through EPsych.
- Use `arguments` blocks for functions with more than 2 input parameters, or whenever input validation is needed. Simple 1–2 parameter functions without validation use traditional parsing.
- Do **not** use compiler directives (e.g. `%#ok<AGROW>`).

## Naming

| Convention | Applies to |
|---|---|
| `PascalCase` | Component names, interfaces, type aliases |
| `camelCase` | Variables, functions, methods |
| Trailing underscore (`resetCount_`, `runtime_`) | Private class members |
| `ALL_CAPS` | Constants |

## Messaging: vprintf, not fprintf

All formatted messages — informational, warning, and error — go through [`helpers/vprintf.m`](https://github.com/dstolz/epsych2/blob/master/helpers/vprintf.m). It is a thin façade over `granary.printf`, from the [granary](https://github.com/dstolz/granary) package: it parses the calling convention and hands one record to `granary.Logger`, which timestamps it, attributes it to the calling function, and dispatches it to the console and to a daily log file. That log defaults to `.error_logs/error_log_ddMMMyyyy.txt` under the repository root, but the directory is configurable (**Customize → Customize... → Error Log Path**, or `granary.setLogDir`), so never rebuild the path by hand — `granary.Logger.instance().LogFile` names the current file.

Keep calling `vprintf`, not `granary.printf`, in EPsych code. The façade is what `granary.config`'s `FacadeFiles` names, so a record is attributed to the code that logged rather than to the wrapper; a new wrapper in that chain must be added to the list in `epsych_startup` or it silently claims every message routed through it.

```matlab
vprintf(verbose_level, msg, ...)        % normal
vprintf(verbose_level, 1, msg, ...)     % second arg 1 = print to error stream
vprintf(0, 1, ME)                       % log an MException (id, message, stack)
```

Levels: `-1` log only (no console), `0` critical/user-facing, `1` general info, `2` debug, `3` verbose (detailed process tracing), `4` trace (per-trial detail).

Three rules worth internalizing:

- **Never end a message with `\n`.** Each record is its own line, and a trailing newline is stripped. `vprintf` is not for partial-line output.
- **Format policy depends on arity.** With values, the message is a printf format string; with *no* values it is literal text. So pass runtime-built strings — `ME.message`, file paths, tool output — as the whole message, and `%` and backslashes survive intact.
- **Don't pre-guard on cost, but don't log per trial either.** The gate is the first thing `vprintf` does, which makes a message no destination wants about 4 µs. Guard with [`visenabled(level)`](https://github.com/dstolz/epsych2/blob/master/helpers/visenabled.m) only when building the *arguments* is genuinely expensive. But the console and the log have separate levels — `GVerbosity` and `GLogVerbosity`, the latter defaulting to `Inf` — so by default **every** message is written, and each written record is a `dbstack` and a file write. No `vprintf` per trial in a display or an analysis; backends leave per-write success records out while `InDispatch` is set ([[Runtime Performance|Runtime-Performance]]).

> ⚠️ **`fprintf` bypasses the session log.** Every message — informational, warning, and error — goes through `vprintf`, or it will not be in `.error_logs/` when someone needs to diagnose a rig. Never end a message with `\n`, and pass runtime-built strings (`ME.message`, paths, tool output) as the whole message so `%` and backslashes survive.

Full reference: [helpers_vprintf.md](https://github.com/dstolz/epsych2/blob/master/documentation/helpers/helpers_vprintf.md), and [granary_Logging.md](https://github.com/dstolz/epsych2/blob/master/documentation/granary/granary_Logging.md) for the seam and the settings `epsych_startup` applies. The package itself — sinks, rotation, caller attribution — is its own repository, [dstolz/granary](https://github.com/dstolz/granary).

## Error handling

- Use `try/catch` sparingly and only for **expected** errors with a real handling strategy; never as a blanket suppressor.
- Log caught exceptions with the standard idiom:

```matlab
try
    % code that may throw
catch ME
    vprintf(0,1,ME);
end
```

- Do **not** guard property/field access with `isprop`/`isfield` — assume they exist unless there is a specific, documented reason to check. (Framework code that must tolerate absence provides its own affordances, e.g. `gui.BehaviorGUI.addControl` skipping unresolvable parameter names.)

> ⚠️ **No `isprop`/`isfield` guards, and no blanket `try/catch`.** Assume properties and fields exist unless there is a specific, documented reason to check; use `try/catch` only for *expected* errors you actually handle, and log them with `vprintf(0,1,ME)`. Framework code that must tolerate absence provides its own affordance instead.

## Commenting

- Explain *why*, not *what*; skip comments that restate the code. Note assumptions and limitations.
- Functions/methods: call syntax first (unlabeled), then a brief description, parameters, and return values, immediately below the function line. Methods defined in separate files get a one-line comment next to their signature in the classdef.
- Classes: purpose, properties, methods, relationships for complex classes, and minimal usage examples. Properties get concise inline comments.

## File organization

```text
obj/+packagename/@ClassName/
  ClassName.m     % classdef, constructor, main methods
  methodName.m    % optional separate method files
```

One class per `@ClassName` directory. Procedural functions are loose `.m` files in the appropriate subdirectory (`helpers/`, `runtime/timerfcns/`, `design/`, ...). File formats: `.eprot` protocol files and `.esub` subject rosters, both MAT files. See [[Developer-Orientation]] for the directory map.

## Testing and validation

> 🔑 **The smoke tests in `tmp/` are the regression net — extend one whenever you change a subsystem.** There is no formal automated suite, so a change without a matching headless test has nothing standing behind it. Run them as `matlab -batch "run('tmp/smoke_test_<name>.m')"`.

There is **no formal automated test suite**. Validation is layered:

- **Smoke tests in `tmp/`** — headless scripts run as `matlab -batch "run('tmp/smoke_test_behaviorgui.m')"`. The directory holds well over a hundred of them (`smoke_test_parameter_monitor.m`, `smoke_test_teensy.m`, `smoke_test_dispatch_order.m`, ...) plus mock hardware and runtimes (`Bpod_Mock.m`, `Intan_RHX_Mock.m`, `SynapseAPI_Mock.m`, `FakeScatterRuntime.m`, `FakeSubjectRegistry.m`). When you add or change a subsystem, add or extend a smoke test alongside it — this is the project's regression net.
- **The MATLAB MCP server** — a persistent MATLAB session the repository registers for linting (`check_matlab_code`) and running code, so the engine starts once rather than paying `matlab -batch`'s startup on every run. One session is shared by every call, so run dependent checks one at a time; never `clear`, `close all` or `delete(timerfindall)` when it is attached to a live session; and restart it after any COM/ActiveX work, because MATLAB caches one COM wrapper class per session. `matlab -batch` remains the fallback, and is still required for `exportapp` screenshots and for tests that drive a modal dialog.
- **Benchmarks for the trial loop** — `tmp/bench_trial_boundary.m` drives the real loop from inside a timer callback against a stand-in that *counts* device calls, so its answer does not depend on the machine; `tmp/bench_rig_preview.m` previews a real roster subject on the rig's own hardware with a simulated animal. Measure from inside a timer callback: code there is never interrupted by another timer, while top-level code is interrupted between statements ([[Runtime Performance|Runtime-Performance]]).
- **`epsych.Protocol.validate()`** — structural checks on a protocol before it reaches the runtime ([[Protocol-Internals]]).
- **"View Trials"** in the RunExpt GUI — previews compiled trials before running ([[Running-a-Session]]).
- **`epsych.SelfTest`** — headless pre-flight diagnostics for a configured session (9 check groups), also available from RunExpt's Help menu.

## Git practices

- Commit messages reference the area changed (see [CommitHistoryOverview.md](https://github.com/dstolz/epsych2/blob/master/documentation/overviews/CommitHistoryOverview.md) for the house style in action).
- Use **feature branches** for significant changes; no force pushes to `main`/`master` without discussion.
- **stimgen submodule**: `obj/stimgen` is a separate repository ([dstolz/stimgen](https://github.com/dstolz/stimgen)) pinned to an exact commit. Changes under `obj/stimgen/` are committed **in the stimgen repo**; bumping the submodule pointer in epsych2 is a separate, deliberate commit. Never add `epsych.*` or `hw.*` references inside stimgen — route hardware access through the `obj/+stimbridge/` seam ([[Stimgen-Integration]]). `epsych.SelfTest` check A3 verifies the pinned commit still satisfies the stimbridge contract.
- **granary submodule**: `obj/granary` is the logging package's own repository ([dstolz/granary](https://github.com/dstolz/granary)), attached the same way and under the same rule — commit changes there, and bump the pointer here as a separate commit. The three EPsych-specific settings (`LogRoot`, `FacadeFiles`, and `PrefGroup = 'eplog'`) are applied in `epsych_startup`, never in the package.
- Clone with `--recurse-submodules`, or run `git submodule update --init --recursive` on an existing checkout ([[Installation-and-Setup]]).
- **behavior_analysis is downstream, never upstream.** The offline-analysis add-on ([dstolz/behavior_analysis](https://github.com/dstolz/behavior_analysis)) calls about 35 EPsych APIs; nothing in this repository may reference it. Changing one of those APIs is fine — it means a follow-up commit there, and its startup refuses an EPsych older than the APIs it uses.

## Extension recipes

Short pointers; each target page has the full walkthrough.

**A hardware backend** — subclass `hw.Interface` in `obj/+hw/@YourBackend/`; implement `setup_interface`, `close_interface`, `connect`, `get_parameter`, `set_parameter`, `trigger`, dependent `IsConnected`, and static `getCreationSpec()`. Note: four hardcoded registries outside the class folder must also be edited — omitting `Protocol.createInterfaceFromStruct_` fails *silently*, reloading saved protocols as `hw.Software` stubs. See [[Writing-a-Hardware-Backend]] and [documentation/hw/hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md).

**A stimulus type** — subclass `stimgen.StimType` *in the stimgen repo* (`obj/stimgen/+stimgen/`); implement `update_signal()` plus the `IsMultiObj`/`CalibrationType`/`Normalization` properties; the base handles gating, normalization, and calibration. Test via `stimgen.StimPlayer`. See [[Stimgen-Integration]].

**An online analysis tool** — subclass `psychophysics.Psych` in `obj/+psychophysics/`; declare a concrete `Results`, implement `recomputeResults_`; online mode subscribes to `RUNTIME.EVENTS.NewData` automatically. `psychophysics.Detection` is the compact model to copy. Optionally add a GUI in `obj/+gui/`, drawing through `epsych.EventHub.deferFor` so it can stay out of the trial boundary. See [[Psychophysics-Framework]].

**A trial selector** — subclass `epsych.TrialSelector`; implement `initialize`, `selectNext`, `onRecompile`; set `Options.trialFunc` to the class name. See [[Trial-Selectors]].

**A paradigm (experiment-specific behavior)** — use `paradigms/` as the pattern: a custom selector, a custom save function (see [[Data-and-Save-Functions]]), and a GUI subclassing `gui.BehaviorGUI` (copy `examples/customgui/ExampleBehaviorGUI.m`; only `build(fig)` and the event hooks are yours to write). See [[Building-a-Behavior-GUI]] and [[GUI-Framework-Internals]].

## Ground rules recap

> 🔑 **Three rules survive every other detail on this page:** messages go through `vprintf`, components talk through `epsych.EventHub` events rather than polling, and an edit under `obj/stimgen/` is a commit in the *stimgen* repository with the pointer bump kept separate.

- Trust the code over stale docs; never invent an API.
- Prefer editing existing files to creating new ones; documentation additions belong in `documentation/` and are cross-linked, not duplicated (stimgen documents itself in its own repo).
- Keep the runtime event contract intact: components communicate through `epsych.EventHub` events (`NewData`, `NewTrial`, `ModeChange`), not polling ([[Runtime-and-Events]]).
