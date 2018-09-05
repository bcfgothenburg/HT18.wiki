1. Some data sets suitable for training and testing are always loaded when starting RStudio. One of these is _Orange_. Use the 

   a. `head()`

   b. `tail()`

   c. `summary()`

   d. `dim()` 

   functions to take a look at the data set. 

2. Type `?Orange`. This will give you the help page for the data set. You can also print the entire data frame by simply typing `Orange`.

3. Now, let’s say that we are only interested in tree number 3. 

   a. First take a look at the column called _Tree_ using the dollar sign `$`.

   b. Use the `==` command to find out which of the elements in this column that are equal to 3. Save the results in a variable that you call _Tree3_.

     ```
     Tree3 <- Orange$Tree==3
     ```

   c. Print out _Tree3_ in the console to se how it looks. What you got is a vector of _logical_ values. 

   d. Use the `which()` function with _Tree3_ as argument to get which places in the vector that contains `TRUE`. Save it into a variable called _ix_

   e. Use square brackets `[]` to extract the part of the data frame that contains tree number 3. That is, extract the column named _Tree_ and the rows stored in your _ix_ variable. Save the results in a data frame called `Orange_out` in your script. 

      Remember that inside the square brackets you first tell which rows, then which columns you want to see, and an empty space means that all should be used. 


***
### Next: [Reading and writing text files](https://github.com/bcfgothenburg/HT18/wiki/R-Intro-IV:-Reading-and-writing-text-files)   
### Previous: [Working with scripts](https://github.com/bcfgothenburg/HT18/wiki/R-Intro-II:-Working-with-scripts) 
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 