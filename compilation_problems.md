# Dealing with compilation problems

One of the best qualities of _pyaneti_ is that part of it is written in _FORTRAN_, and this speed ups the execution time. Unfortunately, this also means that we need to compile the code in order to run it. Sometimes the compilation may fail due to different problems that vary from computer to computer. Here I describe some typical problems that I have seen, and how to solve them.

## Problem: The code does not compile

__You know pyaneti has compiled if there is a *.so file created in your main pyaneti directory (example pyaneti.cpython-36m-x86_64-linux-gnu.so or pyaneti.so)__

Pyaneti comes with a _makefile_ that provides all the instructions to the shell in order to compile the code correctly. The main ingredient of the compilation process is done by a command called _F2PY_. [F2PY](https://www.numfys.net/howto/F2PY/) is a _numpy_ module that allows compiling FORTRAN subroutines as PYTHON functions. If you have a _numpy_ installation in your machine, you should have an F2PY variable in your terminal. However, if you have several PYTHON versions installed in your machine this can lead to problems with the compilation. If this is the case, you have to modify the _makefile_ to indicate the F2PY version to use. Example, if the nominal _makefile_ that comes with _pyaneti_ includes the variable

```
FP=f2py
```  

but your machine has f2py3.6, you can change that line to

```
FP=f2py3.6
```  

and try to compile the code again.

If you have indicated the correct version of f2py in the _makefile_, and the code still does not compile, try to update your _numpy_ version. Sometimes the old version of _numpy_ is not compatible with the newest libraries in your machine.

## Problem: The code compiles, but it does not run

If you compiled the code, you should have a *.so file in your main _pyaneti_ directory. You can run the code by typing

```
./pyaneti.py test
``` 

However, this may fail if the _F2PY_ version used in the _makefile_ does not correspond to the default PYTHON version in your machine. This is solved easily by placing the PYTHON version that we use to compiled the code before the _pyaneti_ call. Example

If we use f2py3.6 to compile the code, we can run the code by running

```
python3.6 pyaneti.py test
``` 

## Other problems

If you find further problems and solutions, feel free to let me know and I can add them here.