# <img src="images/icons/protocol-design.svg" width="26" height="26" alt=""> Designing Protocols

How to build, check, and save experiment protocols with the `epsych.ProtocolDesigner` GUI. This page is for experiment designers and operators; the internals of the protocol data model are covered in [[Protocol-Internals]].

A protocol (`.eprot` file) defines everything a session needs: which hardware interfaces the experiment uses, every parameter and its trial-level values, and the options that control how trials are generated and selected. `epsych.RunExpt` loads the file at session time — see [[Running-a-Session]].

## Opening the designer

```matlab
ui = epsych.ProtocolDesigner();                          % new protocol
ui = epsych.ProtocolDesigner.openFromFile('example.eprot');  % existing file
```

The window has two working areas: the **Interfaces** tree on the left and the **Protocol Parameters** table on the right. Separate dialogs handle **Protocol Options** and the **Compiled Preview**. The message area at the bottom shows the latest action, error, or suggested next step — watch it after every major edit.

## Typical workflow

1. Add an interface.
2. Add modules, if the interface supports manual module editing.
3. Add parameters to the selected module.
4. Set values, ranges, pairings, and expressions.
5. Open **Protocol Options** and confirm trial function and settings.
6. **Compile Protocol** / **Compiled Preview...** to verify the generated trials.
7. Save to `.eprot`.

## Interfaces and modules

Use the **Add Interface** panel (upper left): choose a type from **Interface Type**, click **Add Interface**, and fill in the creation dialog. Duplicate interface types are prevented. The available types are the `hw.Interface` backends — Software, TDT RPvds (RPco.x), TDT Synapse, Intan RHX, Teensy, Bpod, and others; see [[Hardware-Abstraction-Layer]].

> 🚧 The **Teensy**, **Bpod**, and **Intan RHX** interfaces are under development and may not be fully functional yet. You can add them to a protocol and they round-trip through save/load, but validate them against your own hardware before running subjects. `hw.TDT_RPcox` and `hw.Software` are the mature paths.

Interfaces are held in an offline, serialized form while editing — the designer defines protocol structure, it does not start live hardware communication. Every new protocol also starts with one `hw.Software` interface as the default design-time parameter store, which is why a protocol can compile and run with no hardware at all.

In the **Current Interfaces** tree, select an interface or a module under it to focus the parameter table. Use **Add** / **Remove** to manage modules where allowed (some hardware-backed interfaces control their own module list), and **Options** to reopen interface settings.

For TDT interfaces, the **Read HW Params** button fills a module's parameter list from the hardware definition: for `hw.TDT_RPcox` it reads the module's RPvds circuit file directly (no hardware needed); for `hw.TDT_Synapse` it queries the Synapse server read-only. If the module already has parameters you choose Merge, Replace, or Cancel.

## Parameters and trial-level Values

Choose the destination with **Add To Interface** and **Module** above the table, then click **Add Parameter**. The main columns:

