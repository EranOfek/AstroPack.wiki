# Description

Make a 4-tile ULTRASAT image from 4 individual tile images produced beforehand and saved as .mat objects. 
The results of the merging are an AstroImage object and a FITS image file _SimImage_merged.fits_ 

## Example
```matlab
Image = umergeTileImages ('A','tileA.mat','B','tileB.mat','C','tileC.mat','D','tileD.mat');
```