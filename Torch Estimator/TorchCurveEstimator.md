# TorchCurveEstimator Class

The `TorchCurveEstimator` class implements a PyTorch-based estimator for the curvature of a Continuum Robot (CR). It is designed for reconstructing the backbone of a CR by requesting from a `Torch Curve Model` the evaluated backbone positions and projecting the resulting 3D curve onto provided image planes.
## Class Overview

### Constructor

#### `__init__(self, curve_model, l, camera_calibration_parameters, n_steps=50, w=0., dist_norm=2, post_step_cb=[], post_epoch_cb=[])`

In the following, `n` will be the number of polynomials used to approximate the each curvature `ux, uy`, and `uz`. It is typically set to the number of segments that make up the CR.

- **Arguments:**
	- `curve_model` (nn.Module): PyTorch model that parameterizes the reconstruction of thecontinuum robot. The model has to be callable with the arc-length as the only argument.
	- `l` (torch.scalar tensor): The length of the continuum robot from the starting position to the tip of the robot.
	- `camera_calibration_parameters` (list of dicts of length n): A list of dictionaries containing camera calibration parameters.
	- `n_steps` (int): Number of intermediate steps to evaluate the reconstructed CR at. Higher values can lead to better solutions but require more computation time.
	- `w` (double): Weighting of the two cost functions (0 for only tracking pixel distances to the CR).
	- `dist_norm` (int): Order of the metric used to penalize distances. Higher values give more cost to large errors.
	- `post_step_cb` (list of callback functions): List of callback functions to be called after one optimizer step. The functions are called in the order of the list and they are passed the `TorchCurveEstimator` object.
	- `post_epoch_cb` (list of callback functions): List of callback functions to be called after each epoch. The functions are called in the order of the list and they are passed the `TorchCurveEstimator` object.

### Methods

#### `get_img_coordinates(self)`

- **Description:** This function projects the computed backbone points of the  Continuum Robot (CR) into the image coordinates of all connected cameras. In other words, it transforms the 3D points representing the CR's backbone into 2D pixel coordinates on the image planes of the cameras.

- **Returns:**
  - A list of pixel coordinates representing the projected points on the image planes of all connected cameras.

- **Usage:**

```python
# Example usage of get_img_coordinates method
estimator = TorchCurveEstimator(...)
image_coordinates = estimator.get_img_coordinates()
```

The get_img_coordinates method takes the 3D backbone points of the CR and performs the transformation to obtain the corresponding 2D pixel coordinates in the image planes of the connected cameras.

#### `reset_diff_states()`

- **Description:** This function resets the difference states, ensuring that the next call of `get_*_diff_idx` will compute the point correspondences again.

- **Usage:**

```python
# Example usage of reset_diff_states method
estimator = TorchCurveEstimator(...)
estimator.reset_diff_states()
```

The reset_diff_states method is used to clear and reset the difference states, allowing the computation of correspondences in the next call to related methods.

#### `get_pixel_diff_idx(self, cr_img_coordinates, img_idx_data)`

- **Description:** This function computes the closest reconstruction pixel index for each pixel on the  Continuum Robot (CR) in image coordinates and returns the index of the closest point along with the corresponding CR points, sorted by the camera index.

- **Arguments:**
  - `cr_img_coordinates` (m-by-2 int): Coordinates of CR pixels in image coordinates.
  - `img_idx_data` (m-by-1 int): Vector containing the index that identifies the image from which each `cr_img_coordinates` entry was taken.

- **Returns:**
  - A tuple containing two elements:
    - `idx_min_dist` (list): A list of indices representing the closest reconstruction pixel index for each CR pixel.
    - `cr_img_coordinates_sorted` (list): A list of arrays containing the CR pixel coordinates, sorted by the camera index.

- **Usage:**

```python
# Example usage of get_pixel_diff_idx method
estimator = TorchCurveEstimator(...)
cr_pixel_coordinates = [...]  # Replace with the CR pixel coordinates
image_indices = [...]  # Replace with the image indices corresponding to each pixel
closest_pixel_indices, sorted_cr_coordinates = estimator.get_pixel_diff_idx(cr_pixel_coordinates, image_indices)
```
The get_pixel_diff_idx function calculates the index of the closest reconstruction pixel for each CR pixel in image coordinates, providing valuable information for various applications, such as tracking and visualization.

#### `pixel_diff(self, cr_img_coordinates, img_idx_data)`

- **Description:** This function computes the distances between each  Continuum Robot (CR) pixel and its closest reconstruction point in image coordinates. It utilizes previously computed correspondences to determine these distances.

