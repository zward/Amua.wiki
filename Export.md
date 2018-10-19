## Exporting a Model 
Amua models can be exported to other languages, simply click Model -> ![import](https://github.com/zward/Amua/blob/gh-pages/images/export.png) Export...  This allows conceptual models to be independent of any particular implementation, allowing more flexibility in model development and workflow.
Languages currently supported include:
* C++
* Java
* Python 3
* R

![import](https://github.com/zward/Amua/blob/gh-pages/images/screenExport.png)

During export, [variable](https://github.com/zward/Amua/wiki/Variables) expressions will be converted to their expected values in the resulting code - the original expressions will be retained in the comments.  Unique names will also be generated for each node during export.
If the model contains [tables](https://github.com/zward/Amua/wiki/Tables) you will have 2 export options for tables:
* In-line: Explicitly defines table data in the exported code
* Separate Files: Creates a separate .csv file for each table and generates code to read-in these data

The following conversions are currently supported:

|Language|Model Structure|Operators|Distributions|Functions|Matrix Functions|Constants|Lookup Tables|
|--------|:-------------:|:-------:|:-----------:|:-------:|:--------------:|:-------:|:-----------:|
|C++     |X              |         |             |         |                |         |X            |
|Java    |X              |         |             |X        |                |X        |X            |
|Python 3|X              |         |             |         |                |         |X            |
|R       |X              |         |             |X        |                |X        |X            |

Please [report](https://github.com/zward/Amua/issues) any issues discovered when exporting models from Amua.


