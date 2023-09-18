# Polynomial3Torch Class

The `Polynomial3Torch` class represents a parameterization of degree 3 polynomials using PyTorch. The parameters represent the function's values and slopes at the start and end of the domain.
Each row of `u_p` corresponds to this curvature's `[u(s0), u'(s0), u(s1), u'(s1))]`. The function is then defined as
$u(s) = a(s-s0)^3 + b(s-s0)^2 + c(s-s0) + d$ with:

$$ T = s1-s0 $$

$$ a = (2u(s0) - 2u(s1) + Tu'(s0) + Tu'(s1)) {1\over T^3} $$

$$ b = -(3u(s0) - 3u(s1) + 2Tu'(s0) + Tu'(s1)) {1\over T^2}  $$

$$ c = u'(s0) $$

$$ d = u(s0) $$


## Class Overview

### Constructor

#### `__init__(self, n, u=None, optimize=True, continuous=False, random_init=False, end_no_curvature=False)`

- **Description:** Initializes an instance of the `Polynomial3Torch` class.

- **Arguments:**
  - `n` (int): The number of polynomials used to approximate the corresponding curvature. Typically set to the number of tubes.
  - `u_p` (n-by-4 tensor, optional): Optional initialization of the curvature parameters. If not provided, random initialization or zero initialization can be performed. Default is `None`.
  - `optimize` (boolean, default=True): If `True`, the parameters are optimized during training. Default is `True`.
  - `continuous` (boolean, default=False): If `True`, the polynomials are forced to be continuous. Default is `False`.
  - `random_init` (boolean, default=False): If `True` and `u` is None, the parameters are initialized randomly. Default is `False`.
  - `end_no_curvature` (boolean, default=False): If `True`, the last polynomial is forced to be 0, resulting in no curvature. Default is `False`.


### Methods

#### `get_u_fun(self, idx, s0, s1)`

- **Description:** Generates a degree 3 polynomial function based on the curvature parameters.

- **Parameters:**
  - `idx` (int): Index of the polynomial.
  - `s0` (float): Start of the curvature function's domain.
  - `s1` (float): End of the curvature function's domain.

- **Returns:**
  - A function u_fun(s) that computes the polynomial function for s in the specified range [s0, s1].

## Usage

To use the `Polynomial3Torch` class, you can create an instance and access the curvature parameterization through the `u` attribute. You can also generate polynomial functions using the `get_u_fun` method.

```python
# Example usage of Polynomial3Torch
from torch import nn

# Create an instance of Polynomial3Torch
n_polynomials = 5
parameterization = Polynomial3Torch(n=n_polynomials, random_init=True)

# Access the curvature parameters
curvature_params = parameterization.u

# Generate a polynomial function for a specific segment
polynomial_func = parameterization.get_u_fun(0, 0.0, 1.0)
curvature_value = polynomial_func(0.5)
