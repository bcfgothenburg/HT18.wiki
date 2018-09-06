For this task we will use an online data set which includes grades for getting into graduate school. We are interested in how variables, such as GRE (Graduate Record Exam scores), GPA (grade point average) and prestige of the undergraduate institution (rank), effect admission into graduate school. The response variable _admit_ is a binary variable.

1. Load the data into a variable using the following command:

    ```
    mydata <- read.csv("https://stats.idre.ucla.edu/stat/data/binary.csv")
    ```

2. View the first rows of the data using the `head()` function. You will notice that the `gre` and `gpa` variables are continuous and that `rank` is an ordered categorical variable (1-4). We use the function ´factor()´ to tell R to treat it like that (i.e. R will select one of the categories in _rank_ and use it as a reference).  

3. The function `glm()` can do regressions with many different link functions where logistic regression is one of them. The link function for logistic regression is _binomial_ and it is given with the argument `family = "binomial"`.

   a. Do a logistic regression using the `glm()` function. Use _admit_ as response variable and the other variables as predictors (don't forget to use `factor(rank)` instead of `rank` in the formula). Save the results into a variable.

   b. Look at the results using the `summary()` function.

4. The function `exp()` calculates the exponential function. We can use it to compute the odds ratios and confidence intervals. 

   a. Compute odds ratios and their confidence intervals for all significant predictors using the effects and standard errors from your logistic regression. HINT: Save the summary() in a variable called (for ex) `sfit = summary(...)`. Then you can get the effects (betas) and the standard errors from `sfit$coefficients`.  

***
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 
### Previous: [Linear Regression](https://github.com/bcfgothenburg/HT18/wiki/R-Statistics-II:-Linear-Regression)  