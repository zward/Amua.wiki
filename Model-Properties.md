
Model properties can be accessed from the main menu under Model -> Properties.

### Analysis Properties
<img src="https://github.com/zward/Amua/blob/gh-pages/images/screenProperties-Analysis.png" width=370>

#### Model Dimensions
By default, decision trees in Amua are created with Costs as the outcome of interest, but other dimensions can be easily added. For example, Costs, QALYs, and Deaths could all be used simultaneously in the model.  Each dimension should be given a symbol for the model display, and dimensions are separated by a semi-colon `;` in the data entry fields. The number of decimal places reported by the model can also be specified here. Ratios of two dimensions can also be used as the outcome of interest for sensitivity analyses.

#### Analysis Type
* Expected Value: Calculates the expected value of each model dimension
* Cost-Effectiveness Analysis (CEA): Calculates the incremental cost-effectiveness ratio (ICER) of all strategies compared to the specified baseline strategy.  Model dimensions must be selected as 'Costs' and 'Effects'
* Benefit-Cost Analysis (BCA): Calculates the net monetary benefit (NMB) of all strategies based on the specified willingness-to-pay (WTP) threshold.  Model dimensions must be selected as 'Costs' and 'Effects'

### Simulation Properties
<img src="https://github.com/zward/Amua/blob/gh-pages/images/screenProperties-Simulation.png" width=370>

Models can be run as a cohort simulation or as an individual-level Monte Carlo simulation.  If Monte Carlo is selected the random number generator can be seeded so that the same results can be obtained each time the model is run.