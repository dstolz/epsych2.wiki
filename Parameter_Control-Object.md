### Example for a new software parameter

```
p = RUNTIME.S.Module.add_parameter('RewardDelay', 500);
hRewardDelay = gui.Parameter_Control(layoutTrialControls, p, Type = 'editfield', autoCommit = true);
hRewardDelay.Text = "Reward Delay (ms):";
```

***

## Parameter_Control Properties Reference
| Property                 | Description                                                                             | Example Value                              |
|--------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------|

| **Identity / Handles**   |                                                                                         |                                            |
|--------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------|
| `handle`                 | Handle to the associated graphics/UI object (auto-assigned by constructor).             | `[1x1 matlab.ui.control.NumericEditField]` |
| `parent`                 | Handle to the parent UI container (e.g., panel, grid layout) containing this control.   | `[1x1 uipanel]`                            |
| `container`              | Handle to the layout container holding the control.                                     | `[1x1 uigridlayout]`                       |
| `h_label`                | Handle to the `uilabel` object for this control (if used).                             | `[1x1 matlab.ui.control.Label]`            |
| `h_value`                | Handle to the main input UI object (edit field, dropdown, etc).                        | `[1x1 matlab.ui.control.DropDown]`         |

| **Appearance / Behavior**|                                                                                         |                                            |
|--------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------|
| `type`                   | Type of GUI control: `'editfield'`, `'dropdown'`, `'checkbox'`, `'toggle'`, `'readonly'`| `'dropdown'`                               |
| `Text`                   | Label text shown for the control or its label.                                          | `'Set gain (dB):'`                         |
| `colorNormal`            | Background color for the control in normal state.                                       | `'#f0f0f0'`, `[0.94 0.94 0.94]`            |
| `colorOnUpdate`          | Background color when value is changed by user.                                         | `'#00c700'`                                |
| `colorOnUpdateAuto`      | Background color when updated automatically (auto-commit).                              | `'#7ad5ff'`                                |
| `colorOnUpdateExternal`  | Color shown if updated externally (programmatically).                                   | `'#fad85c'`                                |
| `colorOnError`           | Color to show if value entry is invalid or error occurs.                                | `'#e66367'`                                |

| **Parameter Data**       |                                                                                         |                                            |
|--------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------|
| `Parameter`              | The underlying `hw.Parameter` object this control represents.                           | `[1x1 hw.Parameter]`                       |
| `Value`                  | Current value of the control (syncs with GUI and parameter if `autoCommit`).            | `5`, `true`, `'Descending'`                |
| `Values`                 | List of allowable values (mainly for dropdowns, etc).                                   | `[1 2 3]`, `{'A','B','C'}`                 |
| `ValueUpdated`           | `true` if current GUI value differs from parameter’s last value.                        | `false`                                    |
| `autoCommit`             | If `true`, GUI updates immediately commit changes to the underlying parameter.           | `true`                                     |

| **Functionality / Logic**|                                                                                         |                                            |
|--------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------|
| `EvaluatorFcn`           | Function handle to custom value evaluation/validation routine.                          | `@(obj, event) ...`                        |

| **Dependent**            |                                                                                         |                                            |
|--------------------------|-----------------------------------------------------------------------------------------|--------------------------------------------|
| `Name` *(Dependent)*     | Name of the parameter (from `Parameter.Name`).                                          | `'Stimulus Frequency'`                     |


