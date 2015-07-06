This is a brief guide to understanding the naming conventions that `text-show` employs.

| Suffix | Examples | Meaning |
| ------ | -------- | ------- |
| `-t` or `-T` | `showt`, `printT` | Returns a strict `Text` value |
| `-tl` or `-TL` | `showtl`, `printTL` | Returns a lazy `Text` value |
| `-b` or `-B` | `showb`, `unlinesB` | Returns a `Builder` value |
| `-Prec` | `showbPrec` | Takes a precedence argument, which determines how to parenthesize the shown output |
| `-With` | `showbPrecWith` | Takes a single show function for use with occurrences of the last type parameter |
| `-With2` | `showbPrecWith2` | Takes two show functions for use with occurrences of the last two type parameters |