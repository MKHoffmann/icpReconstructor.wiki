# TorchCurvatureEstimator Class

The `TorchCurvatureEstimator` class implements a PyTorch-based estimator for the curvature of a CTCR. It is designed for reconstructing the backbone of a Concentric Tube Continuum Robot (CTCR) by integrating the Serret-Frenet formulas and projecting the resulting 3D curve onto provided images. This class allows for parameterization of the curvature and various customization options.
The `TorchCurvatureEstimator` class inherits from `torch.nn.Module`, so it can be treated like neural networks in standard PyTorch, allowing the optimization using all the tools PyTorch provides. This includes saving and loading, optimizers like ADAM, or learning rate schedulers.

## Class Overview

### Constructor

```python
def __init__(self, l, camera_calibration_parameters, p0=torch.zeros(3, 1), p0_parametric=False, R0=torch.eye(3, 3), R0_parametric=False, ux=None,
             uy=None, uz=None, optimize=[True, True, False], n_steps=50, w=0., method='midpoint', dist_norm=2, continuous_u=[False, False, True], random_init=[False]*3):
```

In the following, `n` will be the number of polynomials used to approximate the each curvature `ux, uy`, and `uz`. It is typically set to be the number of tubes that make up the CTCR.

- **Arguments:**
	- `l` (n-by-1 tensor): List of lengths corresponding to the polynomials used for curvature estimation.
	- `camera_calibration_parameters` (list of dicts of length n): A list of dictionaries containing camera calibration parameters.
	- `p0` (3-by-1 tensor): Initial 3D point where the CTCR exits the actuation unit in world coordinates.
	- `p0_parametric` (boolean): If True, the initial position p0 is estimated as well.
	- `R0` (3-by-3 or 4-by-1 tensor): Initial orientation of the exiting CTCR. Can be a 3x3 matrix from SO(3) or, if R0_parametric is True, a tensor of shape (4,). The matrix can be parametrized using quaternions.
	- `R0_parametric` (boolean): If True, the initial orientation R0 is estimated as well.
	- `ux, uy, uz` (n-by-4 tensor or TorchCurvature): Initial guesses for the parameters of the curvature functions for the x, y, and z curvatures. If set to None, they are either initialized as 0s or uniformly distributed between -5 and 5 if random_init is True.
	- `optimize` (list of booleans): List of booleans indicating whether to optimize the corresponding curvature components [ux, uy, uz].
	- `n_steps` (int): Number of intermediate steps to evaluate the reconstructed CTCR at. Higher values can lead to better solutions but require more computation time.
	- `w` (double): Weighting of the two cost functions (0 for only tracking pixel distances to the CTCR).
	- `method` (str): Integration method for reconstruction, such as "midpoint" or others.
	- `dist_norm` (int): Order of the metric used to penalize distances. Higher values give more cost to large errors.
	- `continuous_u` (list of 3 booleans): If True and `u*` is not of type TorchCurvature, the corresponding curvature `[ux, uy, uz]` is enforced to be continuous.
	- `random_init` (list of 3 booleans): If True and `u*` is not of type TorchCurvature, the corresponding curvature `[ux, uy, uz]` is randomly initialized.

### Inheritance

- `nn.Module`: Inherited from PyTorch's neural network module, allowing the use of PyTorch's automatic differentiation and optimization capabilities.

### Methods

#### `set_funs(self)`

- **Description:** This method fills the curvature function handles and should be called after each optimizer step.

- **Arguments:**
  - None.

The `set_funs` method is responsible for setting up the curvature function handles for different components (ux, uy, uz) based on the current state of the estimator.

#### `u_hat(self, s)`

- **Description:** This function transforms a parameterized curvature function to the necessary skew-symmetric matrix representation. It calculates the skew-symmetric matrix corresponding to the curvature at a given arclength `s` along the reconstructed 3D curve.

- **Arguments:**
  - `s` (float): The arclength parameter value at which to calculate the skew-symmetric matrix.

