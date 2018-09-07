A venn diagram illustrates the relationship between different groups. For example, if you have two overlapping groups the venn diagram will show how many samples that are only in group 1, how many that are only in group 2, how many that are in both groups and how many that are not in any group. 

With genetic data the venn diagrams are for example useful for showing how genes are expressed at different time points. We will work with simulated example data where you can imagine that we have analyzed expression data for 200 markers. We have measured the expression at three different time points and classified each marker as expressed (1) or not expressed (0) at all three time points. For simplicity we do not consider up-regulation or down-regulation here. The data is stored in a file called venndiagramdata.txt. 

1. Read in the data from the file _venndiagramdata.txt_ (you will get the file from your course leader) using the `read.table()` function. The data has a header and is tab separated. Store the data in a variable called _times_

   ```
   times<-read.table(...)
   ```

2. To do the venn diagram we will use two functions from the limma package that you installed in the previous session. Load the limma package using the `library()` function.

3. Before we can plot the venn diagram we need to count how many markers that should be in each cell. A useful function is `vennCounts()` from the limma package. It takes a matrix or data frame of zeros, ones and negative ones indicating membership of a group. 

   1. Use the `vennCounts()` function together with the three time columns in your _times_ data frame to calculate how many markers there are in each set. Store the counts in a variable called _counts_.

   2. Print out _counts_ in the console to see what you got. Try to understand what you see.

4. Now it is time to plot the venn diagram. The function `vennDiagram()` takes the output from `vennCounts()` as input, that is your _counts_ variable. You can also add coloring with the arguments `counts.col` and `circle.col`.

   1. Use the `vennDiagram()` function to plot your _counts_ variable.

   2. Use the color arguments to give the circles one color each. Hint: You need to give the argument either a vector with colors, or a color palette.



***
### Next: [Heat Maps](https://github.com/bcfgothenburg/HT18/wiki/Visualization-V:-Heat-Maps)  
### Previous: [Distributions](https://github.com/bcfgothenburg/HT18/wiki/Visualization-III:-Distributions)  
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 