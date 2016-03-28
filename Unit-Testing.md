# Python Unit Testing
### To run all the unit tests:
- Navigate to the OpenMEE base directory: git/OpenMEE
- run `python -m unittest discover -v . "*_test.py"`

# R Unit Testing
We're using the testthat package for our R unit tests. You may need to install it.

### To run the R unit tests
- Start R
- Enter the following R commands:
   - `library(devtools)`
   - `setwd(directory where openmeer is i.e. "/Users/idahabreh/git/OpenMEE/R/openmeer")`
   - `devtools::test()`