- **Returns:**
  - - `curvature_mat` (3-by-3 tensor): The skew-symmetric matrix containing the curvature functions at the arc-length `s`.
The u_hat method transforms the parameterized curvature into a skew-symmetric matrix representation based on the arclength s along the reconstructed 3D curve.

#### `integrate(self, s_val=None)`

- **Description:** This function computes the solution of the integration process to obtain the 3D curve of the CTCR. Integration is performed only if the previous curvature parameters have changed or if the integration scheme has changed.

- **Arguments:**
  - `self` (CannulaTorchCurvatureEstimator): The calling `CannulaTorchCurvatureEstimator` object.
  - `s_val` (tensor, optional): If values for the arclength are given, the integration scheme is evaluated at these points instead of the ones used in the original integration.

- **Returns:**
  - If `s_val` is `None`, the function returns the solution of the integration process, representing the 3D curve of the CTCR as a tensor. If `s_val` is provided, it returns the solution evaluated at the specified arclength points.

The integrate method computes the 3D curve of the cannula using an integration scheme. It performs the integration only if there have been changes in curvature parameters or the integration scheme itself. You can optionally specify arclength values for which to evaluate the solution.


#### `forward(self, s, x)`


- **Description:** This function represents the right-hand side of the Frenet-Serret ordinary differential equation (ODE). It computes the rate of change of the state vector `x` at a given arclength `s`.

- **Arguments:**
  - `s` (float): The current value of the arclength.
  - `x` (12-by-1 float tensor): The current state vector `x = [p, R]`, where `p` is a 3D point and `R` is a 3x3 rotation matrix.

- **Returns:**
  - A 12-by-1 float tensor representing the rate of change of the state vector `x` at the specified arclength `s`. The first 3 elements are the derivatives of position `p`, and the remaining 9 elements represent the derivatives of the rotation matrix `R`.

- **Usage:**
```python
	estimator = CannulaTorchCurvatureEstimator(...)
	dxds = estimator(s_val=torch.linspace(0, 1, 100))
```

This method describes the Frenet-Serret ODE, which governs the evolution of the CTCR's position and orientation along the curve as a function of arc-length `s`.


#### `get_img_coordinates(self)`

- **Description:** This function projects the computed backbone points of the Concentric Tube Continuum Robot (CTCR) into the image coordinates of all connected cameras. In other words, it transforms the 3D points representing the CTCR's backbone into 2D pixel coordinates on the image planes of the cameras.

- **Returns:**
  - A list of pixel coordinates representing the projected points on the image planes of all connected cameras.

- **Usage:**

```python
# Example usage of get_img_coordinates method
estimator = CannulaTorchCurvatureEstimator(...)
image_coordinates = estimator.get_img_coordinates()
```

The get_img_coordinates method takes the 3D backbone points of the CTCR and performs the transformation to obtain the corresponding 2D pixel coordinates in the image planes of the connected cameras.

#### `reset_diff_states()`

- **Description:** This function resets the difference states, ensuring that the next call of `get_*_diff_idx` will compute the point correspondences again.

- **Usage:**

```python
# Example usage of reset_diff_states method
estimator = CannulaTorchCurvatureEstimator(...)
estimator.reset_diff_states()
```

The reset_diff_states method is used to clear and reset the difference states, allowing the computation of correspondences in the next call to related methods.

#### `get_pixel_diff_idx(self, ctcr_img_coordinates, img_idx_data)`

- **Description:** This function computes the closest reconstruction pixel index for each pixel on the Concentric Tube Continuum Robot (CTCR) in image coordinates and returns the index of the closest point along with the corresponding CTCR points, sorted by the camera index.

- **Arguments:**
  - `ctcr_img_coordinates` (m-by-2 int): Coordinates of CTCR pixels in image coordinates.
  - `img_idx_data` (m-by-1 int): Vector containing the index that identifies the image from which each `ctcr_img_coordinates` entry was taken.

