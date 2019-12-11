In this section we will describe how to simulate a single-bunch instability driven by e-cloud using the PyECLOUD-PyHEADTAIL suite. We will user the [PyPARIS_sim_calls](https://github.com/PyCOMPLETE/PyPARIS_sim_class) package with provides a configurable ready-to-use simulation.

If you don't have it yet, please install the PyECLOUD-PyHEADTAIL suite following the instruction available [here](How-to-install-PyECLOUD). We assume that the tools are installed in ```/home/user/tools```.

Make sure that the packages are in the PYTHON_PATH. They can be added by typing:
```
export FOLDER_WITH_PACKAGES=/home/user/tools
export PYTHONPATH=$FOLDER_WITH_PACKAGES:$FOLDER_WITH_PACKAGES/PyHEADTAIL:$FOLDER_WITH_PACKAGES/NAFFlib:$PYTHONPATH
```

Create a folder for the simulation:
```
mkdir /home/user/Desktop/simulation
cd simulation
```

We copy one of the example simulations of PyPARIS_sim_class:





