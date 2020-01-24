## Contents
1. [Overview](#overview)
2. [One Way](#one-way) ![One way icon](https://github.com/zward/Amua/blob/gh-pages/images/oneWay.png) 
3. [Tornado Diagram](#tornado-diagram) ![Tornado](https://github.com/zward/Amua/blob/gh-pages/images/tornado.png)
4. [Threshold Analysis](#threshold-analysis) ![Threshold](https://github.com/zward/Amua/blob/gh-pages/images/threshold.png)
5. [Stacked One Way](#stacked-one-way) ![Stacked](https://github.com/zward/Amua/blob/gh-pages/images/oneWayStacked_16.png)
6. [Two Way](#two-way) ![Two-Way](https://github.com/zward/Amua/blob/gh-pages/images/twoWay.png)
7. [Probabilistic (PSA)](#probabilistic) ![PSA](https://github.com/zward/Amua/blob/gh-pages/images/psa.png)

## Overview
Amua has several types of sensitivity analyses available.  Sensitivity analyses can only be run on [parameters](https://github.com/zward/Amua/wiki/Parameters), however, so if you want to include a model parameter in a sensitivity analysis make sure that it is defined first.  All sensitivity results can be exported to CSV files for use in other programs.

## One Way 
Performs a one-way sensitivity analysis on the selected parameter in the table (highlighted in blue).  Enter a min/max value and the number of intervals. The dashed line indicates the base case parameter value.

![One way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenOneWay.png)

## Tornado Diagram
Creates a tornado diagram showing how sensitive the model results are to upper/lower bounds of the parameters in the table.  Only parameters with min/max values entered will be included in the diagram.

![Tornado screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTornado.png)

## Threshold Analysis
Performs a one-way sensitivity analysis on the selected parameter and identifies the value at which 2 selected strategies yield the same outcome of interest. The dashed line indicates the base case parameter value.

A numerical ‘tolerance’ can be specified for what is considered ‘equal’ – i.e. how close the strategies have to be for them to be considered to intersect.  Setting a looser tolerance can help the model converge more quickly to an approximation when model outcomes are discrete (e.g. Monte Carlo simulation) and/or take a long time to run. 

![Threshold screen](https://github.com/zward/Amua/blob/gh-pages/images/screenThreshold.png)

Note:  _Amua performs a binary search of the parameter neighborhood to identify the intersection of strategies.  This procedure may be sensitive to the choice of search bounds (min/max values) so care should be taken if there are multiple intersections or convergence is not achieved._

## Stacked One Way
Performs a series of one-way sensitivity analyses on parameters in the table and determines the best strategy at each value.  Enter min/max values for parameters and the number of intervals.  Results can be viewed in parameter space or by model outcomes.

![Stacked1](https://github.com/zward/Amua/blob/gh-pages/images/screenStacked1.png)

![Stacked2](https://github.com/zward/Amua/blob/gh-pages/images/screenStacked2.png)

## Two Way
Performs a two-way sensitivity analysis of the selected parameters.  

### Area Chart
For each combination of values (a grid defined by min/max values and intervals for each parameter) the model determines which strategy is optimal to minimize/maximize the outcome of interest.

![Two-way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTwoWay.png)

### Surface Chart
A surface chart of model outcomes for a particular strategy is also displayed for two-way sensitivity analysis.  While a large number of intervals results in a smoother area chart, this can result in difficultly visualizing the surface chart - different intervals may be needed depending on which chart you are creating.  The surface chart is based on the [Java Surface Plot](http://javasurfaceplot.sourceforge.net) package and is interactive:
* Rotate: Mouse Click & Drag
* Zoom: Shift Key + Mouse Click & Drag
* Move: Control Key + Mouse Click & Drag

![Two-way screen](https://github.com/zward/Amua/blob/gh-pages/images/screenTwoWaySurface.png)

## Probabilistic
A probabilistic sensitivity analysis (PSA) samples all model parameters simultaneously (see [distributions](https://github.com/zward/Amua/wiki/Distributions)).  The random number generator used to sample parameters can be seeded.

The distribution of model results can be viewed:

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSA.png)

Specific sampled parameters can be selected:

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSAParams.png)

Ratio outcomes (CEA or BCA results) can be viewed as scatter plots:

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSAScatter.png)

A cost-effectiveness acceptability curve (CEAC) can also be viewed for CEA/BCA results:

![PSA screen](https://github.com/zward/Amua/blob/gh-pages/images/screenPSA_CEAC.png)