- **Arguments:**
  - `cr_img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index that identifies the image from which each point in `cr_img_coordinates` was taken.

- **Returns:**
  - `diffs` (tensor): A tensor containing the distances between each CR pixel and its closest reconstruction point in image coordinates.

- **Usage:**

```python
# Example usage of pixel_diff method
estimator = TorchCurveEstimator(...)
cr_pixel_coordinates = torch.tensor([...])  # Replace with the CR pixel coordinates
image_indices = torch.tensor([...])  # Replace with the image indices corresponding to each pixel
distances = estimator.pixel_diff(cr_pixel_coordinates, image_indices)
```

The pixel_diff function calculates the distances between CR pixels and their closest reconstruction points, which is valuable for evaluating the accuracy of the reconstruction and other analysis tasks.

#### `get_backbone_diff_idx(self, cr_img_coordinates, img_idx_data)`

- **Description:** This function computes, for each backbone point in image coordinates, the index of the closest CR pixel. It establishes correspondences between backbone points and CR pixels, helping to determine the closest CR pixel for each backbone point.

- **Arguments:**
  - `cr_img_coordinates` (m-by-2 int): Coordinates of CR pixels in image coordinates.
  - `img_idx_data` (m-by-1 int): A vector containing the index that identifies the image from which each `cr_img_coordinates` entry was taken.

- **Returns:**
  - A tensor or list containing the indices of the closest CR pixel for each backbone point in image coordinates.

The get_backbone_diff_idx function establishes correspondences between backbone points and CR pixels in image coordinates, providing essential information for various applications, such as point tracking and analysis.


#### `backbone_diff(self, cr_img_coordinates, img_idx_data)`

- **Description:** This function computes the distance of each CR pixel to the closest reconstruction point in image coordinates. It measures the discrepancy between the CR pixel coordinates and the corresponding reconstructed point coordinates.

- **Arguments:**
  - `cr_img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index that identifies the image from which each CR pixel in `cr_img_coordinates` was taken.

- **Returns:**
  - A tensor containing the distances between each CR pixel and its closest reconstruction point in image coordinates.

You can use this function to quantify the differences between the positions of CR pixels and their corresponding reconstructed points, which can be valuable for various analysis and evaluation tasks.

#### `backbone_loss(self, img_coordinates, img_idx_data)`

- **Description:** This function computes the average distance of each backbone point to the corresponding CR pixel in image coordinates. It calculates a measure of the overall discrepancy between the reconstructed backbone points and the corresponding CR pixels.

- **Arguments:**
  - `img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index that identifies the image from which each CR pixel in `img_coordinates` was taken.

- **Returns:**
  - A scalar value representing the average distance between the reconstructed backbone points and the corresponding CR pixels in image coordinates.

You can use this function to quantify the quality of the reconstruction by measuring how closely the reconstructed backbone points match the CR pixel positions. A lower value indicates a better match.

#### `loss(self, img_coordinates, img_idx_data)`

- **Description:** This method computes the combined loss as a weighted sum of two separate cost functions: `pixel_loss` and `backbone_loss`. The weight `w` determines the contribution of each cost function to the overall loss.

- **Arguments:**
  - `img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index of the image from which each point in `img_coordinates` was captured.

- **Returns:**
  - $J = (1-w)\cdot \text{pixel loss} + w\cdot\text{backbone loss}$

If $w \le 0$, the backbone loss is not computed. If $w \ge 1$, the pixel loss is not computed. If $w = 0$, the loss is equal to the pixel loss. If $w = 1$, the loss is equal to the backbone loss.


#### `loss_3d_dist(self, s, pts)`

- **Description:** This function computes the cost function for a labeled set of 3D points with their corresponding arc-lengths. It combines two cost functions: the average distance of the backbone points to the 3D points and the distance of the tip of the CR to the last 3D point. The weight `w` is used to balance the influence of these two components.

- **Arguments:**
  - `s` (m-by-1 tensor): A tensor of (approximated) arc-lengths corresponding to the 3D points.
  - `pts` (m-by-3 tensor): 3D points of the CR that are known.

- **Returns:**
  - A scalar value representing the cost computed based on the given 3D points and their arc-lengths. The cost is a combination of the average distance of the reconstructed backbone points to the 3D points and the distance of the CR's tip to the last 3D point.

You can use this cost function to optimize the parameters of the CR reconstruction in a way that minimizes the discrepancy between the reconstructed backbone and the known 3D points while considering the position of the CR's tip.



#### `fit(self, pixel_list, optimizer=None, n_iter=5, lr=0.2, batch_size=None, repetitions=1, grad_tol=1e-4, scheduler=None)`

- **Description:** This function runs the optimization process based on the provided image coordinates of the Continuum Robot (CR). By default, it uses the Adam optimizer with a small weight decay value (1e-6), utilizes the full dataset for optimization, and resets point correspondences after each gradient descent step.

- **Arguments:**
  - `pixel_list` (list): A list of pixel coordinates corresponding to the CR in each image. The length of this list must match the number of camera calibration parameters.
  - `optimizer` (PyTorch optimizer): An optimizer for the optimization process. It's recommended to use Adam with a small weight decay value (1e-6).
  - `n_iter` (int): The number of epochs, indicating how many times the dataset is used for optimization.
  - `lr` (double): Learn rate for the default optimizer if no optimizer is provided.
  - `batch_size` (int): The number of CR pixels used per Stochastic Gradient Descent (SGD) step. If not specified, the full dataset is used.
  - `repetitions` (int): The number of times the same batch is reused, reducing the need for recalculating point correspondences.
  - `grad_tol` (double): The tolerance on the necessary condition of optimality. If the absolute value of all partial derivatives is below `grad_tol`, the optimization algorithm terminates early.
  - `scheduler` (torch.optim.LRScheduler): This argument can be used to provide a learning-rate scheduler like `ReduceLROnPlateau` to change the learn rate during the optimization. Default: `None`

- **Usage:**

```python
# Example usage of the fit method
estimator = TorchCurveEstimator(...)
pixel_data = [...]  # Replace with the list of pixel coordinates
optimizer = torch.optim.Adam(estimator.parameters(), lr=0.001, weight_decay=1e-6)
estimator.fit(pixel_data, optimizer=optimizer, n_iter=10, batch_size=32, repetitions=2, grad_tol=1e-5)
```

The fit function performs the optimization process based on the provided image coordinates of the CR, allowing you to fine-tune the parameters for accurate reconstruction.
