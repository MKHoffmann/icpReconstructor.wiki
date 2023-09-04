# Polynome3Torch Class

The `Polynome3Torch` class represents a parameterization of degree 3 polynomials using PyTorch. The parameters represent the function's values and slopes at the start and end of the domain.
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

- **Description:** Initializes an instance of the `Polynome3Torch` class.

- **Arguments:**
  - `n` (int): The number of polynomials used to approximate the cannula. Typically set to the number of tubes.
  - `u_p` (str or n-by-4 tensor, optional): Optional initialization of the curvature parameters. If not provided, random initialization or zero initialization can be performed.
  - `optimize` (boolean, default=True): If `True`, the parameters are optimized during training.
  - `continuous` (boolean, default=False): If `True`, the polynomials are forced to be continuous.
  - `random_init` (boolean, default=False): If `True` and `u` is None, the parameters are initialized randomly.
  - `end_no_curvature` (boolean, default=False): If `True`, the last polynomial is forced to be 0, resulting in no curvature.

- **Attributes:**
  - `n` (int): The number of polynomials used to approximate the cannula. Typically set to the number of tubes.
  - `u_p` (str or n-by-4 tensor, optional): Optional initialization of the curvature parameters. If not provided, random initialization or zero initialization can be performed.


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

To use the `Polynome3Torch` class, you can create an instance and access the curvature parameterization through the `u` attribute. You can also generate polynomial functions using the `get_u_fun` method.

```python
# Example usage of Polynome3Torch
from torch import nn

# Create an instance of Polynome3Torch
n_polynomials = 5
parameterization = Polynome3Torch(n=n_polynomials, random_init=True)

# Access the curvature parameters
curvature_params = parameterization.u

# Generate a polynomial function for a specific segment
polynomial_func = parameterization.get_u_fun(0, 0.0, 1.0)
curvature_value = polynomial_func(0.5)
