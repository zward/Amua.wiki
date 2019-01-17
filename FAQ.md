## Frequently Asked Questions
[What is the difference between a parameter and a variable?](#qParamVar)   
[What does it say my probabilities don't sum to 1.0?](#qProb)



***
**What is the difference between a parameter and a variable?**   

[Parameters](https://github.com/zward/Amua/wiki/Parameters) are fixed for a given simulation and can be explored in [sensitivity analyses](https://github.com/zward/Amua/wiki/Sensitivity-Analysis) or fit via [model calibration](https://github.com/zward/Amua/wiki/Model-Calibration).  Parameters are used to explore *2nd-order* or *parameter* uncertainty.   

[Variables](https://github.com/zward/Amua/wiki/Variables) can change within a simulation - either over time (via variable updates), or across individuals in a Monte Carlo simulation.  You could use variables to count the number of events an individual experiences, or to model heterogeneity in a cohort.  Variables can thus be used to explore *1st-order* or *stochastic* uncertainty.

Example:  Suppose you are developing a Monte Carlo HIV model and want each individual to have their own CD4 count drawn from a distribution.  You could use *parameters* to specify the distribution (e.g. mean and variance) and use a *variable* called CD4 to assign each person a value sampled from the distribution.
***
- My probabilities don't sum to 1!  They sum to 0.99999999.
	Because computers use finite precision there will be times when your probabilties do not sum exactly to 1.0.
	Amua has a tolerance set internally (10^-8), but generally you should specifiy one of the probabilities as 'C' (complementary probability)
	so that Amua will ensure that the probabilities sum to 1.0
	
- How do I report a bug?
	If you get an error message, check the error log and submit a copy.
	Describe what you were doing.
	If you don't get an error message but you think there is a bug, it's important to be able to reproduce the behaviour.
	You may be able to get more information by running Amua from the command line since the console should capture any error reporting.
	Always submit your system information from the error log.
	
- Is Amua stable?
	Amua is still in the early stages of development, but every effort will be made to ensure that new versions of Amua
	will be backwards compatible with models developed in earlier versions.
	Early versions of Amua are focused on basic features.
	Next versions will focus on performance (e.g. multi-threading options)
	Next comes other model types
	
- What is the order of note updates?
	
- How do I cite Amua?
	Still working on a paper...  For now cite the website