- **Returns:**
  - A tuple containing two elements:
    - `idx_min_dist` (list): A list of indices representing the closest reconstruction pixel index for each CTCR pixel.
    - `ctcr_img_coordinates_sorted` (list): A list of arrays containing the CTCR pixel coordinates, sorted by the camera index.

- **Usage:**

```python
# Example usage of get_pixel_diff_idx method
estimator = CannulaTorchCurvatureEstimator(...)
ctcr_pixel_coordinates = [...]  # Replace with the CTCR pixel coordinates
image_indices = [...]  # Replace with the image indices corresponding to each pixel
closest_pixel_indices, sorted_ctcr_coordinates = estimator.get_pixel_diff_idx(ctcr_pixel_coordinates, image_indices)
```
The get_pixel_diff_idx function calculates the index of the closest reconstruction pixel for each CTCR pixel in image coordinates, providing valuable information for various applications, such as tracking and visualization.

#### `pixel_diff(self, ctcr_img_coordinates, img_idx_data)`

- **Description:** This function computes the distances between each Concentric Tube Continuum Robot (CTCR) pixel and its closest reconstruction point in image coordinates. It utilizes previously computed correspondences to determine these distances.

- **Arguments:**
  - `ctcr_img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CTCR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index that identifies the image from which each point in `ctcr_img_coordinates` was taken.

- **Returns:**
  - `diffs` (tensor): A tensor containing the distances between each CTCR pixel and its closest reconstruction point in image coordinates.

- **Usage:**

```python
# Example usage of pixel_diff method
estimator = CannulaTorchCurvatureEstimator(...)
ctcr_pixel_coordinates = torch.tensor([...])  # Replace with the CTCR pixel coordinates
image_indices = torch.tensor([...])  # Replace with the image indices corresponding to each pixel
distances = estimator.pixel_diff(ctcr_pixel_coordinates, image_indices)
```

The pixel_diff function calculates the distances between CTCR pixels and their closest reconstruction points, which is valuable for evaluating the accuracy of the reconstruction and other analysis tasks.

#### `get_backbone_diff_idx(self, ctcr_img_coordinates, img_idx_data)`

- **Description:** This function computes, for each backbone point in image coordinates, the index of the closest CTCR pixel. It establishes correspondences between backbone points and CTCR pixels, helping to determine the closest CTCR pixel for each backbone point.

- **Arguments:**
  - `ctcr_img_coordinates` (m-by-2 int): Coordinates of CTCR pixels in image coordinates.
  - `img_idx_data` (m-by-1 int): A vector containing the index that identifies the image from which each `ctcr_img_coordinates` entry was taken.

- **Returns:**
  - A tensor or list containing the indices of the closest CTCR pixel for each backbone point in image coordinates.

The get_backbone_diff_idx function establishes correspondences between backbone points and CTCR pixels in image coordinates, providing essential information for various applications, such as point tracking and analysis.


#### `backbone_diff(self, ctcr_img_coordinates, img_idx_data)`

- **Description:** This function computes the distance of each CTCR pixel to the closest reconstruction point in image coordinates. It measures the discrepancy between the CTCR pixel coordinates and the corresponding reconstructed point coordinates.

- **Arguments:**
  - `ctcr_img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CTCR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index that identifies the image from which each CTCR pixel in `ctcr_img_coordinates` was taken.

- **Returns:**
  - A tensor containing the distances between each CTCR pixel and its closest reconstruction point in image coordinates.

You can use this function to quantify the differences between the positions of CTCR pixels and their corresponding reconstructed points, which can be valuable for various analysis and evaluation tasks.

#### `backbone_loss(self, img_coordinates, img_idx_data)`

- **Description:** This function computes the average distance of each backbone point to the corresponding CTCR pixel in image coordinates. It calculates a measure of the overall discrepancy between the reconstructed backbone points and the corresponding CTCR pixels.

