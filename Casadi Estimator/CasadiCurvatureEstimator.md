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
  - `self` (CannulaTorchCurvatureEstimator): The calling `CannulaTorchCurvatureEstimator` object.
  - `s` (float): The current value of the arclength.
  - `x` (12-by-1 float tensor): The current state vector `x = [p, R]`, where `p` is a 3D point and `R` is a 3x3 rotation matrix.

- **Returns:**
  - A 12-by-1 float tensor representing the rate of change of the state vector `x` at the specified arclength `s`. The first 3 elements are the derivatives of position `p`, and the remaining 9 elements represent the derivatives of the rotation matrix `R`.

- **Usage:**
```python
	estimator = CannulaTorchCurvatureEstimator(...)
	dxds = estimator(s_val=torch.linspace(0, 1, 100))
```

The forward method calculates the rate of change of the state vector x based on the Frenet-Serret ODE, which is essential for integrating the 3D curve of the cannula.


#### `ode(self, s, x)`

- **Description:** This function represents the right-hand side of the Frenet-Serret ordinary differential equation (ODE). It computes the rate of change of the state vector `x` at a given arclength `s`.

- **Arguments:**
  - `s` (float): The current value of the arc-length.
  - `x` (12-by-1 casadi.MX): The current state vector `x`, which consists of 12 elements - 3 for position `p` and 9 for the rotation matrix `R`. `p` is the position of the CTCR in world coordinates, and `R` is the rotation matrix describing the orientation of the CTCR at the current arc-length.

- **Returns:**
  - A 12-by-1 casadi.MX vector representing the rate of change of the state vector `x` at the specified arclength `s`. The first 3 elements are the derivatives of position `p`, and the remaining 9 elements represent the derivatives of the rotation matrix `R`.

This method is crucial for solving the Frenet-Serret ODE, which governs the evolution of the CTCR's position and orientation along the curve as a function of arc-length `s`.
