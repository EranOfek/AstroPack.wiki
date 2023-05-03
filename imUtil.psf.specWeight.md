# Description

Given an array of source spectra and their positions on the detector plane, as well as an array of laboratory-measured point spread functions (PSFs) for various wavelengths and positions on the plane, make an array of spectrum-weighted PSFs for each of the sources.

## Example

```matlab
% SpecSrc is a vector of AstroSpec spectra, RadSrc is a vector of source pixel distances,
% PSFData is a 4-D array of laboratory PSFs
% 
PSF = imUtil.psf.specWeight( SpecSrc, RadSrc, PSFdata, Args);
```