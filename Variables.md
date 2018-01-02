Variables can be defined to make it easier to update parameter values or to account for uncertainty in model inputs.  Variables must be defined in order to run [sensitivity analyses](https://github.com/zward/Amua/wiki/Sensitivity-Analysis).  A list of model variables is displayed in the workspace sidebar.

#### Adding a variable 
Click the Add Variable button ![Add](https://github.com/zward/Amua/blob/gh-pages/images/add.png) on the Variable sidebar to define a new variable.  

#### Editing a variable
Double-click on a variable in the table or select a variable and click the Edit button ![Add](https://github.com/zward/Amua/blob/gh-pages/images/edit.png) to view/edit it.  Each variable must be given a unique name.  There are also a few reserved words that cannot be used as variable names – an error message will appear if you try to use one of these.  A notes field is also provided for additional information about a variable.

In the expression field you can enter [mathematical expressions](https://github.com/zward/Amua/wiki/Math) or probability distributions.  The expected value of a variable expression will be used in base case model runs.  When entering an expression you can press the Enter key or click Evaluate to calculate the expected value.

![Var screen](https://github.com/zward/Amua/blob/gh-pages/images/screenVar.png)

#### Deleting a variable
Select the variable in the table and click the Delete button ![Var screen](https://github.com/zward/Amua/blob/gh-pages/images/delete.png).

#### Using a variable
Simply type the variable name in the relevant field on the canvas to attach a variable to a node in the model.  Variables will turn blue in the formula bar.  Multiple variables can be used in a field, and you can mix distributions, variables, and math expressions.  Variables can also be used when defining other variables, allowing for hierarchical models to easily be defined.

#### Show use
Click the Show Use button ![Var screen](https://github.com/zward/Amua/blob/gh-pages/images/showUse.png) to highlight occurrences of the selected variable in the model.  (Click the Clear button ![Var screen](https://github.com/zward/Amua/blob/gh-pages/images/clearEV.png) to remove highlighting.)