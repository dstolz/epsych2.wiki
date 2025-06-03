

### How and When to Use

* **Purpose:**
  The `Software` module, despite inheriting from the hardware abstraction (`hw.Interface`) allows for software parameters to be used in the same way as hardware parameters.

* **How:**

  * Instantiate with parameter names and values.
  * Access and update experiment parameters through `Module`.
  * Use `.set_parameter()` to safely update experiment settings (updates `hw.Parameter` objects).
  * Use the `mode` property to change or listen for state changes (e.g., for trial control, automation).

* **Integration:**
  This class is often the foundation for experiment GUIs, linking `Parameter_Control` GUIs to actual experiment logic, and is referenced via the global `RUNTIME.S`.

### Example: Creating and Using a `Software` Object

```matlab
% Create parameter names and initial values
paramNames = {'Gain', 'StimulusFrequency', 'EnableSound'};
initialVals = {2.5, 1000, true};

% Create a Software object for your experiment
S = hw.Software(paramNames, initialVals);

% Add a new parameter via Module
P = hw.Parameter(S);
P.Name = 'NewParameter';
P.Value = 42;
S.Module.Parameters(end+1) = P;

% Set a parameter's value
S.set_parameter('Gain', 5);

% Access hardware and module
hwInterface = S.HW;
moduleObj = S.Module;

% Listen to mode changes
addlistener(S, 'mode', @(src, evt) disp('Mode changed!'));
```

***

# Class Properties

### Identity / Handles

| Property   | Description                                          | Example Value           |
|------------|------------------------------------------------------|-------------------------|
| `HW`       | The associated hardware interface or object.         | `[1x1 hw.Interface]`    |
| `Module`   | The `hw.Module` instance that contains parameters.   | `[1x1 hw.Module]`       |

### Configuration & Behavior

| Property   | Description                                                        | Example Value  |
|------------|--------------------------------------------------------------------|---------------|
| `mode`     | Current mode/state of the software interface (observable property).| `1`           |
| `Type`     | Constant identifying the class type as `'Software'`.               | `'Software'`  |
