# CasadiCurvatureEstimator

The `CasadiCurvatureEstimator` class implements a Casadi-based estimator for the curvature of a CTCR. It is designed for reconstructing the backbone of a Concentric Tube Continuum Robot (CTCR) by integrating the Serret-Frenet formulas and projecting the resulting 3D curve onto provided images. This class allows for parameterization of the curvature and various customization options.

## Class Overview

### Constructor

```python
def __init__(self, l, camera_calibration_parameters, p0=np.zeros((3, 1)), p0_parametric=False, R0=np.eye(3, 3), R0_parametric=False, ux=None, uy=None, uz=None, optimize=[True, True, False], n_steps=50, w=0.0, method='rk4', dist_norm=2, continuous_u=[False, False, True], random_init=[False] * 3
            ):
```

In the following, `n` will be the number of polynomials used to approximate the each curvature `ux, uy`, and `uz`. It is typically set to be the number of tubes that make up the CTCR.

#### Arguments

- `l` (n-by-1 np.array or casadi.MX): The length of each tube in the CTCR.
- `camera_calibration_parameters` (list of dicts of length n): A list of dictionaries containing camera calibration parameters.
- `p0` (3-by-1 np.array or casadi.MX): Initial 3D point where the CTCR exits the actuation unit in world coordinates.
- `p0_parametric` (boolean): If True, the initial position p0 is estimated as well.
- `R0` (3-by-3 or 4-by-1 np.array or casadi.MX): Initial orientation of the exiting CTCR. Can be a 3x3 matrix from SO(3) or, if R0_parametric is True, a tensor of shape (4,). The matrix can be parametrized using quaternions.
- `R0_parametric` (boolean): If True, the initial orientation R0 is estimated as well.
- `ux, uy, uz` (n-by-4 np.array or casadi.MX or CasadiCurvature): Initial guesses for the parameters of the curvature functions for the x, y, and z curvatures. If set to None, they are either initialized as 0s or uniformly distributed between -5 and 5 if random_init is True.
- `optimize` (list of booleans): List of booleans indicating whether to optimize the corresponding curvature components [ux, uy, uz].
- `n_steps` (int): Number of intermediate steps to evaluate the reconstructed CTCR at. Higher values can lead to better solutions but require more computation time.
- `w` (double): Weighting of the two cost functions (0 for only tracking pixel distances to the CTCR).
- `method` (str): Integration method for reconstruction, such as "midpoint" or others.
- `dist_norm` (int): Order of the metric used to penalize distances. Higher values give more cost to large errors.
- `continuous_u` (list of 3 booleans): If True and `u*` is not of type CasadiCurvature, the corresponding curvature `[ux, uy, uz]` is enforced to be continuous.
- `random_init` (list of 3 booleans): If True and `u*` is not of type CasadiCurvature, the corresponding curvature `[ux, uy, uz]` is randomly initialized.

### Methods

#### `set_funs( )`

#### `set_funs(self)`

- **Description:** This method is responsible for filling the curvature function handles. Unlike the PyTorch implementation, the Casadi implementation does not need to be called every time the curvature parameters are changed. Instead, the curvature functions are set once during initialization and then used for the integration.

#### `add_u_constraint(self, ax, lower_bound=None, upper_bound=None)`

- **Description:** This method is used for adding bounds to the curvature parameters. These constraints are added to the Casadi optimization problem.

- **Arguments:**
  - `ax` (str): The axis for which the curvature parameters are constrained. It can be one of the following: "x," "y," or "z."

  - `lower_bound` (double, np.array, or casadi.MX, optional): The lower bound for the curvature parameters. If a scalar is given, the same bound is used for all curvature parameters. If a vector is given, the bound is set for each curvature parameter individually.

  - `upper_bound` (double, np.array, or casadi.MX, optional): The upper bound for the curvature parameters. If a scalar is given, the same bound is used for all curvature parameters. If a vector is given, the bound is set for each curvature parameter individually.

- **Returns:** None

This method allows you to impose constraints on the curvature parameters in the Casadi optimization problem, ensuring that the curvature values remain within specified bounds during optimization.

#### `initial_solve(self)`

- **Description:** This method performs an initial solve of the optimization problem. It is necessary to initialize the Casadi solver used in the computation of the `pixel_loss` and `backbone_loss`. During this initial solve, the curvature functions are set, the integration is performed, and the optimization solver is configured.

- **Arguments:** None

- **Returns:** None

This method prepares the Casadi optimization solver and performs an initial solve to set up the optimization problem for subsequent iterations.

#### `solve_3d(self, s, pts)`

- **Description:** This method solves the optimization problem for the given 3D points `pts` at the estimated positions `s`. The optimization problem is solved using Casadi. The resulting curvature parameters can then be used to reconstruct the CTCR's backbone. The program first sets the curvature functions, followed by the construction of the continuity constraints for the Serret-Frenet formulas. The resulting ODE is integrated using the selected method in the variable `self.method`.

- **Arguments:**
  - `s` (m-by-1 np.array): The arc-lengths at which the 3D points `pts` were estimated.
  - `pts` (m-by-3 np.array): The 3D points that were estimated at the arc-lengths `s`.

- **Returns:**
  - `ux` (n-by-4 np.array): Values of the x-curvature parameters for all x-curvature functions.
  - `uy` (n-by-4 np.array): Values of the y-curvature parameters for all y-curvature functions.
  - `uz` (n-by-4 np.array): Values of the z-curvature parameters for all z-curvature functions.

This method prepares the Casadi optimization solver, performs the optimization to estimate curvature parameters, and returns the resulting values for the x, y, and z-curvature parameters.


