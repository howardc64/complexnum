# Complex numbers: two jobs they do better

A complex number is a point on a plane. Multiplying by one rotates a point, and using them guarantees that every polynomial has all its roots. Drag the dots and see both.

Left view: real numbers or matrices Right view: complex numbers

Key words

z = x + yi

A point on the plane. x is how far right, y is how far up.

z̄ (mirror image)

The point flipped across the real axis: x − yi.

Im(z)

The height y of the point.

θ, φ

Angles. θ is how far we rotate; φ is where the vector points to start.

Discriminant D

b² − 4c. Negative means no real roots.

Winding number

How many times a closed path circles the origin.

## Rotation

The same vector drawn two ways. Drag the dot and compare the two sets of equations.

Angle θ **40°** Shear k **0.6** Stretch along x: sₓ **1.6** Stretch along y: s_y **0.6**

Vector x **3**

Vector y **1.5**

## Matrix view: (x, y)

Formula

*x*′ *y*′ = cos θ −sin θ sin θ cos θ *x* *y*

With your numbers

= 0.77 −0.64 0.64 0.77 3 1.5 = 1.33 3.08

Written out

*x* ′ = *x* cos θ − *y* sin θ = 1.33 *y* ′ = *x* sin θ + *y* cos θ = 3.08

## Complex view: x + yi

Formula

*z* ′ = (cos θ + *i* sin θ) *z* = e *iθ* *z*

With your numbers

= (0.77 + 0.64 *i*)(3 + 1.5 *i*)

Result

= 1.33 + 3.08 *i*

In polar form

*z* = *r* e *iφ* ⟹ *z* ′ = *r* e *i*(φ+θ): *r* = 3.35, φ = 26.57°, φ+θ = 66.57°. In words: multiply the lengths, add the angles.

### Rotation: complex numbers are simpler

- One multiplication by e*iθ* does the whole job. The matrix needs a 2×2 grid of cos and sin terms.
- Rotating twice just adds angles: e*iα*·e*iβ* = e*i*(α+β). With matrices you must multiply two 2×2 grids.
- Rotation never changes a vector’s length, and the complex form makes that obvious: |e*iθ*| = 1.

## Equations

Chapter 1 showed that multiplying by eiθ rotates a point. The same numbers do a second job: a real graph can run out of crossings, but the complex plane never runs out of roots.

Slope term b **−2**

Constant c **−3**

Degree n **4**

Circle radius R **4.5**

## Real view: the parabola y = x² + bx + c

Formula

*y* = *x*² − 2*x* − 3

Discriminant

*D* = *b*² − 4*c* = 16

What it means

The parabola crosses the x‑axis twice.

## Complex view: all the roots

Formula with your numbers

*x* = (−*b* ± √*D*) / 2 = (2 ± √16) / 2

Roots

= 3 or −1

What it means

Both roots sit on the real axis.

### The roots never vanish; they leave the line

Raise c until the parabola lifts off the x‑axis. The two real roots meet, then step off the real axis as a mirror‑image pair a ± bi. A graph on the real line only shows where the curve crosses; the complex plane keeps every root in view.