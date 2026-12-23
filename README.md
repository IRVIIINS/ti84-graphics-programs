# TI-84 graphics programs

TI-Basic programs that check computer graphics math by hand, made for COSC 4370 at the University of Houston, Fall 2026.

| Program | What it solves |
|---|---|
| `BARY` | barycentric weights of a point, then the interpolated value |
| `BARY_TEXTURE` | barycentric weights, then texture coordinates |
| `BEZIER`, `BEZIER2` | a point on a Bezier curve and its weights |
| `BILERP` | bilinear blend, from four values or a texture |
| `GRID` | edge and center values of a 2 x 2 texel grid |
| `MIPMAP` | mipmap levels, texels and storage |
| `ORTHO` | pixel to world and back, orthographic |
| `ARM2`, `ARM2_OUTPUT` | two-link arm, forward and inverse kinematics |
| `MATID` | reads matrix [A] and says which transform it is |

`programs/` has the calculator files. `source/` has the same code as readable text.

## Install

Open the `.8xp` files in TI Connect CE and send them to the calculator, then press `prgm`. Two pairs share an on-calculator name (`ARM2`, and `BEZIER`), so send only one of each pair. `BARY_TEXTURE` also installs as `BARY`.

Check your class rules before using programs on a quiz or exam.

## Example

The formula behind `ARM2`, angles measured from the Z axis:

```
X = L1 sin(t1) + L2 sin(t1 + t2)
Z = L1 cos(t1) + L2 cos(t1 + t2)
cos(t2) = (X^2 + Z^2 - L1^2 - L2^2) / (2 L1 L2)
```

If that last value is outside -1 to 1, the arm can't reach the point.
