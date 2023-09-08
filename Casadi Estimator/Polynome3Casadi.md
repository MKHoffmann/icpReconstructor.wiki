# Polynome3Casadi Class

The `Polynome3Casadi` class provides parameterization of degree 3 polynomials suitable for use with Casadi. These polynomials allow for easy initialization based on simulation results from physics-based models. The parameters for the polynomials are specified as `up(i,:) = [f(l[i-1]), f'(l[i-1]), f(l[i]), f'(l[i])]`, where `i` represents the polynomial index.

## Class Overview

### Inheritance

- `CasadiCurvature`: Inherited from the `CasadiCurvature` abstract base class, providing a structure for parameterized curvature functions.

### Methods

#### `__init__(self, n, u_p=None, continuous=False, random_init=False, end_no_curvature=False)`

- **Description:** Initializes the `Polynome3Casadi` object with the specified parameters.

- **Parameters:**
  - `n` (int): Number of polynomials used to approximate the continuous tube-like curve (typically set to the number of tubes).
  - `u_p` (str or n-by-4 tensor, optional): Optional initialization of the curvature parameters. Default is `None`.
  - `continuous` (boolean): If `True`, forces the polynomials to be continuous. Default is `False`.
  - `random_init` (boolean): If `True` and `u_p` is `None`, initializes the parameters randomly. Default is `False`.
  - `end_no_curvature` (boolean): If `True`, forces the last polynomial to have zero curvature, making it physically more reasonable for certain applications. Default is `False`.

### Usage

The `Polynome3Casadi` class can be used to create parameterized polynomials of order 3 suitable for Casadi-based optimization. You can initialize the class with your desired configuration and use the generated polynomials in the Casadi-based fitting or as an initialization for PyTorch-based fitting..

Example:

```python
# Initialize a Polynome3Casadi object with 5 polynomials and random initialization.
polynomial_params = Polynome3Casadi(n=5, random_init=True)

# Use the generated polynomials in your Casadi-based optimization problem.
curvature_function = polynomial_params.get_u_fun(0, 0.0, 1.0)
```