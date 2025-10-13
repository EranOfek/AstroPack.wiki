<h3>Context</h3>

1. Assuming you would like to inspect specific images/catalogs and you know the mount, camera, fieldid, cropid, and date.
2. You would like to mark up a specific coordinate.
3. You would like to upload the specific images to ds9 and blink them.
4. You would like to perform forced photometry on selected targets.
5. You would like to report the forced photometry data as a report to the MPC

Assumptions:
* The image data disks are mounted to your computer.

<h3>Searching the specific visits and displaying all the relevant images</h3>

The following function will search for relevant images taken during a specific night
and upload them into a <a href="https://github.com/EranOfek/AstroPack/wiki/ds9">DS9analysis</a> object.
```
Mount=5;
Camera=3;
Date=[12 10 2025];
FieldID=978;
CropID=6;
D9=pipeline.last.disp.ds9_nightFieldCrop(Mount, Camera, Date, FieldID, CropID);
```

The _DS9analysis_ object contained in D9 contains the property Images, which is an <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a> array with all the images taken during this night, with the specific properties (4 images in the above example).

The _DS9analyis_ object also opened a ds9 display and upload the images to different buffers in ds9.

Note that the _AstroImage_ object also contains the mask image, the PSF and the catalog data.
For example, in order to see the PSF of the first image:
```
D9.Images(1).PSFData.surface
```
Or in order to get the JD of all the images:
```
JD=D9.Images.julday
```

You can also excess additional information (by click or by coordinates) using functions like:
_D9.getMask_, _D9.getBack_, _D9.getXY_, _D9.imexam_, _D9.moments_, etc.


<h3>Mark specific coordinates</h3>

To mark specific known coordinates
```
RA = 347.68895; % deg
Dec = 2.93502; % deg
ds9.plotc(RA, Dec);
```

To delete the marker use:
```
ds9.delete_region
```

<h3>Blinking the images</h3>

```
ds9.match_wcs
>> ds9.blink 
To stop blink mode - execute: ds9.single
>> ds9.single
```

<h3>Forced photometry</h3>

In the frame you care about:
```
Phot=D9.forcedPhot
% click on the star of interest
```
The output is a table with the photometry information.

<h3>Report measurments to the MPC</h3>

First, concat all the tables with forced photometry tables.
Next you can use:
__imUtil.asteroids.generateReportMPC_ADES__ to generate an MPC report.
Assuming the forced photometry table is in a variable _Phot_:
```
Nm = size(Phot,1);
Phot.AstIndex = ones(Nm,1);  % asteroid index
[JD,ExpTime]=D9.Images.julday;
Phot.ExpTime  = ExpTime(:);
Phot.SN       = 1.086./Phot.MAGERR_PSF;  % fix a bug: Issue: #738

Head = D9.Images.getStructKey('FWHM');
Phot.FWHM = [Head.FWHM]';

% add additional columns if needed:

% If needed, supply also the Submitter, Observer, Measurer, Comment, etc.
imUtil.asteroids.generateReportMPC_ADES(Phot, 'MyReport.xml');
```
Finally, you can submit the XML report in _MyReport.xml_ via:
<a href="https://minorplanetcenter.net/submit_xml?method=post">MPC report submission</a>.


