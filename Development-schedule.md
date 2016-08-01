## To do

### Top priorities
- Add pip package manager installation support.
- Improve python examples, by adding a gallery and notebook to the web page.
- Fix fortran STOP statements by reporting errors in the fortran code and using a callback statement in PythonWrappers.f95

### Other things....
- Add unittests for all routines.
- Make a configuration file to determine if underscores need to be appended to LAPACK and FFTW routine names.
- Rewrite the Legendre functions such that they are accurate beyond degree 2800.
- Make all images publication quality.
- Rewrite the spherical harmonic rotation routines such that they are done using real harmonics as in Blanco et al. (1997).
- Allow MakeGravGrid to output maps in geodetic coordinates.
- Create MakeGravGridPoint, MakeGradGridPoint and MakeGeoidGridPoint for the calculations at any point on or above the ellipsoid.
- Change NormalGravity to allow either geocentric or geodetic latitude.
- Add an a priori power spectrum constraint to the routine SHExpandLSQ.
- I/O support for the [ICGEM-format](http://icgem.gfz-potsdam.de/ICGEM/), including version 2