The installation of PyECLOUD, PyHEADTAIL and other related libraries on MAC-OS can be difficult due to compatibility issues with compilers and libraries.

# Recommended method
The most robust solution is to use a linux virtual machine (Ubuntu is recommended). A recipe to setup a virtual machine can be found [here](https://medium.com/@mannycodes/installing-ubuntu-18-04-on-mac-os-with-virtualbox-ac3b39678602).

# Alternative method
The code might run with a full [anaconda installation](https://www.anaconda.com/distribution/).
After installing Anaconda and before installing PyECLOUD, PyHEADTAIL etc. it is necessary to get a fortran compiler. For this purpose please type:
```
conda install gfortran_osx-64
```

See also [this recipe](https://github.com/PyCOMPLETE/PyHEADTAIL/wiki/Installation-Notes#installation-on-macos-with-anaconda) (more recent) that works for for PyHEADTAIL (not tested on PyECLOUD).

