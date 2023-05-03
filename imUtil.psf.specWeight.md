Given an array of source spectra and their positions on the detector plane, as well as an array of laboratory-measured point spread functions (PSFs) for various wavelengths and positions on the plane, make an array of spectrum-weighted PSFs for each of the sources.

Example: PSF = imUtil.psf.specWeight( PSFdata, RadSrc, Rad, Spec );