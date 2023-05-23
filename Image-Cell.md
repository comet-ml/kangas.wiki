The Kangas UI will render an Image Cell when processing a cell with an image datatype. For more on the Kangas image datatype, see here: https://github.com/comet-ml/kangas/wiki/Image

A cell with an image value type will display the image when ungrouped. In grid view, a thumbnail of the image will be displayed. When expanded, the full image will be rendered. If the image was logged to Kangas with annotations, these will automatically be processed and rendered in the expanded view.

## Grid view

![image](https://github.com/comet-ml/kangas/assets/42076840/6a406395-fbfd-48ba-a246-6c7646afc2b6)

## Expanded View

![image](https://github.com/comet-ml/kangas/assets/42076840/e1eff91e-4c77-44a3-8d50-c72e4155f08b)

## Grouped View

When grouped, image cells render the group of images in a gallery view. In the grid view, this gallery is a set of thumbnails:

![image](https://github.com/comet-ml/kangas/assets/42076840/782f7a24-0541-404f-a0f2-fc295f1db4de)

When expanded, the full annotated images are viewable in a scrollable gallery. Transformations and annotations can also be manipulated across the entire group.

![image](https://github.com/comet-ml/kangas/assets/42076840/b49dac4c-8650-4075-b2c1-1abfffac24bf)
