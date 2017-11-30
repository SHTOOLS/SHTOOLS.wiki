# The PYSHTOOLS Module

### Installation

1. Download the master branch of shtools
1. Compile with `make`

### A short tour of SHTOOLS in Ipython
import the pyshtools module: `import pyshtools as shtools`.

Explore the contents of the shtools library: `shtools.<TAB>`, where `<TAB>` is the tab key.

Read the documentation of a function: `shtools.pyshexpanddh?`.

Explore the SHTOOLS constants : `shtools.constant<TAB>`.

Print the info string of a SHTOOLS constants : `shtools.constant.constantname.info()`.

### spherical harmonics transforms
Here is an example of generating a simple random field on the sphere from a given
power spectrum and random coefficients:

```python
#---- imports ----
import sys
import numpy as np
import matplotlib.pyplot as plt

sys.path.append('/shtoolspath')
from pyshtools.expand import MakeGridDH

#---- generate normal distributed coefficients ----
nl      = 201                 # 201 degrees from l=0 to l=200
ls      = np.arange(nl)       # this array contains the degrees
power   = 1./(5**2+ls**2)**2  # coefficient power, scalelength: l=5
coeffs  = np.random.normal(size=(2, nl, nl))  # dimensions refer to (a/b, l, m)
coeffs *= np.sqrt(power)                      # multiply coefficients along l axis

#---- spherical harmonics transform ----
grid    = MakeGridDH(coeffs,sampling=2)  #sampling=1 has nlon=nlat, sampling=2 has nlon=2*nlat

#--- for plotting only ---
plt.imshow(grid)
plt.show()
```

[[images/shtransform1.png]]