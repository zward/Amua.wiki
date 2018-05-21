## Overview
Many common probability distributions are built-in to Amua.  Distributions can be used to model:
* A random variable drawn from the distribution - indicated by the argument _**~**_
* The expected value of a distribution - indicated by the argument _**E**_
* The variance of a distribution - indicated by the argument _**V**_
* The probability density/mass (PDF/PMF) of a distribution - indicated by the argument _**f**_ 
* The cumulative probability (CDF) of a distribution - indicated by the argument _**F**_ 
* The quantile (inverse CDF) of a distribution - indicated by the argument _**Q**_

Distributions will turn green in the formula bar. Hovering over a distribution name in the formula bar will show a tool-tip with more information.  The [plot function](https://github.com/zward/Amua/wiki/Tools#plot-function) tool also provides an easy way to visualize distributions. 

## Types of Distributions
* [Discrete](#discrete)
* [Continuous](#continuous)
* [Multivariate](#multivariate)

## Discrete
|Distribution|Name|Description|Parameters|Support|
|:----------:|----|-----------|----------|-------|
|`Bern`      |Bernoulli|The probability distribution of a single Boolean-valued outcome|`p`: Probability of success|Integers in `{0,1}`|
|`Bin`       |Binomial|Used to model the number of successes that occur in a fixed number of repeated trials|`n`: Number of trials (Integer `>0`)<br> `p`: Probability of success|Integers in `{0,1,...,n}`|
|`Cat`       |Categorical|A discrete probability distribution of a random variable that can take on one of `n` possible values|`p`: Row vector of size `n`containing event probabilities (real numbers in `[0,1]`) that sum to `1.0`|Integers in `{0,1,...n-1}`|
|`DUnif`     |Discrete Uniform|Used to model a discrete distribution where all values are equally likely|`a`: Minimum value, inclusive (integer)<br> `b`: Maximum value, inclusive (integer)|Integers in `{a,a+1,...,b}`|
|`Geom`      |Geometric|Used to model the number of successes that occur before the first failure|`p`: Probability of success|Integers in `{0,1,...}`|
|`HGeom`     |Hypergeometric|Used to model the number of successes in a fixed number of draws without replacement|`w`: Number of possible successes (Integer `>0`)<br> `b`: Number of other possible outcomes (Integer `>0`)<br> `n`: Number of draws (Integer `>0`)|Integers in `{0,1,...,min(w,n)}`|
|`NBin`      |Negative Binomial|Used to model the number of successes that occur among repeated trials before a specified number of failures happen|`r`:  Number of failures until the trials are stopped (Integer `≥0`)<br> `p`: Probability of success|Integers in `{0,1,...}`|
|`Pois`      |Poisson|Used to model the number of events that occur in a fixed interval of time/space with a known average rate|`λ`: Average number of events in the interval (`>0`)|Integers in `{0,1,...}`|
|`Zipf`      |Zipf|Used to model discrete power law distributions|`s`: Exponent (real number `>0`)<br> `n`: Number of elements (integer `≥1`)|Integers in `{1,2,...,n}`|

## Continuous
|Distribution|Name|Description|Parameters|Support|
|:----------:|----|-----------|----------|-------|
|`Beta`      |Beta|A continuous distribution bounded by `0` and `1`. Often used to model probabilities |`a`: Shape parameter `>0`<br> `b`: Shape parameter `>0`|Real numbers in `[0,1]`|
|`Cauchy`    |Cauchy|A bell-shaped distribution with heavy tails. *Note*: Mean and variance are undefined|`x_0`: Location parameter<br> `γ`: Scale parameter `>0`|Real numbers|
|`ChiSq`     |Chi-Square|Distribution of the sum of squares of `k` independent standard normal variables|`k`: Degrees of freedom (Integer `>0`)|Real numbers `≥0`|
|`Expo`      |Exponential|Used to model the time between events with a constant average rate|`λ`: Average rate of events `>0`|Real numbers `>0`|
|`Gamma`     |Gamma|A continuous distribution that yields positive real numbers|`k`: Shape `>0`<br> `θ`: Scale `>0`|Real numbers `>0`|
|`Gumbel`    |Gumbel|Used to model the distribution of the extrema (max/min) of a number of samples of various distributions|`μ`: Location<br> `β`: Scale `>0`|Real numbers|
|`HalfCauchy`|Half-Cauchy|Positive Half-Cauchy. *Note*: Mean and variance are undefined|`γ`: Scale parameter `>0`|Real numbers `>0`|
|`HalfNorm`|Half-Normal|Positive Half-Normal|`σ`: Standard deviation `>0`|Real numbers `>0`|
|`Laplace` |Laplace    |A continuous distribution that can be thought of as two Exponential distributions put back-to-back|`μ`: Location<br> `b`: Scale `>0`|Real numbers|
|`Logistic`|Logistic|A continuous distribution that resembles the Normal distribution in shape but has heavier tails|`μ`: Location<br> `s`: Scale `>0`|Real numbers|

## List of Distributions
* [Discrete](#discrete-distributions)
   * [Binomial](#binomial)
   * [Discrete Uniform](#discrete-uniform)
   * [Geometric](#geometric)
   * [Hypergeometric](#hypergeometric)
   * [Negative Binomial](#negative-binomial)
   * [Poisson](#poisson)
   * [Zipf](#zipf)
   * [Empirical](#empirical)
* [Continuous](#continuous-distributions)
   * [Beta](#beta)
   * [Exponential](#exponential)
   * [Gamma](#gamma)
   * [Gumbel](#gumbel)
   * [Laplace](#laplace)
   * [Logistic](#logistic)
   * [Log-Normal](#log-normal)
   * [Normal](#normal), [Truncated Normal](#truncated-normal)
   * [Pareto](#pareto)
   * [Triangular](#triangular), [Triangular to Beta](#triangular-to-beta)
   * [Uniform](#uniform)
   * [Weibull](#weibull)

## Discrete Distributions
### Binomial
Used to model the number of successes that occur in a fixed number of repeated trials.
#### Parameters
* _n_: Number of trials
* _p_: Probability of success

#### Functions
* `Bin(n,p)`:  Returns a random variable (or EV in base case) from the Binomial distribution. Integer in {0,1,...,_n_}
* `Bin(k,n,p,f)`: Returns the value of the Binomial PMF at _k_. Pr(_X_=_k_)
* `Bin(k,n,p,F)`: Returns the value of the Binomial CDF at _k_. Pr(_X_≤_k_)

***

### Discrete Uniform
Used to model a discrete distribution where all values are equally likely.
#### Parameters
* _a_: Minimum value, inclusive (integer)
* _b_: Maximum value, inclusive (integer)

#### Functions
* `DUnif(a,b)`:  Returns a random variable (or EV in base case) from the Discrete Uniform distribution. Integer in {_a_,_a_+1,...,_b_}
* `DUnif(k,a,b,f)`: Returns the value of the Discrete Uniform PMF at _k_. Pr(_X_=_k_)
* `DUnif(k,a,b,F)`: Returns the value of the Discrete Uniform CDF at _k_. Pr(_X_≤_k_)

***

### Geometric
Used to model the number of successes that occur before the first failure.
#### Parameters
* _p_: Probability of success

#### Functions
* `Geom(p)`:  Returns a random variable (or EV in base case) from the Geometric distribution. Integer in {0,1,...}
* `Geom(k,p,f)`: Returns the value of the Geometric PMF at _k_. Pr(_X_=_k_)
* `Geom(k,p,F)`: Returns the value of the Geometric CDF at _k_. Pr(_X_≤_k_)

***

### Hypergeometric
Used to model the number of successes in a fixed number of draws without replacement.
#### Parameters
* _w_: Number of possible successes
* _b_: Number of other possible outcomes
* _n_: Number of draws

#### Functions
* `HGeom(w,b,n)`:  Returns a random variable (or EV in base case) from the Hypergeometric distribution. Integer in {0,1,...,min(_w_,_n_)}
* `HGeom(k,w,b,n,f)`: Returns the value of the Hypergeometric PMF at _k_. Pr(_X_=_k_)
* `HGeom(k,w,b,n,F)`: Returns the value of the Hypergeometric CDF at _k_. Pr(_X_≤_k_)

***

### Negative Binomial
Used to model the number of successes that occur among repeated trials before a specified number of failures happen.
#### Parameters
* _r_: Number of failures until the trials are stopped
* _p_: Probability of success

#### Functions
* `NBin(r,p)`:  Returns a random variable (or EV in base case) from the Negative Binomial distribution. Integer in {0,1,...}
* `NBin(k,r,p,f)`: Returns the value of the Negative Binomial PMF at _k_. Pr(_X_=_k_)
* `NBin(k,r,p,F)`: Returns the value of the Negative Binomial CDF at _k_. Pr(_X_≤_k_)

***
### Poisson
Used to model the number of events that occur in a fixed interval of time/space with a known average rate.
#### Parameters
* _λ_: Average number of events in the interval

#### Functions
* `Pois(λ)`:  Returns a random variable (or EV in base case) from the Poisson distribution. Integer in {0,1,...}
* `Pois(k,λ,f)`: Returns the value of the Poisson  PMF at _k_. Pr(_X_=_k_)
* `Pois(k,λ,F)`: Returns the value of the Poisson  CDF at _k_. Pr(_X_≤_k_)

***
### Zipf
Used to model discrete power law distributions.
#### Parameters
* _s_: Exponent (real number >1)
* _n_: Number of elements (Integer >1)

#### Functions
* `Zipf(s,n)`:  Returns a random variable (or EV in base case) from the Zipf distribution. Integer in {1,2,...,n}
* `Zipf(k,s,n,f)`: Returns the value of the Zipf PMF at _k_. Pr(_X_=_k_)
* `Zipf(k,s,n,F)`: Returns the value of the Zipf CDF at _k_. Pr(_X_≤_k_)

***

### Empirical
A user-defined empirical distribution can be defined in a table.  See [distribution tables](https://github.com/zward/Amua/wiki/Tables#distribution).
#### Parameters
* _n_: Table column (1,2,3,...)

#### Functions
* _tableName_`(n)`:  Returns a random variable (EV in base case) from the user-defined distribution.
* _tableName_`(k,n,f)`: Returns the value of the user-defined PMF at _k_. Pr(_X_=_k_)
* _tableName_`(k,n,F)`: Returns the value of the user-defined CDF at _k_. Pr(_X_≤_k_)

***

## Continuous Distributions
### Beta
A continuous distribution bounded by 0 and 1.  Often used to model probabilities.
#### Parameters
* _a_: Shape parameter (>0)
* _b_: Shape parameter (>0)

#### Functions
* `Beta(a,b)`:  Returns a random variable (or EV in base case) from the Beta distribution. Real number in [0,1]
* `Beta(x,a,b,f)`: Returns the value of the Beta PDF at _x_.
* `Beta(x,a,b,F)`: Returns the value of the Beta CDF at _x_. Pr(_X_≤_x_)

***
### Exponential
Used to model the time between events.
#### Parameters
* _λ_: Average rate of events (>0)

#### Functions
* `Expo(λ)`:  Returns a random variable (or EV in base case) from the Exponential distribution. Real number >0
* `Expo(x,λ,f)`: Returns the value of the Exponential PDF at _x_.
* `Expo(x,λ,F)`: Returns the value of the Exponential CDF at _x_. Pr(_X_≤_x_)

***
### Gamma
A continuous distribution that yields positive real numbers.
#### Parameters
* _k_: Shape (>0)
* _θ_: Scale (>0)

#### Functions
* `Gam(k,θ)`:  Returns a random variable (or EV in base case) from the Gamma distribution. Real number >0
* `Gam(x,k,θ,f)`: Returns the value of the Gamma PDF at _x_.
* `Gam(x,k,θ,F)`: Returns the value of the Gamma CDF at _x_. Pr(_X_≤_x_)

***
### Gumbel
Used to model the distribution of the extrema (max/min) of a number of samples of various distributions.
#### Parameters
* _μ_: Location
* _β_: Scale (>0)

#### Functions
* `Gumb(μ,β)`:  Returns a random variable (or EV in base case) from the Gumbel distribution. Real number
* `Gumb(x,μ,β,f)`: Returns the value of the Gumbel PDF at _x_.
* `Gumb(x,μ,β,F)`: Returns the value of the Gumbel CDF at _x_. Pr(_X_≤_x_)

***
### Laplace
A continuous distribution that can be thought of as two [exponential](#exponential) distributions put back-to-back.
#### Parameters
* _μ_: Location
* _β_: Scale (>0)

#### Functions
* `Lap(μ,β)`:  Returns a random variable (or EV in base case) from the Laplace distribution. Real number
* `Lap(x,μ,β,f)`: Returns the value of the Laplace PDF at _x_.
* `Lap(x,μ,β,F)`: Returns the value of the Laplace CDF at _x_. Pr(_X_≤_x_)

***
### Logistic
A continuous distribution that resembles the [normal](#normal) distribution in shape but has heavier tails.
#### Parameters
* _μ_: Location
* _s_: Scale (>0)

#### Functions
* `Logi(μ,s)`:  Returns a random variable (or EV in base case) from the Logistic distribution. Real number
* `Logi(x,μ,s,f)`: Returns the value of the Logistic PDF at _x_.
* `Logi(x,μ,s,F)`: Returns the value of the Logistic CDF at _x_. Pr(_X_≤_x_)

***
### Log-Normal
A continuous distribution of a random variable whose logarithm follows a [normal](#normal) distribution.
#### Parameters
* _μ_: Location
* _σ_: Scale (>0)

#### Functions
* `LogN(μ,σ)`:  Returns a random variable (or EV in base case) from the Log-Normal distribution. Real number >0
* `LogN(x,μ,σ,f)`: Returns the value of the Log-Normal PDF at _x_.
* `LogN(x,μ,σ,F)`: Returns the value of the Log-Normal CDF at _x_. Pr(_X_≤_x_)

***
### Normal
Canonical bell-shaped distribution.
#### Parameters
* _μ_: Mean
* _σ_: Standard deviation

#### Functions
* `Norm(μ,σ)`:  Returns a random variable (or EV in base case) from the Normal distribution. Real number
* `Norm(x,μ,σ,f)`: Returns the value of the Normal PDF at _x_.
* `Norm(x,μ,σ,F)`: Returns the value of the Normal CDF at _x_. Pr(_X_≤_x_)

***
### Truncated Normal
A [normal](#normal) distribution bound by min/max values.  Values falling outside the bounds are re-distributed (normally) within the specified support to maintain the shape of the distribution.
#### Parameters
* _μ_: Mean
* _σ_: Standard deviation
* _a_: Minimum value
* _b_: Maximum value

#### Functions
* `tNorm(μ,σ,a,b)`:  Returns a random variable (or EV in base case) from the Truncated Normal distribution. Real number between _a_ and _b_
* `tNorm(x,μ,σ,a,b,f)`: Returns the value of the Truncated Normal PDF at _x_.
* `tNorm(x,μ,σ,a,b,F)`: Returns the value of the Truncated Normal CDF at _x_. Pr(_X_≤_x_)

***
### Pareto
A power law probability distribution.
#### Parameters
* _k_: Scale (>0) minimum possible value of _x_
* _α_: Shape (>0) Pareto index

#### Functions
* `Par(k,α)`:  Returns a random variable (or EV in base case) from the Pareto distribution. Positive real number
* `Par(x,k,α,f)`: Returns the value of the Pareto PDF at _x_.
* `Par(x,k,α,F)`: Returns the value of the Pareto CDF at _x_. Pr(_X_≤_x_)

***
### Triangular
A simple distribution to model the minimum, most likely, and maximum values of a random variable.
#### Parameters
* _a_: Minimum value, inclusive (real number)
* _b_: Maximum value, exclusive
* _c_: Mode (most likely value)
			
#### Functions
* `Tri(a,b,c)`:  Returns a random variable (or EV in base case) from the Triangular distribution. Real number in [_a_,_b_)
* `Tri(x,a,b,c,f)`: Returns the value of the Triangular PDF at _x_.
* `Tri(x,a,b,c,F)`: Returns the value of the Triangular CDF at _x_. Pr(_X_≤_x_)

***
### Triangular to Beta
Converts a [Triangular](#triangular) distribution to a [Beta](#beta)-shaped distribution using the PERT method.
#### Parameters
* _a_: Minimum value, inclusive (real number)
* _b_: Maximum value, exclusive
* _c_: Mode (most likely value)

#### Functions
* `TriBe(a,b,c)`:  Returns a random variable (or EV in base case) from the resulting Beta-shaped distribution. Real number in [_a_,_b_)
* `TriBe(x,a,b,c,f)`: Returns the value of the resulting Beta-shaped PDF at _x_.
* `TriBe(x,a,b,c,F)`: Returns the value of the resulting Beta-shaped CDF at _x_. Pr(_X_≤_x_)

***
### Uniform
Used to model a continuous distribution where all values are equally likely.
#### Parameters
* _a_: Minimum value, inclusive
* _b_: Maximum value, exclusive

#### Functions
* `Unif(a,b)`:  Returns a random variable (or EV in base case) from the Uniform distribution. Real number in [_a_,_b_)
* `Unif(x,a,b,f)`: Returns the value of the Uniform PDF at _x_.
* `Unif(x,a,b,F)`: Returns the value of the Uniform CDF at _x_. Pr(_X_≤_x_)

***
### Weibull
Often used to model time-to-failure.
#### Parameters
* _a_: Shape parameter (>0)
* _b_: Scale parameter (>0)

#### Functions
* `Weib(a,b)`:  Returns a random variable (or EV in base case) from the Weibull distribution. Real number >0
* `Weib(x,a,b,f)`: Returns the value of the Weibull PDF at _x_.
* `Weib(x,a,b,F)`: Returns the value of the Weibull CDF at _x_. Pr(_X_≤_x_)