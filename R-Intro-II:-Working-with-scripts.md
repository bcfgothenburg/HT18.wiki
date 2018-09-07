1. Open a new file and save it in a suitable location. R scripts should be saved with a `.R` ending, so you know that it is R code in the file. Also, using spaces in file names may cause you trouble, so try to use `_` instead of space. 

   In your script you should try to write as much of your work as possible. Then you can go back later and edit the code or view what you have done.

2. It is a good idea to complement your code with comments about what it does. You might know now what it is doing, but in a few weeks time you have probably forgotten it. All comments start with `#`. Anything written on a line after `#` will be disregarded when running the code.

   1. In your script: Write a comment header with date, your name and a short description of what this script is. For example

      ```
      #2018-09-11, Anna Andersson
      #First exercise in the R course
      ```


3. Now, copy the expression you wrote in the console and place it in the script. 

   1. Run the expression by placing your marker on the line (by clicking it), and then either click the “Run” button in the top left corner of the editor, or press Ctrl+Enter.

   2. Edit your code so that you save the expression into a variable called `my_expr` using the `<-` command. Run the code again

   3. On a new line use the `print()` function to print the value of your new variable.

      ```
      print( ... )
      ```

   4. What happens if you put citation marks around the name of the variable in the `print()` function?

   5. Run the entire script. You can do this by 
       *	marking all code (using the pointer or Ctrl+A) and press Ctrl+Enter, or
       *	marking all code and press the “Run” button, or
       *	pressing the “Source” button in the top right of the editor, which runs the entire script
       *	Using the `source()` function, with the path to the script as argument, e.g:

        ```
         source("C:/My_R_Scripts/My_script.R")
         ```

        

***
### Next: [Data Frames](https://github.com/bcfgothenburg/HT18/wiki/R-Intro-III:-Data-Frames)  
### Previous: [Getting Started](https://github.com/bcfgothenburg/HT18/wiki/R-Intro-I:-Getting-Started)  
### Home: [R programming applied to genomic data](https://github.com/bcfgothenburg/HT18/wiki/R-programming-applied-to-genomic-data) 