| Column | Meaning |
| --- | --- |
| `Name` | Parameter name |
| `Type` | Float, Integer, Boolean, Buffer, Coefficient Buffer, String, File, StimType, or Undefined — see [Parameter types](#parameter-types) |
| `Expression` | Optional formula for numeric/boolean types |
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

Editing rules worth knowing: the **Value** cell is directly editable only for String, StimType, and Coefficient Buffer parameters; other types use **Edit Selected Value** or the **Expression** column; changing a type may reset the stored value; an invalid edit refreshes the row back to its last valid state and the status line explains why. The next section covers this type by type.

The **Find** box (`Ctrl+F`) filters the table by name — partial, case-insensitive, `*`/`?` wildcards, and dotted `Module.Parameter` searches all work. **Parameter → Find and Replace in Names...** (`Ctrl+H`) renames in bulk with a full preview, and automatically rewrites expressions that referenced the renamed parameters. Renames cannot reach code outside the protocol (custom trial functions, save functions, custom GUIs), and there is no undo — save first.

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
| `String` | One string, or a list of strings | Dedicated editor, or the `Value` cell | ❌ | ❌ |
| `File` | One or more file paths | File picker via **Edit Selected Value** | ❌ | ❌ |
| `StimType` | `stimgen.StimType` stimulus objects | StimPlayer bank editor | ❌ | Random picks among levels |
| `Undefined` | Placeholder; value resets to `0` | — | ❌ | ❌ |

Two rules cut across the whole table. **Expressions** are accepted only on Float, Integer, and Boolean parameters that are not triggers — switching a parameter with an expression to any other type silently clears the expression and says so in the status line. **Min/Max clamping and `Random`** are numeric ideas: String, File, and StimType values skip the range check entirely, so leaving `Min`/`Max` at their defaults on those rows is harmless.

Changing type is a value-changing edit. Numeric conversions round or recast in place; a switch to String, File, Coefficient Buffer, or StimType opens that type's editor immediately, and cancelling the editor puts the old type and old values back. Values that cannot be carried into the new type are cleared rather than mangled — compile afterwards and check the preview.

### String

Strings are the type to reach for when a trial needs a label rather than a number: a condition name, a message for a custom GUI, a token your trial-selector switches on.

Use **Edit Selected Value** for the full editor. It takes **one value per line** — a single line stores a scalar string, several lines store a string array, and each line becomes one trial level. The `Value` cell also accepts direct edits, where semicolons separate the entries.

Because a multi-line String parameter is a genuine multi-level parameter, it joins the cross-product like any numeric parameter would. Three strings crossed with four frequencies gives twelve conditions.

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

- **`hw.Software` only.** StimType is not a hardware parameter. Assigning it to a parameter on a hardware-backed module raises `hw:Parameter:StimTypeRequiresSoftware`. Put StimType parameters on the default Software interface.
- **Values are never written to hardware.** Where a Float parameter is pushed to the interface on every write, a StimType value is only stored. Your trial function, custom GUI, or save function reads the object out of the trial and does something with it — renders it, hands it to a `stimgen.StimPlayer`, or writes its waveform to a buffer.
- **stimgen must be checked out.** `obj/stimgen` is a git submodule. Without it, MATLAB cannot resolve the class and substitutes a placeholder struct when loading a saved protocol — quietly, without an error. `epsych_startup` warns when the submodule is missing; heed it. See [[Stimgen-Integration]].

To edit the levels, double-click the `Value` cell (or use **Edit Selected Value**). The designer opens a `stimgen.StimPlayer` window alongside a small companion dialog. Build the stimulus set in StimPlayer — add, configure, audition — or click **Load Saved Bank...** to pull in a saved `.spl` bank, then click **Apply Current Bank**. Every stimulus in the bank becomes one trial level of the parameter, in bank order. The companion dialog stays open while you work, and **Cancel** leaves the parameter untouched.

The `Value` column then shows the stimuli's `DisplayName`s separated by semicolons. A StimType parameter with several levels expands the trial table exactly like any other multi-valued parameter, so `Random` on a StimType row means "pick uniformly among these stimuli" rather than "draw a number in `[Min, Max]`".

### Undefined

`Undefined` is a placeholder, not a value type. Switching to it resets the stored value to `0`. You will normally meet it in one of two ways: as the type assigned to an RPvds tag EPsych could not classify, or as the honest state of a parameter you have added but not yet decided about. Either way it is a prompt to pick a real type before the protocol is run.

## Paired vs. unpaired parameters: the cross-product

Compilation expands **unpaired** multi-valued parameters as a full cross-product. Two unpaired parameters with 3 values each produce 9 trial conditions.

Parameters sharing the same **Pair** name instead advance together:

- parameter A values: `1, 2, 3`
- parameter B values: `10, 20, 30`

Paired, these compile to three conditions — `(1,10)`, `(2,20)`, `(3,30)` — instead of nine. Paired parameters must have matching value counts.

Use pairing whenever values belong together (e.g., a stimulus file and its level), and the cross-product when you genuinely want every combination.

## Expressions

The **Expression** column lets a numeric or boolean parameter be calculated from others instead of entered manually — e.g. `amplitude * 2` or `baseISI + 50`. Expressions can reference sibling parameters by bare name, parameters elsewhere as `Module.Parameter`, and either form with a `.Min`, `.Max`, `.Value`, or `.Values` suffix. A failing expression highlights the row and reports the error in the message area.

Two tools help you check derived values:

- **Protocol → Plot Parameter Dependencies...** (`Ctrl+Shift+G`) draws a graph of which parameters are calculated from which, with each expression annotated on the arrows that feed it. Color coding flags problems: red stars for broken expressions, red arrows for circular references, orange arrows where an expression uses the *previous* trial's value.
- **Check Calculations...** (`Ctrl+Shift+K`) gives the full per-parameter report, including parameters the graph omits.

## Protocol options

Click **Protocol Options** (`Ctrl+Shift+O`):

- **Trial Function** — the name of a custom trial selector class. Leave empty for the default balanced-random selection. See [[Trial-Selectors]].
- **Compile At Runtime** — recompile the protocol automatically when the session starts.
- **Include WAV Buffers** — expand WAV file parameters into hardware buffers during compilation.

These apply to the whole protocol, not to one parameter.

## Compiling, previewing, validating

**Compile Protocol** (`Ctrl+Shift+C`) builds the trial table; **Compiled Preview...** (`Ctrl+Shift+V`) shows it. Use the preview to confirm the trial count, that parameter combinations look right, that paired parameters stay aligned, and that expressions resolve to the expected final values. The preview table can be exported to the workspace, `.mat`, `.csv`, or `.xlsx`.

Compile early and often — problems are far easier to trace after a few edits than after a large batch.

Validation also happens outside the designer: `epsych.Protocol.validate()` runs when RunExpt loads the protocol and again at **Run**/**Preview**, and the session Self-Test's Protocol group compiles an isolated copy and checks, among other things, that the trigger parameters the runtime requires (`x_NewTrial_<BoxID>`, `x_ResetTrig_<BoxID>`, `x_TrialComplete_<BoxID>`) exist for every subject's box. See [[Running-a-Session]] and [[Trial-Lifecycle]].

## Saving and loading

The **File** menu edits the protocol info text, loads and saves protocols, and can open the current protocol as JSON for inspection. Saving writes an `.eprot` file (a MAT file under the hood); each save increments the `protocolVersion` stamp, which is how RunExpt detects that a subject's loaded protocol is older than the file on disk.

Legacy `.prot` files remain loadable — both the designer's load dialog and RunExpt's protocol pickers accept `*.eprot` and `*.prot` (the designer also loads `.json`).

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
