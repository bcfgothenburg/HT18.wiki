1. **The `topTable()` function can be used to look at the top-ranked genes. You can use the _number_ argument to extract more rows. The `nrow()` function usually gives the number of rows of a data frame or matrix, but can also be used on your linear fit to extract the number of probes.** 

   1. **Use the `nrow()` function to find out the number of probes in your data.** 

   2. **Use the number of probes together with your linear fit as arguments to the `topTable()` function to create a table with all probes.** 

   3. **How many probes that have significant adjusted p-values on the 0.05 level. Write this value in your report**

2. The `decideTests()` function returns a 0 for each non-significant test, a 1 if upregulated, and -1 if downregulated. 

   1. Use the `decideTests()` function on your model fit. Save it into a variable.

   2. Use the results form `decideTests()` as argument in `table()` function, to learn how many probes are up- and down regulated.

3. **The `volcanoplot()` function can be used to create a volcano plot. Significant genes can be highlighted in the plot by adding the number of genes to print with the _highlight_ argument. The imported gene names have been saved in a data frame called _genes_ which you can access through writing `$genes` after the name of your fitted models.**

   1. **Do a volcano plot where you highlight all genes that are significant after adjusting for multiple tests. You should use the _names_ arguments together with the _Symbol_ vector from the _genes_ data frame stored in your model fit.** 

   2. **Save this this plot and include it in your report**







***
### Next: [If you have time](https://github.com/bcfgothenburg/HT18/wiki/R-Expr-VIII:-If-you-have-time)  
### Previous: [Data analysis](https://github.com/bcfgothenburg/HT18/wiki/R-Expr-VI:-Data-analysis)  
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 
