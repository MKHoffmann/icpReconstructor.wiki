# EpipolarReconstructor Class

The `EpipolarReconstructor` class estimates the configuration of a CTCR using two 2D images captured by stereo cameras. Epipolar geometry is used to establish the correspondence between the two images. The 3D coordinates are then computed through triangulation.

## Class Overview

### Constructor

#### `__init__(self, img_0, img_1, A0, A1, dist0, dist1, P0, P1, R, T, bin_threshold, tip_estimator_params_0, tip_estimator_params_1)`

- **Arguments:**
  - `img_0`,`img_1` (np.array): Images captured by cam.0 and cam.1. They are supposed to be grayscale images. If they are color images, they will be converted to grayscale images in the program.
  - `A0`,`A1` (3-by-3 np.array):Intrinsic camera matrices for camera 0 and camera 1, which describes the intrinsic parameters of the cameras (such as focal length and optical center).
  - `dist0`,`dist1` (5-by-1 np.array): It consists of 5 distortion coefficients, reflecting radial distortion and tangential distortion.
  - `P0`,`P1` (4-by-3 np.array): Camera projection matrices, which are used to map 3D points in the 3D coordinate system with respect to the optical center of camera 0 to 2D points in the image plane.
  - `R` (3-by-3 np.array): The rotation matrix specifies the orientation of the 3D coordinate system with respect to the optical center of camera 0 relative to the world coordinate system with respect to the origin of the CTCR.
  - `T` (3-by-1 np.array): Translation vector describes the position of the camera's optical center relative to the world coordinate system with respect to the origin of the CTCR.
  - `bin_threshold` (int): Sets pixel values in grayscale images greater than or equal to `bin_threshold` to 255 and less than bin_threshold to 0. The recommended value is 200.
  - `tip_estimator_params_0`,`tip_estimator_params_1` (mat file): Stored data in MATLAB. 
   Defines the initial points and initial directions of the skeleton in camera 0 and camera 1. Defines the blanked out area (part of the robot's frame) which exceeds the required area.


### Methods

#### `get_2D (self, plot = False, real_image = False)`

- **Description:** Obtains the skeletons of images from camera 0 and camera 1, and arranges the pixel coordinates of the skeletons in the order of the path from the starting point.
 
- **Parameters:**
  - `plot` (boolean, default=False): If `True`, images from camera 0 and camera 1 are displayed through the window.
  - `real_image` (boolean, default=False): If `True`, the image is a real photograph; 
  If `False`, the image is artificial and is from simulated data, and no blanked-out area is required.

- **Returns:**

  - ` data_cam_0`, `data_cam_1` (n-by-2 np.array): They represent the 2D coordinates of each pixel in the skeletons of images from camera 0 and camera 1. Pixels are arranged according to the path from the starting point. `n` is the number of pixels in the skeletons of images.
  - ` kan_img_open_0`, `kan_img_open_1` (np.array): Grayscale images of `img_0` and `img_1` after skeletonization.


#### `get_3D (self, data_cam_0=None, data_cam_1=None, interval = 20, plot=False)`

- **Description:** Obtains the 3D coordinates of the skeleton based on the 2D coordinates data in camera 0 and camera 1.
To establish correspondences for each point in the skeleton from camera 0 and camera 1, the points in the skeleton from camera 0 are projected into camera 1 using the fundamental matrix. 
The intersection points between the skeleton in camera 1 and the projection lines are identified as the corresponding points from camera 0.

 
- **Parameters:**
  - ` data_cam_0`, `data_cam_1` (n-by-2 np.array): The 2D coordinates of each point in the skeletons of images from camera 0 and camera 1, which are arranged in the order of the path from the starting point. If `None`, method `get_2D`  will be called.
  - `interval` (int): Determines how often projection lines are cast from camera 0 in camera 1 to search for corresponding points in camera 0. 
  Increasing the interval value appropriately can reduce the algorithm's computation time.
  - `plot` (boolean, default=False): If `True`, image of the 3D reconstruction is displayed.

- **Returns:**
  - ` data_3d_list` (n-by-3 np.array): The 3D coordinates of the skeleton.


#### `get_3D_faster (self, data_cam_0=None, data_cam_1=None, segment = 20, plot=True)`

- **Description:** Instead of using projection lines to establish correspondences for each point in the skeletons of images from camera 0 and camera 1, 
the 'get_3D_faster' method divides 'skeleton_0' and 'skeleton_1' into multiple segments using a few projection lines, 
ensuring that the points within each segment in camera 0 and camera 1 correspond evenly to each other. Compared to `get_3D`, it is faster but has accuracy issues.

 
- **Parameters:**
  - ` data_cam_0`, `data_cam_1` (n-by-2 np.array): The 2D coordinates of each point in the skeletons of images from camera 0 and camera 1, which are arranged in the order of the path from the starting point. If `None`, method `get_2D`  will be called.
  - `segment` (int): The number of segments into which the skeleton in camera 0 and camera 1 is divided.
  - `plot` (boolean, default=False): If `True`, image of the 3D reconstruction is displayed.

- **Returns:**
  - ` data_3d_list` (n-by-3 np.array): The 3D coordinates of the skeleton.


## Usage

To use the `EpipolarReconstructor` class, first use the `get_2D` method to generate 2D coordinates of the skeleton from the cameras. Then, use the `get_3D` method to generate 3D coordinates of the skeleton using epipolar geometry.

Example:

```python
img_0 = cv2.imread("test0.jpg")
img_1 = cv2.imread("test1.jpg")

tip_estimator_params_0 = "param_cam_0.mat"
tip_estimator_params_1 = "param_cam_1.mat"

bin_threshold = 200

reconstructor = EpipolarReconstructor(img_0, img_1, A0, A1, dist0, dist1, P0, P1, R, T, bin_threshold, tip_estimator_params_0, tip_estimator_params_1)

Data_cam_0, Data_cam_1 = reconstructor.get_2D(plot=False)
Data_3d =  reconstructor.get_3D(data_cam_0 = Data_cam_0, data_cam_1 = Data_cam_1, interval = 10, plot=True)
```
