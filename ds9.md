# Background

ds9 is a static class for basic ds9 control and communication.
The class requires the user to install <a href="https://sites.google.com/cfa.harvard.edu/saoimageds9">ds9</a> and <a href="https://github.com/ericmandel/xpa/blob/master/xpaset.c">xpa</a>. A reference list of XPA commands is available  <a href="http://ds9.si.edu/doc/ref/xpa.html">here</a>.

DS9analaysis is a class for advanced analysis of <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a> objects via ds9.
DS9analysis allows the user to load AstroImage objects including their metadata (e.g., <a href="https://github.com/EranOfek/AstroPack/wiki/MaskImage">Mask image</a>, <a href="https://github.com/EranOfek/AstroPack/wiki/AstroCatalog">Catalog data</a>), and to interact with the data in the AstroImage object
(e.g., get sources from the catalog, get mask image values).

# ds9 static class main functions

To see the ds9 methods, click ds9.<tab>.

## ds9 examples

### open ds9 and load images

```matlab
ds9.open
ds9.disp('FileName.fits');

% or you can open the file directly using:
ds9 FileName.fits
% or
ds9('FileName.fits')
```

You can load to ds9, FITS files, matrices or AstroImage objects
```matlab
ds9(rand(100,100))
AI = AstroImage('FileName.fits');
ds9(AI)
```

You can load a sequence of images to multiple frames:
```matlab
ds9('*.fits');
%or
AI = AstroImage('*.fits');
ds9(AI)
```

% you can load an image to a specific frame
```matlab
ds9(AI, 2)
```

and you can switch frame using:
```matlab
ds9.frame(2)
```

### Manipulate the image

You can zoom, rotate, pan, and scale an image. For example:

```matlab
% zoom in by factor of 2
ds9.zoom('in')
% absolute zoom
ds9.zoom(4)
% or relative zoom
ds9.zoom('4')
```

To rotate an image:
```matlab
ds9.rotate(30)
```

Scaling the image:
```matlab
ds9.scale('linear')
ds9.scale('log',100)
ds9.scale('log 100');
ds9.scale('limits',1520,1900)
```

### Coordinates

### Get pixel values

### region files and plot




# DS9analysis main functions

## DS9analaysis examples

### Load images

### Get pixel values

### Get source data

