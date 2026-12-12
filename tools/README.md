# tools

Helper modules for PHYS 159.

- `data_entry.py`: a spreadsheet interface for entering lab data in Jupyter (described below).
- `phys159_functions.py`: helper functions for the PHYS 159 lab notebooks.

Students get these files through the course's nbgitpuller links, so an update
pushed here reaches them the next time they click a link (then restart the
notebook's kernel). `install_phys159_open_jupyter.ipynb` writes a one-line
`phys159_tools.pth` file into each student's user site-packages folder that
points at this folder, so any notebook can `import data_entry` and
`from phys159_functions import *`.

## data_entry.py

A spreadsheet interface for data entry in Python/Jupyter, for use in the PHYS 159 labs.
It is adapted from the [`data-entry2`](https://pypi.org/project/data-entry2/) package
(originally written for PHYS 119).

Requires: `ipydatagrid`

### Getting started

```python
import data_entry

data_entry.sheet("name")
```

This creates or loads `name.csv` and presents it as a "live" spreadsheet-like
interface. The sheet is for data entry only: no calculations are possible in the
spreadsheet itself. Do your analysis in the notebook cells that follow.

### Entering data

- To edit a cell, click it and start typing. To edit the current value, try
  double-clicking (it doesn't always take, so you may need a few tries), or click
  and press F2.
- After editing a cell, Enter moves to the next cell down. Tab moves to the next
  cell to the right, and Shift+Tab moves left.
- Simple expressions can be evaluated, for example `=1+3/np.sqrt(3)`.
- Copy and paste only work for single cells.
- Put a `#` in front of a row to comment it out.
- Put a `$` in front of a column name to comment out the column (useful for
  non-numeric columns).

### Add Row and Add Column

Add Row and Add Column do what they claim. To *remove* unwanted empty rows and
columns, just re-run the cell that sets up the sheet: empty rows and columns are
deleted.

### Generate Vectors

Generate Vectors creates a NumPy array for each non-commented column, so you can
use your data in the notebook. Two pandas data frames are also created:

- `self.df` contains just the data in the vectors.
- `self.fdf` contains everything in the whole table, as strings.

### Copying a sheet

To take a snapshot of a current sheet and start a new one:

```python
data_entry.sheet_copy("old", "new")
```

If `new.csv` exists, it is loaded. If not, `old.csv` is copied to `new.csv`.

### Column headers, sorting and filters

There is a top row of cell headers that lets you adjust column widths, and also
filter and sort. You usually don't want to sort or filter your data. If you do,
you can always restore the correct order by sorting the key column in ascending
order (there are some extra spaces in front of the Variable and Units row
headers to make that work).

### Backups

To help avoid disastrous data loss, every time Generate Vectors is pressed a
snapshot of the current sheet is saved in `csv_backups` (as long as it differs
from the most recent backup). You can look around in there, copy a backup,
rename it and move it up to where the notebook can use it.

### Displaying all sheets

To output all sheets created in the notebook:

```python
data_entry.display_sheets()
```

### Known issues

The sheet only renders when the notebook is exported if
**Settings > Auto Save Widget State** is turned on. Turn this on before you
export or submit your notebook.

## phys159_functions.py

Beginner-friendly measurement, uncertainty and plotting helpers for the UBC
PHYS 159 lab course. The functions are written for students who are new to Python:
mistakes produce a plain-language message in red rather than a traceback,
and every function explains itself through `help()`.

### Functions

| Function | Returns |
|---|---|
| `t_score(x1, dx1, x2, dx2)` | the t'-score comparing two measurements |
| `mean(data)` | the mean of a set of measurements |
| `standard_deviation(data)` | the standard deviation of a set of repeated measurements |
| `standard_unc_of_mean(data)` | the standard uncertainty of the mean |
| `plot_data(x, y, dy, ...)` | a plot of data with error bars; with `m` and `b`, a straight-line model, and with `residuals=True`, the residuals underneath |
| `plot_residuals(x, y, dy, m, b, ...)` | the same as `plot_data(..., residuals=True)` |
| `autofit(x, y, dy, ...)` | the best-fit straight line (minimum chi-squared), plotted with its residuals; $m \pm \delta m$, $b \pm \delta b$ and the reduced chi-squared in the legend and printed under the plot, and kept as `autofit1`, `autofit2`, ... (`.m`, `.dm`, `.b`, `.db`, `.chi2`); with `pick=True`, points can be left out of the fit by clicking them or in a table (`.excluded`) |
| `manual_fit(x, y, dy, ...)` | an interactive fit in the notebook: sliders and number boxes for `m` and `b`, with the residuals updating live |

### Use in a notebook

```python
from phys159_functions import *

t_score(10, 2, 12, 3)                   # 0.5547
mean([10.1, 10.3, 9.8])                 # 10.07
standard_deviation([10.1, 10.3, 9.8])   # 0.2517
standard_unc_of_mean([10.1, 10.3, 9.8]) # 0.1453

help(t_score)                           # call signature and examples

plot_data(x=DxVec, y=FVec, dy=dFVec, m=2.1, b=0, residuals=True,
          title="Hooke's law", x_label=r"Compression $\Delta x$ (m)",
          y_label="Force (N)")
manual_fit(DxVec, FVec, dFVec)         # then manual_fit1.m, manual_fit1.b
autofit(DxVec, FVec, dFVec)            # then autofit1.m, autofit1.dm, ...
autofit(DxVec, FVec, dFVec, pick=True) # click points to leave them out
```

That import also brings in `np`, as a backup for a notebook whose own
`import numpy as np` is missing. Lab notebooks should still carry that
import: it is what students are taught, and it is what makes their code work
outside the course. Both names refer to the same module, so having both costs
nothing, and a student who rebinds `np` in their notebook cannot affect these
functions.

### Design notes

- A **warning** appears as an amber block labelled `Warning:`. The
  calculation carries on and the result is still returned, because the values
  might be right.
- An **error** appears as a red block labelled `ERROR:` and stops the cell, by
  raising `Phys119Error` (the class keeps its original name in the code).
- Both blocks borrow Jupyter's own colour variables, so they sit in the
  colours the notebook already uses for machine output, and they are flat and
  square cornered rather than rounded with a left bar. Course notebooks use
  the rounded left-bar style for authored callouts, and the two should not
  look alike. Nothing further down the notebook runs on a result that was
  never produced. In a notebook the student sees the box and no traceback.
- Outside a notebook, both fall back to plain text on stderr, and the
  exception behaves like any other Python exception, which is what makes the
  test suite straightforward.
- Calling a function with the wrong number of arguments shows the usage line
  and a pointer to `help()`.
- Values come back as plain Python floats, so students see a clean number
  rather than `np.float64(...)`.
- Axis labels default to the variable names typed in the call, and titles
  and labels accept LaTeX between `$` signs. A LaTeX mistake gets a short
  message naming the label, rather than matplotlib's long error.
- `manual_fit` remembers each fit beside the notebook, so re-running the
  cell, even after a restart, brings the line back where it was left.
  `autofit` remembers the points left out in the same way.

### Credit

`phys159_functions` was derived from
[`phys119_functions`](https://github.com/phys119/phys119_functions), which was
developed by Joss Ives for UBC Physics Labs, in collaboration with Claude
(Anthropic), 2026.

`standard_deviation` and `standard_unc_of_mean` are adapted from functions
developed by Rebeckah Fussell for Cornell Physics Labs.

MIT licensed. See [LICENSE-phys159_functions](LICENSE-phys159_functions).
