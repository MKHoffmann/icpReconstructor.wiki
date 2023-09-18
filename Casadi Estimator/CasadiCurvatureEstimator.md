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