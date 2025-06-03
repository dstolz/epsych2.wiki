### Example for a new software parameter

```
p = RUNTIME.S.Module.add_parameter('RewardDelay', 500);
hRewardDelay = gui.Parameter_Control(layoutTrialControls, p, Type = 'editfield', autoCommit = true);
hRewardDelay.Text = "Reward Delay (ms):";
```

***

## Parameter_Control Properties Reference
### Identity / Handles

| Property     | Description                                                                             | Example Value                              |
|--------------|-----------------------------------------------------------------------------------------|--------------------------------------------|
| `handle`     | Handle to the associated graphics/UI object (auto-assigned by constructor).             | `[1x1 matlab.ui.control.NumericEditField]` |
| `parent`     | Handle to the parent UI container (e.g., panel, grid layout) containing this control.   | `[1x1 uipanel]`                            |
| `container`  | Handle to the layout container holding the control.                                     | `[1x1 uigridlayout]`                       |
| `h_label`    | Handle to the `uilabel` object for this control (if used).                              | `[1x1 matlab.ui.control.Label]`            |
| `h_value`    | Handle to the main input UI object (edit field, dropdown, etc).                         | `[1x1 matlab.ui.control.DropDown]`         |

### Appearance / Behavior

| Property           | Description                                                                   | Example Value                    |
|--------------------|-------------------------------------------------------------------------------|----------------------------------|
| `type`             | Type of GUI control: `'editfield'`, `'dropdown'`, `'checkbox'`, `'toggle'`, `'readonly'` | `'dropdown'`           |
| `Text`             | Label text shown for the control or its label.                                 | `'Set gain (dB):'`               |
| `colorNormal`      | Background color for the control in normal state.                              | `'#f0f0f0'`, `[0.94 0.94 0.94]`  |
| `colorOnUpdate`    | Background color when value is changed by user.                                | `'#00c700'`                      |
| `colorOnUpdateAuto`| Background color when updated automatically (auto-commit).                     | `'#7ad5ff'`                      |
| `colorOnUpdateExternal` | Color shown if updated externally (programmatically).                     | `'#fad85c'`                      |
| `colorOnError`     | Color to show if value entry is invalid or error occurs.                       | `'#e66367'`                      |

### Parameter Data

| Property      | Description                                                               | Example Value                    |
|---------------|---------------------------------------------------------------------------|----------------------------------|
| `Parameter`   | The underlying `hw.Parameter` object this control represents.              | `[1x1 hw.Parameter]`             |
| `Value`       | Current value of the control (syncs with GUI and parameter if `autoCommit`). | `5`, `true`, `'Descending'`   |
| `Values`      | List of allowable values (mainly for dropdowns, etc).                     | `[1 2 3]`, `{'A','B','C'}`       |
| `ValueUpdated`| `true` if current GUI value differs from parameter’s last value.           | `false`                          |
| `autoCommit`  | If `true`, GUI updates immediately commit changes to the underlying parameter. | `true`                       |

### Functionality / Logic

| Property        | Description                                           | Example Value             |
|-----------------|------------------------------------------------------|---------------------------|
| `EvaluatorFcn`  | Function handle to custom value evaluation/validation routine. | `@(obj, event) ...`      |

### Dependent

| Property     | Description                                         | Example Value              |
|--------------|-----------------------------------------------------|----------------------------|
| `Name`       | Name of the parameter (from `Parameter.Name`).      | `'Stimulus Frequency'`     |


***

### Example: `EvaluatorFcn` Using a Custom Function

Suppose you have a function saved as `myCustomValidator.m` somewhere on your MATLAB path:

```matlab
% File: myCustomValidator.m
function [value, success] = myCustomValidator(obj, event)
    % Only allow even integers between 2 and 20
    value = round(event.Value);
    if mod(value, 2) ~= 0 || value < 2 || value > 20
        value = 2;  % Default to 2 if invalid
        success = false;
        % Optionally: show a warning or dialog here
    else
        success = true;
    end
end
```

**Usage in `Parameter_Control`:**

```matlab
% Create parameter and Parameter_Control
p = RUNTIME.S.Module.add_parameter('EvenParameter', 4);
h = gui.Parameter_Control(layoutTrialControls, p, Type = 'editfield');

% Use your custom validator as the EvaluatorFcn
h.EvaluatorFcn = @myCustomValidator;
```

**What happens:**

* If the user enters `9`, the value is reset to `2` (not allowed; must be even).
* If the user enters `18`, the value is accepted.
* If the user enters `25`, it’s clamped to `2` and marked unsuccessful.

The function needs to be located on the MATLAB's path.
