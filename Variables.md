Unlike parameters which are fixed for a given run of the model, variables can change within a simulation.

Variables may change across people, allowing heterogeneity to be modeled, or they may change over time. 

Variables are local in scope to each model strategy or Markov chain.


Variables ![variable](https://github.com/zward/Amua/blob/gh-pages/images/counter.png) can be defined to keep track of model events and dynamically update expressions as the model runs.  Variables are updated via Variable Update ![Counter Updates](https://github.com/zward/Amua/blob/gh-pages/images/updateCounter_16.png) expressions attached to nodes (see below).

Variable names can be referenced globally (like parameters), but variable values are updated separately within each strategy or Markov Chain. In cohort models, each variable has a single value per model cycle and updates are performed by multiplying the update expression by the current prevalence at the specified node. In Monte Carlo models the variables for each individual are updated separately, allowing for heterogeneity to be modeled.  

### Variable Updates
Variable update expressions can be added to nodes by clicking the Add/Remove Variable Update button ![Variable Updates](https://github.com/zward/Amua/blob/gh-pages/images/updateCounter_16.png) on the toolbar or pop-up menu.  Variable Updates are applied on entry to each node before any other node attributes are evaluated.  Only one variable update field is provided per node, but multiple expressions can be entered by placing `;` symbols between each update expression. Variables are updated via assignment operators that change the value of the current variable.  The following assignment operators are allowed.  For these examples the variable is initialized to `var = 3`.

|Operator|Description|Example|
|:------:|-----------|-------|
|`=`     |Equals|`var = 3 + 3` -> `var=6`|
|`++`    |Increment by `1`|`var++` -> `var=4`|
|`--`    |Decrement by `1`|`var--` -> `var=2`|
|`+=`    |Add to the current value|`var+=2` -> `var=5`|
|`-=`    |Subtract from the current value|`var-=2` -> `var=1`|
|`*=`    |Multiply the current value|`var*=2` -> `var=6`|
|`/=`    |Divide the current value|`var/=2` -> `var=1.5`|