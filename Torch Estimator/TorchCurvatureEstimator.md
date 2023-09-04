# TorchCurvatureEstimator Class

The `TorchCurvatureEstimator` class implements a PyTorch-based estimator for the curvature of a cannula. It is designed for reconstructing the backbone of a Curved Tube Cannula Reconstruction (CTCR) by integrating Serret-Frenet formulas and projecting the resulting 3D curve onto provided images. This class allows for parameterization of the curvature and various customization options.
The `TorchCurvatureEstimator` class inherits from `torch.nn.Module`, so it can be treated like neural networks in standard PyTorch, allowing the optimization using all the tools PyTorch provides. This includes saving and loading, optimizers like ADAM, or learning rate schedulers.

## Class Overview

### Constructor

```python
def __init__(self, l, camera_calibration_parameters, p0=torch.zeros(3, 1), p0_parametric=False, R0=torch.eye(3, 3), R0_parametric=False, ux=None,
             uy=None, uz=None, optimize=[True, True, False], n_steps=50, w=0., method='midpoint', dist_norm=2, continuous_u=[False, False, True], random_init=[False]*3):
```

- **Arguments:**
- `l` (tensor): List of lengths corresponding to the polynomials used for curvature estimation.
- `camera_calibration_parameters` (list of dictionaries): A list of dictionaries containing camera calibration parameters.
- `p0` (3-by-1 tensor): Initial 3D point where the CTCR exits the actuation unit in world coordinates.
- `p0_parametric` (boolean): If True, the initial position p0 is estimated as well.
- `R0` (3-by-3 or 4-by-1 tensor): Initial orientation of the exiting CTCR. Can be a 3x3 matrix from SO(3) or, if R0_parametric is True, a tensor of shape (4,). The matrix can be parametrized using quaternions.
- `R0_parametric` (boolean): If True, the initial orientation R0 is estimated as well.
- `ux, uy, uz` (n-by-4 tensor or TorchCurvature): Initial guesses for the parameters of the curvature functions for the x, y, and z curvatures. If set to None, they are either initialized as 0s or uniformly distributed between -5 and 5 if random_init is True.
- `optimize` (list of booleans): List of booleans indicating whether to optimize the corresponding curvature components [ux, uy, uz].
- `n_steps` (int): Number of intermediate steps to evaluate the reconstructed cannula at. Higher values can lead to better solutions but require more computation.
- `w` (double): Weighting of the two cost functions (0 for only tracking pixel distances to the cannula).
- `method` (str): Integration method for reconstruction, such as "midpoint" or others.
- `dist_norm` (int): Order of the metric used to penalize distances. Higher values give more cost to large errors.
- `continuous_u` (list of 3 booleans): If True, the corresponding curvature `[ux, uy, uz]` is enforced to be continuous.
- `random_init` (list of 3 booleans): If True, the corresponding curvature `[ux, uy, uz]` is randomly initialized.

### Inheritance

- `nn.Module`: Inherited from PyTorch's neural network module, allowing the use of PyTorch's automatic differentiation and optimization capabilities.

### Methods

#### `set_funs(self)`

- **Description:** This method fills the curvature function handles and should be called after each optimizer step.

- **Arguments:**
  - None.

- **Returns:**
  - None.

#### `u_hat(self, s)`

- **Description:** This function transforms a parameterized curvature function to the necessary skew-symmetric matrix representation. It calculates the skew-symmetric matrix corresponding to the curvature at a given arclength `s` along the reconstructed 3D curve.

- **Arguments:**
  - `s` (float): The arclength parameter value at which to calculate the skew-symmetric matrix.

- **Returns:**
  - A skew-symmetric matrix as a 3x3 torch tensor.


#### `integrate(self, s_val=None)`

- **Description:** This function computes the solution of the integration process to obtain the 3D curve of the cannula. Integration is performed only if the previous curvature parameters have changed or if the integration scheme has changed.

- **Arguments:**
  - `self` (CannulaTorchCurvatureEstimator): The calling `CannulaTorchCurvatureEstimator` object.
  - `s_val` (tensor, optional): If values for the arclength are given, the integration scheme is evaluated at these points instead of the ones used in the original integration.

- **Returns:**
  - If `s_val` is `None`, the function returns the solution of the integration process, representing the 3D curve of the cannula as a tensor. If `s_val` is provided, it returns the solution evaluated at the specified arclength points.

#### `forward(self, s, x)`

- **Description:** This function represents the right-hand side of the Frenet-Serret ordinary differential equation (ODE). It computes the rate of change of the state vector `x` at a given arclength `s`.

- **Arguments:**
  - `self` (CannulaTorchCurvatureEstimator): The calling `CannulaTorchCurvatureEstimator` object.
  - `s` (float): The current value of the arclength.
  - `x` (12-by-1 float tensor): The current state vector `x = [p, R]`, where `p` is a 3D point and `R` is a 3x3 rotation matrix.

- **Returns:**
  - A 12-by-1 float tensor representing the rate of change of the state vector `x` at the specified arclength `s`.

- **Usage:**
```python
	estimator = CannulaTorchCurvatureEstimator(...)
	dxds = estimator(s_val=torch.linspace(0, 1, 100))
```

#### `get_pixelpoints(self)`

- **Description:** This function computes the 3D reconstruction of the CTCR's backbone and projects these points onto the image planes of the connected cameras.

- **Arguments:**
  - `self` (CannulaTorchCurvatureEstimator): The calling `CannulaTorchCurvatureEstimator` object.

- **Returns:**
  - A list of pixel coordinates representing the projected points on the image planes of all connected cameras.

- **Usage:**

```python
# Example usage of get_pixelpoints method
estimator = CannulaTorchCurvatureEstimator(...)
projected_points = estimator.get_pixelpoints()


## Usage

Subclasses of `TorchCurvature` should provide concrete implementations of the `get_u_fun` method. These implementations should return a PyTorch tensor representing a parameterized curvature function for a specific curve or purpose.

```python
from torch import nn
from abc import ABC, abstractmethod

class CustomCurvature(TorchCurvature):
    def get_u_fun(self, idx, t0, t1):
        # Implement the parameterized curvature function here using PyTorch operations.
        # Return the computed curvature as a PyTorch tensor.
		def u_fun(s):
			# Returns the curvature at the given arclength s

# Example usage of CustomCurvature
curvature_func = CustomCurvature()
curvature_result = curvature_func.get_u_fun(0, 0.0, 1.0)
