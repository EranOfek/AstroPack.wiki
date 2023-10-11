# Description

The function allows to construct a library of spectrum-weighted ULTRASAT PSFs based on Pickles' stellar spectra.
The output is two matlab objects containing a) spectrum-weighted PSFs and b) their flux containment radii for a range of 
two spectral parameters -- T_{eff} and log(g) -- and a range of radial distances of the source from the detector tile's inner corner.
The flux containment radius is calculated for a given level of flux containment.

## Example

```matlab
% The PSF containment radius is calculated for 90% flux containment:
ultrasat.weightedPSF('ContainmentLevel',0.9);
```