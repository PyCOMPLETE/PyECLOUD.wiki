**>>>>> LINKS TO BE CHANGED AFTER MERGE <<<<<**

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

Copy one of the example simulations of PyPARIS_sim_class:
```
cp /home/user/tools/PyPARIS_sim_class/examples/001b_simulation_with_eclouds_synchrotron/* .
```

The simulation configuration can be changed by editing the input file Simulation_parameters.py.
A detailed description of the different parameters can be found [here](https://github.com/PyCOMPLETE/PyPARIS_sim_class/blob/arbitrary_synchrotron/Simulation_parameters_doc.md).

To run the simulation on a single CPU-core, execute:
```
bash 000_run_serial.sh
```

To run the simulation on multiple CPU-core on a single compute (node) using python-multiprocessing, execute:
```
bash 001_run_multiproc.sh
```

To run the simulation on multiple CPU-core on multiple interconnected computers using python-multiprocessing, execute:
```
bash 002_run_MPI.sh
```
At the end of the simulation, basic plots of the output results can be made by executing:
```
python 004_some_checks.py
```

