##Importing a Model 
Amua can import models from TreeAge (click Model -> Import...).  Currently, support is limited to decision trees.  Any variables recognized in the model will be converted to Amua variables.  Other model objects such as probability distributions are not converted.  Find/Replace can be used to address unrecognized entries in the model.  
Please [report](https://github.com/zward/Amua/issues) any issues discovered when importing models.

##Exporting a Model 
Amua models can be exported to other languages, simply click Model -> Export...  This allows conceptual models to be independent of any particular implementation, allowing more flexibility in model development and workflow.
Languages currently supported include:
* C++ ![cppIcon](https://github.com/zward/Amua/blob/gh-pages/images/cppIcon_48.png)
* Excel (XML)
* Java
* Python
* R  
During export, [variable](https://github.com/zward/Amua/wiki/Variables) expressions will be converted to their expected values in the resulting code - the original expressions will be retained in the comments.
Please [report](https://github.com/zward/Amua/issues) any issues discovered when exporting models from Amua.