- **Arguments:**
  - `img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CTCR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index that identifies the image from which each CTCR pixel in `img_coordinates` was taken.

- **Returns:**
  - A scalar value representing the average distance between the reconstructed backbone points and the corresponding CTCR pixels in image coordinates.

You can use this function to quantify the quality of the reconstruction by measuring how closely the reconstructed backbone points match the CTCR pixel positions. A lower value indicates a better match.

#### `loss(self, img_coordinates, img_idx_data)`

- **Description:** This method computes the combined loss as a weighted sum of two separate cost functions: `pixel_loss` and `backbone_loss`. The weight `w` determines the contribution of each cost function to the overall loss.

- **Arguments:**
  - `img_coordinates` (m-by-2 tensor): A tensor containing the image coordinates of CTCR pixels.
  - `img_idx_data` (m-by-1 tensor): A tensor containing the index of the image from which each point in `img_coordinates` was captured.

- **Returns:**
  - $J = (1-w)\cdot \text{pixel loss} + w\cdot\text{backbone loss}$

If $w \le 0$, the backbone loss is not computed. If $w \ge 1$, the pixel loss is not computed. If $w = 0$, the loss is equal to the pixel loss. If $w = 1$, the loss is equal to the backbone loss.


#### `loss_3d_dist(self, s, pts)`

- **Description:** This function computes the cost function for a labeled set of 3D points with their corresponding arc-lengths. It combines two cost functions: the average distance of the backbone points to the 3D points and the distance of the tip of the CTCR to the last 3D point. The weight `w` is used to balance the influence of these two components.

- **Arguments:**
  - `s` (m-by-1 tensor): A tensor of (approximated) arc-lengths corresponding to the 3D points.
  - `pts` (m-by-3 tensor): 3D points of the CTCR that are known.

- **Returns:**
  - A scalar value representing the cost computed based on the given 3D points and their arc-lengths. The cost is a combination of the average distance of the reconstructed backbone points to the 3D points and the distance of the CTCR's tip to the last 3D point.

You can use this cost function to optimize the parameters of the CTCR reconstruction in a way that minimizes the discrepancy between the reconstructed backbone and the known 3D points while considering the position of the CTCR's tip.



#### `fit(self, pixel_list, optimizer=None, n_iter=5, batch_size=None, repetitions=1, grad_tol=1e-4)`

- **Description:** This function runs the optimization process based on the provided image coordinates of the Concentric Tube Continuum Robot (CTCR). By default, it uses the Adam optimizer with a small weight decay value (1e-6), utilizes the full dataset for optimization, and resets point correspondences after each gradient descent step.

- **Arguments:**
  - `pixel_list` (list): A list of pixels corresponding to the CTCR in each image. The length of this list must match the number of camera calibration parameters.
  - `optimizer` (PyTorch optimizer): An optimizer for the optimization process. It's recommended to use Adam with a small weight decay value (1e-6).
  - `n_iter` (int): The number of epochs, indicating how many times the dataset is used for optimization.
  - `batch_size` (int): The number of CTCR pixels used per Stochastic Gradient Descent (SGD) step. If not specified, the full dataset is used.
  - `repetitions` (int): The number of times the same batch is reused, reducing the need for recalculating point correspondences.
  - `grad_tol` (double): The tolerance on the necessary condition of optimality. If the absolute value of all partial derivatives is below `grad_tol`, the optimization algorithm terminates early.

- **Usage:**

```python
# Example usage of the fit method
estimator = CannulaTorchCurvatureEstimator(...)
pixel_data = [...]  # Replace with the list of pixel coordinates
optimizer = torch.optim.Adam(estimator.parameters(), lr=0.001, weight_decay=1e-6)
estimator.fit(pixel_data, optimizer=optimizer, n_iter=10, batch_size=32, repetitions=2, grad_tol=1e-5)
```

The fit function performs the optimization process based on the provided image coordinates of the CTCR, allowing you to fine-tune the parameters for accurate reconstruction.
