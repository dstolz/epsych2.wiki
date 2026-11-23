# <img src="images/icons/protocol-design.svg" width="26" height="26" alt=""> Designing Protocols

How to build, check, and save experiment protocols with the `epsych.ProtocolDesigner` GUI. This page is for experiment designers and operators; the internals of the protocol data model are covered in [[Protocol-Internals]].

A protocol (`.eprot` file) defines everything a session needs: which hardware interfaces the experiment uses, every parameter and its trial-level values, and the options that control how trials are generated and selected. `epsych.RunExpt` loads the file at session time — see [[Running-a-Session]].

## Table of contents

- [Opening the designer](#opening-the-designer)
- [Typical workflow](#typical-workflow)
- [Interfaces and modules](#interfaces-and-modules)
- [Parameters and trial-level Values](#parameters-and-trial-level-values)
  - [Copying and moving parameters between modules](#copying-and-moving-parameters-between-modules)
- [Parameter types](#parameter-types)
  - [String](#string)
  - [File](#file)
  - [Buffer and Coefficient Buffer](#buffer-and-coefficient-buffer)
  - [StimType](#stimtype)
  - [Undefined](#undefined)
- [Paired vs. unpaired parameters: the cross-product](#paired-vs-unpaired-parameters-the-cross-product)
- [Expressions](#expressions)
- [Protocol options](#protocol-options)
- [Compiling, previewing, validating](#compiling-previewing-validating)
- [Saving and loading](#saving-and-loading)
- [Version history](#version-history)
- [Troubleshooting](#troubleshooting)
- [Related pages and docs](#related-pages-and-docs)

## Opening the designer

```matlab
ui = epsych.ProtocolDesigner();                          % new protocol
ui = epsych.ProtocolDesigner.openFromFile('example.eprot');  % existing file
```

![The Protocol Designer with the example detection protocol loaded](images/ProtocolDesigner.png)

*The main window is a toolbar over one full-width **Protocol Parameters** table. Everything else — interfaces, options, the compiled preview, check calculations, the dependency graph — opens as its own dialog from that toolbar. The message area at the bottom reports the latest action, error, or suggested next step; watch it after every major edit.*

The toolbar's buttons are icons — hover one for its name and keyboard shortcut:

| Icon | Action |
|---|---|
| Blank page, open folder, floppy disk, floppy with pencil | **New** (`Ctrl+N`), **Open...** (`Ctrl+O`), **Save** (`Ctrl+S`), **Save As...** (`Ctrl+Shift+S`) |
| Chip | **Interfaces...** (`Ctrl+Shift+I`) |
| Gear | **Options...** (`Ctrl+Shift+O`) |
| Hammer | **Compile** (`Ctrl+Shift+C`) |
| Table and magnifier | **Preview...** (`Ctrl+Shift+V`) |
| Calculator | **Check Calcs...** (`Ctrl+Shift+K`) |
| Node graph | **Dependencies...** (`Ctrl+Shift+G`) |
| Magnifier over swatches | **Find/Replace...** (`Ctrl+H`) |
| Keyboard, open book | **Shortcuts** (`Ctrl+Shift+?`), **User Guide** |

## Typical workflow

1. **Interfaces...** — add an interface.
2. Add modules, if the interface supports manual module editing.
3. Add parameters to the selected module.
4. Set values, ranges, pairings, and expressions.
5. **Options...** — confirm the trial function and settings.
6. **Compile** / **Preview...** — verify the generated trials.
7. Save to `.eprot`.

## Interfaces and modules

Interfaces live in a dialog of their own, opened with the toolbar's **Interfaces...** button. In its **Add Interface** panel choose a type from **Interface Type**, click **Add Interface**, and fill in the creation dialog. Duplicate interface types are prevented. The available types are the `hw.Interface` backends — Software, TDT RPvds (RPco.x), TDT Synapse, Intan RHX, Teensy, Bpod, the NE-1000 syringe pump, and others; see [[Hardware-Abstraction-Layer]].

![The Interfaces dialog](images/ProtocolDesigner_Interfaces.png)

*The **Add Interface** builder above, the **Current Interfaces** tree below. Selecting an interface or module here focuses the parameter table back in the main window. The dialog raises rather than duplicates — opening it a second time brings the existing window forward.*

> 🚧 The **Teensy**, **Bpod**, and **Intan RHX** interfaces are under development and may not be fully functional yet. You can add them to a protocol and they round-trip through save/load, but validate them against your own hardware before running subjects. `hw.TDT_RPcox`, `hw.Software`, and `hw.NE1000` are the mature paths.

Interfaces are held in an offline, serialized form while editing — the designer defines protocol structure, it does not start live hardware communication. Every new protocol also starts with one `hw.Software` interface as the default design-time parameter store, which is why a protocol can compile and run with no hardware at all.

In the **Current Interfaces** tree, select an interface or a module under it to focus the parameter table. Use **Add Module** / **Remove Module** to manage modules where allowed (some hardware-backed interfaces control their own module list), and **Options** to reopen interface settings.

For TDT interfaces, the **Read HW Params** button fills a module's parameter list from the hardware definition: for `hw.TDT_RPcox` it reads the module's RPvds circuit file directly (no hardware needed); for `hw.TDT_Synapse` it queries the Synapse server read-only. If the module already has parameters you choose Merge, Replace, or Cancel.

A `hw.TDT_Synapse` interface can also drive a processor Synapse runs in **legacy mode** — an RPvdsEx circuit loaded whole — with the circuit's tags as the module's parameters; name the module after the processor exactly as Synapse lists it (`RZ6(1)`). Two cautions: give the protocol **either** a `TDT_RPcox` **or** a `TDT_Synapse` interface for that processor, never both, since Synapse loads the circuit itself; and Read HW Params against an idle legacy processor reports every tag as a scalar `Float`, so set the Type of buffer tags by hand. See [hw_TDT_Synapse.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_TDT_Synapse.md) (🚧 the Synapse backend is still under development).

## Parameters and trial-level Values

Choose the destination with **Add To Interface** and **Module** above the table, then click **Add Parameter**. The main columns:

| Column | Meaning |
| --- | --- |
| `Name` | Parameter name |
| `Type` | Float, Integer, Boolean, Buffer, Coefficient Buffer, String, File, StimType, or Undefined — see [Parameter types](#parameter-types) |
| `Expression` | Optional formula. On numeric and boolean parameters it computes the value; on String and StimType parameters it instead picks *which item* in the list to use |
| `Value` | The parameter's value(s) |
| `Min` / `Max` | Numeric limits; out-of-range writes are clamped |
| `Random` | Randomize values (requires finite Min and Max) |
| `Pair` | Link parameters so they advance together at compile |
| `Access` | Read or write behavior |
| `Unit` | Display unit shown in GUIs |
| `Visible` | Whether the parameter is intended to be visible |
| `Trigger` | Trigger flag for boolean parameters |
| `Update Every Trial` | Checked (default): value re-sent to hardware every trial. Uncheck for write-once settings, e.g. controls an operator adjusts during a session |
| `Description` | Free-text note |

A parameter's design-time trial levels live on its `Values`. A parameter with a single value is a constant; a parameter with multiple values varies across trials and becomes a dimension of the compiled trial table.

> 🔑 **`Values` is where trial structure comes from.** One value is a constant; several values make the parameter a dimension of the trial table. Everything else on the row — pairing, expressions, `Random`, `Min`/`Max` — modifies *how* those levels are produced, not whether they exist.

Editing rules worth knowing: the **Value** cell is directly editable only for String, StimType, and Coefficient Buffer parameters; other types use **Edit Selected Value** or the **Expression** column; changing a type may reset the stored value; an invalid edit refreshes the row back to its last valid state and the status line explains why. The next section covers this type by type.

> ⚠️ **Uncheck `Update Every Trial` for anything an operator adjusts mid-session.** The column is checked by default, which means the design-time value is re-sent to the hardware at every trial — overwriting whatever the operator just dialled in. Write-once settings and live operator knobs both need it unchecked.

The **Find** box (`Ctrl+F`) filters the table by name — partial, case-insensitive, `*`/`?` wildcards, and dotted `Module.Parameter` searches all work. **Parameter → Find and Replace in Names...** (`Ctrl+H`) renames in bulk with a full preview, and automatically rewrites expressions that referenced the renamed parameters. Renames cannot reach code outside the protocol (custom trial functions, save functions, custom GUIs), and there is no undo — save first.

### Copying and moving parameters between modules

**Copy / Move...** below the parameter table (also **Parameter → Copy or Move Parameters...**, `Ctrl+Shift+X`) copies or moves parameters into another module — a second module on the same interface, or one on a different interface, such as from the Software interface onto a TDT device. Select rows first and the dialog opens on their module with them ticked; pick **From**, **To**, **Copy** or **Move**, and what to do when the target already has a parameter of that name (a numbered name, **overwrite** it, or skip). Nothing changes until you press **Copy** or **Move**: the table previews every ticked row's new name and notes, with overwrites shaded amber and skips red. The dialog then closes and the main window reports what landed, what was skipped, and anything that needs attention.

What it does so the result still compiles and still means the same thing:

- **Names stay unique across the protocol**, because compile requires it — a *copy* into another module is always renamed (`ToneLevel` → `ToneLevel_1`); a *move* keeps its name where it can.
- **A renamed hardware parameter still addresses its source's device tag**, so `ToneLevel_1` on a TDT module writes tag `ToneLevel` rather than silently pointing at a different tag in the circuit.
- **Expressions keep naming the parameter they named before** — transferred parameters stay wired to each other, a reference to one left behind becomes `Module.Parameter`, and a move rewrites every other expression in the protocol that named it (listed before you apply).
- **A roved parameter copied without a Pair multiplies the trial count**; the notes say so.

There is no undo, and code outside the protocol that names a parameter must be updated by hand — save first.

## Parameter types

A parameter's `Type` decides three things: what its `Values` may contain, how you edit it, and how much of the rest of the table applies to it. Most parameters are Float, Integer, or Boolean and behave the way you would expect. The remaining types — String, File, Buffer, Coefficient Buffer, StimType, and Undefined — are the ones worth reading about before you use them.

Change a type from the `Type` dropdown, or from **Parameter → Change Selected Type** (`Ctrl+1` through `Ctrl+9`, in the order listed below).

| Type | Holds | How you set it | Expressions | Min/Max, Random |
| --- | --- | --- | --- | --- |
| `Float` | Double-precision number | `Value` cell, or an expression | ✅ | ✅ |
| `Integer` | Number, rounded on entry | `Value` cell, or an expression | ✅ | ✅ |
| `Boolean` | `true`/`false`; also the only type that can be a `Trigger` | Checkbox in the `Value` cell | ✅ | Min/Max forced to `[0, 1]` |
| `Buffer` | Numeric array (a hardware data buffer) | Read from hardware; not hand-edited | ❌ | ❌ |
| `Coefficient Buffer` | Numeric array (filter coefficients) | Dedicated editor — paste or import | ❌ | ❌ |
| `String` | One string, or a list of strings | Dedicated editor, or the `Value` cell | ✅ (selects an index) | ❌ |
| `File` | One or more file paths | File picker via **Edit Selected Value** | ❌ | ❌ |
| `StimType` | `stimgen.StimType` stimulus objects | StimPlayer bank editor | ✅ (selects an index) | Random picks among levels |
| `Undefined` | Placeholder; value resets to `0` | — | ❌ | ❌ |

Two rules cut across the whole table. **Expressions** are accepted on Float, Integer, Boolean, String, and StimType parameters that are not triggers — but they mean different things: on the numeric and boolean types the expression *computes the value*, while on String and StimType it returns a 1-based *index into the item list*. Switching a parameter to a type that supports no expression at all clears it and says so in the status line; switching between a value-computing type and an index-selecting type keeps the expression text and reports that its meaning changed. **Min/Max clamping and `Random`** are numeric ideas: String, File, and StimType values skip the range check entirely, so leaving `Min`/`Max` at their defaults on those rows is harmless.

Changing type is a value-changing edit. Numeric conversions round or recast in place; a switch to String, File, Coefficient Buffer, or StimType opens that type's editor immediately, and cancelling the editor puts the old type and old values back. Values that cannot be carried into the new type are cleared rather than mangled — compile afterwards and check the preview.

### String

Strings are the type to reach for when a trial needs a label rather than a number: a condition name, a message for a custom GUI, a token your trial-selector switches on.

Use **Edit Selected Value** for the full editor. It takes **one value per line** — a single line stores a scalar string, several lines store a string array, and each line becomes one trial level. The `Value` cell also accepts direct edits, where semicolons separate the entries.

Because a multi-line String parameter is a genuine multi-level parameter, it joins the cross-product like any numeric parameter would. Three strings crossed with four frequencies gives twelve conditions.

That changes if you give the parameter an **Expression**. The list then becomes a lookup table rather than a set of trial levels — the expression picks which entry to use on each trial — so the parameter contributes a single placeholder column to the compile instead of multiplying it. The same three strings crossed with four frequencies then gives four trials, not twelve.

### File

File parameters hold paths to resources the experiment needs at runtime — WAV stimuli, lookup tables, anything read from disk. The `Value` cell is not editable; use **Edit Selected Value**, which lets you choose one file or many (depending on the parameter), remove entries from the current list, clear it, and preview the full paths. Selecting more than one file makes it a multi-level parameter, one level per file.

The stored value is a path, not the file's contents. A protocol is therefore portable only as far as its paths are — moving the protocol to another machine means either reproducing the directory layout or re-picking the files. Pairing (below) is the usual way to keep a file locked to its matching level, gain, or condition label.

### Buffer and Coefficient Buffer

Both hold numeric arrays rather than scalars, and the `Value` column summarises them as `[N values]` instead of printing the contents.

**Buffer** parameters are hardware-owned. For `hw.TDT_RPcox`, **Read HW Params** creates them automatically from the RPvds circuit — data buffer tags become `Buffer`, coefficient tags become `Coefficient Buffer`, and tags of an unrecognised type become `Undefined`. There is no designer editor for a plain `Buffer`; its contents come from the circuit or from experiment code at runtime.

**Coefficient Buffer** does have an editor, opened from the `Value` cell. You can paste coefficients as free-form numeric text — separated by spaces, commas, semicolons, or newlines — or click **Extract from Calibration File...** to pull the equalization FIR filter straight out of a stimgen calibration (`.esgc`) file. That second path is the normal one: it is how a measured speaker correction gets from the calibration workflow into an RPvds filter tag. See [[Stimuli-and-Calibration]].

Unlike other multi-valued parameters, a coefficient buffer is a *single* level whose value happens to be a vector — it does not expand the trial table.

### StimType

A `StimType` parameter stores actual `stimgen.StimType` stimulus objects as its trial levels, so the protocol carries the full stimulus definition — class and every property — rather than a pointer to a file. This is the closest EPsych comes to "the stimulus itself is a trial variable."

Three constraints are worth knowing up front:

- **Any backend, not just `hw.Software`.** StimType parameters are supported on every backend and are written like any other type — `set_parameter` receives the `stimgen.StimType` object itself. What the backend does with it varies: `hw.TDT_RPcox` writes the generated waveform to the parameter's RPvds tag at the module's sample rate, while the others log it and keep it host-side for your trial function, custom GUI, or save function to use.
- **stimgen must be checked out.** `obj/stimgen` is a git submodule. Without it, MATLAB cannot resolve the class and substitutes a placeholder struct when loading a saved protocol — quietly, without an error. `epsych_startup` warns when the submodule is missing; heed it. See [[Stimgen-Integration]].

To edit the levels, double-click the `Value` cell (or use **Edit Selected Value**). The designer opens a `stimgen.StimPlayer` window alongside a small companion dialog. Build the stimulus set in StimPlayer — add, configure, audition — or click **Load Saved Bank...** to pull in a saved `.spl` bank, then click **Apply Current Bank**. Every stimulus in the bank becomes one trial level of the parameter, in bank order. The companion dialog stays open while you work, and **Cancel** leaves the parameter untouched.

The `Value` column then shows the stimuli's `DisplayName`s separated by semicolons. A StimType parameter with several levels expands the trial table exactly like any other multi-valued parameter, so `Random` on a StimType row means "pick uniformly among these stimuli" rather than "draw a number in `[Min, Max]`" — unless the parameter carries an **Expression**, in which case the bank is a lookup table the expression indexes into and the trial count is unaffected.

### Undefined

`Undefined` is a placeholder, not a value type. Switching to it resets the stored value to `0`. You will normally meet it in one of two ways: as the type assigned to an RPvds tag EPsych could not classify, or as the honest state of a parameter you have added but not yet decided about. Either way it is a prompt to pick a real type before the protocol is run.

## Paired vs. unpaired parameters: the cross-product

Compilation expands **unpaired** multi-valued parameters as a full cross-product. Two unpaired parameters with 3 values each produce 9 trial conditions.

Parameters sharing the same **Pair** name instead advance together:

- parameter A values: `1, 2, 3`
- parameter B values: `10, 20, 30`

Paired, these compile to three conditions — `(1,10)`, `(2,20)`, `(3,30)` — instead of nine. Paired parameters must have matching value counts.

Use pairing whenever values belong together (e.g., a stimulus file and its level), and the cross-product when you genuinely want every combination.

> ⚠️ **Unpaired is the default, and it multiplies.** Every unpaired multi-valued parameter multiplies the trial count — three such parameters with five values each is 125 conditions, not 15. Pair the parameters that belong together, then read the trial count off **Preview...** before you run.

## Expressions

The **Expression** column lets a numeric or boolean parameter be calculated from others instead of entered manually — e.g. `amplitude * 2` or `baseISI + 50`. Expressions can reference sibling parameters by bare name, parameters elsewhere as `Module.Parameter`, and either form with a `.Min`, `.Max`, `.Value`, or `.Values` suffix. A failing expression highlights the row and reports the error in the message area.

**On String and StimType parameters an expression selects rather than computes.** The result is a 1-based index into the parameter's item list, so `TrialType + 1` picks the second cue when `TrialType` is 1. Two constraints follow from that: the result must be a whole number, and it must land inside the list. Wrap a fractional result in `round()` or `fix()`, and clamp a possibly-out-of-range one with `min(max(expr,1),n)`; otherwise the parameter raises `hw:Parameter:IndexExpressionNotInteger` or `…OutOfRange`. `hw.Parameter.expressionSelectsIndex` is the single predicate that decides which of the two meanings applies.

> 🔑 **An expression computes on numeric rows and selects on String/StimType rows.** Same column, two meanings — on a String or StimType parameter the result is a 1-based *index into the item list*, and it must be a whole number inside the list (`round()` it, and clamp with `min(max(expr,1),n)`). An indexed parameter also stops expanding the trial table: the list becomes a lookup table instead of a set of levels.

> ⚠️ **A non-empty expression wins over the value you typed.** It is re-evaluated on every dispatch, so a constant must live in `Values`, never in `Expression`.

Two tools help you check derived values:

- **Protocol → Plot Parameter Dependencies...** (`Ctrl+Shift+G`) draws a graph of which parameters are calculated from which, with each expression annotated on the arrows that feed it. Color coding flags problems: red stars for broken expressions, red arrows for circular references, orange arrows where an expression uses the *previous* trial's value.
- **Check Calculations...** (`Ctrl+Shift+K`) gives the full per-parameter report, including parameters the graph omits. Its **Inputs** panel is an editable `Variable | Values | Note` table: set a variable's **Values** cell to a scalar or a vector (`500`, `[0.5 1 2]`, `100:100:1000`) and every combination is simulated, so you can see what a formula does across the range it will actually meet at runtime rather than at one point.

## Protocol options

Click **Options...** (`Ctrl+Shift+O`):

- **Trial Function** — the name of a custom trial selector class. Leave empty for the default balanced-random selection. See [[Trial-Selectors]].
- **Compile At Runtime** — recompile the protocol automatically when the session starts.
- **Include WAV Buffers** — expand WAV file parameters into hardware buffers during compilation.

These apply to the whole protocol, not to one parameter.

## Compiling, previewing, validating

**Compile** (`Ctrl+Shift+C`) builds the trial table; **Preview...** (`Ctrl+Shift+V`) shows it. Use the preview to confirm the trial count, that parameter combinations look right, that paired parameters stay aligned, and that expressions resolve to the expected final values. The preview table can be exported to the workspace, `.mat`, `.csv`, or `.xlsx`, and its **Transpose** checkbox flips it to one row per parameter — easier to read when the protocol has many more conditions than parameters.

![The compiled trial preview](images/CompiledPreview.png)

*The example protocol's six conditions: five tone levels plus a catch trial. One row per condition, one column per parameter.*

Compile early and often — problems are far easier to trace after a few edits than after a large batch.

> 🔑 **The preview is the last honest check before an animal sees the protocol.** Confirm four things in it: the trial count, that paired parameters stay aligned, that expressions resolved to the values you expected, and that no parameter is stuck on a placeholder. A protocol that compiles is not the same as a protocol that is correct.

Validation also happens outside the designer: `epsych.Protocol.validate()` runs when RunExpt loads the protocol and again at **Run**/**Preview**, and the session Self-Test's Protocol group compiles an isolated copy and checks, among other things, that the trigger parameters the runtime requires (`x_NewTrial_<BoxID>`, `x_ResetTrig_<BoxID>`, `x_TrialComplete_<BoxID>`) exist for every subject's box. See [[Running-a-Session]] and [[Trial-Lifecycle]].

## Saving and loading

The **File** menu edits the protocol info text, loads and saves protocols, and can open the current protocol as JSON for inspection. Saving writes an `.eprot` file (a MAT file under the hood); each save increments the `protocolVersion` stamp, which is how RunExpt detects that a subject's loaded protocol is older than the file on disk.

The designer's load dialog also accepts `.json`; RunExpt's protocol pickers offer `.eprot` only. The older `.prot` extension is no longer offered in any dialog, though `epsych.Protocol.load` still reads such a file when given its path.

## Version history

**Saving no longer discards what it overwrites.** Every save that changes the `protocolVersion` archives the version it replaces *inside the same `.eprot`* — the file is its own history, so it travels with the protocol when you copy it to another rig.

**File → Version History...** lists what a file holds and offers four things:

- **Compare** any two versions — what actually changed, not just that something did. The comparison lists every added, removed, and altered parameter by `Interface > Module > Parameter`, with a filter, a changed-only tick, and **Copy Report** for a notebook entry. Comparing leaves the dialog open, because what changed is usually what decides whether to open or restore.
- **Open** an archived version as an unsaved working copy — loaded into the designer and marked modified, with the current path kept, so `Ctrl+S` saves it back as a *new* version.
- **Restore** an archived version, rewriting the file. The default is git-revert style: the old content comes back as a freshly minted version, so the counter stays monotonic and every out-of-date check keeps working.
- Do nothing, having read the list.

Four consequences worth knowing:

- **Within one file, a version string identifies content.** A same-version write — a phase save, or `save(..., IncrementVersion=false)` — replaces content without adding an archive entry.
- **History belongs to the file, not the protocol object.** `Save As` to a new path starts a fresh archive; the original file keeps its own. JSON files keep no history at all.
- **A phase file updated to a newer protocol keeps what it replaced.** Its old content is listed as `v3.260814+pre-update.<timestamp>` and can be restored like any other entry — see [[Parameter Files and Phases|Parameter-Files-and-Phases#bringing-a-phase-up-to-the-current-protocol]].
- **Retention is keep-all**, so a heavily-saved file grows. A protocol embedding WAV or calibration buffers is the case to watch — a warning is logged past ~200 MB.

The same machinery is what lets the [[subject roster|Subjects-and-Projects]] revert an animal to the protocol version it was actually running. Reference: [documentation/epsych/epsych_Protocol.md](https://github.com/dstolz/epsych2/blob/master/documentation/epsych/epsych_Protocol.md).

> ⚠️ **Bulk renames still have no undo**, and neither does a restore of a file someone else is also using — check who else is on that protocol before rewriting it.

## Troubleshooting

- **Cannot add a module** — the interface manages its own modules; check its options instead.
- **A row turned red** — an expression or value error; read the status message, fix, recompile.
- **Value cell not editable** — expected for many types; only String, StimType, and Coefficient Buffer accept direct table edits. Use **Edit Selected Value**, the expression field, or check [Parameter types](#parameter-types).
- **StimType shows a struct or an empty value after loading** — the `obj/stimgen` submodule is missing. Run `git submodule update --init --recursive` and reload the protocol.
- **Compilation failed** — check the most recent edits first: file paths, paired value counts, expressions, protocol options.

More in [[Troubleshooting]].

## Related pages and docs

- [[Quick-Start]] — a minimal protocol end to end
- [[Running-a-Session]] — running what you built
- [[Protocol-Internals]] — the `epsych.Protocol` data model and compile pipeline
- [[Stimuli-and-Calibration]] — StimType parameters and calibration
- [[Stimgen-Integration]] — the stimgen submodule and the stimbridge seam
- Parameter reference: [documentation/hw/hw_Parameter.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Parameter.md)
- Full user guide: [documentation/design/ProtocolDesigner_UserGuide.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/ProtocolDesigner_UserGuide.md)
- Developer reference: [documentation/design/ProtocolDesigner.md](https://github.com/dstolz/epsych2/blob/master/documentation/design/ProtocolDesigner.md)
