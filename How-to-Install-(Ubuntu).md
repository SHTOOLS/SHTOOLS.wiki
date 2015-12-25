### Install the dependencies LAPACK, BLAS, and FFTW:

```bash
sudo apt-get install libblas-dev liblapack-dev g++ gfortran libfftw3-dev tcsh
```

### Compile & Install SHTOOLS:
```bash
make
sudo make install
make python-tests
# make fortran-tests
```

### Import:
```python
import pyshtools as shtools
```

For **Anaconda users** you need to tell it to add the path for the local Python modules:
```python
import sys
sys.path.append('/usr/local/lib/python2.7/site-packages')
import pyshtools as shtools
```