Principal Component Analysis is a linear transformation where you emphasize the variation in your data. It is a way to rotate the room and look at the data from an angle where the largest variation is expressed. You can use the principal components to identify and adjust for population or sample stratification in your data.

Doing a PCA is actually very simple. The difficult part is to understand what you see. 

1. We will start by calculating the principal components. This is done in a function called `prcomp()`. This function takes a numerical data frame as input.  

   a. Calculate the prinicipal components for the numerical columns in _iris_ using the `prcomp()` function. Store them in a variable called _pc_.

   ```
   pc<-prcomp(...)
   ```

   b. Plot your _pc_ variable with the `plot` function. Set `type="l"`. This plots the variances of the principal components. You can see that the variance is large for the first PC and decreases for every PC. 


2. Your _pc_ variable contains a lot of information. It is neither a vector, a data frame, a matrix or any of the other classes we have seen so far. 

   a. Write `class(pc)` in your console to find out which class _pc_ belongs to.

   b. Write `names(pc)` in your console to find out what _pc_ contains.

3. The prinicpal components are found in the matrix _pc$x_. We plot them in a score plot. 




# apply PCA - scale. = TRUE is highly 
# advisable, but default is FALSE. 
ir.pca <- prcomp(log.ir,
                 center = TRUE,
                 scale. = TRUE) 
#Plot the variances of the Principal components
plot(ir.pca, type = "l")
summary(ir.pca)
palette(rainbow(3))
plot(ir.pca$x[,"PC1"],ir.pca$x[,"PC2"],col=ir.species) #Score plot


***
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 
### Previous: [Heat Maps](https://github.com/bcfgothenburg/HT18/wiki/Visualization-VI:-Heat-Maps) 
