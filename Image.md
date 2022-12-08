<a id="kangas.datatypes.image"></a>

# kangas.datatypes.image

<a id="kangas.datatypes.image.Image"></a>

## Image Objects

```python
class Image(Asset)
```

An Image asset.

<a id="kangas.datatypes.image.Image.__init__"></a>

#### \_\_init\_\_

```python
def __init__(data=None,
             name=None,
             format="png",
             scale=1.0,
             shape=None,
             colormap=None,
             minmax=None,
             channels="last",
             metadata=None,
             source=None,
             unserialize=False,
             color_order="rgb")
```

Logs the image.

**Arguments**:

- `data` - Required if source not given. data is one of the following:
  - a path (string) to an image
  - a file-like object containing an image
  - a numpy matrix
  - a TensorFlow tensor
  - a PyTorch tensor
  - a list or tuple of values
  - a PIL Image
- `name` - String - Optional. A custom name to be displayed on the dashboard.
  If not provided the filename from the `data` argument will be
  used if it is a path.
- `format` - Optional. String. Default: 'png'. If the data is
  actually something that can be turned into an image, this is the
  format used. Typical values include 'png' and 'jpg'.
- `scale` - Optional. Float. Default: 1.0. If the data is actually
  something that can be turned into an image, this will be the new
  scale of the image.
- `shape` - Optional. Tuple. Default: None. If the data is actually
  something that can be turned into an image, this is the new shape
  of the array. Dimensions are (width, height) or (width, height, colors)
  where `colors` is 3 (RGB) or 1 (grayscale).
- `colormap` - Optional. String. If the data is actually something
  that can be turned into an image, this is the colormap used to
  colorize the matrix.
- `minmax` - Optional. (Number, Number). If the data is actually
  something that can be turned into an image, this is the (min, max)
  used to scale the values. Otherwise, the image is autoscaled between
  (array.min, array.max).
- `channels` - Optional. Default 'last'. If the data is
  actually something that can be turned into an image, this is the
  setting that indicates where the color information is in the format
  of the 2D data. 'last' indicates that the data is in (rows, columns,
  channels) where 'first' indicates (channels, rows, columns).
- `color_order` - Optional. Default 'rgb'. The color order of the incoming
  image data. Only applied when data is an array and color_order is
  "bgr".

<a id="kangas.datatypes.image.Image.to_pil"></a>

#### to\_pil

```python
def to_pil()
```

Return the image as a Python Image Library (PIL) image.

**Example**:

```python
>>> import kangas as kg
>>> image = kg.Image("filename.jpg").to_pil()
>>> image.show()
```

<a id="kangas.datatypes.image.Image.show"></a>

#### show

```python
def show()
```

Show the image.

<a id="kangas.datatypes.image.Image.convert_to_source"></a>

#### convert\_to\_source

```python
def convert_to_source(filename=None)
```

A PNG filename to save the loaded image.

Under development.

<a id="kangas.datatypes.image.Image.add_regions"></a>

#### add\_regions

```python
def add_regions(label, *regions, score=None, **metadata)
```

Add polygon regions to an image.

**Arguments**:

- `label` - (str) the label for the regions
- `regions` - list or tuples of at least 3 points
- `score` - (optional, number) a score associated
  with the region.
  

**Example**:

```python
>>> image = Image()
>>> image.add_regions("car", [(x1, y1), ...], [(x2, y2), ...])
```

<a id="kangas.datatypes.image.Image.add_bounding_boxes"></a>

#### add\_bounding\_boxes

```python
def add_bounding_boxes(label, *boxes, score=None, **metadata)
```

Add bounding boxes to an image.

**Arguments**:

- `label` - (str) the label for the regions
- `boxes` - list or tuples of exactly 2 points (top-left, bottom-right)
- `score` - (optional, number) a score associated
  with the region.
  

**Example**:

```python
>>> image = Image()
>>> box1 = [(x1, y1), (x2, y2)]
>>> box2 = [(x1, y1), (x2, y2)]
>>> image.add_bounding_boxes("Person", box1, box2, ...)
```

<a id="kangas.datatypes.image.Image.add_mask"></a>

#### add\_mask

```python
def add_mask(label, image, **metadata)
```

Add a mask to an image.

Under development.

**Example**:

```python
>>> image = Image()
>>> image.add_mask("attention", Image(MASK))
```

<a id="kangas.datatypes.image.Image.add_annotations"></a>

#### add\_annotations

```python
def add_annotations(text, anchor, *points, score=None, **metadata)
```

Add an annotation to an image.

Under development.

**Example**:

```python
>>> image = Image()
>>> image.add_annotations("Tumors", (50, 50), (100, 100), (200, 200), ...)
```

