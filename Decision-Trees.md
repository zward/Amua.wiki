## Contents
1. Model Workspace and Properties
2. Building a Tree
3. Running the Tree
4. Display Options

## Model Workspace and Properties

### Workspace Layout
The workspace for decision trees is comprised of 3 resizable components:

![Workspace](https://github.com/zward/Amua/blob/gh-pages/images/treeWorkspace.png)

1. Canvas: The model is displayed on the main canvas which can be edited by using the toolbar or by right-clicking on model nodes.
2. Variable Sidebar: The sidebar displays variables used in the model.  The sidebar can be collapsed/expanded by pressing the small triangle buttons on the sidebar.
3. Bottom Pane: The bottom area of the screen displays information about the current model.
   * ![Console](https://github.com/zward/Amua/blob/gh-pages/images/console.png) Console: Displays model output and messages 
   * ![Formula](https://github.com/zward/Amua/blob/gh-pages/images/formula.png) Formula Bar: Editor for probabilities or payoffs.  Variables, functions, and distributions are color-coded for visual ease
   * ![Notes](https://github.com/zward/Amua/blob/gh-pages/images/notes.png) Notes: Interactive notes pane to display information about nodes in the tree 

### Model Properties
Model properties can be accessed from the main menu under Model -> Properties.

![Properties](https://github.com/zward/Amua/blob/gh-pages/images/properties.png)
#### Model Dimensions
By default, decision trees in Amua are created with Costs as the outcome of interest, but other dimensions can be easily added. For example, Costs, QALYs, and Deaths could all be used simultaneously in the model.  Each dimension should be given a symbol for the model display, and dimensions are separated by a semi-colon ‘;’ in the data entry fields.  Ratios of two dimensions can also be used as the outcome of interest for sensitivity analyses.
#### Decimal Precision
The number of decimal places reported by the model can also be specified here.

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
* Costs: Intermediate costs can also be added to decision or chance nodes by clicking the cost button ![Costs](https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png) on the toolbar or pop-up menu. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.
* Notes: More information (ex: notes, citations/sources, etc.) about nodes can be entered in the notes pane at the bottom of the screen.

Probabilities, payoffs, and costs can be edited on the canvas or the formula bar at the bottom.  The entries will be evaluated when the field/formula bar loses focus and the text will turn red in the event of an error.