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
