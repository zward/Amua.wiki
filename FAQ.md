## Frequently Asked Questions
[What is the difference between a parameter and a variable?](#What-is-the-difference-between-a-parameter-and-a-variable)   
[Why does it say my probabilities do not sum to 1?](#Why-does-it-say-my-probabilities-do-not-sum-to-1)   
[What is the order of operations at each node?](#What-is-the-order-of-operations-at-each-node)   
[How do I report a bug?](#How-do-I-report-a-bug)   
[How do I request a new feature?](#How-do-I-request-a-new-feature)   
[Is Amua stable?](#Is-Amua-stable)

***
#### What is the difference between a parameter and a variable?

[Parameters](https://github.com/zward/Amua/wiki/Parameters) are fixed for a given simulation and can be explored in [sensitivity analyses](https://github.com/zward/Amua/wiki/Sensitivity-Analysis) or fit via [model calibration](https://github.com/zward/Amua/wiki/Model-Calibration).  Parameters are used to explore *2nd-order* or *parameter* uncertainty.   

[Variables](https://github.com/zward/Amua/wiki/Variables) can change within a simulation - either over time (via variable updates), or across individuals in a Monte Carlo simulation.  You could use variables to count the number of events an individual experiences, or to model heterogeneity in a cohort.  Variables can thus be used to track events or explore *1st-order* or *stochastic* uncertainty.

Example:  Suppose you are developing a Monte Carlo HIV model and want each individual to have their own CD4 count drawn from a distribution.  You could use *parameters* to specify the distribution (e.g. mean and variance) and use a *variable* called CD4 to assign each person a value sampled from the distribution.
***
#### Why does it say my probabilities do not sum to 1?
Computers store numbers using finite precision, so there will be times when your probabilities do not sum exactly to 1.0.
Amua has a tolerance of 10<sup>-8</sup> set internally to deal with this issue, but if you still run into it you should specify one of the probabilities as ***C*** (complementary probability) so that Amua will ensure that all probabilities sum to 1.
***
#### What is the order of operations at each node?
1. Cycle rewards are applied (if Markov State)
2. Costs are applied (if applicable)
3. Explicit variable updates (if applicable)
4. Implicit (dependent) variable updates (if applicable)
5. Child probabilities are calculated

***
#### How do I report a bug?
You can report bugs by [submitting an issue](https://github.com/zward/Amua/issues).  
Some guidelines for submitting a helpful bug report:   
* Check the list of issues first to see if the problem has already been submitted  
* Include a copy of the error log (Help -> Error Log).  Even if the error was not recorded the log has system information that might be useful
* Describe how to reproduce the problem
* If the error log is empty you can usually get more information by running Amua from the command line since the console should capture any error reporting that doesn't get recorded by the error log
***
#### How do I request a new feature?
You can request new features by [submitting an issue](https://github.com/zward/Amua/issues).  
Here is a general road map of planned future development:
1. Stability: Early versions of Amua are focused on fleshing out basic features and fixing bugs
2. Calibration methods: Adding other methods for model calibration
3. Performance: Future versions will focus on improving performance (e.g. multi-threading and distributed computing options)
4. Enhancements: Adding other model types and support for other languages

***
#### Is Amua stable?
Amua is still in the early stages of development, but every effort will be made to ensure that new versions of Amua will be backwards compatible with models developed in earlier versions.  Models are saved in XML format, so in the worst case scenario, the tags in older models can be updated to be compatible with newer versions.
***