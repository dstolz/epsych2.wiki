## SlidingWindowPerformancePlot Class

Computes and plots cumulative trial performance metrics (such as d-prime, hit rate, false alarm rate, or bias).


### Overview

The `SlidingWindowPerformancePlot` class creates a live-updating line plot in a MATLAB axes, showing key performance measures over blocks (windows) of trials. It connects to a psychophysics object and automatically updates as new data arrive.


### Properties

**Configurable Properties**
- `psychObj`: Reference to the main psychophysics object providing trial data.
- `plotType`: Which metric to plot. One of `"dPrime"`, `"HitRate"`, `"FARate"`, or `"Bias"`. Default: `"dPrime"`.
- `palettename`: Name of the color palette for the plot. Default: `"gem12"`.
- `MarkerSize`: Size of markers in the plot. Default: `10`.
- `Marker`: Marker symbol (e.g., `'.'`, `'o'`). Default: `'.'`.
- `LineStyle`: Line style for the plot (e.g., `'-'`, `'--'`). Default: `'-'`.
- `LineWidth`: Width of plot lines. Default: `1.5`.

**Read-only/Calculated Properties**
- `hAxes`: Handle to the axes used for plotting.
- `hLines`: Handle(s) to the line objects in the plot.
- `Data`: Internal data structure for plotting.
- `hl_NewData`: Listener for trial data update events.
- `plotValues`: Unique stimulus values currently plotted.
- `trialBits`: Logical matrix of bitmask outcomes for trials.
- `N`: Struct with counts for each outcome per window/value (stimulus, hit, catch, false alarm, values, trial index).
- `Rate`: Struct with hit rate and false alarm rate per window/value.
- `dPrime`: D-prime value(s) per window/value.
- `Bias`: Bias value(s) per window/value.

---

### Key Methods

- **Constructor:**  
  `obj = SlidingWindowPerformancePlot(pObj, ax)`  
  Creates the plot in the specified axes (`ax`) and links it to a psychophysics object (`pObj`).

- **compute:**  
  Calculates hit rates, false alarm rates, d-prime, and bias for each window.

- **plot:**  
  Draws the selected metric (`plotType`) as a function of trial index.

- **update:**  
  Updates the plot after new data is available.

- **setup_plot:**  
  Initializes axes, line objects, and applies color palettes and labels.


### Example Usage

```matlab
% Suppose you have a psychophysics object 'P' and an axes 'ax'
swPlot = gui.SlidingWindowPerformancePlot(P, ax);


% The plot will update automatically as new trials are added.
````


### Workflow

1. **Create** the plot object with a reference to your psychophysics data and a target axes.
2. **Configure** display options (`plotType`, `Marker`, etc.) as desired.
3. **View** the figure as it updates in real time, displaying your chosen metric over trial windows.


### When to Use

Use the `SlidingWindowPerformancePlot` class when you want to **visualize changes in behavioral performance** (such as d-prime, hit rate, or bias) across trials in a psychophysical or neuroscience experiment.


**Summary:**
`SlidingWindowPerformancePlot` is a drop-in GUI element for live tracking and visualization of behavioral performance over time using a sliding trial window.
