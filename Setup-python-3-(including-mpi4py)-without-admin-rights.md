The following guide shows how to get a complete python installation without administrator rights:

**Step 1:** We move to the folder where we want to place our installation:

    /afs/cern.ch/work/g/giadarol/sim_workspace_mpi_py3

**Step 2:** We download, compile and install the latest version of python 3 from the [python website](https://www.python.org/downloads/source/):
```    
mkdir python_src
cd python_src
wget https://www.python.org/ftp/python/3.8.0/Python-3.8.0.tar.xz
tar xvf Python-3.8.0.tar.xz
cd Python-3.8.0
./configure --prefix=/afs/cern.ch/work/g/giadarol/sim_workspace_mpi_py3/python3
make
make install
``` 



    wget https://www.python.org/ftp/python/2.7.11/Python-2.7.11.tar.xz
    mkdir python_src
    mv Python-2.7.11.tar.xz python_src/
    cd python_src
    tar xvf Python-2.7.11.tar.xz
    cd Python-2.7.11
    mkdir /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27
    ./configure --prefix=/afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27
    make
    make install

**Possible issues with ssl:**
In order to be able to use pip at a later stage, python needs to be compiled with ssl support. Please check that this is the case:

    /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27/bin/python
    import ssl

In case this gives an exception, please install ssl library and recompile python (in Ubuntu this can be done by sudo apt install libssl-dev).

**Possible issues with sqlite3:**
In order to be able to use jupyter notebooks at a later stage, python needs to be compiled with sqlite3 support. Please check that this is the case:

    /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27/bin/python
    import sqlite3

In case this gives an exception, please install sqlite library and recompile python (in Ubuntu this can be done by sudo apt install libsqlite3-dev).

**Possible issues with tk:**
In order to be able to use ipython --pylab at a later stage, python needs to be compiled with tk support. Please check that this is the case:

    /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27/bin/python
    import _tkinter

In case this gives an exception, please install tk library and recompile python (in Ubuntu this can be done by sudo apt install tklib; sudo apt install tk-dev ).



**Step 3:** We install virtualenv

     cd ..
     curl -LO https://pypi.python.org/packages/source/v/virtualenv/virtualenv-15.0.0.tar.gz
     tar -zxvf virtualenv-15.0.0.tar.gz
     cd virtualenv-15.0.0
     /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27/bin/python setup.py install
     cd ..

**Step 4:** We create our virtual environment

    cd /afs/cern.ch/work/g/giadarol/sim_workspace_mpi
    mkdir virtualenvs
    cd virtualenvs
    /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27/bin/virtualenv py2.7 [continues]
             --python=/afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python27/bin/python

**Step 5:** We activate our brand new virtual environment

    cd py2.7/bin
    source ./activate

If we type:
    
    which python
we get:

    /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/virtualenvs/py2.7/bin/python

**Step 6**: We use pip to install the python modules that we need
 
     pip install numpy
     pip install scipy
     pip install cython
     pip install h5py
     pip install ipython
     pip install matplotlib

**Step 7 (optional):** Installing mpi4py

We do not have an MPI installation we need to get one (for CERN users: skip this for CNAF cluster):

     cd /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/python_src
     wget https://www.open-mpi.org/software/ompi/v1.10/downloads/openmpi-1.10.2.tar.bz2
     tar jxf openmpi-1.10.2.tar.bz2
     cd openmpi-1.10.2
    ./configure --prefix=/afs/cern.ch/work/g/giadarol/sim_workspace_mpi/openmpi
     make all install

We set the environment variable for the MPI compiler:

    export MPICC=/afs/cern.ch/work/g/giadarol/sim_workspace_mpi/openmpi/bin/mpicc

At this point be careful not to have other MPI paths in your environment (for example set in your .bashrc)

pip will use the compiler pointed by your MPICC variable to compile mpi4py:

    pip install mpi4py

_Important:_ Python jobs using mpi4py must be run with the mpiexec corresponding to the MPI compiler that has been used. In our case:

    /afs/cern.ch/work/g/giadarol/sim_workspace_mpi/openmpi/bin/mpiexec

Of course we can add the folder to our PATH or create a shortcut.


**Step 8:** Install h5py:
If you don't need parallel hdf5 I/O you can just:
   
    pip install h5py

Instead in case you need parallel hdf5 I/O and you want to compile your own hdf5 library:

    wget https://support.hdfgroup.org/ftp/HDF5/current/src/hdf5-1.10.5.tar.bz2
    tar jxf hdf5-1.10.5.tar.bz2
    cd hdf5-1.10.5/
    ./configure --prefix=/afs/cern.ch/work/g/giadarol/sim_workspace_mpi/hdf5lib --enable-parallel --enable-shared
    make
    make install
    CC=/usr/bin/mpicc HDF5_MPI="ON" HDF5_DIR=/afs/cern.ch/work/g/giadarol/sim_workspace_mpi/hdf5lib pip install --no-binary=h5py h5py

**Step 9:** At this point we are able to download and install the PyECLOUD-PyHEADTAIL environment: 
    
    git clone https://github.com/PyCOMPLETE/PyECLOUD  
    git clone https://github.com/PyCOMPLETE/PyKLU  
    git clone https://github.com/PyCOMPLETE/PyHEADTAIL  
    git clone https://github.com/PyCOMPLETE/PyPIC  
    git clone https://github.com/PyCOMPLETE/NAFFlib
    git clone https://github.com/PyCOMPLETE/PyPARIS  

    cd PyPIC
    make

    cd ../PyHEADTAIL
    make
    cd ..
    mv PyHEADTAIL PyHEADTAIL_inst
    mv PyHEADTAIL_inst/PyHEADTAIL .

    cd PyECLOUD
    ./setup_pyecloud

    cd ../PyKLU
    ./install
    
    cd ../NAFFlib/NAFFlib
    make py2
    cd ../..
    mv NAFFlib NAFFlib_inst
    mv NAFFlib_inst/NAFFlib .

A couple of references that helped with this task:

[1] [[https://www.open-mpi.org/faq/?category=building#easy-build]]

[2] [[http://stackoverflow.com/questions/5506110/is-it-possible-to-install-another-version-of-python-to-virtualenv]]