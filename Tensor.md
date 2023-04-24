<a id="kangas.datatypes.tensor"></a>

# kangas.datatypes.tensor

<a id="kangas.datatypes.tensor.Tensor"></a>

## Tensor Objects

```python
class Tensor(Asset)
```

A Tensor asset.

<a id="kangas.datatypes.tensor.Tensor.__init__"></a>

#### \_\_init\_\_

```python
def __init__(tensor=None, metadata=None, unserialize=False)
```

Create a tensor asset.

**Arguments**:

- `tensor` - a tensor (possibly-nested list of numbers)
  

**Example**:

  
```python
>>> import kangas as kg
>>> dg = kg.DataGrid()
>>> for row in rows:
>>>     tensor = row[0]
>>>     kg.append([kg.Tensor(tensor)])
>>> dg.save("tensors.datagrid")
```