#### `u_hat(self, s)`

- **Description:** This method transforms the curvature parameters to the necessary skew-symmetric matrix at the given arc-length `s`. The `idx_fun` is the index of the curvature function that is active at the current arc-length.

- **Arguments:**
  - `s` (double): The arc-length at which the curvature function is evaluated.

- **Returns:**
  - `curvature_mat` (3-by-3 np.array or casadi.MX): The skew-symmetric matrix containing the curvature functions at the arc-length `s`.

The u_hat method transforms the parameterized curvature into a skew-symmetric matrix representation based on the arclength s along the reconstructed 3D curve.


#### `integrate(self)`

- **Description:** This method integrates the Serret-Frenet formulas using the selected integration method stored in the atttribute `self.method`. It also sets the continuity constraints for the full discretization of the ODE.

This method is responsible for numerically integrating the Serret-Frenet formulas to compute the CTCR's backbone based on the curvature parameters. It uses the selected integration method and ensures continuity constraints to ensure a smooth curve reconstruction.


#### `ode(self, s, x)`

- **Description:** This function represents the right-hand side of the Frenet-Serret ordinary differential equation (ODE). It computes the rate of change of the state vector `x` at a given arclength `s`.

- **Arguments:**
  - `s` (float): The current value of the arc-length.
  - `x` (12-by-1 casadi.MX): The current state vector `x`, which consists of 12 elements - 3 for position `p` and 9 for the rotation matrix `R`. `p` is the position of the CTCR in world coordinates, and `R` is the rotation matrix describing the orientation of the CTCR at the current arc-length.

- **Returns:**
  - A 12-by-1 casadi.MX vector representing the rate of change of the state vector `x` at the specified arclength `s`. The first 3 elements are the derivatives of position `p`, and the remaining 9 elements represent the derivatives of the rotation matrix `R`.

This method describes the Frenet-Serret ODE, which governs the evolution of the CTCR's position and orientation along the curve as a function of arc-length `s`.


#### `get_img_coordinates(self)`

- **Description:** This method returns the image coordinates of reconstruction after projection to all images. In the first call, the projection is performed using the camera calibration parameters stored in the attribute `self.camera_calibration_parameters` and stores in `self.__bb_pixel_coordinates`. Subsequent calls use the stored pixel coordinates, as these should not change during optimization. Recomputation can be enforced by calling `reset_bb_pixel_coordinates`.

- **Returns:**
  - A list of m-by-2 matrices containing the image coordinates of the computed backbone points in each image. Each entry in the list corresponds to a different image and contains image coordinates of the backbone points projected onto that image's plane.

This method is essential for obtaining the image coordinates of the CTCR's backbone points, which can be used for various downstream tasks such as point correspondences and error calculations.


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
  - `ctcr_img_coordinates` (m-by-2 np.array): The image coordinates of CTCR pixels.
  - `img_idx_data` (m-by-1 np.array): The index that identifies the image from which each CTCR pixel in `ctcr_img_coordinates` was taken.

- **Returns:**
  - A tensor containing the distances between each CTCR pixel and its closest reconstruction point in image coordinates.

You can use this function to quantify the differences between the positions of CTCR pixels and their corresponding reconstructed points, which can be valuable for various analysis and evaluation tasks.

#### `backbone_loss(self, img_coordinates, img_idx_data)`

- **Description:** This function computes the average distance of each backbone point to the corresponding CTCR pixel in image coordinates. It calculates a measure of the overall discrepancy between the reconstructed backbone points and the corresponding CTCR pixels.

- **Arguments:**
  - `img_coordinates` (m-by-2 np.array): The image coordinates of CTCR pixels.
  - `img_idx_data` (m-by-1 np.array): The index that identifies the image from which each CTCR pixel in `img_coordinates` was taken.

- **Returns:**
  - A scalar value representing the average distance between the reconstructed backbone points and the corresponding CTCR pixels in image coordinates.

You can use this function to quantify the quality of the reconstruction by measuring how closely the reconstructed backbone points match the CTCR pixel positions. A lower value indicates a better match.

#### `loss(self, img_coordinates, img_idx_data)`

- **Description:** This method combines two cost functions, `pixel_loss` and `backbone_loss`, as a weighted sum using the parameter `w` as the weight.

- **Arguments:**
  - `img_coordinates` (m-by-2 np.array): An array containing the image coordinates of CTCR pixels.
  - `img_idx_data` (m-by-1 np.array): An array containing the index of the image from which each point in `img_coordinates` was captured.

- **Returns:**
  - $J = (1-w)\cdot \text{pixel loss} + w\cdot\text{backbone loss}$

If $w \le 0$, the backbone loss is not computed. If $w \ge 1$, the pixel loss is not computed. If $w = 0$, the loss is equal to the pixel loss. If $w = 1$, the loss is equal to the backbone loss. The `casadi.cse` function is used to perform common subexpression elimination to optimize the computational efficiency of the loss expression.

#### `reset_bb_pixel_coordinates(self)`

- **Description:** This method resets the backbone pixel coordinates to `None`, ensuring that they are recomputed the next time they are needed. While this function can be useful when camera parameters change, it is typically not necessary. It's important to note that calling this function may increase computation time, as the backbone pixel coordinates will be recomputed instead of reused. This results in a larger computational graph in Casadi than necessary.

- **Usage:** This function can be called to clear and reset the backbone pixel coordinates, allowing the computation of these coordinates to be performed again when needed.

It's worth noting that calling this function should be done sparingly and with consideration of its potential impact on computational efficiency. We introduced it for reasons, long forgotten... but it's still here.
