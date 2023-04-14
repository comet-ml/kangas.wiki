<a id="kangas.datatypes.embedding"></a>

# kangas.datatypes.embedding

<a id="kangas.datatypes.embedding.Embedding"></a>

## Embedding Objects

```python
class Embedding(Asset)
```

An Embedding asset.

<a id="kangas.datatypes.embedding.Embedding.__init__"></a>

#### \_\_init\_\_

```python
def __init__(embedding=None,
             label=None,
             projection="pca",
             include=True,
             file_name=None,
             metadata=None,
             source=None,
             unserialize=False)
```

Create an embedding vector.

**Arguments**:

- `embedding` - a vector (list of numbers)
- `label` - (str) a label that provides the color of this embedding's point
- `projection` - (str) the type of projection either 'pca' or 't-sne'
- `include` - (bool) whether to include this vector when determining the
  projection. Useful if you want to see one part of the datagrid in
  the project of another.
  

**Example**:

  
```python
>>> import kangas as kg
>>> dg = kg.DataGrid()
>>> for row in rows:
>>>     target = row[0]
>>>     kg.append([kg.Embedding(row[1:], label=target)])
>>> dg.save("embeddings.datagrid")
```

