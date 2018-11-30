Documentation can be automatically generated for models developed in Amua.  Simply click Model -> ![document](https://github.com/zward/Amua/blob/gh-pages/images/document.png) Document...  

![screenshot](https://github.com/zward/Amua/blob/gh-pages/images/screenDocument.png)

This will create an [R Markdown](https://rmarkdown.rstudio.com/index.html) file (.Rmd) that documents the model structure, properties, and inputs.  
This R Markdown file can then be output to different formats from [RStudio](https://www.rstudio.com/) by changing the output format in the header:

|Format|Header Option|
|------|------|
|HTML  |output: html_document|
|PDF   |output: pdf_document|
|Word  |output: word_document|
