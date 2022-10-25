For the following examples, `dg` is assumed to be a Kangas DataGrid.

```python
import kangas as kg

dg = kg.DataGrid(name="A Meaningful Name", ...)
```

Make sure you call `dg.save()` when you are done constructing your DataGrid. And make sure you give the DataGrid a name. Otherwise, it will be saved in your temporary directory.

For more details, see [DataGrid()](https://github.com/comet-ml/kangas/wiki/DataGrid#datagrid)

## Overview

You can imagine Kangas DataGrid's operating as a list of lists, or a list of dicts. 

Of special note is that adding rows and changing the DataGrid is quick and easy while it is in memory. However, after saving a DataGrid, altering it is much more expensive. In some circumstances, it may be easier to re-create the DataGrid from scratch, rather than attempting to add rows after it has been saved.

## Appending Data

For in-memory DataGrid's, you can easily add rows via the DataGrid.append() or DataGrid.extend() methods.

You can append a row using a list or position-oriented data:

```python
dg.append([value1, value2, value3, ...])
```

Or you can append a row using a dictionary of keyword-oriented data, where each keyword is a column name:

```python
dg.append({"column a": value_a, "column b": value_b, "column c": value_c, ...})
```

Likewise, you can extend a DataGrid with multiple rows at once:

```python
dg.extend([
    [value1_1, value1_2, value1_3, ...],
    [value2_1, value2_2, value2_3, ...],
])
```

Or you can extend with many rows using a dictionary of keyword-oriented data, where each keyword is a column name:

```python
dg.extend([
    {"column a": value1_a, "column b": value1_b, "column c": value1_c, ...},
    {"column a": value2_a, "column b": value2_b, "column c": value2_c, ...},
)
```
Note that for DataGrid's on disk (after `DataGrid.save()`) you are restricted to using `DataGrid.extend()` as this is such an expensive procedure.

## Appending columns

Before saving your DataGrid, you may add additional columns:

```python
dg.append_column("column name", [row1_value, row2_value, row3_value, ...])
```
or:

```python
dg.append_columns(
    ["column 1 name", "column 2 name"], 
    [
        [row1_value1, row1_value1, row1_value1, ...],
        [row2_value1, row2_value2, row2_value3, ...],
    ]
)
```

Note that the number of row values must exactly match the number of rows in the DataGrid.

## Removing rows

After reading or constructing, you can remove rows using the `DataGrid.pop(INDEX)` method:

```python
dg.pop(0)
```

The `INDEX` is a zero-based integer.

For additional information see:
* [DataGrid.append()](https://github.com/comet-ml/kangas/wiki/DataGrid#append)
* [DataGrid.extend()](https://github.com/comet-ml/kangas/wiki/DataGrid#extend)
* [DataGrid.pop()](https://github.com/comet-ml/kangas/wiki/DataGrid#pop)