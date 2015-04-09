## Releases
### v0.3.1

- Add man pages for Python routines, Python web documentation, and improve python help.
- Add SHTOOLS grid and spherical harmonic coefficient Python classes (and associated attributes). 
- Add package manager installation support (Brew, pip)
- Add precomputed test results to ensure that a small number of routines work (1 Legendre function, 1 SH transform, and 1 LAPACK routine).

### v0.3.2

- Improve python examples, by adding gallery to the web page.
- Make all images publication quality.
- Add Python 3 support.

## To do...
- Look into using Doxygen for project documentation.
- Make a configuration file to determine if underscores need to be appended to LAPACK and FFTW routine names.
- Rewrite the Legendre functions such that they are accurate beyond degree 2800.
- Rewrite the spherical harmonic rotation routines such that they are done using real harmonics as in Blanco et al. (1997).
- Parallelize routines such as SHExpandGLQ, SHExpandDH, MakeGridDH, MakeGridGLQ.
- Allow MakeGravGrid to output maps in geodetic coordinates.
- Change NormalGravity to allow either geocentric or geodetic latitude.
- Add an a priori power spectrum constraint to the routine SHExpandLSQ.