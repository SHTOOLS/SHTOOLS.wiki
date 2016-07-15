## To do

- Add pip package manager installation support.
- Improve python examples, by adding a gallery to the web page.
- Make all images publication quality.
- Add precomputed test results to ensure that a small number of routines work (1 Legendre function, 1 SH transform, and 1 LAPACK routine).
- Look into using Doxygen for project documentation.
- Make a configuration file to determine if underscores need to be appended to LAPACK and FFTW routine names.
- Rewrite the Legendre functions such that they are accurate beyond degree 2800.
- Rewrite the spherical harmonic rotation routines such that they are done using real harmonics as in Blanco et al. (1997).
- Allow MakeGravGrid to output maps in geodetic coordinates.
- Change NormalGravity to allow either geocentric or geodetic latitude.
- Add an a priori power spectrum constraint to the routine SHExpandLSQ.