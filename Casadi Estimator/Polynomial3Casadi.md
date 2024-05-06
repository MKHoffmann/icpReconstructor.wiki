# Polynomial3Casadi Class

The `Polynomial3Casadi` class produces a parameterization of degree 3 polynomials using CasADi. The parameters represent the function's values and slopes at the start and end of the domain.
Each row of `u_p` corresponds to this curvature's `[u(s0), u'(s0), u(s1), u'(s1))]`. The function is then defined as
$u(s) = a(s-s0)^3 + b(s-s0)^2 + c(s-s0) + d$ with:

$$ T = s1-s0 $$

$$ a = (2u(s0) - 2u(s1) + Tu'(s0) + Tu'(s1)) {1\over T^3} $$

$$ b = -(3u(s0) - 3u(s1) + 2Tu'(s0) + Tu'(s1)) {1\over T^2}  $$

$$ c = u'(s0) $$

$$ d = u(s0) $$

## Class Overview

### Inheritance

- `CasadiCurvature`: Inherited from the `CasadiCurvature` abstract base class, providing a structure for parameterized curvature functions. See the [CasadiCurvature](CasadiCurvature.md) documentation for more information.

### Constructor

#### `__init__(self, n, u_p=None, continuous=False, random_init=False, end_no_curvature=False)`

- **Description:** Initializes the `Polynomial3Casadi` object with the specified parameters.

- **Parameters:**
  - `n` (int): The number of polynomials used to approximate the corresponding curvature. Typically set to the number of tubes.
  - `u_p` (n-by-4 np.array or casadi.MX, optional): Optional initialization of the curvature parameters. Default is `None`.
  - `continuous` (boolean): If `True`, forces the polynomials to be continuous. Default is `False`.
  - `random_init` (boolean): If `True` and `u_p` is `None`, initializes the parameters randomly. Default is `False`.
  - `end_no_curvature` (boolean): If `True`, forces the last polynomial to have zero curvature, making it physically more reasonable for certain applications. Default is `False`.

### Methods

#### `get_u_fun(self, idx, s0, s1)`

- **Description:** Generates a degree 3 polynomial function based on the curvature parameters.

- **Parameters:**
  - `idx` (int): Index of the polynomial.
  - `s0` (float): Start of the curvature function's domain.
  - `s1` (float): End of the curvature function's domain.

- **Returns:**
  - A function u_fun(s) that computes the polynomial function for `s` in the specified range $[s0, s1]$.

### Usage

The `Polynomial3Casadi` class can be used to create parameterized polynomials of order 3 suitable for Casadi-based optimization. You can initialize the class with your desired configuration and use the generated polynomials in the Casadi-based fitting or as an initialization for PyTorch-based fitting..

Example:

```python
# Initialize a Polynomial3Casadi object with 5 polynomials and random initialization.
polynomial_params = Polynomial3Casadi(n=5, random_init=True)

# Use the generated polynomials in your Casadi-based optimization problem.
curvature_function = polynomial_params.get_u_fun(0, 0.0, 1.0)
```