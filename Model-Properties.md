Model properties can be accessed from the main menu under Model -> Properties.
The following properties tabs are available:
* [Analysis](#analysis-properties)
* [Simulation](#simulation-properties)
* [Markov](#markov-properties)

***

### Analysis Properties
<img src="https://github.com/zward/Amua/blob/gh-pages/images/screenProperties-Analysis.png" width=370>

#### Model Dimensions
By default, models in Amua are created with Costs as the outcome of interest, but other dimensions can be easily added. For example, Costs, QALYs, and Deaths could all be used simultaneously in the model.  Each dimension should be given a symbol for the model display, and dimensions are separated by a semi-colon `;` in the data entry fields. The number of decimal places reported by the model can also be specified here.

|Analysis Type|Description|
|-------------|-----------|
|Expected Value|Calculates the expected value of each model dimension|
|Cost-Effectiveness Analysis (CEA)|Calculates the incremental cost-effectiveness ratio (ICER) of all strategies compared to the specified baseline strategy.  Model dimensions must be selected as 'Cost' and 'Effect'|
|Benefit-Cost Analysis (BCA)|Calculates the net monetary benefit (NMB) of all strategies based on the specified willingness-to-pay (WTP) threshold.  Model dimensions must be selected as 'Cost' and 'Benefit'|

***

### Simulation Properties
<img src="https://github.com/zward/Amua/blob/gh-pages/images/screenProperties-Simulation.png" width=370>

* Simulation type: Models can be run as a cohort simulation or as an individual-level Monte Carlo simulation.  Selecting Monte Carlo simulation enables other simulation options and the allows for the definition of subgroups (see below).  
* Cohort size/# simulations: Specifies the size of the cohort if cohort simulation is selected, or the number of individuals to simulate if Monte Carlo simulation is selected.

If Monte Carlo is selected the random number generator can be seeded so that the same results are obtained each time the model is run.

***

### Markov Properties
<img src="https://github.com/zward/Amua/blob/gh-pages/images/screenProperties-Markov.png" width=370>

Additional properties can be set for [Markov Models](https://github.com/zward/Amua/wiki/Markov-Models) <img src="https://github.com/zward/Amua/blob/gh-pages/images/markovChain_16.png" width=12>:
* Max cycles: A backstop used to stop the simulation in case the termination condition is never met   
* State Prevalence Decimals: Sets the decimal places for rounding state prevalence in the Markov Trace
* Half-cycle correction: If selected this will apply a half-cycle correction to the rewards in the first and last cycle of the simulation
* Discounting:  A discount rate can be specified for each model dimension and the first cycle in which discounting should occur can also be specified