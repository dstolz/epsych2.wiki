## History Class

Displays and updates a trial-by-trial history table for behavioral sessions.

### Overview

The `History` class creates a live-updating GUI table showing trial outcomes, timestamps, responses, and selected parameters from a linked psychophysics experiment object. The table updates automatically as new trials are collected and can color rows by outcome for quick visual scanning.

***


### Key Methods

- **Constructor:**  
  `h = gui.History(pObj, container)`  
  Creates a history table in the specified container and links to the psychophysics object.

- **update:**  
  Refreshes table data from the experiment as new trials are collected.

- **set.psychObj:**  
  Changes the linked psychophysics object and triggers an update.



### Example Usage

```matlab
% Suppose you have a psychophysics object "P" and a panel "myPanel"
histTable = gui.History(P, myPanel);

% Show only specific fields in the history table:
histTable.ParametersOfInterest = {'Depth', 'TrialType', 'Reminder'};

% The table updates automatically as new trials are collected.
````



### Typical Workflow

* Create a `gui.History` object in your main GUI or a panel, passing in the psychophysics object and a container.
* Optionally set `ParametersOfInterest` to control which columns appear.
* The table will automatically display trial timestamps, response labels, and selected parameter columns, updating after every new trial.


### When to Use

Use `History` whenever you want a scrolling display of trial-by-trial outcomes, responses, and parameters during an experiment.


**Summary:**
The `History` class is an auto-updating trial log for experimental GUIs—ideal for monitoring and quick assessment of session progress.


***
### Properties

#### Identity & Configuration

| Property               | Description                                               | Example Value             |
|------------------------|-----------------------------------------------------------|---------------------------|
| `psychObj`             | Linked psychophysics object (source of trial data).       | `[1x1 psychophysics]`     |
| `ParametersOfInterest` | Cell array of field names to display in the table.        | `{'Depth','TrialType'}`   |

#### UI Handles

| Property     | Description                                 | Example Value                        |
|--------------|---------------------------------------------|--------------------------------------|
| `TableH`     | Handle to the `uitable` displaying data.    | `[1x1 matlab.ui.control.Table]`      |
| `ContainerH` | Handle to the containing figure or panel.   | `[1x1 uipanel]` or `[1x1 figure]`    |

#### Data and Info

| Property | Description                         | Example Value     |
|----------|-------------------------------------|------------------|
| `Data`   | Data formatted for table display.   | Table cell array |
| `Info`   | Metadata for table (e.g. trial IDs) | Structure        |

#### Listeners

| Property     | Description                                 | Example Value            |
|--------------|---------------------------------------------|--------------------------|
| `hl_NewData` | Listener for new trial data; triggers update| `[1x1 event.listener]`   |

