### Node Types
Decision trees are comprised of 3 types of nodes:
   * ![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) Decision nodes define decision points in the model.  These nodes indicate choices that are under your control.
   * ![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) Chance nodes define probability events in the model.  
   * ![Terminal node](https://github.com/zward/Amua/blob/gh-pages/images/terminalNode_16.png) Terminal nodes define the payoffs associated with model outcomes.

### Node Attributes
* Name: Each node can be given a name.  Names do not have to be unique in the tree.
* Probability: Chance nodes <img src="https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png" width=12> must have probabilities that sum to `1.0`.  The letter **_c_** or **_C_** is used to indicate a complementary probability (i.e. sums to `1.0`). 
* Payoffs: Terminal nodes <img src="https://github.com/zward/Amua/blob/gh-pages/images/terminalNode_16.png" width=12> contain payoff values for each model dimension. 
* Costs: Intermediate costs (also called 'tolls') can be added to decision <img src="https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png" width=12> or chance <img src="https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png" width=12> nodes by clicking the cost button <img src="https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png" width=12> on the toolbar or pop-up menu. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.
* Notes: More information (ex: notes, citations/sources, etc.) about nodes can be entered in the notes pane <img src="https://github.com/zward/Amua/blob/gh-pages/images/notes.png" width=12> at the bottom of the screen.

### Tree Results
After the model is run the expected values for each branch will be displayed on the canvas to the right of each chance node <img src="https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png" width=12>.  The number of individuals in the cohort who end up at the end of each branch will also be displayed to the right of each terminal node <img src="https://github.com/zward/Amua/blob/gh-pages/images/terminalNode_16.png" width=12>.