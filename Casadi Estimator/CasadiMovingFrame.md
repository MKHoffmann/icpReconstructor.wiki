
# CasadiMovingFrame Class

The `CasadiMovingFrame` class extends the `CasadiCurveModel` to implement the rotation frame formulation for reconstructing a continuum robot's backbone. The class integrates curvature parameterizations into the motion planning of continuum robots using Casadi's optimization capabilities.

## Class Overview

#### `__init__(self, l, p0, p0_parametric, R0, R0_parametric, ux, uy, uz, optimize, n_steps, w, method, dist_norm, continuous_u, random_init)`
- **Description:** Initializes a new instance of the `CasadiMovingFrame` class with specified parameters for the continuum robot model.
- **Arguments:**
  - `l` (tensor): Torch tensor of lengths up to which each polynomial is used, typically matching the lengths of the robot's segments.
  - `p0` (3-by-1 array): The initial position of the continuum robot in world coordinates. Typically a fixed position that is not changing.
  - `p0_parametric` (boolean): Experimental! Whether to optimize the initial position `p0`.
  - `R0` (3-by-3 or 4-by-1 array): Initial orientation of the robot. Can be a rotation matrix or a quaternion if `R0_parametric` is True.
  - `R0_parametric` (boolean): Experimental! If True, the initial orientation `R0` is parametrically estimated using quaternions.
  - `ux`, `uy`, `uz` (n-by-4 array or CasadiParameterizedFunction): Initial guesses or instances of TorchCurvature for x, y, and z curvatures.
  - `optimize` (list of booleans): Specifies which curvatures (ux, uy, uz) should be optimized if they are not given as TorchCurvature objects.
  - `integrator` (str): Specifies the integration method to use.
  - `continuous_u` (list of booleans): Whether the curvature functions should be continuous.
  - `random_init` (list of booleans): Whether to initialize the curvature parameters randomly.

#### Methods

#### `set_funs(self)`
- **Description:** Initializes the curvature function handles which are necessary for the integration process. Unlike the PyTorch implementation, here, this method has only to be called once. It iterates through each segment's length and assigns curvature functions for the x, y, and z directions.

#### `u_hat(self, s)`
- **Description:** Converts the curvature parameters into a skew-symmetric matrix necessary for the quaternion or rotation matrix integration process. Depending on the segment in which the arc-length `s` falls, it fetches the appropriate curvature function, computes the skew-symmetric matrix and returns it for use in the differential equation representing the robot's motion.

#### `integrate(self, s_val)`
- **Description:** Performs numerical integration to compute the robot's configuration along its length based on the provided curvature functions. This method uses the specified integration method to solve the differential equations for the moving frame formulation. It is used to reach arc-length steps between the ones used for the continuity constraints in `setup`.

#### `add_u_constraint(self, ax, lower_bound, upper_bound)`
- **Description:** Adds constraints to the curvature parameters, allowing for bounding the solutions within specified limits, enhancing the physical realism of the model.

#### `setup(self, s=None)`
- **Description:** Prepares and sets up the integration process by defining continuity constraints and integrating the moving frame formulas using the selected numerical method.

#### `ode(self, s, x)`
- **Description:** Defines the differential equations for the moving frame, describing how the position and orientation of the robot change with respect to the arc-length.

#### `get_p(self)`
- **Description:** Retrieves the position component of the robot's state.

#### `collect_parameters(self)`
- **Description:** Collects all optimizable parameters from the curvature models.

### Usage Example

```python
# Initialize the moving frame model with specific parameters
model = CasadiMovingFrame(l=[...], p0=np.zeros((3, 1)), ...)

# Set up and apply constraints to curvature functions
model.set_funs()
model.add_u_constraint('x', lower_bound=0, upper_bound=10)

# Perform integration to compute the robot configuration
configuration = model.integrate(np.linspace(0, 1, 100))
```