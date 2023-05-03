# Description

Given an array of source spectra and their positions on the detector plane, as well as an array of laboratory-measured point spread functions (PSFs) for various wavelengths and positions on the plane, make an array of spectrum-weighted PSFs for each of the sources.

## Example

```matlab
% RadSrc is a vector of source pixel radii, Spec is a vector of their AstroSpec spectra, PSFData is a 4-D array of laboratory PSFs
PSF = imUtil.psf.specWeight( PSFdata, RadSrc, Rad, Spec );
```