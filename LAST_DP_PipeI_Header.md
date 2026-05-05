# LAST Data Products/pipeline I / Headers

This page describes the FITS image headers of LAST data products.

## Header keywords
Here we provide the description for special header keywords. Standard keywords (e.g., 'NAXIS1') are excluded.

|Type     | Key      | Units | Description |
|:--------|:---------|:------|:------------|
|         |'JD'      | JD    | Julian day of the begining of exposure |
|         |'MIDJD'   | JD    | Julian day of mid-exposure |
|         |'EXPTIME' | s     | Exposure time of image |
| PSF info|'FWHM'|   arcsec     | FWHM measured by the radial cumsum of the PSF flux crossing half the total flux (i.e., effective radius of half the energy)|
|         |'PSF_FITN'|             | Normalization of Gaussian fit, where the PSF is normalized to unity.| 
|         |'PSF_FITA'| arcsec  | $\sigma$-width of the major axis of the best fit Gaussian.| 
|         |'PSF_FITB'| arcsec | $\sigma$-width of the minor axis of the best fit Gaussian.| 
|         |'PSF_FITT'| deg      | Rotation angle of the best fit 2D Gaussian measured from the X-axis counterclock wise.| 