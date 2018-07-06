### Node Types
Markov models are comprised of 5 types of nodes:
   * ![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) Decision nodes define decision points in the model.  These nodes indicate choices that are under your control.
   * ![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) Chance nodes define probability events in the model.  
   * ![Markov Chain](https://github.com/zward/Amua/blob/gh-pages/images/markovChain_16.png) A Markov Chain contains a set of discrete Markov states and the transitions between them.   
   * ![Markov State](https://github.com/zward/Amua/blob/gh-pages/images/markovState_16.png) Markov States are a set of mutually exclusive, completely exhaustive discrete states in the model.   
   * ![State Transition](https://github.com/zward/Amua/blob/gh-pages/images/stateTransition_16.png) State Transitions define the allowable transitions between Markov States.   

### Markov Trace
The current model cycle is represented by the variable **_t_**.  The model begins at cycle `0` and all transitions are assumed to happen at the end of each cycle.

The Markov Trace records the prevalence of each state and rewards/counters for each cycle and can be referenced by the variable **_trace_**[_cycle_,_column_] where _cycle_ is the model cycle and _column_ is either the column index (integer) or column name (string) in the trace.

### Counters
Counters ![Counter](https://github.com/zward/Amua/blob/gh-pages/images/counter.png) can be defined to keep track of model events and dynamically update expressions as the model runs.  Counters are updated via Counter Update ![Counter Updates](https://github.com/zward/Amua/blob/gh-pages/images/updateCounter_16.png) expressions attached to nodes (see below).

Counter names can be referenced globally (like variables), but counter values are updated separately within each Markov Chain. In cohort models, each counter has a single value per model cycle and counter updates are performed by multiplying the update expression by the current prevalence at the specified node. In Monte Carlo models the counters for each individual are updated separately, allowing for heterogeneity to be modeled.  

### Node Attributes
* Name: Each node can be given a name.  Markov State names must be unique within the Markov Chain.
* Probability: Chance nodes must have probabilities that sum to `1.0`.  Markov States must have initial probabilities (i.e. starting prevalence) that sum to `1.0`.  Probabilities can be entered as decimals, fractions, formulas, variables, or the letter **_c_** or **_C_** can be entered to indicate a complementary probability (i.e. sums to `1.0`). 
* Rewards: Cycle rewards for each Markov State can be defined for each dimension in the model.  Variable rewards by cycle can be defined using a table or other math expression.  A half-cycle correction can also be applied in Markov Properties.         
* State Transition: The next Markov state must be entered for each transition node.   
* Termination Condition:  A termination condition must be specified for each Markov Chain.  The chain runs until the condition evaluates to `true`.
* Counter Updates: Counter update expressions can be added to nodes by clicking the Add/Remove Counter Update button ![Counter Updates](https://github.com/zward/Amua/blob/gh-pages/images/updateCounter_16.png) on the toolbar or pop-up menu.  Counter Updates are applied on entry to each node before any other node attributes are evaluated.  Only one counter update field is provided per node, but multiple expressions can be entered by placing `;` symbols between each update expression. Counters are updated via assignment operators that change the value of the current counter.  The following assignment operators are allowed.  For these examples the counter is initialized to `counter = 3`.

|Operator|Description|Example|
|:------:|-----------|-------|
|`=`     |Equals|`counter = 3 + 3` -> `counter=6`|
|`++`    |Increment by `1`|`counter++` -> `counter=4`|
|`--`    |Decrement by `1`|`counter--` -> `counter=2`|
|`+=`    |Add to the current value|`counter+=2` -> `counter=5`|
|`-=`    |Subtract from the current value|`counter-=2` -> `counter=1`|
|`*=`    |Multiply the current value|`counter*=2` -> `counter=6`|
|`/=`    |Divide the current value|`counter/=2` -> `counter=1.5`|

* Costs: Intermediate costs (also called 'tolls') can be added to decision, chance, or transition nodes by clicking the cost button ![Costs](https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png) on the toolbar or pop-up menu. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.
* Notes: More information (ex: notes, citations/sources, etc.) about nodes can be entered in the notes pane at the bottom of the screen.


### Markov Properties