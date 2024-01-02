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
% and delete the content of a frame
ds9.delete_frame;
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

You can use the ds9 engines to convert RA/Dec coordinates to X/Y coordinates and vice versa.
The following functions work on the image in the current frame, and they require the image header will contain the WCS information.
```matlab
[CooX,CooY]=ds9.coo2xy(RA,Dec);

% or
[CooX,CooY]=ds9.coo2xy(RA,Dec,'image');
% where the 3rd optional argument can be image/physical

% and from X/Y to RA/Dec:
[RA,Dec]=ds9.xy2coo(X,Y)
% and you cam also choose the output coordinate system: 'icrs'|'fk5'|'fk4'
[RA,Dec]=ds9.xy2coo(X, Y, 'fk4')
```

### Interactivly get position and pixel values

The following functions are availble:
* ds9.ginput - Interactively get the coordinates (X/Y or WCS)
* ds9.getpos - Get X,Y position and pixel value (like ds9.ginput, but for X/Y positions)
* ds9.getcoo - Interactively get the coordinates (WCS). (like ds9.ginput but for RA/Dec positions).
* ds9.getbox - Get the pixel values in a specified box region.

```matlab
[CooX,CooY,Val,Key]=ds9.ginput('icrs','q','key'); % stop after user clicked 'q'
[CooX,CooY,Val,Key]=ds9.ginput('icrs',2,'mouse'); % return after two mouse clicks

% Get a matrix of pixel values within a box:
[MatVal,MatX,MatY]=getbox([1 10 21 30], 'section', 'image')
```

### region files and plot


### Lock and Match

### image examination


# DS9analysis main functions

## DS9analaysis examples

### Load images

The DS9analysis class contains AstroImage objects and display each image in its own frame.
The Images property in the DS9analysis is an array of AstroImage objects.

The following examples show how to load (and display) some AstroImage objects.
```matlab
% create a DS9analysis object
D9 = DS9analysis;  
% Load an AstroImage object AI(1) into the first frame:
D9.load(AI(1), 1)

% load an AstroImage object AI(2) into the second frame:
D9.load(AI(2), 2)
```

### Get pixel values


### Get source data

