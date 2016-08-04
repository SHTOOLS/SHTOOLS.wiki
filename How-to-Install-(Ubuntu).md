### Install the Requirements (LAPACK, BLAS, and FFTW):
```bash
sudo apt-get install libblas-dev liblapack-dev g++ gfortran libfftw3-dev tcsh
```

### Install the Python Library (standard installation)
go to the SHTOOLS directory that contains the file ```setup.py```. Then execute:
```bash
pip install .
```
This will install pyshtools to the system python library directory. It automatically determines
whether you are using anaconda and puts it into the correct path.

### Install the Python Library (development installation)
go to the SHTOOLS directory that contains the file ```setup.py```. Then execute:
```bash
pip install -v -e .
``` 
This will build the library inplace (under pyshtools) and makes a link to the system python folder. The advantage of
such an installation is, that the python parts of SHTOOLS can be edited without rebuilding the whole library in place.

### Fortran only
### Compile the SHTOOLS Fortran library:
```bash
make fortran
```

### Import with:
```python
import pyshtools
```