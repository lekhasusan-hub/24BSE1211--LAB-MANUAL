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

<img width="607" height="567" alt="image" src="https://github.com/user-attachments/assets/06b0504c-f044-45d6-98ec-49d92e0b5b62" />
<img width="630" height="209" alt="image" src="https://github.com/user-attachments/assets/f02d550c-8990-4203-92d1-6fd5082b028b" />


### Result and Discussion
Evaluated the gradient of the scalar field $f = x^2 + y^2 + z^2$ using `SymPy` as $(2x, 2y, 2z)$. Identified it as a vector field, verified it numerically via central finite differences, and plotted the vector field using `NumPy` and `Matplotlib` libraries.

### Application Problems

#### Application Problem 1: Temperature Distribution in a Metal Plate
**Problem Statement:**
Consider a thin metal plate with uniform thickness. The temperature distribution across the plate is described by a scalar field $T(x,y)$, where $T$ is the temperature at the point $(x, y)$ on the plate. The temperature distribution is given by the function:
$$T(x,y) = 100e^{-\frac{x^2+y^2}{2}}$$
where the temperature is measured in degrees Celsius and the coordinates $x$ and $y$ are measured in meters.

* **(i)** Determine the temperature gradient $\nabla T(x,y)$, which describes the rate and direction of the most rapid temperature increase at any point $(x, y)$ on the plate.
* **(ii)** Compute and visualize the temperature distribution $T(x,y)$ over a specified region of the plate.
* **(iii)** Compute and visualize the temperature gradient $\nabla T(x,y)$ over the same region of the plate.

#### Application Problem 2: Electric Potential Distribution in a Region
**Problem Statement:**
Consider a two-dimensional region with a static electric field. The electric potential $V(x,y)$ in this region is given by a scalar field that describes the potential at any point $(x,y)$. The electric potential distribution is given by the function:
$$V(x,y) = V_0 e^{-\frac{x^2+y^2}{2a^2}}$$
where $V_0$ is the maximum potential at the origin $(0,0)$, and $a$ is a characteristic length scale.

* **(i)** Determine the electric field $\mathbf{E}$, which is the negative gradient of the electric potential $-\nabla V$, at any point $(x,y)$ in the region.
* **(ii)** Compute and visualize the electric potential distribution $V(x,y)$ over a specified region.
* **(iii)** Compute and visualize the electric field $\mathbf{E}(x,y)$ over the same region.
