# Background

Photometry deals with measuring the flux of sources (objects) in astronomical images. The measurement is done usually by subtracting the background and summing all the pixels that belong to the source. The output typically has units of counts or electrons, and this can be converted to some magnitude using a zero point - e.g.,

$Mag = ZP - 2.5 \log_{10}(Counts)$

The zero point can be arbitrary, in this case, we usually refer to the magnitude as instrumental magnitude, or it can be related to some magnitude system (e.g., Vega, AB), which is called calibrated magnitudes. Magnitude calibration is discussed in a different document.
In this document, we discuss how to measure flux in 2D astronomical images, and we provide some examples in MATLAB.

## Pre-photometry processes

Before we perform photometry the image needs to go through some basic calibration processes, like bias and dark subtraction, linearization, flat-field correction, and fringe correction. These topics are covered in manuals.topic.BiasFlatCalib
Two critical steps required before we perform photometric measurements are to estimate the background level and variance of the background around the source. The background is required in order to subtract the sky contribution from the flux, while the variance is required for any source detection and error estimation.
These properties are typically estimated either by:
Measuring the (robust) mean and std in an annulus around each source.
Measuring the background and variance in small regions of the image and interpolating in between. 
The signal-to-noise ratio
Before we discuss the details of how photometry is performed we need to discuss the signal-to-noise ratio (S/N).
The signal-to-noise measures the ratio between signal and noise - in other words, this is the inverse of the relative uncertanty. The relative uncertainty in magnitude units is given by

$\Delta{Mag} = \frac{1.086}{S/N}$


where the constant 1.086 originate from the logarithmic base of the magnitude system.
One can define two types of S/N:

1. S/N for detection (S/N)_det - This is the S/N for a detection process. Source detection is an hypothesis testing: in this case we would like to compare the alternative hypothesis that there is a  source in some position q, agains the null hypothesis that there is no source at position q (only background). Therefore, in this type of S/N, only the background terms appears in the denominator. I.e., the noise contribution of the source is irelevant. 
2. S/N for a measurment process (S/N)_meas - This is the S/N for a measurment of some property of the siurce (like total flux). Here the denominator should include all the noise terms that may affect the flux of the source, including the flux of the source itself.
It is clear that

$\Big(\frac{S}{N}\Big)_{\rm det}\ge \Big(\frac{S}{N}\Big)_{\rm meas}$

For photometry using CCD or CMOS detectors, the typical terms are:

$\Big(\frac{S}{N}\Big)_{\rm det} = \frac{Ft}{aBAt + aDt + aR^{2}}$

$\Big(\frac{S}{N}\Big)_{\rm meas} = \frac{Ft}{FAt + aBAt + aDt + aR^{2}}$



