1. When you work with your own data you usually have it stored in a file. When you generate results in R you most often want to print them into a file. The function `write.table()` can write a data frame into a text file. The function `read.table()` can read a text file into a data frame.

   1. Use the function `write.table()` to write the _Orange_out_ data frame into a text file. Remember to also give R the path to where you want to store the file.
    
   2. Play around with the different arguments in `write.table()` and see what happens.
 
   3. Use the `read.table()` function to read your file into R again. Save the data in a data frame called _Orange_in_. 
 
   4. Are _Orange_in_ and _Orange_out_ identical? Use the `summary()` function on each of them. Is there any difference? 


***
### Next: [Plotting](https://github.com/bcfgothenburg/HT18/wiki/R-Intro-V:-Plotting)  
### Previous: [Data Frames](https://github.com/bcfgothenburg/HT18/wiki/R-Intro-III:-Data-Frames) 
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 
