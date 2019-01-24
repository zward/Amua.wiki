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

The value of each variable is also recorded in the trace each cycle.  In Monte Carlo Markov models the expected value (i.e. mean across individuals) of each variable is recorded.

### Node Attributes
* Name: Each node can be given a name.  Markov State <img src="https://github.com/zward/Amua/blob/gh-pages/images/markovState_16.png" width=12> names must be unique within the Markov Chain <img src="https://github.com/zward/Amua/blob/gh-pages/images/markovChain_16.png" width=12>.
* Probability: Chance nodes <img src="https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png" width=12> must have probabilities that sum to `1.0`. Markov States <img src="https://github.com/zward/Amua/blob/gh-pages/images/markovState_16.png" width=12> must have initial probabilities (i.e. starting prevalence) that sum to `1.0`.  The letter **_c_** or **_C_** can be entered to indicate a complementary probability (i.e. sums to `1.0`). 
* Rewards: Cycle rewards for each Markov State <img src="https://github.com/zward/Amua/blob/gh-pages/images/markovState_16.png" width=12> can be defined for each dimension in the model.  Rewards that vary by cycle can be defined using a [table](https://github.com/zward/Amua/wiki/Tables) or other [math expression](https://github.com/zward/Amua/wiki/Math).  A half-cycle correction and/or discounting can also be applied in [Markov Properties](https://github.com/zward/Amua/wiki/Model-Properties#markov-properties).         
* State Transition: The next Markov State <img src="https://github.com/zward/Amua/blob/gh-pages/images/markovState_16.png" width=12> must be entered for each transition node <img src="https://github.com/zward/Amua/blob/gh-pages/images/stateTransition_16.png" width=12>.   
* Termination Condition:  A termination condition must be specified for each Markov Chain <img src="https://github.com/zward/Amua/blob/gh-pages/images/markovChain_16.png" width=12>.  The chain runs until the condition evaluates to `true`.
* Variable Updates: <img src="https://github.com/zward/Amua/blob/gh-pages/images/variable.png" width=12> Variable update expressions can be added to nodes by clicking the Add/Remove Variable Update button <img src="https://github.com/zward/Amua/blob/gh-pages/images/updateVariable_16.png" width=12> on the toolbar or pop-up menu.  See [variables](https://github.com/zward/Amua/wiki/Variables) for more information.
* Costs: Costs (or transition rewards) can be added to nodes by clicking the cost button <img src="https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png" width=12> on the toolbar or pop-up menu.
* Notes: More information (ex: notes, citations/sources, etc.) about nodes can be entered in the notes pane <img src="https://github.com/zward/Amua/blob/gh-pages/images/notes.png" width=12> at the bottom of the screen.


### Markov Properties
See [model properties](https://github.com/zward/Amua/wiki/Model-Properties#markov-properties)