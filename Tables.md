Tables can be defined to allow models to lookup a specific value or draw from an empirical distribution. A list of defined tables is displayed in the workspace sidebar, as well as key properties such as the table type and size.

##Add/Remove Table

#### Adding a table 
Click the Add Table button ![Add](https://github.com/zward/Amua/blob/gh-pages/images/add.png) on the Table sidebar to define a new table.  

#### Deleting a table
Select the table in the list and click the Delete button ![Var screen](https://github.com/zward/Amua/blob/gh-pages/images/delete.png).

#### Editing a table
Double-click on a table in the list or select a table and click the Edit button ![Edit](https://github.com/zward/Amua/blob/gh-pages/images/edit.png) to view/edit it.  Each table must be given a unique name.  There are also a few reserved words that cannot be used as table names – an error message will appear if you try to use one of these.  A notes field is also provided for additional information about a table.

##Entering Table Data
Table data can be entered manually or imported.
####Manual
The table dimensions must be specified by adding/removing rows and columns using the '+'/'-' buttons.  When adding a column you will be prompted to enter a column name.  You can then type in the table values.
####Import
Click the Import button ![Import](https://github.com/zward/Amua/blob/gh-pages/images/import.png) and select the .csv file to import.  The table will automatically be resized to fit the imported data.  The first row in the file will be used as table headers.
####Paste
First select the table to copy in a spreadsheet (such as Excel), then click the Clipboard icon to paste the selected data in an Amua table.  The first row of data will be used as table headers.



#### Using a table
Simply type the variable name in the relevant field on the canvas to attach a variable to a node in the model.  Variables will turn blue in the formula bar.  Multiple variables can be used in a field, and you can mix distributions, variables, and math expressions.  Variables can also be used when defining other variables, allowing for hierarchical models to easily be defined.

#### Show use
Click the Show Use button ![Var screen](https://github.com/zward/Amua/blob/gh-pages/images/showUse.png) to highlight occurrences of the selected variable in the model.  (Click the Clear button ![Var screen](https://github.com/zward/Amua/blob/gh-pages/images/clearEV.png) to remove highlighting.)