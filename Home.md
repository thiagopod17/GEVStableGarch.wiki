General advices and conventions: 

* User functions must be named with the prefix 'gs', e.g. gsSelect. 

* Naming convention:
  * Function names are in lowerCamelCase: One word names consist of lower case letters and names consisting of more than one word all, except the first word, are capitalized as in colMeans or suppressPackageStartupMessage.
  * Internal function names start with a dot sign ( . ), e.g. .getFormula.
  * Variable names are in period.separated
  * Constant names are in UPPERCASE format, e.g. TOLSTABLE, APARCH, MA.

* Try to construct functions with predetermined objectives. 

* Avoid creating big functions. Big functions make the task of reading the code very time consuming and difficult.

* If you add a new function to the package, lets say "function1" you will need to create testCases for us to evaluate the correctness of this function. These test cases must contain the expected output from the program, so that anyone working on it has a way to evaluate the function later.

* Create the code for each function in a separate file and insert the GPL header in each of them. 

Advices for working on the project:
  * Modify files inside RSTUDIO. Even if you only wants to change a file name you must do it inside RSTUDIO.
  * Do not use RSTUDIO for committing to github. Instead, use the Github software installed in your computer to commit the project.
  * Good practice in writing code: https://git.libssh.org/projects/libssh.git/tree/README.CodingStyle