# Description

Measure the pixel radius of signal containment in a PSF stamp at a given containment level.
Note that the result may be unstable at low containment levels or if most of the signal is located relatively far from the center of the PSF stamp.

## Example

```matlab
% Here PSF is a 2D array containing the PSF stamp and 0.5 corresponds to 50% signal containment
Rad = imUtil.psf.containment (PSF, 0.5);
```