# Python Unit Testing
### To run all the unit tests:
- Navigate to the OpenMEE base directory: git/OpenMEE
- run `python -m unittest discover -v . "*_test.py"`

- One may encounter issues with unittest + virtualenv. I have had success using unittest2, and specifying the particulra module to be tested: `python -m unittest2 python_to_R_test.py`

# R Unit Testing
We're using the testthat package for our R unit tests. You may need to install it.

### To run the R unit tests
- Start R
- Enter the following R commands:
   - `library(devtools)`
   - `setwd (directory where openmeer is, e.g., "/Users/idahabreh/git/OpenMEE/R/openmeer")`
   - `devtools::test()`