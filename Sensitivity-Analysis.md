##Contents
1. [Overview](#overview)
2. [One Way](#one-way) ![One-Way](https://github.com/zward/Amua/blob/gh-pages/images/oneWay.png) 
3. [Tornado Diagram](#tornado-diagram) ![Tornado](https://github.com/zward/Amua/blob/gh-pages/images/tornado.png)
4. [Threshold Analysis](#threshold-analysis) ![Threshold](https://github.com/zward/Amua/blob/gh-pages/images/threshold.png)
5. [Two Way](#two-way) ![Two-Way](https://github.com/zward/Amua/blob/gh-pages/images/twoWay.png)
6. [Probabilistic (PSA)](#probabilistic-(PSA))

##Overview
Amua has several types of sensitivity analyses available.  Sensitivity analyses can only be run on variables, however, so if you want to include a model parameter in a sensitivity analysis make sure that it is defined as a variable first.  You can select which model dimension is explored, or a ratio of two dimensions (such as Cost/QALY) can be selected as the outcome of interest.  All sensitivity results can be exported to CSV files for use in other programs.

##One Way ![One-Way](https://github.com/zward/Amua/blob/gh-pages/images/oneWay.png)
Performs a one-way sensitivity analysis on the selected variable in the table (highlighted in blue).  Enter a min/max value and the number of intervals.

![One way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenOneWay.png)

##Tornado Diagram ![Tornado](https://github.com/zward/Amua/blob/gh-pages/images/tornado.png)
Creates a tornado diagram showing how sensitive the model results are to upper/lower bounds of the variables in the table.  Only variables with min/max values entered will be included in the diagram.

![Tornado screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTornado.png)

##Threshold Analysis ![Threshold](https://github.com/zward/Amua/blob/gh-pages/images/threshold.png)
Performs a one-way sensitivity analysis on the selected variable and identifies the value at which 2 selected strategies yield the same outcome of interest.  

![Threshold screen](https://github.com/zward/Amua/blob/gh-pages/images/screenThreshold.png)

Note:  _Currently the model performs a binary search of the parameter neighborhood to identify the intersection of strategies.  This procedure may be sensitive to the choice of search bounds (min/max values) so care should be taken if there are multiple intersections or convergence is not achieved._

##Two Way ![Two-Way](https://github.com/zward/Amua/blob/gh-pages/images/twoWay.png)
Performs a two-way sensitivity analysis of the selected variables.  For each combination of values (a grid defined by min/max values and intervals for each variable) the model determines which strategy is optimal to minimize/maximize the outcome of interest.

![Two-way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTwoWay.png)

##Probabilistic (PSA) ![PSA](https://github.com/zward/Amua/blob/gh-pages/images/psa.png)
Samples from all model variables simultaneously (see Distributions).  Results and sampled variables can be viewed in various formats: sorted by iteration or quantile, or plotted by probability/cumulative probability distribution.  Variables can be sampled using common random numbers by setting a seed.  Sampling can also be done independently or linked across all variables (i.e. one quantile is drawn per iteration and applied to all variables).

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSA.png)

Ratio outcomes can be viewed as scatter plots:

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSAScatter.png)
