# Writing a Hardware Backend

A step-by-step guide to authoring a new `hw.Interface` subclass and — critically — registering it in the hardcoded sites outside your class folder that make it save, load, and appear in the Protocol Designer. Read [[Hardware-Abstraction-Layer]] first for the object model this page builds on.

Primary reference: [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md). Use `hw.TDT_Synapse` (dynamic discovery from a live API) and `hw.TDT_RPcox` (configured modules, then tag scan) as the two reference patterns; `hw.Software` and `hw.Teensy` are also good study material.

> 🚧 `hw.Teensy`, `hw.Bpod`, and `hw.Intan_RHX` are themselves under development and may not be fully functional yet. They are cited throughout this page because their *structure* is the current best example of the patterns being taught — but do not assume every behavior they implement is finished or validated. Cross-check anything you copy against `hw.TDT_RPcox`, `hw.Software`, and `hw.NE1000`, which are the stable references.

## Table of contents

- [1. Class skeleton](#1-class-skeleton)
- [2. Populate modules and parameters in `setup_interface`](#2-populate-modules-and-parameters-in-setup_interface)
- [3. `getCreationSpec()` for the Protocol Designer](#3-getcreationspec-for-the-protocol-designer)
- [4. Registration — the part that is easy to miss](#4-registration--the-part-that-is-easy-to-miss)
- [5. Testing](#5-testing)
- [Authoring checklist](#authoring-checklist)
- [See also](#see-also)

## 1. Class skeleton

Create `obj/+hw/@YourBackend/YourBackend.m` (setup logic conventionally in a separate `setup_interface.m`):

```matlab
classdef YourBackend < hw.Interface

  properties (SetAccess = protected)
    HW          % backend handle(s)
    Module      % hw.Module array
  end

  properties (SetObservable, AbortSet)
    mode (1,1) hw.DeviceState
  end

  properties (Constant)
    Type = "YourBackend"      % stable identifier; also the serialization key
  end

  properties (Dependent)
    IsConnected (1,1) logical
  end

  methods
    function obj = YourBackend(varargin)
      obj.setup_interface(varargin{:});
    end
    function connect(obj), end                 % establish the backend connection
    function tf = get.IsConnected(obj), end
    function t = trigger(obj, name), end
    function ok = set_parameter(obj, name, value), end
    function value = get_parameter(obj, name), end
  end

  methods (Access = protected)
    setup_interface(obj, varargin)
    close_interface(obj)
  end

  methods (Static)
    function spec = getCreationSpec(), end     % hw.InterfaceSpec for the designer
  end
end
```

The inherited helpers (`find_parameter`, `all_parameters`, `filter_parameters`) already solve discovery; your subclass only solves backend-specific connection and I/O.

## 2. Populate modules and parameters in `setup_interface`

Two established patterns:

- **Discover from the backend** (`hw.TDT_Synapse`): connect the API, enumerate devices and sample rates, create one `hw.Module` per discovered unit, then query per-module parameter metadata.
- **Configure then scan** (`hw.TDT_RPcox`): constructor inputs name the circuits/devices; create one backend object and one `hw.Module` each, then convert the device's tag table into `hw.Parameter` objects.

Either way:

```matlab
M = hw.Module(obj, label, name, index);
M.Fs = sampleRate;                      % from the device — never leave the 1 Hz default
M.Info.BackendName = backendName;       % extra metadata goes in Info, not ad hoc properties

P = hw.Parameter(obj);
P.Name = info.Name;  P.Type = info.Type;  P.Access = info.Access;
P.Min = info.Min;    P.Max = info.Max;    P.isArray = info.IsArray;
P.Module = M;                           % every parameter must have Module assigned
M.Parameters(end+1) = P;
obj.Module(end+1) = M;
```

For hand-authored shims, `M.add_parameter(name, value, ...)` creates and appends in one step.

Conventions to honor so the shipped GUIs behave consistently: `!` prefix marks a trigger (`P.isTrigger = P.Name(1) == '!'`); `_`/`~` (Synapse) or `_~#%` (RPcox) mark hidden parameters. Map backend types onto the `hw.Parameter` `Type` vocabulary (`Float`, `Integer`, `Boolean`, `Buffer`, `Coefficient Buffer`, `String`, `File`, `StimType`, `Undefined`) once, in `setup_interface`. Runtime-critical triggers must use `Access='Any'`, not `'Write'` — runtime lookups filter on `'Read'` access and would never find them.

> ⚠️ **`set_parameter` will be handed a `stimgen.StimType` object, from inside the trial loop.** `double(stim)` and `string(stim)` both throw there. Test `hw.Interface.isStimulusValue(v)` first, then either render it with `hw.Interface.stimulusPayload(v, Fs)` or log it and return `true` if your hardware has nothing to do with a waveform.

Also implement `mode` translation to/from `hw.DeviceState` (a `set.mode`/`get.mode` pair), keep `trigger()` as an explicit pulse (write 1, `pause(0.001)`, write 0) separate from ordinary writes, and make `close_interface()` idle the hardware then release the backend handle. `set_parameter`/`get_parameter` must accept either names or `hw.Parameter` handles, and `get_parameter` must preserve requested name order.

**Handle stimulus values.** Since StimType parameters became available on every backend, `set_parameter` can be handed a `stimgen.StimType` object — and it will be, from inside the trial dispatch loop, where `double(stim)` and `string(stim)` both throw. Test for it first with `hw.Interface.isStimulusValue(v)`, then either render it with `hw.Interface.stimulusPayload(v, P(i).Module.Fs)` (which reconciles the sample rate for you) or log it and return `true` if your hardware has nothing to do with a waveform.

Optionally override `canReadHardwareParameters`/`readHardwareParameters` (enables the designer's **Read HW Params** button without connecting) and `selfTest` (pre-flight diagnostics). Route setup-time discovery and the on-demand read through one shared populate helper, as both TDT backends and `hw.Teensy` (`populateModuleParametersFromDescriptor`) do.

## 3. `getCreationSpec()` for the Protocol Designer

The designer builds its **Add Interface** dialog generically from your spec:

```matlab
function spec = getCreationSpec()
  opts = [ ...
    hw.InterfaceSpecOption('name','port', 'label','Serial port', 'defaultValue','', 'required',false), ...
    hw.InterfaceSpecOption('name','baudRate', 'label','Baud rate', 'inputType','numeric', 'defaultValue',115200)];
  spec = hw.InterfaceSpec('YourBackend', 'Your Backend', 'One-line description.', opts, ...
    @(o) hw.YourBackend(char(o.port), BaudRate=o.baudRate));
end
```

See [obj/+hw/@Software/Software.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bhw/%40Software/Software.m) for the minimal case and the Teensy/Bpod specs for file pickers, checkboxes, and dropdowns. Support a `Connect=false` constructor option: the designer constructs an interface every time one is added or modified, and connecting (port scans, boot delays) just to edit a protocol is unacceptable.

## 4. Registration — the part that is easy to miss

> ⚠️ **Four registry sites, no reflection — and the fourth fails silently.** Miss `getAvailableInterfaceSpecs` and the backend never appears; miss `getInterfaceEditState` and **Modify** errors; miss `toStruct` and constructor options vanish from saved files; miss `createInterfaceFromStruct_` and saved protocols **reload as `hw.Software` stubs with no error at all** — every hardware write becomes a silent no-op. Verify with the `class(...)` check in [Testing](#5-testing).

**There is no reflection.** A new backend does not appear anywhere, and does not survive a save/load cycle, until you edit the hardcoded registries outside your class folder. The `hw.Teensy`/`hw.Bpod` integration commit (`2e7e739`) touched exactly these sites and is the worked example; the later `hw.NE1000` commit (`e6e9767`) is a smaller one — a single-module serial device — if you want a diff you can read in one sitting:

| Registry site | What to add | Failure mode if omitted |
|---|---|---|
| [obj/+epsych/@ProtocolDesigner/private/getAvailableInterfaceSpecs.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ProtocolDesigner/private/getAvailableInterfaceSpecs.m) | An entry in the `specs` cell calling `hw.YourBackend.getCreationSpec()`, usually wrapping `createFcn` to force `Connect=false` | Backend never appears in the designer's **Add Interface** picker |
| [obj/+epsych/@ProtocolDesigner/private/getInterfaceEditState.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40ProtocolDesigner/private/getInterfaceEditState.m) | A `case 'YourBackend'` mapping the live interface's properties back into the spec's option struct | **Modify** on an existing interface errors (`Editing is not implemented for interface type ...`) |
| [obj/+epsych/@Protocol/toStruct.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Protocol/toStruct.m) | `isprop`-guarded blocks serializing your constructor options into the interface struct (existing property names like `Port`, `BaudRate`, `AutoDetect` are already handled; new ones need new blocks) | Constructor options silently vanish from saved `.eprot` files |
| [obj/+epsych/@Protocol/createInterfaceFromStruct_.m](https://github.com/dstolz/epsych2/blob/master/obj/%2Bepsych/%40Protocol/createInterfaceFromStruct_.m) | A `case 'YourBackend'` reconstructing the interface with `Connect=false` from the serialized struct | **Silent**: the `otherwise` branch falls back to `hw.Software()`, so saved protocols reload as Software stubs — modules and parameter metadata survive but every hardware write becomes a no-op, with no error |

The last row is the dangerous one: `Protocol.createInterfaceFromStruct_` deliberately degrades rather than throws, so an unregistered backend *looks* like it loads fine. Also note two contracts baked into that function:

- Reconstruct with `Connect=false` — opening a saved protocol must never touch hardware.
- Parameter `Values` are deliberately *not* restored there; `epsych.Protocol.fromStruct` restores them in a single pass after all interfaces exist, so cross-interface `Expression` references resolve regardless of declaration order. Do not "fix" this by restoring values inside your case. See [[Protocol-Internals]].

> ⚠️ **Opening a saved protocol must never touch hardware.** Reconstruct with `Connect=false`, and do not restore parameter `Values` inside your `case` — `fromStruct` does that in a later pass, after every interface exists, so cross-interface `Expression` references resolve regardless of declaration order.

Serial ports and similar machine-specific settings should round-trip as-authored and be corrected at connect time (`AutoDetect`), not validated at load.

## 5. Testing

Smoke-test the contract directly, then through `epsych.Protocol`:

```matlab
I = hw.YourBackend(..., Connect=false);
disp(I.Type); disp({I.Module.Label});
P = I.all_parameters();  disp({P.Name})

% Protocol integration
prot = epsych.Protocol();
prot.addInterface(I);                    % rejects duplicate Types
prot.save(fullfile(tempdir,'t.eprot'));
prot2 = epsych.Protocol.load(fullfile(tempdir,'t.eprot'));
class(prot2.Interfaces(end))             % MUST be hw.YourBackend, not hw.Software
```

> 🔑 **`class(prot2.Interfaces(end))` is the regression test for the whole registration table.** If it comes back `hw.Software`, a registry site is missing — that one line catches the failure that produces no error message.

That final `class(...)` check is the regression test for the registration table above. Exercise explicitly: scalar read/write, array read/write if supported, and trigger pulse behavior for `isTrigger` parameters. EPsych has no formal test suite; add a headless smoke test under `tmp/` following [tmp/smoke_test_teensy_protocol.m](https://github.com/dstolz/epsych2/blob/master/tmp/smoke_test_teensy_protocol.m) (round-trips construction options and parameter metadata through save/load).

## Authoring checklist

- Constructor gathers everything needed to connect; `Connect=false` yields a usable offline object
- `setup_interface()` fills `obj.HW` and `obj.Module`; every `hw.Parameter` has `Module` assigned
- `Type`, `Access`, `Min`, `Max`, `Visible`, `isArray` populated where the backend exposes them
- `mode` round-trips through `hw.DeviceState`; never fabricate `Idle` on a flaky read
- `trigger`/`set_parameter`/`get_parameter` accept names or handles; `get_parameter` preserves order
- `set_parameter` tests `hw.Interface.isStimulusValue` before coercing, so a StimType write cannot throw inside the trial loop
- `close_interface()` idles hardware and releases handles
- `getCreationSpec()` returns a complete `hw.InterfaceSpec`
- **All four registry sites edited; save/load round trip verified**

## See also

- [[Hardware-Abstraction-Layer]] — the contract this implements
- [[Protocol-Internals]] — serialization details and `fromStruct` ordering
- [[Contributing-and-Conventions]] — naming, `vprintf`, error-handling rules
- Repo docs: [hw_Interface_Tutorial.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Interface_Tutorial.md), [hw_Teensy.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Teensy.md), [hw_Bpod.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Bpod.md), [hw_Intan_RHX.md](https://github.com/dstolz/epsych2/blob/master/documentation/hw/hw_Intan_RHX.md)
