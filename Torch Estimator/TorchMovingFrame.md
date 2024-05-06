
# TorchMovingFrame Class

The `TorchMovingFrame` class implements the moving frame formulation for reconstructing a continuum robot's backbone, using parameterized curvature functions provided by instances of `TorchCurvature`.

## Class Overview

### Constructor

```python
def __init__(self, l, p0=torch.zeros(3, 1), p0_parametric=False, R0=None, R0_parametric=False, rotation_method="rotm", 
             ux=None, uy=None, uz=None, optimize=[True, True, False], integrator='midpoint', continuous_u=[False, False, True], 
             random_init=[False] * 3):
    super().__init__()
    # Initialization of the model components
    ...
```

- **Arguments:**
  - `l` (tensor): Torch tensor of lengths up to which each polynomial is used, typically matching the lengths of the robot's segments.
  - `p0` (3-by-1 tensor): The initial position of the continuum robot in world coordinates. Typically a fixed position that is not changing.
  - `p0_parametric` (boolean): Experimental! Whether to optimize the initial position `p0`.
  - `R0` (3-by-3 or 4-by-1 tensor): Initial orientation of the robot. Can be a rotation matrix or a quaternion if `R0_parametric` is True.
  - `R0_parametric` (boolean): Experimental! If True, the initial orientation `R0` is parametrically estimated using quaternions.
  - `ux`, `uy`, `uz` (n-by-4 tensor or TorchCurvature): Initial guesses or instances of TorchCurvature for x, y, and z curvatures.
  - `optimize` (list of booleans): Specifies which curvatures (ux, uy, uz) should be optimized if they are not given as TorchCurvature objects.
  - `integrator` (str): Specifies the integration method to use.
  - `continuous_u` (list of booleans): Whether the curvature functions should be continuous.
  - `random_init` (list of booleans): Whether to initialize the curvature parameters randomly.

### Methods

#### `set_funs(self)`
- **Description:** Initializes the curvature function handles which are necessary for the integration process. This method is typically called after any change to the curvature parameters or the optimization settings to ensure the model uses the latest functional representations of curvature. It iterates through each segment's length and assigns curvature functions for the x, y, and z directions.

#### `u_hat(self, s)`
- **Description:** Converts the curvature parameters into a skew-symmetric matrix necessary for the quaternion or rotation matrix integration process. Depending on the segment in which the arc-length `s` falls, it fetches the appropriate curvature function, computes the skew-symmetric matrix and returns it for use in the differential equation representing the robot's motion.

#### `integrate(self, s_val)`
- **Description:** Performs numerical integration to compute the robot's configuration along its length based on the provided curvature functions. This method uses the specified integration method to solve the differential equations (using rotation matrices or quaternions) for the moving frame formulation. The integration is performed only if there has been a change in the parameters or the integrator itself, otherwise, it reuses the previous solution to save computation time.

#### `forward(self, s_val)`
- **Description:** A PyTorch-style forward pass method that acts as a wrapper for the `integrate` method. Unlike `integrate`, this method only returns the position data `p(s)`.

### Properties

#### `integrator`
- **Getter/Setter:** Manages the numerical integrator used for solving the ODE. It ensures that the model accurately reflects changes to the integrator by resetting any cached solutions, forcing a re-computation on the next integration request.

### Sources

[1] 10.1109/TRO.2010.2062570, Rucker, D. Caleb, Bryan A. Jones, and Robert J. Webster III. "A geometrically exact model for externally loaded concentric-tube continuum robots." IEEE transactions on robotics 26.5 (2010): 769-780.

### Usage Example

```python
# Initialize the moving frame model
model = TorchMovingFrame(l=torch.tensor([...]), p0=torch.tensor([...]), R0=torch.tensor([...]))

# Set up curvature functions
model.set_funs()

# Integrate to compute the robot's configuration
configuration = model.integrate(torch.linspace(0, 1, 100))
```

This class formulates the backbone of a continuum robot using the moving frame ODE and curvature functions, supporting both rotation matrices and quaternion-based orientation.
