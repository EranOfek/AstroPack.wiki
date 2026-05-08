# LAST Data Products/pipeline I / Headers

This page describes the FITS image headers of LAST data products.

## Header keywords
Here we provide the description for special header keywords. Standard keywords (e.g., 'NAXIS1') are excluded.

|Type     | Where | Key      | Units | Description |
|:--------|:------|:---------|:------|:------------|
|         | EC    |`JD`      | JD    | Julian day of the begining of exposure |
|         | EC    |`MIDJD`   | JD    | Julian day of mid-exposure |
|         | EC    |`EXPTIME` | s     | Exposure time of image |
| PSF info| EC    |`FWHM`    |   arcsec     | FWHM measured by the radial cumsum of the PSF flux crossing half the total flux (i.e., effective radius of half the energy)|
|         | EC    |`PSF_FITN`|             | Normalization of Gaussian fit, where the PSF is normalized to unity.| 
|         | EC    |`PSF_FITA`| arcsec  | $\sigma$-width of the major axis of the best fit Gaussian.| 
|         | EC    |`PSF_FITB`| arcsec | $\sigma$-width of the minor axis of the best fit Gaussian.| 
|         | EC    |`PSF_FITT`| deg      | Rotation angle of the best fit 2D Gaussian measured from the X-axis counterclock wise.| 
| Matched | C     |`RP_MRMS`  | mag      | Minimum RMS of relative photometry over all epochs in vist |
|         | C     |`RP_MMRMS` | mag      | Magnitude of the minimum RMS of relative photometry over all epochs in vist |
| ID      | C     |`ID_PROCF` | string   | ID of the first proc images in the visit coadd.|
|         | C     |`ID_PROCL` | string   | ID of the last proc images in the visit coadd. |
