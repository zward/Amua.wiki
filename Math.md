Amua interprets many types of mathematical expressions.  Expressions can be composed of:
* [Operators](https://github.com/zward/Amua/wiki/Operators)
* [Functions](https://github.com/zward/Amua/wiki/Functions)
* [Matrix Functions](https://github.com/zward/Amua/wiki/Matrix-Functions)
* [Distributions](https://github.com/zward/Amua/wiki/Distributions)
* [Constants](https://github.com/zward/Amua/wiki/Constants)

Each mathematical object is represented internally as a `Numeric` object.  A `Numeric` object can be of different types:
* `INTEGER`: Integer (32-bit signed two's complement integer, which has a minimum value of -2<sup>31</sup> and a maximum value of 2<sup>31</sup>-1)
* `DOUBLE`: Real number (double-precision 64-bit IEEE 754 floating point)
* `BOOL`: Boolean value equal to `true` or `false`
* `MATRIX`: Matrix (or vector) of `DOUBLE` elements

Amua dynamically infers each object's type and performs the appropriate operation.  An error will be thrown if object types are not conformable.