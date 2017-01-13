##Overview
There are several probability distributions built-in to Amua.  Distributions can be used to model:
* The expected value of a distribution - used in base case simulations
* The probability density/mass of a distribution - indicated by the parameter _**f**_ 
* The cumulative probability of a distribution - indicated by the parameter _**F**_ 
* A random variable drawn from the distribution - used in probabilistic [sensitivity analysis](https://github.com/zward/Amua/wiki/Sensitivity-Analysis)

Distributions will turn green in the formula bar. Hovering over a distribution name in the formula bar will show a tool-tip with more information.

##List of Distributions
* [Discrete](#discrete-distributions)
   * [Binomial](#binomial)

##Discrete Distributions
###Binomial
Used to model the number of successes that occur in a fixed number of repeated trials.
####Parameters
* _k_: Number of successes
* _n_: Number of trials
* _p_: Probability of success

####Functions
* `Bin(n,p)`:  Returns a random variable (or EV in base case) following the Binomial distribution. Integer in {0,1,...,_n_}
* `Bin(k,n,p,f)`: Returns the value of the Binomial PMF at _k_. Probability mass Pr(_X_=_k_)
* `Bin(k,n,p,F)`: Returns the value of the Binomial CDF at _k_. Cumulative probability Pr(_X_≤_k_)
