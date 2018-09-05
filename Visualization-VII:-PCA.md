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

3. The prinicpal components are found in the matrix _pc$x_. We can plot them in a score plot. 

   a. Take a look at the matrix _pc$x_ using `head()` to find out how the principal components are stored.

   b. Then extract PC1 and PC2 from _pc$x_ and save them into new variables

   ```
   PC1<-pc$x[, ... ]
   PC2<-pc$x[, ... ]
   ```

   c. Now plot _PC1_ against _PC2_ using the `plot()` function. 

   d. To be able to distinguish the different species, add the `col` argument with the _iris$Species_ vector as input.

 
4. Often when we work with multiple variables they have different distributions. Even if all are normally distributed they usually have different mean values and standard deviation. To make the comparison of variables easier we can add two arguments to the `prcomp()` function. The argument `center = TRUE` will center the data around 0 and the argument `scale = TRUE` will scale the variables to have a variance of 1. The `center` and `scale` arguments are by default set to FALSE but it is recommended to set these TRUE.

   a. Add the `center = TRUE` and `scale = TRUE` arguments to your `prcomp()` function and run it.

   b. Extract the first and second principal component again and plot them to see the difference. If you have saved your code in a script this will be very easy to just run again.


***
### Next: [If you have time](https://github.com/bcfgothenburg/HT18/wiki/Visualization-VII:-If-you-have-time) 
### Previous: [Heat Maps](https://github.com/bcfgothenburg/HT18/wiki/Visualization-VI:-Heat-Maps) 
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 
