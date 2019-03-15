## Dependencies:

PyECLOUD has been tested **exclusively on Linux** (mainly Ubuntu and SLC distributions). 

To operate it needs the following general **tools and libraries**:
 * Python 2.7.XX
 * numpy
 * scipy
 * matplotlib (mainly for examples and tests)
 * cython
 * f2py
 * mpi4py (in case PyPARIS parallelisation is needed)

## Preparation of your the python environment
If you are already working with the [python script stack](https://www.scipy.org/stackspec.html) you can skip this section

Different options can be used to setup the working environment:
* It is recommended to install [Anaconda](https://www.continuum.io/downloads) or [Miniconda](https://docs.conda.io/en/latest/miniconda.html) and use pip to install the missing modules. 
* It is possible to compile and install your python and all required packages following the instruction here:
   * [[Setup python (including mpi4py) without admin rights]]
* On Ubuntu is is possible to install the required packages following the instruction here:
   * [[Install PyECLOUD on Ubuntu]]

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