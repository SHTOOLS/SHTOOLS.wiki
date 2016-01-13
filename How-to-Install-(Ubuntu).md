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


For **Anaconda users** (Python 2.7) you need to copy pyshtools into Anaconda's pkgs directory:
```bash
cp -r /usr/local/lib/python2.7/site-packages/pyshtools/ ~/anaconda2/pkgs/
```

```python
import pyshtools as shtools
```