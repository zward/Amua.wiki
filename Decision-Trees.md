## Model Workspace and Properties

### Workspace Layout
The workspace for decision trees is comprised of 3 resizable components:

![Terminal node](https://github.com/zward/Amua/blob/gh-pages/images/treeWorkspace.png)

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

## Building a Decision Tree
### Node Types
Decision trees are comprised of 3 types of nodes:
   * ![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) Decision nodes define decision points in the model.  These nodes indicate choices that are under your control.
   * ![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) Chance nodes define probability events in the model.  
   * ![Terminal node](https://github.com/zward/Amua/blob/gh-pages/images/terminalNode_16.png) Terminal nodes define the payoffs associated with model outcomes.

### Adding Nodes

### Node Attributes
Probabilities can be entered as decimals, fractions, formulas, or the letter _c_ or _C_ can be entered to indicate complementary probabilities (i.e. sums to 1.0). 
![Costs](https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png) In addition to defining outcomes for terminal nodes, intermediate costs can also be added to decision or chance nodes. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.
