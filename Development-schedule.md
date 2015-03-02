## Releases
### v0.3

Add full support for Python.

### v0.3.1

Add man pages for Python routines and Python web documentation.

### v0.3.2

Add SHTOOLS grid and spherical harmonic coefficient Python classes (and associated attributes). Start to write a manuscript describing SHTOOLS, for publication in a geosciences journal such as AGU Earth and Space Science.

### v0.3.3

Add Python example programs, similar to those written in Fortran.

### v0.3.4

Add Python 3 support

## To do / wish list
- Make a configuration file to determine if underscores need to be appended to LAPACK and FFTW routine names.
- Rewrite the Legendre functions such that they are accurate beyond degree 2800.
- Rewrite the spherical harmonic rotation routines such that they are done using real harmonics as in Blanco et al. (1997).
- Parallelize routines such as SHExpandGLQ, SHExpandDH, MakeGridDH, MakeGridGLQ.
- Allow MakeGravGrid to output maps in geodetic coordinates.
- Change NormalGravity to allow either geocentric or geodetic latitude.
- Add an a priori power spectrum constraint to the routine SHExpandLSQ.
