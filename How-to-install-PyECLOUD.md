## Dependencies

PyECLOUD has been tested **exclusively on Linux** (mainly Ubuntu and SLC distributions). 

To operate it needs the following general **tools and libraries**:
 * Python 3.7+
 * numpy
 * scipy
 * matplotlib (mainly for examples and tests)
 * cython
 * mpi4py (in case PyPARIS parallelization is needed)

If you are using Python 3.12+, distutils is deprecated. To compile the FORTRAN code, you will also need:
 * meson
 * setuptools

## Preparation of your python environment
If you are already working with the [python scipy stack](https://www.scipy.org/stackspec.html) you can skip this section

Different options can be used to setup the working environment:
* It is recommended to install [Miniforge](https://github.com/conda-forge/miniforge), install compilers through conda, and use pip to install the required packages.
   * A simple guide on how to install miniforge is available [here](Install-miniforge)
* It is possible to compile and install your python and all required packages following the instruction here:
   * [[Setup python 3 (including mpi4py) without admin rights]]
* (This "should be" deprecated) Some information for Mac users is available [here](Mac-users)

## Install PyECLOUD and its friend libraries:
(for buildup simulations, only PyECLOUD, PyKLU and PyPIC are required)

### Clone tools from repositories 
```
git clone https://github.com/pycomplete/PyECLOUD
git clone https://github.com/pycomplete/PyPIC
git clone https://github.com/pycomplete/PyKLU
git clone https://github.com/pycomplete/PyHEADTAIL
git clone https://github.com/pycomplete/NAFFlib
git clone https://github.com/pycomplete/PyPARIS
git clone https://github.com/pycomplete/PyPARIS_sim_class
git clone https://github.com/pycomplete/PyPARIS_CoupledBunch_sim_class
```


### Compile
```
cd PyECLOUD
./setup_pyecloud
cd ..

cd PyPIC
make
cd ..

cd PyKLU
./install
cd ..

cd PyHEADTAIL
make
cd ..

cd NAFFlib/NAFFlib
make py3
cd ..
```

### Include the packages in your PYTHONPATH
I have cloned the tools in /home/giadarol/Desktop/PyFRIENDS_python3
```
export FOLDER_WITH_PACKAGES=/home/giadarol/Desktop/PyFRIENDS_python3
export PYTHONPATH=$FOLDER_WITH_PACKAGES:$FOLDER_WITH_PACKAGES/PyHEADTAIL:$FOLDER_WITH_PACKAGES/NAFFlib:$PYTHONPATH
``` 
(this step will have to be repeated each time you open a new shell, alternative you can put these commands in your bashrc file)

### Alternative: Include packages in your Conda Environment

This can be done by creating a file `local-packages.pth` inside your conda environment in the folder:
```
{/PATH/TO/CONDA/ENV}/lib/python{PYTHON.VERSION}/site-packages/local-packages.pth
``` 
which contains the following lines:
``` 
/PATH/TO/SCRIPTS
/PATH/TO/SCRIPTS/PyHEADTAIL
/PATH/TO/SCRIPTS/NAFFlib
``` 
This will enable you to seamlessly import all the PyCOMPLETE packages inside your conda environment.