

# `Parameter_Update`

### Example: Using `Parameter_Update` with `Parameter_Control`

```matlab
% Assume you already have a grid layout 'layoutMain' in your uifigure
% and a few Parameter_Control objects (for example, pc1, pc2, pc3)

% 1. Create a panel and a Parameter_Update button
panelUpdate = uipanel(layoutMain, Title = 'Update Parameters');
panelUpdate.Layout.Row = 3;
panelUpdate.Layout.Column = 1;

% 2. Create the Parameter_Update object in the panel
paramUpdate = gui.Parameter_Update(panelUpdate);

% 3. Create several Parameter_Control objects to control experiment parameters
p1 = RUNTIME.S.Module.add_parameter('Intensity', 60);
pc1 = gui.Parameter_Control(panelUpdate, p1, Type = 'editfield');
pc1.Text = "Stimulus Intensity (dB):";

p2 = RUNTIME.S.Module.add_parameter('TrialOrder', "Descending");
pc2 = gui.Parameter_Control(panelUpdate, p2, Type = 'dropdown');
pc2.Values = ["Descending","Ascending","Random"];
pc2.Text = "Trial Order:";

p3 = RUNTIME.S.Module.add_parameter('EnableSound', true);
pc3 = gui.Parameter_Control(panelUpdate, p3, Type = 'checkbox');
pc3.Text = "Enable Sound:";

% 4. Link all Parameter_Control objects to the Parameter_Update button
paramUpdate.watchedHandles = [pc1, pc2, pc3];
```

---

### How to Use in Practice

* **What happens:**

  * The `Parameter_Update` button monitors all linked `Parameter_Control` objects (via its `watchedHandles` property).
  * If any parameter value is changed in the GUI and not yet committed, the button becomes active (its color and text change).
  * When you click the button, all modified parameters are committed together (e.g., applied to the next trial or session).

* **Why use this pattern:**

  * **Consistency:** Ensures that parameter changes are only applied at appropriate times (e.g., between trials), not immediately as the user edits.
  * **User Feedback:** Gives clear visual indication that something has changed and needs to be committed.
  * **Batch Updates:** Allows the user to adjust several parameters before applying all changes at once, which is often necessary in behavioral or experimental software.

* **Best practice:**

  * Use `Parameter_Control` for each parameter you want editable in the GUI.
  * Add a single `Parameter_Update` object, and set its `watchedHandles` property to all the relevant controls.
  * Never set parameter values directly; always use the GUI controls and update button to keep everything in sync.


***
### Identity / Handles

| Property   | Description                                                | Example Value                        |
|------------|------------------------------------------------------------|--------------------------------------|
| `Button`   | Underlying `uibutton` object used for updating parameters. | `[1x1 matlab.ui.control.Button]`     |
| `Figure`   | Handle to the containing figure window.                    | `[1x1 matlab.ui.Figure]`             |

### Parameter Tracking

| Property         | Description                                                                | Example Value                |
|------------------|----------------------------------------------------------------------------|------------------------------|
| `watchedHandles` | Array of handles (typically `Parameter_Control` objects) being watched for changes. | `[1x4 Parameter_Control]`    |

### Appearance / Behavior

| Property                | Description                                               | Example Value    |
|-------------------------|-----------------------------------------------------------|------------------|
| `color_needToUpdate`    | Background color for the button when parameters need updating. | `'#98fa98'`      |
| `color_nothingToUpdate` | Background color when all parameters are up-to-date.      | `'#f0f0f0'`      |
| `color_updateImmediately`| Color when "update immediately" mode is activated.       | `'#e28743'`      |
