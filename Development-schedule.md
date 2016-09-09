## To do

### Top priorities
- Fix fortran STOP statements by reporting errors in the fortran code and using a callback statement in PythonWrappers.f95
- Create a routine that checks the validity of all keyword arguments (name and value) that are input into the three main classes. 

### Other things....
- Add unittests for all routines.
- Create MakeGravGridPoint, MakeGradGridPoint and MakeGeoidGridPoint for the calculations at any point on or above the ellipsoid.
- Change NormalGravity and MakeGravGrid to allow the creation of maps in geodetic coordinates.
to allow either geocentric or geodetic latitude.
- Add an a priori power spectrum constraint to the routine SHExpandLSQ.
- I/O support for the [ICGEM-format](http://icgem.gfz-potsdam.de/ICGEM/), including version 2
- Modify MakeGravGrid to output the potential.
- Create a `gravity` and `magnetic` subclass of `SHCoeffs`.
- Make a configuration file to determine if underscores need to be appended to LAPACK and FFTW routine names.
- Rewrite the Legendre functions such that they are accurate beyond degree 2800.
- Rewrite the spherical harmonic rotation routines such that they are done using real harmonics as in Blanco et al. (1997).
