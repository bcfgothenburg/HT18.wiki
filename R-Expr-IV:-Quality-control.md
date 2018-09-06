Your data is currently saved as an _AffyBatch_ object, which cannot be handled by _limma_. The function `rma()` in the package _affy_  can do background correction, normalization (quantile normalization) and return an _ExpressionSet_ object which _limma_ can take care of. You can also decide to skip the background correction and/or the normalization using the _normalize_ and _background_ arguments, and you will still get an _ExpressionSet_ object. 

1. Apply the `rma()` function to your raw data both with and without normalization and background correction, and save it as two new variables with suitable names. 

2. **You can access the expression values of your _ExpressionSet_ object using the `exprs()` function. The `boxplot()` function does not take an _ExpressionSet_ object as input since it expects a data frame or a matrix, but if you apply the `exprs()` function to your _ExpressionSet_ it works fine.**

     **a. Use the `boxplot()` function together with the `exprs()`function to create boxplots on your each of your two _ExpressionSet_ objects. Also use the _main_ argument to set suitable titles to the two plots.**

     **b. Do the same with data that is normalized but not background corrected, or the other way around.** 

     **c. At the top of the plot window in R-Studio there is a button called _Export_ that you can use to save your plots.** 

     **d. Add the boxplots of both your data sets (with and without background correction and normalization) to your report.**

3. **The `plotMDS()` function makes MDS plots. It can read _ExpressionSet_ objects so you don't need to use the `exprs()` function here.**

    **a. Use the `plotMDS()`to create two MDS plots on the same data as for the boxplots.** 

   **b. Include the two MDSplots in your report.**

**4. Write a comment in your report about the differences you can see before and after normalization and background correction.**





***
### Next: [Annotation](https://github.com/bcfgothenburg/HT18/wiki/R-Expr-V:-Annotation) 
### Previous: [Read data](https://github.com/bcfgothenburg/HT18/wiki/R-Expr-III:-Read-data)  
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 