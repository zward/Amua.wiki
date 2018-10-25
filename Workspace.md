[Model Workspace and Properties](#model-workspace-and-properties)   
[Building a Model](#building-a-model)   
[Running a Model](#running-a-model)   
[Display Options](#display-options)   

## Model Workspace and Properties

### Workspace Layout
The workspace for decision trees is comprised of 3 resizable components:

![Workspace](https://github.com/zward/Amua/blob/gh-pages/images/screenWorkspace.png)

1. Canvas: The model is displayed on the main canvas which can be edited by using the toolbar or by right-clicking on model nodes.
2. Object Sidebar: The sidebar displays [model objects](https://github.com/zward/Amua/wiki/Model-Objects).  The sidebar can be collapsed/expanded by pressing the small triangle buttons on the sidebar.
3. Bottom Pane: The bottom area of the screen displays information about the current model.
   * ![Console](https://github.com/zward/Amua/blob/gh-pages/images/console.png) Console: Displays model output and messages. Model objects are color-coded for visual ease and display more information if hovered over
   * ![Notes](https://github.com/zward/Amua/blob/gh-pages/images/notes.png) Notes: Interactive notes pane to display information about nodes in the tree 
   * ![Parameter sets](https://github.com/zward/Amua/blob/gh-pages/images/notes.png) Parameter Sets: Models can be run with different sets of parameters to explore uncertainty 

### Model Properties
Model properties can be accessed from the main menu under Model -> Properties.

![Properties](https://github.com/zward/Amua/blob/gh-pages/images/properties.png)
#### Model Dimensions
By default, decision trees in Amua are created with Costs as the outcome of interest, but other dimensions can be easily added. For example, Costs, QALYs, and Deaths could all be used simultaneously in the model.  Each dimension should be given a symbol for the model display, and dimensions are separated by a semi-colon ‘;’ in the data entry fields.  Ratios of two dimensions can also be used as the outcome of interest for sensitivity analyses.
#### Decimal Precision
The number of decimal places reported by the model can also be specified here.

## Building a Model
### Adding Nodes
Child nodes can be added to a selected ![Decision node](https://github.com/zward/Amua/blob/gh-pages/images/decisionNode_16.png) decision or ![Chance node](https://github.com/zward/Amua/blob/gh-pages/images/chanceNode_16.png) chance node in a few ways:
   * Double-click:  This will add 2 chance nodes to the selected node if it has no children - otherwise only 1 chance node will be added
   * Toolbar:  Click the appropriate node type on the toolbar to add it to the tree
   * Right-click:  Right-click on the parent node to show the pop-up menu, then choose Add -> and select the node type
   * Copy/Paste: Existing sub-trees can be copied and pasted elsewhere in the tree using the Edit menu, pop-up menu, or keyboard shortcuts (Ctrl-C, Ctrl-V)

Probabilities, payoffs, and costs can be edited on the canvas or the formula bar at the bottom.  The entries will be evaluated when the field/formula bar loses focus and the text will turn red in the event of an error.

Node attributes can also be changed using Find/Replace ![Find](https://github.com/zward/Amua/blob/gh-pages/images/find.png) under the Edit menu.  The scope of the find/replace operation can be made global or field-specific (e.g. only affect payoffs, etc.)

### Changing Node Types
![Change type](https://github.com/zward/Amua/blob/gh-pages/images/changeType.png) Chance and terminal nodes can be switched back and forth via the toolbar or the pop-up menu.

### Removing Nodes
Nodes and sub-trees can be deleted by selecting the node/root of the sub-tree and pressing 'Delete' on the keyboard, or by clicking 'Delete' on the pop-up menu.  Nodes/sub-trees can also be cut and pasted elsewhere using the Edit menu, pop-up menu, or keyboard shortcuts (Ctrl-X, Ctrl-V)

## Running a Model
#### Check Model
You can click the check modelbutton ![Check tree](https://github.com/zward/Amua/blob/gh-pages/images/checkTree.png) to ensure that there are no errors before running the model.  Any errors found (such as probabilities that don't sum to 1.0) will be highlighted in yellow and must be addressed before the model can be run.  A list of errors (if any) will also be displayed on the console.
#### Run Model
Click the run button ![Run tree](https://github.com/zward/Amua/blob/gh-pages/images/runTree.png) to run the model.  It is not necessary to check the tree first as this will be done automatically.  The expected values of each node will be appear on the canvas and summary output will be displayed on the console.

## Display Options
#### Clear
The clear button ![Clear](https://github.com/zward/Amua/blob/gh-pages/images/clearEV.png) removes any annotations (such as expected values and highlighting) from the canvas and clears the console.
#### Tree Alignment
There are a number of features to help customize your visualization of the tree:
 * OCD (Optimize Current Display): Aligns all nodes horizontally (by level) and ensures adequate vertical spacing
 * ![Vertical spacing](https://github.com/zward/Amua/blob/gh-pages/images/equalY.png) Vertical Spacing: Equalizes the vertical distance between children of the selected node
 * ![Collapse](https://github.com/zward/Amua/blob/gh-pages/images/collapse.png) Collapse/Expand: Collapses or expands the sub-tree beginning at the selected node
 * ![Align Left](https://github.com/zward/Amua/blob/gh-pages/images/alignLeft.png) Align Left: Aligns terminal nodes left - nested one level to the right of their parents
 * ![Align Right](https://github.com/zward/Amua/blob/gh-pages/images/alignRight.png) Align Right: Aligns all terminal nodes to the far right

#### Zoom
The zoom slider and +/- buttons allow you to zoom in and out on the canvas

#### Screenshot
The screenshot button ![Screenshot](https://github.com/zward/Amua/blob/gh-pages/images/screenshot.png) copies a snapshot of the canvas to the clipboard that can be pasted in other applications.  You can also save an image of the canvas as a PNG, GIF, or JPEG by going to Model -> Save As... 