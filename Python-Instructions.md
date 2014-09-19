### Installation:

1. download the python-wrapper branch of shtools
1. change the compiler in the shtools Makefile to gfortran
1. compile with make python-wrapper

### A mini SHTOOLS tour in Ipython:
you first need to import the pyshtools module in ipython with the command `import pyshtools`. If this worked, you can explore the library content with the TAB key typing: `pyshtools.<TAB>`. As a result the library contents show up. We have tried to leave all wrapped functions as they were in the main library such that you can use the detailed Fortran documentation to know what the functions are doing. Sometimes, however the input/output variables change slightly about which you can find out by typing for example: `pyshtools.pyshexpanddh?`, which will show the python documentation.