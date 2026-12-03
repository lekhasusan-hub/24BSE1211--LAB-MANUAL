## Experiment 3: Evaluating Gradient of a Scalar Field and Visualize (CO1)

### Aim
Compute the gradient of a scalar field and visualize.

### Theory & Computational Context

* **Analytical Formulation:** Given a differentiable scalar field $f(x, y, z)$, the **gradient** $\nabla f$ is a vector field pointing in the direction of the maximum rate of increase of $f$, and is orthogonal to the level surfaces $f(x, y, z) = c$:
  $$\nabla f = \frac{\partial f}{\partial x}\mathbf{i} + \frac{\partial f}{\partial y}\mathbf{j} + \frac{\partial f}{\partial z}\mathbf{k}$$
  In heat transfer, heat flux follows $\mathbf{q} = -k\nabla T$, and in electrostatics, the electric field is the negative potential gradient $\mathbf{E} = -\nabla V$.
* **Computational Bridge (CO1):** Symbolically, `SymPy` computes exact partial derivatives `[sp.diff(f, var) for var in (x, y, z)]`. Numerically, on a discrete meshgrid with step spacing $h$, partial derivatives are approximated via the second-order **Central Finite-Difference Stencil** (`np.gradient`):
  $$\frac{\partial f}{\partial x}\bigg|_{(x_i, y_j)} \approx \frac{f(x_i + h, y_j) - f(x_i - h, y_j)}{2h} + O(h^2)$$

### Algorithm
* **Step 1:** Import the libraries `Numpy`, `Sympy`, and `Matplotlib`.
* **Step 2:** Define the symbolic coordinate variables `x, y, z`.
* **Step 3:** Define the scalar field $f(x, y, z)$.
* **Step 4:** Compute the symbolic gradient vector $\nabla f = \left[\frac{\partial f}{\partial x}, \frac{\partial f}{\partial y}, \frac{\partial f}{\partial z}\right]$.
* **Step 5:** Define a 2D meshgrid of points $(X, Y)$ where you want to evaluate the gradient.
* **Step 6:** Initialize arrays $(U, V)$ to store the gradient components.
* **Step 7:** Evaluate the gradient components across the grid (and verify against the numerical central finite-difference gradient).
* **Step 8:** Plot the gradient vectors using `matplotlib` (`ax.quiver`).

### Case
Find the gradient of the scalar field $f = x^2 + y^2 + z^2$ and plot the gradient field in the $z = 0$ plane over $[-10, 10] \times [-10, 10]$.
