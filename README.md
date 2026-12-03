## Extensions

Beyond the starter language, this Animator adds new shapes, math builtins, and calculus operations on shapes.

### Shapes

| Shape | Description |
|---|---|
| `Circle(radius, x, y)` | A circle centered at (x, y). Uses canvas coordinates (y grows downward). |
| `Function(f)` | Plots y = f(x) for x in [-500, 500]. y grows upward, like a math graph. |
| `Polar(radius, from, to)` | Plots the polar curve r(θ) for θ from `from` to `to` (radians). |
| `Parametric(x, y, from, to)` | Plots (x(t), y(t)) for t in [from, to]. |
| `Derivative(shape)` | Numerical derivative of a shape (central difference). Cancels with `Integral`. |
| `Integral(shape)` | Antiderivative of a shape from 0 (trapezoid rule). Cancels with `Derivative`. |

### Math

- **Constants:** `pi()`
- **Trig (radians):** `sin`, `cos`, `asin`, `acos`, `atan`, `atan2(y, x)`
- **Powers and logs:** `sqrt`, `exp`, `ln`, `log` (base 10), `pow(x, y)`
- **Rounding:** `floor`, `ceiling`, `sign`
- **Other:** `factorial(n)`, `abs(n)` (Int or Float)

### Division

- `x / y` returns an **Int**, truncated toward zero.
- `div(x, y)` returns a **Float** (true division).
- Dividing by zero returns 0 instead of erroring.

### Other changes

- `Point(x, y)` and `abs` accept Floats as well as Ints.
- The Built-ins tab in the editor documents all of the above, grouped into Inputs, Functions, Shapes, Math, Operators, and Lists.

### Example

```
Path(Function(fn(x) { 100.0 * sin(div(x, 50)) }), 0, 30, 2)
```
