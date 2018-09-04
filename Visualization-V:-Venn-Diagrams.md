A venn diagram illustrates the relationship between different groups. With genetic data the venn diagrams are for example useful for showing how genes are expressed at different time points. We will work with simulated example data where you can imagine that we have analyzed expression data for 200 markers. We have measured the expression at three different time points and classified each marker as expressed (1) or not expressed (0) at all three time points. The data is stored in a file called venndiagramdata.txt. 

1. Read in the data from the file venndiagramdata.txt using the `read.table()` function. The data has a header and is tab separated. Store the data in a variable called _times_

   ```
   times<-read.table(...)
   ```

2. To do the venn diagram we will use two functions from the limma package that you installed in the previous session. Load the limma package using the `library()` function.

3. 

counts<-vennCounts(times[,2:4])

vennDiagram(counts, counts.col="blue", circle.col=c("red","green","purple"))



***
### Next: [Heat Maps](https://github.com/bcfgothenburg/HT18/wiki/Visualization-VI:-Heat-Maps)  
### Previous: [Distributions](https://github.com/bcfgothenburg/HT18/wiki/Visualization-IV:-Distributions)  