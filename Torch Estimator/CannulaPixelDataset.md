# CannulaPixelDataset Class

The `CannulaPixelDataset` class represents a dataset of pixel positions that correspond to a Curved Tube Cannula Reconstruction (CTCR) task. It is designed to store pixel positions along with their corresponding camera indices.

## Class Overview

### Constructor

```python
def __init__(self, p_list)
```

- **Arguments**:
	- `p_list` (list): A list containing pixel positions for different cameras. Has to be in the order corresponding to the camera calibration matrices provided to the `TorchCurvatureEstimator` object.
	
- **Properties**:
	- `p` (m-by-2 tensor): A tensor of pixel positions.
	- `img_idx` (m-by-1 tensor): A tensor containing the index of the corresponding camera for each pixel position.
	
- **Methods**:
	- __len__(self): Returns the total number of pixel positions in the dataset.
	- __getitem__(self, idx): Retrieves a specific pixel position and its corresponding camera index from the dataset.

## Examples
### Create a list of pixel positions
```python
pixel_positions = [
    # List of pixel positions for camera 0
    np.array([[x0, y0], [x1, y1], ...]),
    # List of pixel positions for camera 1
    np.array([[x0, y0], [x1, y1], ...]),
    # ...
]
```

### Create an instance of CannulaPixelDataset
```python
dataset = CannulaPixelDataset(pixel_positions)
```
