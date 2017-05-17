## Contents
1. [Overview](#overview)
2. [One Way](#one-way) ![One way icon](https://github.com/zward/Amua/blob/gh-pages/images/oneWay.png) 
3. [Tornado Diagram](#tornado-diagram) ![Tornado](https://github.com/zward/Amua/blob/gh-pages/images/tornado.png)
4. [Threshold Analysis](#threshold-analysis) ![Threshold](https://github.com/zward/Amua/blob/gh-pages/images/threshold.png)
5. [Two Way](#two-way) ![Two-Way](https://github.com/zward/Amua/blob/gh-pages/images/twoWay.png)
6. [Probabilistic (PSA)](#probabilistic) ![PSA](https://github.com/zward/Amua/blob/gh-pages/images/psa.png)

## Overview
Amua has several types of sensitivity analyses available.  Sensitivity analyses can only be run on [variables](https://github.com/zward/Amua/wiki/Variables), however, so if you want to include a model parameter in a sensitivity analysis make sure that it is defined as a variable first.  You can select which model dimension is explored, or a ratio of two dimensions (such as Cost/QALY) can be selected as the outcome of interest.  All sensitivity results can be exported to CSV files for use in other programs.

## One Way 
Performs a one-way sensitivity analysis on the selected variable in the table (highlighted in blue).  Enter a min/max value and the number of intervals.

![One way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenOneWay.png)

## Tornado Diagram
Creates a tornado diagram showing how sensitive the model results are to upper/lower bounds of the variables in the table.  Only variables with min/max values entered will be included in the diagram.

![Tornado screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTornado.png)

## Threshold Analysis
Performs a one-way sensitivity analysis on the selected variable and identifies the value at which 2 selected strategies yield the same outcome of interest.  

![Threshold screen](https://github.com/zward/Amua/blob/gh-pages/images/screenThreshold.png)

Note:  _Currently the model performs a binary search of the parameter neighborhood to identify the intersection of strategies.  This procedure may be sensitive to the choice of search bounds (min/max values) so care should be taken if there are multiple intersections or convergence is not achieved._

## Two Way
Performs a two-way sensitivity analysis of the selected variables.  

### Area Chart
For each combination of values (a grid defined by min/max values and intervals for each variable) the model determines which strategy is optimal to minimize/maximize the outcome of interest.

![Two-way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTwoWay.png)

### Surface Chart
A surface chart of model outcomes for a particular strategy is also displayed for two-way sensitivity analysis.  While a large number of intervals results in a smoother area chart, this can result in difficultly visualizing the surface chart - different intervals may be needed depending on which chart you are creating.  The surface chart is based on the [Java Surface Plot](http://javasurfaceplot.sourceforge.net) package and is interactive:
* Rotate: Mouse Click & Drag
* Zoom: Shift Key + Mouse Click & Drag
* Move: Control Key + Mouse Click & Drag

![Two-way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTwoWaySurface.png)

## Probabilistic
A probabilistic sensitivity analysis (PSA) samples all model variables simultaneously - see [Distributions](https://github.com/zward/Amua/wiki/Distributions).  Results and sampled variables can be viewed in various formats: sorted by iteration or quantile, or plotted by probability/cumulative probability distribution.  Variables can be sampled using common random numbers by setting a seed.  Sampling can also be done independently or linked across all variables (i.e. one quantile is drawn per iteration and applied to all variables).

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSA.png)

Ratio outcomes can be viewed as scatter plots:

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSAScatter.png)
