## Functions
The following functions are available.  Most functions can be applied element-wise to matrices.  Check each function for details on accepted arguments.  Functions will turn maroon in the formula bar.

|Function |Name  |Description              |Arguments|Accepts Matrix|
|:-------:|------|-------------------------|---------|--------------|
|`abs`    |Absolute Value|`abs(x)`: Returns the absolute value of `x`|Real number|Yes|
|`acos`   |Arccosine|`acos(x)`: Returns the arccosine of `x`|Real number in `[-1,1]`|Yes|
|`asin`   |Arcsine|`acos(x)`: Returns the arcsine of `x`|Real number in `[-1,1]`|Yes|
|`atan`   |Arctangent|`atan(x)`: Returns the arctangent of `x`|Real number|Yes|
|`bound`  |Bounded Value|`bound(x,a,b)`: Bounds `x` to be in `[a,b]`|`x`: Real number<br> `a`: Lower bound (inclusive), real number<br>	`b`: Upper bound (inclusive), real number|Yes|
|`cbrt`   |Cube Root|`cbrt(x)`: Returns the cube root of `x`|Real number|Yes|
|`ceil`   |Ceiling|`ceil(x)`: Returns the nearest integer above `x`|Real number|Yes|
|`choose` |Binomial Coefficient|`choose(n,k)`: Returns the Binomial Coefficient  <a href="https://www.codecogs.com/eqnedit.php?latex=\binom{n}{k}" target="_blank"><img src="https://latex.codecogs.com/gif.latex?\binom{n}{k}" title="\binom{n}{k}" /></a>|`n`: Integer<br> `k`: Integer|No|
|`cos`   |Cosine|`cos(x)`: Returns the cosine of `x`|Real number|Yes|
|`cosh`   |Hyperbolic Cosine|`cosh(x)`: Returns the hyperbolic cosine of `x`|Real number|Yes|

* `abs`: Absolute value
* `acos`: Arccosine 
* `asin`: Arcsine
* `atan`: Arctangent
* `bound`: Bounds a value by a ceiling and floor. Arguments: bound(_val,min,max_) Ex: `bound(3,4,5)=4`
* `cbrt`: Cubic root
* `ceil`: Nearest upper integer (ceiling)
* `cos`: Cosine
* `cosh`: Hyperbolic cosine
* `exp`: Euler’s number raised to the power (e^x)
* `floor`: Nearest lower integer
* `if`: if(Expression,True,False)
* `log`: Natural log (base e)
* `log10`: Log base 10
* `log2`: Log base 2
* `min`: Returns the minimum of two values
* `max`: Returns the maximum of two values
* `sin`: Sine
* `sinh`: Hyperbolic sine
* `sqrt`: Square root
* `tan`: Tangent
* `tanh`: Hyperbolic tangent
* `signum`: Signum function (extracts the sign of a real number)