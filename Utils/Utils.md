# Utility Functions and Classes Documentation

## Functions

### `image_to_idx(img)`
Transforms a binary image to coordinates of nonzero pixels.

- **Arguments:**
  - `img`: A binary image array.
- **Returns:**
  - Array of indices where the image is nonzero.

### `camera_folder_to_params(camera_folder, cams, package)`
Reads camera parameters from a folder for specified cameras.

- **Arguments:**
  - `camera_folder`: Folder containing camera parameters.
  - `cams`: Number of cameras or a list of camera indices.
  - `package`: Specifies the package, "torch" or "casadi", to determine how files are loaded and processed.
- **Returns:**
  - List of dictionaries containing camera parameters.

### `ball_tree_norm(A, B, p)`
Efficient nearest neighbor search using Ball Tree and Minkowski distance.

- **Arguments:**
  - `A`: First set of points.
  - `B`: Second set of points.
  - `p`: Minkowski distance parameter.
- **Returns:**
  - Indices of the nearest neighbors in B for each point in A.

### `find_longest_path(skeleton_pixels, initial_point)`
Finds the longest path in a skeletonized image starting from the closest pixel to an initial point.

- **Arguments:**
  - `skeleton_pixels`: Coordinates of skeleton pixels.
  - `initial_point`: Starting point coordinates.
- **Returns:**
  - Longest path as an array of pixel coordinates.

### `discretizeODE(odefun, method, dim, dt, s, x, dtype)`
Discretizes an ODE using a specified method and advances the state.

- **Arguments:**
  - `odefun`: ODE function.
  - `method`: Numerical integration method.
  - `dim`: Dimension of the state vector.
  - `dt`: Time step.
  - `s`: Current time.
  - `x`: Current state.
  - `dtype`: Data type for computations.
- **Returns:**
  - State of the system at the next time step.

### `getMethod(method)`
Retrieves the Butcher tableau for a specified numerical integration method.

- **Arguments:**
  - `method`: Name of the integration method.
- **Returns:**
  - Butcher tableau as a NumPy array.

### `fromWorld2Img(pos, A, dist, P, R, T)`
Converts 3D world coordinates to 2D pixel coordinates using camera calibration parameters.

- **Arguments:**
  - `pos`: 3D world coordinates.
  - `A`: Camera intrinsic matrix.
  - `dist`: Distortion coefficients.
  - `P`: Projection matrix.
  - `R`: Rotation matrix for the first camera in world coordinates.
  - `T`: Translation vector for the first camera in world coordinates.
- **Returns:**
  - 2D pixel coordinates.

### `fromWorld2ImgCasadi(pos, A, dist, P, R, T)`
CasADi version of `fromWorld2Img` for optimization and control applications.

- **Arguments:**
  - Same as `fromWorld2Img`.
- **Returns:**
  - 2D pixel coordinates in CasADi format.

### `spaceCarving(images, cam_params, x_bounds, y_bounds, z_bounds, resolution)`
Performs space carving to reconstruct a 3D volume on a grid from multiple images.

- **Arguments:**
  - `images`: List of images.
  - `cam_params`: Camera parameters.
  - `x_bounds`, `y_bounds`, `z_bounds`: Volume bounds.
  - `resolution`: Grid resolution.
- **Returns:**
  - 3D points representing the carved space.

### `spaceCarvingReconstruction(images, cam_params, p0, x_bounds, y_bounds, z_bounds, resolution)`
Reconstructs a 3D model and finds the longest path in the skeletonized volume. This 

- **Arguments:**
	- `images`: List of images.
  - `cam_params`: Camera parameters.
  - `x_bounds`, `y_bounds`, `z_bounds`: Volume bounds.
  - `resolution`: Grid resolution.
  - `p0`: 3D point to start from searching for the CR's backbone (fixed point with known coordinate).
- **Returns:**
  - Longest path and 3D points of the reconstructed volume.

## Class: PixelDataset

A dataset class for managing pixel positions corresponding to a Continuum Robot (CR).

### `__init__(self, p_list)`
- **Arguments:**
  - `p_list`: List of pixel positions.
- **Methods:**
  - `__len__`: Returns the number of pixels.
  - `__getitem__`: Retrieves a pixel and its corresponding image index.

This documentation provides an overview of functions and classes designed for image processing, camera calibration, and 3D reconstruction tasks in Python, utilizing packages like NumPy, PyTorch, and CasADi.
