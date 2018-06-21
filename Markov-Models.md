### Node Types
Markov models are comprised of 5 types of nodes:
   * ![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) Decision nodes define decision points in the model.  These nodes indicate choices that are under your control.
   * ![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) Chance nodes define probability events in the model.  
   * ![Markov Chain](https://github.com/zward/Amua/blob/gh-pages/images/markovChain_16.png) A Markov Chain contains a set of discrete Markov states and the transitions between them.   
   * ![Markov State](https://github.com/zward/Amua/blob/gh-pages/images/markovState_16.png) Markov States are a set of mutually exclusive, completely exhaustive discrete states in the model.   
   * ![State Transition](https://github.com/zward/Amua/blob/gh-pages/images/stateTransition_16.png) State Transitions define the allowable transitions between Markov States.   

### Node Attributes
* Name: Each node can be given a name.  Names do not have to be unique in the tree.
* Probability: Chance nodes must have probabilities that sum to 1.0.  Probabilities can be entered as decimals, fractions, formulas, variables, or the letter _c_ or _C_ can be entered to indicate a complementary probability (i.e. sums to 1.0). 
* Payoffs: Terminal nodes contain payoff values for each model dimension.  Payoffs can be entered as decimals, fractions, formulas, or variables.
* Costs: Intermediate costs (also called 'tolls') can be added to decision or chance nodes by clicking the cost button ![Costs](https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png) on the toolbar or pop-up menu. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.
* Notes: More information (ex: notes, citations/sources, etc.) about nodes can be entered in the notes pane at the bottom of the screen.

Probabilities, payoffs, and costs can be edited on the canvas or the formula bar at the bottom.  The entries will be evaluated when the field/formula bar loses focus and the text will turn red in the event of an error.

Node attributes can also be changed using Find/Replace ![Find](https://github.com/zward/Amua/blob/gh-pages/images/find.png) under the Edit menu.  The scope of the find/replace operation can be made global or field-specific (e.g. only affect payoffs, etc.)

### Markov Trace

### Markov Properties