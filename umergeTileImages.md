# Description

Make a 4-tile ULTRASAT image from 4 individual tile images produced beforehand and saved as .mat objects. 
The resulting image also showing the gaps between the detector chips is saved as a FITS file _SimImage_merged.fits_

## Example
```matlab
Image = umergeTileImages ('A','tileA.mat','B','tileB.mat','C','tileC.mat','D','tileD.mat');
```