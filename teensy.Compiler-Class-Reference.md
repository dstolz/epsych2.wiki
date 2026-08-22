# <img src="images/icons/hardware.svg" width="26" height="26" alt=""> `teensy.Compiler` Class Reference

🚧 Turns a [[teensy.Program|teensy.Program-Class-Reference]] into the wire records the EPsychTeensy firmware executes, checking it against the board's fixed array sizes on the way: [obj/+teensy/@Compiler/Compiler.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Compiler/Compiler.m). **Under development.**

This page is the class card. For the record format itself, read the [wire protocol reference](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md); for the model being compiled, [[Teensy-Program-Model]].

## Table of contents

- [Class diagram](#class-diagram)
- [What compilation produces](#what-compilation-produces)
- [The firmware limits](#the-firmware-limits)
- [Methods](#methods)
- [Static helpers](#static-helpers)
- [Defaults that are decisions](#defaults-that-are-decisions)
- [Usage](#usage)
- [See also](#see-also)

## Class diagram

Everything below is in the `teensy` package except `Teensy`, which is `hw.Teensy`; the diagram drops the prefixes. `$` marks a static member.

```mermaid
classDiagram
    direction LR

    class Compiler {
        +LIMITS
        +FORMAT_VERSION
        +compile(program)
        +stats(program)
        +emitWireProgram(program)
        +upload(result, iface)
        +hasError(report)$
        +countBySeverity(report, severity)$
        +wireValue(value, program)$
        -checkCapacity_(program)
        -checkNames_(program)
        -checkConditions_(program)
    }

    class Program {
        +validate()
    }

    class Condition {
        +toPostfix(program)
    }

    class Action {
        +toArgs(program)
    }

    class Teensy {
        +sendProgramBlock(lines)
    }

    Compiler ..> Program : compiles
    Compiler ..> Condition : postfix tokens
    Compiler ..> Action : wire arguments
    Compiler ..> Teensy : upload sends the record stream

    note for Compiler "LIMITS mirrors the compile-time array sizes in firmware/EPsychTeensy/Config.h. Changing one means changing both, and MAX_LINE_CHARS must equal hw.Teensy.MAX_LINE_LENGTH."
```

## What compilation produces

`compile` returns one struct:

| Field | Contents |
|---|---|
| `Ok` | Logical; true only when nothing in the report is error-severity |
| `Lines` | Cellstr of wire records, framed `PROG BEGIN` … `PROG END` |
| `Text` | The same, joined by newlines, for display |
| `Report` | Issue struct array — see [teensy.issue](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/issue.m) |
| `Stats` | Struct array of `Resource` / `Used` / `Limit` |

The report is assembled from four sources in order: `program.validate()`, then the compiler's own `checkCapacity_`, `checkNames_`, and `checkConditions_`. Emission only runs when nothing so far is an error, and any issue emission itself raises can still turn `Ok` false and discard the lines.

**Compilation always returns a report, including when it refuses to emit.** The designer shows it either way, because "what is wrong with it" is more useful than "it failed".

The output format is one ASCII line per record, names declared once and referenced by 1-based index thereafter, and transition conditions as postfix token lists a fixed-depth stack evaluator can run inside the sampling interrupt. `hw.Teensy.sendProgramBlock` sends it; `hw.Teensy.readProgramBlock` reads it back as text.

## The firmware limits

`teensy.Compiler.LIMITS` is a constant struct mirroring the compile-time array sizes in [firmware/EPsychTeensy/Config.h](https://github.com/dstolz/epsych2/blob/master/firmware/EPsychTeensy/Config.h):

| Limit | Value | Checked against |
|---|---|---|
| `MAX_STATES` | 64 | `numel(program.States)` |
| `MAX_CHANNELS` | 32 | `numel(program.Channels)` |
| `MAX_VARIABLES` | 48 | `numel(program.Variables)` |
| `MAX_TIMERS` | 8 | `numel(program.GlobalTimers)` |
| `MAX_COUNTERS` | 8 | `numel(program.Counters)` |
| `MAX_ACTIONS_PER_STATE` | 8 | Entry + exit actions, worst state |
| `MAX_TRANSITIONS_PER_STATE` | 8 | Worst state |
| `MAX_COND_TOKENS` | 24 | Longest postfix token list |
| `MAX_STACK_DEPTH` | 8 | Deepest evaluator stack any condition needs |
| `MAX_NAME_CHARS` | 23 | Every state, channel, variable, timer, and counter name |
| `MAX_LINE_CHARS` | 240 | Must equal `hw.Teensy.MAX_LINE_LENGTH` and the firmware's `LINE_BUFFER_LEN` |

`FORMAT_VERSION = 1` is the wire format this compiler emits, written into the `V` header record.

`stats(program)` reports `Used` against `Limit` for each resource whether or not it fits — the designer's capacity table tints amber past 80% and red at the limit, which is only possible because the numbers exist for a passing program too.

## Methods

| Method | Role |
|---|---|
| `compile(program)` | Validate, check capacity, names, and conditions, then emit. Returns the result struct above |
| `stats(program)` | Resource use against the limits, independent of whether the program compiles |
| `emitWireProgram(program)` | The record stream alone, for an already-checked program. Implemented in [emitWireProgram.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bteensy/%40Compiler/emitWireProgram.m) |
| `upload(result, iface)` | Send a compiled result to a connected [[hw.Teensy\|hw.Teensy-Class-Reference]]. Returns `[ok, msg]`; refuses a result that did not compile and an interface that is not an `hw.Teensy`, rather than throwing |

The three private checks each produce issues with a `Remedy`:

- **`checkCapacity_`** — one error per resource over its limit, remedied by simplifying or by raising the limit *in the firmware and here*.
- **`checkNames_`** — names travel on the wire, so each must be at most `MAX_NAME_CHARS` and a valid MATLAB identifier.
- **`checkConditions_`** — per transition: evaluator depth over `MAX_STACK_DEPTH`, token count over `MAX_COND_TOKENS`, and any token whose `ArgRefs` holds `-1`, meaning the condition refers to a variable that does not exist.

## Static helpers

```matlab
tf = teensy.Compiler.hasError(report);
n  = teensy.Compiler.countBySeverity(report, "warning");
s  = teensy.Compiler.wireValue("@HoldTime", program);   % "#3"
```

- **`hasError(report)`** exists because `[report.Severity]` on an empty issue array is a `double []`, and comparing that to a string throws. **Every caller that tests a report should come through here** — the designer's `suggestNextStep`, the compile path, and the smoke tests all do.
- **`countBySeverity(report, severity)`** returns 0 on an empty report rather than erroring on the same expression.
- **`wireValue(value, program)`** renders a literal-or-reference as a wire field. A literal becomes its number; an `"@Name"` reference becomes `#<index>` so the firmware looks the value up in its constant table and the host can change it per trial with an ordinary `SET`. `Inf` and `NaN` both collapse onto `"0"` — the firmware's "no timer" sentinel — rather than overflowing; integers format as `%d`, everything else as `%.6g`.

## Defaults that are decisions

- **A report is always returned, even when nothing is emitted.** The Compile tab is the place a user finds out what is wrong; failing without a report would make it useless exactly when it is needed.
- **`LIMITS` is duplicated from `Config.h` deliberately.** There is no shared header between MATLAB and the firmware, so the host has to carry its own copy — which is why "changing one means changing both" is written on the constant itself, and why a red capacity row's remedy names both files.
- **`MAX_LINE_CHARS` must equal `hw.Teensy.MAX_LINE_LENGTH`.** The backend chunks `SETM` below that length; a compiler emitting longer records would produce lines the transport silently truncates.
- **A variable reference the program cannot resolve is an *error*, not a zero.** `toPostfix` marks it `ArgRefs = -1` and `checkConditions_` refuses to emit — an unresolved index of 0 uploaded to the board would be discovered at run time, in an animal's session.
- **`upload` returns `[false, msg]` rather than throwing** for a result that did not compile or an interface that is not a Teensy. Its caller is a GUI button that has to say why.
- **Capacity is measured on the *worst* state, not the total.** Actions, transitions, tokens, and stack depth are per-state firmware arrays, so a program with sixty simple states and one complicated one fails on the complicated one.

## Usage

```matlab
c = teensy.Compiler();
r = c.compile(program);

if r.Ok
    disp(r.Text)
else
    for i = 1:numel(r.Report)
        fprintf('%s  %s  %s\n', r.Report(i).Severity, r.Report(i).Where, r.Report(i).Message);
    end
end
```

Capacity, and sending it to a board:

```matlab
s = c.stats(program);
disp(struct2table(s))

[ok, msg] = c.upload(r, iface);     % iface is a connected hw.Teensy
vprintf(1, 'upload: %s', msg);
```

## See also

- [[Class-Reference]] — every other class in the toolbox, indexed by topic
- [[teensy.Program Class Reference|teensy.Program-Class-Reference]] — the document being compiled
- [[teensy.Condition Class Reference|teensy.Condition-Class-Reference]] · [[teensy.Action Class Reference|teensy.Action-Class-Reference]] — the two classes that emit their own wire arguments
- [[teensy.Simulator Class Reference|teensy.Simulator-Class-Reference]] — the execution semantics the emitted records must produce
- [[hw.Teensy Class Reference|hw.Teensy-Class-Reference]] — `sendProgramBlock`, `readProgramBlock`
- [[Teensy-Program-Model]] · [[Teensy-Trial-Designer]]
- Repo docs: [hw_Teensy_Program_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy_Program_Protocol.md), [teensy_Program_Model.md](https://github.com/dstolz/epsych2/blob/master/documentation/teensy/teensy_Program_Model.md)
