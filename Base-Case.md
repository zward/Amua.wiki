### Base Case
Selecting Run -> Run Model or clicking the run button ![Run tree](https://github.com/zward/Amua/blob/gh-pages/images/runTree.png) will run the base case of the model.

In the base case there is no parameter uncertainty.  That is, all [parameters](https://github.com/zward/Amua/wiki/Parameters) are deterministic and any parameter [distributions](https://github.com/zward/Amua/wiki/Distributions) are set to the their expected values.

However, there is stochastic uncertainty in the base case for Monte Carlo simulations, so individual-level [variable](https://github.com/zward/Amua/wiki/Variables) distributions will be sampled from.  The random number generator can be seeded (see [simulation properties](https://github.com/zward/Amua/wiki/Model-Properties#simulation-properties)) so that the same results are obtained each time the base case is run.