
## Building a Tree
### Node Types
Decision trees are comprised of 3 types of nodes:
   * ![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) Decision nodes define decision points in the model.  These nodes indicate choices that are under your control.
   * ![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) Chance nodes define probability events in the model.  
   * ![Terminal node](https://github.com/zward/Amua/blob/gh-pages/images/terminalNode_16.png) Terminal nodes define the payoffs associated with model outcomes.

### Adding Nodes
Child nodes can be added to a selected ![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) decision or ![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) chance node in a few ways:
   * Double-click:  This will add 2 chance nodes to the selected node if it has no children - otherwise only 1 chance node will be added
   * Toolbar:  Click the appropriate node type on the toolbar to add it to the tree
   * Right-click:  Right-click on the parent node to show the pop-up menu, then choose Add -> and select the node type
   * Copy/Paste: Existing sub-trees can be copied and pasted elsewhere in the tree using the Edit menu, pop-up menu, or keyboard shortcuts (Ctrl-C, Ctrl-V)

### Changing Node Types
![Change type](https://github.com/zward/Amua/blob/gh-pages/images/changeType.png) Chance and terminal nodes can be switched back and forth via the toolbar or the pop-up menu.

### Removing Nodes
Nodes and sub-trees can be deleted by selecting the node/root of the sub-tree and pressing 'Delete' on the keyboard, or by clicking 'Delete' on the pop-up menu.  Nodes/sub-trees can also be cut and pasted elsewhere using the Edit menu, pop-up menu, or keyboard shortcuts (Ctrl-X, Ctrl-V)

### Node Attributes
* Name: Each node can be given a name.  Names do not have to be unique in the tree.
* Probability: Chance nodes must have probabilities that sum to 1.0.  Probabilities can be entered as decimals, fractions, formulas, variables, or the letter _c_ or _C_ can be entered to indicate a complementary probability (i.e. sums to 1.0). 
* Payoffs: Terminal nodes contain payoff values for each model dimension.  Payoffs can be entered as decimals, fractions, formulas, or variables.
* Costs: Intermediate costs (also called 'tolls') can be added to decision or chance nodes by clicking the cost button ![Costs](https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png) on the toolbar or pop-up menu. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.
* Notes: More information (ex: notes, citations/sources, etc.) about nodes can be entered in the notes pane at the bottom of the screen.

Probabilities, payoffs, and costs can be edited on the canvas or the formula bar at the bottom.  The entries will be evaluated when the field/formula bar loses focus and the text will turn red in the event of an error.

Node attributes can also be changed using Find/Replace ![Find](https://github.com/zward/Amua/blob/gh-pages/images/find.png) under the Edit menu.  The scope of the find/replace operation can be made global or field-specific (e.g. only affect payoffs, etc.)
