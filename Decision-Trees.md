## Contents
1. [Model Workspace and Properties](#model-workspace-and-properties)
2. [Building a Tree](#building-a-tree)
3. [Running the Tree](#running-the-tree)
4. [Display Options](#display-options)

## Model Workspace and Properties

### Workspace Layout
The workspace for decision trees is comprised of 3 resizable components:

![Workspace](https://github.com/zward/Amua/blob/gh-pages/images/treeWorkspace.png)

1. Canvas: The model is displayed on the main canvas which can be edited by using the toolbar or by right-clicking on model nodes.
2. Variable Sidebar: The sidebar displays variables used in the model.  The sidebar can be collapsed/expanded by pressing the small triangle buttons on the sidebar.
3. Bottom Pane: The bottom area of the screen displays information about the current model.
   * ![Console](https://github.com/zward/Amua/blob/gh-pages/images/console.png) Console: Displays model output and messages 
   * ![Formula](https://github.com/zward/Amua/blob/gh-pages/images/formula.png) Formula Bar: Editor for quantitative fields.  Variables, functions, and distributions are color-coded for visual ease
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
* Costs: Intermediate costs (also called 'tolls') can be added to decision or chance nodes by clicking the cost button ![Costs](https://github.com/zward/Amua/blob/gh-pages/images/cost_16.png) on the toolbar or pop-up menu. These costs are added to any payoffs that occur later in the branch, so negative numbers should be used to capture costs.
* Notes: More information (ex: notes, citations/sources, etc.) about nodes can be entered in the notes pane at the bottom of the screen.

Probabilities, payoffs, and costs can be edited on the canvas or the formula bar at the bottom.  The entries will be evaluated when the field/formula bar loses focus and the text will turn red in the event of an error.

Node attributes can also be changed using Find/Replace ![Find](https://github.com/zward/Amua/blob/gh-pages/images/find.png) under the Edit menu.  The scope of the find/replace operation can be made global or field-specific (e.g. only affect payoffs, etc.)

## Running the Tree
#### Check Tree
You can click the check tree button ![Check tree](https://github.com/zward/Amua/blob/gh-pages/images/checkTree.png) to ensure that there are no errors before running the model.  Any errors found (such as probabilities that don't sum to 1.0) will be highlighted in yellow and must be addressed before the model can be run.  A list of errors (if any) will also be displayed on the console.
#### Run Tree
Click the run button ![Run tree](https://github.com/zward/Amua/blob/gh-pages/images/runTree.png) to run the model.  It is not necessary to check the tree first as this will be done automatically.  The expected values of each node will be appear on the canvas and summary output will be displayed on the console.

## Display Options
#### Clear
The clear button ![Clear](https://github.com/zward/Amua/blob/gh-pages/images/clearEV.png) removes any annotations (such as expected values and highlighting) from the canvas and clears the console.
#### Tree Alignment
There are a number of features to help customize your visualization of the tree:
 * OCD: Aligns all nodes horizontally (by level) and ensures adequate vertical spacing
 * ![Vertical spacing](https://github.com/zward/Amua/blob/gh-pages/images/equalY.png) Vertical Spacing: Equalizes the vertical distance between children of the selected node
 * ![Collapse](https://github.com/zward/Amua/blob/gh-pages/images/collapse.png) Collapse/Expand: Collapses or expands the sub-tree beginning at the selected node
 * ![Align Left](https://github.com/zward/Amua/blob/gh-pages/images/alignLeft.png) Align Left: Aligns terminal nodes left - nested one level to the right of their parents
 * ![Align Right](https://github.com/zward/Amua/blob/gh-pages/images/alignRight.png) Align Right: Aligns all terminal nodes to the far right

#### Zoom
The zoom slider and +/- buttons allow you to zoom in and out on the canvas

#### Screenshot
The screenshot button ![Screenshot](https://github.com/zward/Amua/blob/gh-pages/images/screenshot.png) copies a snapshot of the canvas to the clipboard that can be pasted in other applications.  You can also save an image of the canvas as a PNG, GIF, or JPEG by going to Model -> Save As... 
