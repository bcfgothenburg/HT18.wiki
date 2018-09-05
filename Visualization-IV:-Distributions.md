Before you start analyzing new data you should always get familiar with it. A great way is to study how the data is distributed. 

## Histograms
A very easy alternative to check the distribution of your data is using a histogram. The `hist()` function takes a vector and computes a histogram of it.

1. Draw a histogram of the Sepal Width from the Iris data frame.

2. One useful argument in the `hist` function is `breaks`. You can use it to set how many staples you want.

   a. Use the `par` function together with the `mfrow` argument to create a plot window with 2 rows and 2 columns.

   b. Copy your histogram code from above and run it to get the histogram in the first position.

   c. Create a histogram for Sepal Length and add the argument `breaks=20`.

   d. Create a histogram for Petal Length where the input to `breaks` is `c(1:10)`

   e. Create a histogram for Petal Width where the input to `breaks` is `seq(0,5,by=0.2)`

   f. If you didn't do it before, run the code so that you have all four histograms open in the same window. Try to understand what the different input to `breaks` did.

## Density plots
Instead of looking at histograms we can calculate the density function for a vector and plot it. 

3. The density is calculated using the function `density()`. Calculate this for all four numeric vectors in the Iris data frame and store them into th variables SW for Sepal Width, SL for Sepal Length, PW for Petal Width and PL for Petal Length:

   ```
   SW <- density(iris$Sepal.Width)
   SL <- ...
   PW <- ...
   PL <- ...   
   ```

4. If you haven't closed the window after you did the histograms, do that using `dev.off()`. Then plot the density function _SW_ using the `plot` function. Also add the arguments 

      a. `type = "l"` to plot the density as a line, 

      b. `xlim = c(0,10)` to be able to fit in also the other density functions, 

      c. `xlab=""` to not get a label under the x-axis.

5. Add the density functions _SL_, _PW_ and _PL_ to the same plot using the `points()` function together with the `type="l"` argument.

6. To be able to distinguish the distributions we add colors to the plot and since the distributions are overlapping we will work with transparent colors. The `palette()` function will set the color palette and transparency for coming plots. It takes for example a color palette function as argument. (Recall the boxplot session for color palettes). We will use four colors from the `terrain.colors()` palette. The transparency is an argument in the color pallet, called `alpha`, that takes a number between 0-1 where 1 is non transparent and 0 is no color.  


      a. Add the following code to your script and run it:

      ```
      palette(terrain.colors(4, alpha=0.7))
      ```

      b. Based on the description above, try to understand what happened when you ran the code from _a_.


7. We will now fill the space under the lines using a function called `polygon()`. It takes a density function and a color as arguments. Since we already decided that we will only use four colors from the terrain colors, it's enough to give the `col` argument a number between 1-4.

      a. Use the `polygon()` function together with each of the density functions and a different color per density to fill the plot with colors: 
 
     ```
      polygon(SW, col=1)
      polygon(..., col=2)
      ...
      ```

8. Add a legend to the plot (you might need to change the order of the colors, depending on how you defined them):

      ``` 
      legend("topright", legend=c(...), col=c(...), pch=20)
      ```


***
### Next: [Venn Diagrams](https://github.com/bcfgothenburg/HT18/wiki/Visualization-V:-Venn-Diagrams)  
### Previous: [More advanced settings for plot](https://github.com/bcfgothenburg/HT18/wiki/Visualization-III:-More-advanced-settings-for-plot)  
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 