```
curl https://repo.anaconda.com/miniconda/Miniconda3-latest-MacOSX-x86_64.sh -o minic3.sh
```

```
bash minic3.sh
```
(when prompted provide installation path, in my case /Users/giadarol/Desktop/PyFRIENDS/miniconda3)

```
source /Users/giadarol/Desktop/PyFRIENDS/miniconda3/bin/activate
```

```
conda install -c anaconda gcc 
conda install -c anaconda gfortran_osx-64 
```

```
pip install numpy
pip install scipy
pip install matplotlib
pip install cython
pip install h5py
```
