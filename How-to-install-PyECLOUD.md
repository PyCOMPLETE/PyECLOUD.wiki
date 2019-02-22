PyECLOUD has been tested **exclusively on Linux** (mainly Ubuntu and SLC distributions). 

To operate it needs the following general **tools and libraries**:
 * Python 2.7.XX
 * numpy
 * scipy
 * matplotlib (mainly for examples and tests)
 * cython
 * f2py

The procedure for setting up the environment on Ubuntu is described in the page
* [[Install PyECLOUD on Ubuntu]]

On SLC 6 it is recommended to install [Anaconda](https://www.continuum.io/downloads) and use pip to install the missing modules. Alternative you can compile and install your python following the instruction here (the step concerning mpi4py can be skipped):

* [[Setup python (including mpi4py) without admin rights]]

PyECLOUD relies on other two CERN developed modules, namely **PyPIC** and **PyKLU** (python wrapper to the KLU solver within [suitesparse](http://faculty.cse.tamu.edu/davis/suitesparse.html) library). The full set of codes can be cloned from GitHub and installed with the following instructions:

    git clone https://github.com/PyCOMPLETE/PyECLOUD
    git clone https://github.com/PyCOMPLETE/PyKLU
    git clone https://github.com/PyCOMPLETE/PyPIC
    
    cd PyPIC
    make

    cd ../PyECLOUD
    ./setup_pyecloud

    cd ../PyKLU
    ./install