## Scatterplots
1. During this exercise we will work with the data set _iris_. This is a data frame that is already installed and loaded into R. Spend a few minutes to get familiar with the _iris_ data set using the `help()` function and the `head()` function

   ```
   help(iris)

   head(iris)
   ```


2. The _iris_ data set has five columns, four of them with measures of sepal and petal length and width. Use the `plot()` function with only the column _Sepal.Length_ as input. Remember that you can use the _$_ sign to pick out a column from a data frame. 

   a. On wich of the axes do you see the length? 

   b. What does the other axis show?



3. Now, give the `plot()` function two vectors as argument instead: Sepal Length on the x-axis and Petal Length on the y-axis.

4. The plot function uses the column names from the data frame as labels for the axis. Usually you want to write something that is more informative here. Copy the plot code from above and add the arguments _xlab_ and _ylab_ to set the labels to "Sepal Length (cm)" and "Petal Length (cm)" instead.

5. You can also add a header to the plot using the _main_ argument. Copy the plot code from above and add the argument _main_ to give your plot the header: "Scatter plot of Iris data"


   Your plot should now look like this

![Scatter plot](https://github.com/bcfgothenburg/HT18/blob/master/scatterplotIris.png)

## Barplots
A barplot is a staples diagram that shows the number of something for different grouping. We will create a barplot that shows how many flowers in each species of Iris that have a Sepal length larger than the overall mean of Sepal Length.

6. First we need to know the mean of Sepal Length. Use the function `mean()` and give it the Sepal Length column from the Iris data frame as only argument. Save the mean into a variable called _m_.

   ```
   m <- mean(...)
   ```

7. Now we will create a vector which has one value per flower. This value should be `TRUE` if the corresponding flower has a Sepal Length larger than the mean and `FALSE` if it is smaller than (or equal to) the mean. 

   a. Use the Sepal Length vector from Iris, the logical operator `>` and your mean variable _m_ to create a vector that shows if the length is larger than the mean for each flower. Save this vector in the variable _large_: 

   ```
   large <- ... > ...
   ```

   b. Look at your variable _large_. What did you get? What do the TRUE/FALSE values tell you?

8. Next step is to calculate how many flowers of each species that are larger than the mean. We can do this using the function `table()`. 

   a. Give the `table()` function your _large_ variable as first argument and `iris$Species` as second argument. What do you get? Save this into a variable that you call _counts_.

   ```
   counts <- table( ... )
   ```

9. Finally we have what we need to do the barplot. Use your _counts_ variable as argument to the `barplot()` function to create a barplot.

10. Using arguments you can modify the plot to make it look better:
 
      a. Use the argument `col=c("red","blue")`.
   
      b. Add the argument `names.arg=c("Setosa","Versicolor","Virginica")`. What happened?

      c. Add the argument `space=0`. What happened?


## Boxplots
A boxplot can be used to compare summary statistics between a number of groups. The `boxplot()` function shows the mean, upper and lower 25% and the "extremes" (usually the min and max values unless there are outliers). The `boxplot()` function takes a data frame as input. 

11. Create a boxplot to compare the numeric columns in Iris. That is, give a data frame with the first four columns from Iris as input to `boxplot()`. 

12. We can use colors to get a more interesting plot. Add the argument `col="blue"` to your boxplot command.

13. Depending on what you want to show you might want to use different colors on all or groups of boxes. R has some color pallets that we can use. They consist of colors that looks good together. 

      a. Change the `col` argument to be `col=rainbow(4)`.

      b. Now change the `col` argument to be `col=rainbow(2)`. Now you only get two colors that are repeated.

      c. Try out another palette. You can use for example heat.colors, terrain.colors, topo.colors, or cm.colors.

      d. The different palettes are actually functions and we can add arguments to them. The argument `s` can be added to the rainbow palette and controls the saturation of the color. Change the `col` argument to be `col = rainbow(4, s=0.5)`.



***
### Next: [Simple settings for plots](https://github.com/bcfgothenburg/HT18/wiki/Visualization-II:-Simple-settings-for-plots)  
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 