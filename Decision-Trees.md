# Decision Trees
Amua contains a rich set of features for developing Decision Tree models. 

## Node Types
Decision trees are comprised of 3 types of nodes:

![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) Decision nodes define decision points in the model.  These nodes indicate choices that are under your control.

![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) Chance nodes define probability events in the model.  Probabilities can be entered as decimals, fractions, formulas, or the letter _c_ or _C_ can be entered to indicate complementary probabilities (i.e. sums to 1.0). 

![Terminal node](https://github.com/zward/Amua/blob/gh-pages/images/terminalNode_16.png) Terminal nodes define the payoffs associated with model outcomes.

![Costs](https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png) In addition to defining outcomes for terminal nodes, intermediate costs can also be added to decision or chance nodes. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.

## Model Properties
Model properties can be accessed from the main menu under Model -> Properties.

![Properties](https://github.com/zward/Amua/blob/gh-pages/images/properties.png)
#### Model Dimensions
By default, decision trees in Amua are created with Costs as the outcome of interest, but other dimensions can be easily added. For example, Costs, QALYs, and Deaths could all be used simultaneously in the model.  Each dimension should be given a symbol for the model display, and dimensions are separated by a semi-colon ‘;’ in the data entry fields.  Ratios of two dimensions can also be used as the outcome of interest for sensitivity analyses.
#### Decimal Precision
The number of decimal places reported by the model can also be specified here.

