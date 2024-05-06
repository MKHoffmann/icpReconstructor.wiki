
# PolynomialKCasadi Class

The `PolynomialKCasadi` class produces a parameterization of degree K polynomials using CasADi. The parameters are the factors of each monomial.

## Class Overview

### Constructor

#### `__init__(self, n, K, u_p=None, optimize=True, random_init=False, end_no_curvature=False)`

- **Arguments:**
  - `n` (int): Number of polynomials, typically corresponding to the number of segments in a robot.
  - `K` (int): Degree of the polynomial to be used for each segment.
  - `u_p` (str or n-by-K+1 tensor): Optional initial values for the polynomial coefficients.
  - `optimize` (bool): Whether to optimize the polynomial coefficients during the process.
  - `random_init` (bool): If True and `u_p` is None, the coefficients are initialized randomly.
  - `end_no_curvature` (bool): If True, forces the curvature of the last polynomial to zero, often used to enforce physical constraints.

### Methods

#### `get_u_fun(self, idx, s0, s1)`
- **Description:** Constructs a function that represents the K-th degree polynomial based on curvature parameters for a given segment. The function calculates the polynomial value at any given arc-length \( s \) within the segment defined between \( s0 \) and \( s1 \).

- **Arguments:**
  - `idx` (int): Index specifying the segment whose polynomial function is to be returned.
  - `s0` (float): Starting arc-length of the segment.
  - `s1` (float): Ending arc-length of the segment.

- **Returns:**
  - A function that computes the curvature at any point s within the specified segment.

### Usage Example

```python
# Initialize PolynomialKCasadi with degree 3 for 5 segments
polynomial_model = PolynomialKCasadi(n=5, K=3, random_init=True)

# Retrieve a function for the first segment
u_fun = polynomial_model.get_u_fun(0, 0.0, 1.0)
curvature_at_point = u_fun(0.5)  # Compute curvature at s=0.5
```
