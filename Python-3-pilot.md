### Activate your python 3 installation
```
source ~/miniconda3/bin/activate 
```

### Clone tools from repositories 
```
git clone https://github.com/pycomplete/PyECLOUD
git clone https://github.com/pycomplete/PyPIC
git clone https://github.com/pycomplete/PyKLU
```

### Checkout Python 3 version and compile


```
cd PyECLOUD
git checkout v8.2.0_python3 
cd ..

cd PyPIC
git checkout v2.4.4_python3 
cd ..
```
PyKLU is natively compatible with Python 3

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
```