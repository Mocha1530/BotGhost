# BotGhost Math Syntax

These functions are undocumented by BotGhost. The account owner confirmed them by probing the variable directly.

All of these go inside a BotGhost math variable. The three names do the same job:

- `{math[1 + 1]}`
- `{solve[1 + 1]}`
- `{solve_equation[1 + 1]}`

In the examples below, `->` means "gives". Decimals marked `≈` are rounded.

## Number methods

| Syntax | Result | Notes |
|---|---|---|
| `number("67")` | `67` | Turns numeric text (in quotes) into a number (without quotes) |
| `(67).toString(2)` | `"1000011"` | Gives text, so it errors on its own. Wrap it in `number()` to work around this. That reads the digits as the decimal number 1000011; it doesn't convert back to 67 |
| `(67).valueOf()` | `67` | Returns the same number |

## Conditionals

### Ternary

`condition ? ifTrue : ifFalse`

The condition left of `?` must give a single true/false value. On the right, the part before `:` is used when it is true, and the part after when it is false.

- `true ? 1 : 0` -> `1`
- `1 > 2 ? 1 : 0` -> `0` (1 is not greater than 2)

### Multiple conditions

- `and`: true only if both sides are true. `true and false ? 1 : 0` -> `0`
- `or`: true if at least one side is true. `false or true ? 1 : 0` -> `1`

### Number checks

These return true/false and can be used as a ternary condition.

| Syntax | Result | Checks |
|---|---|---|
| `isFinite(67)` | `true` | Is the number finite |
| `isInteger(6.7)` | `false` | Is it a whole number |
| `isNaN(NaN)` | `true` | Is it NaN (useful for validating number variables) |

## Math

### Rounding

| Syntax | Result | Does |
|---|---|---|
| `round(6.7)` | `7` | Rounds to the nearest whole number |
| `floor(6.7)` | `6` | Rounds down |
| `ceil(6.7)` | `7` | Rounds up |

### Arithmetic, roots and powers

| Syntax | Result | Does |
|---|---|---|
| `abs(-67)` | `67` | Absolute (positive) value |
| `sign(67)` | `1` | Sign of the number: `1`, `-1`, `0`, `-0` or `NaN` |
| `pow(6, 7)` | `279936` | 6 to the power of 7 |
| `sqrt(9)` | `3` | Square root |
| `cbrt(64)` | `4` | Cube root |
| `hypot(9, 4, 16, 19)` | `≈26.72` | Square root of the sum of the squares |

### Min, max, random

| Syntax | Result | Does |
|---|---|---|
| `max(6, 7)` | `7` | Largest number |
| `min(6, 7)` | `6` | Smallest number |
| `random()` | e.g. `0.67` | Random decimal from 0 (inclusive) to 1 (exclusive) |

### Logarithms and exponentials

| Syntax | Result | Does |
|---|---|---|
| `exp(67)` | `e⁶⁷` | e to the power of 67 |
| `expm1(67)` | `e⁶⁷ - 1` | e to the power of 67, minus 1 |
| `log(67)` | `≈4.20` | Natural logarithm, ln(67) |
| `log1p(67)` | `≈4.22` | ln(1 + 67) |
| `log10(67)` | `≈1.83` | Base-10 logarithm |
| `log2(67)` | `≈6.07` | Base-2 logarithm |

### Trigonometry and hyperbolics

- **Standard:** `sin(x)`, `cos(x)`, `tan(x)`
- **Inverse:** `asin(x)`, `acos(x)`, `atan(x)`, `atan2(y, x)` (angle from the X-axis to point (x, y))
- **Hyperbolic:** `sinh(x)`, `cosh(x)`, `tanh(x)`
- **Inverse hyperbolic:** `asinh(x)`, `acosh(x)`, `atanh(x)`

## Constants

| Constant | Value | Meaning |
|---|---|---|
| `PI` | `≈3.14` | Pi |
| `E` | `≈2.72` | Euler's number |
| `Infinity` | `Infinity` | Infinity |
| `LN2` | `≈0.69` | Natural log of 2 |
| `LN10` | `≈2.30` | Natural log of 10 |
| `SQRT2` | `≈1.41` | Square root of 2 |
| `SQRT1_2` | `≈0.71` | Square root of 1/2 |

## Bitwise operators

| Syntax | Result | Operator |
|---|---|---|
| `6 & 7` | `6` | AND |
| `6 \| 7` | `7` | OR |
| `134 >> 1` | `67` | Sign-propagating right shift |
| `67 << 32` | `67` | Left shift (in JavaScript the shift count wraps at 32, so this shifts by 0) |
| `135 >>> 1` | `67` | Zero-fill right shift |
