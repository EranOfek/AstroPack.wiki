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

$\Big(\frac{S}{N}\Big)_{\rm det} = \frac{Ft}{\sqrt{aBAt + aDt + aR^{2}}}$

$\Big(\frac{S}{N}\Big)_{\rm meas} = \frac{Ft}{\sqrt{FAt + aBAt + aDt + aR^{2}}}$

Here $F$ is the flux of the source, $t$ is the exposure time, $B$ is the background level per unit time, $D$ is the same as the background  but for the dark current contribution, $R$ is the readout noise, $A$ is the effective collecting area of the telescope, and $a$ is the area of the source (e.g., in pixels). For a Gaussian PSF $a=4\pi\sigma^{2}$, where $\sigma$ is the Gaussian sigma-width.
The square root in the denominator is due to the fact that we assume that the noise is Poisson and the photons are not correlated (i.e., the std of a Poisson random variable is given by its square root).
When $F>B$ and $F>R^{2}$ we say that the noise is dominated by the source (i.e, the source-noise-dominated regime),
when $B>F$ and $B>R^{2}$ we are in the background-noise dominated regime,
while when $R^{2}$ is the largest we are in the read-noise-dominated regime.

In reality, the sources have some point spread function (PSF). This means that different pixels containing the source contains different counts, and therefore one can apply different weight to different pixels. We usually interested in the weights that maximize the S/N.
For Gaussian noise the S/N for detection it is possible to show that the optimal weights have the exact shape of the PSF (see [Zackay & Ofek 2017a](https://ui.adsabs.harvard.edu/abs/2017ApJ...836..187Z/abstract); and [Ofek & Zackay 2018](https://ui.adsabs.harvard.edu/abs/2018AJ....155..169O/abstract) for the Poisson noise case).
The optimal S/N (i.e., the maximal possible) for the detection of a Gaussian PSF is given by ([Ofek & Ben-Ami 2020](https://ui.adsabs.harvard.edu/abs/2020PASP..132l5004O/abstract)):


$\Big(\frac{S}{N}\Big) = \sqrt{\int_{0}^{\infty}{2\pi r dr \frac{F^{2}A_{\rm eff}^{2}t_{\rm E}^{2} }{B A_{\rm eff} t_{\rm E} }\frac{e^{-r^2/(\sigma^{2})} }{4\pi^{2}\sigma^{4}}  }}  = \frac{F A_{\rm eff} t_{\rm E}}{\sqrt{4\pi\sigma^{2} B A_{\rm eff} t_{\rm E} }} $

Here $\sigma$ is the Gaussian PSF sigma-width, and $A_{\rm eff}$ is the telescope's effective aperture. From this expression we can also calculate the limiting flux of the telescope for source detection at some (S/N) level:

$F_{\rm lim} = \sqrt{4\pi}\Big(\frac{S}{N}\Big) B^{1/2} \sigma (A_{\rm eff} t_{\rm E})^{-1/2}$

We can also calculate the S/N for source measurments (see derivation in [Zackay & Ofek 2017a](https://ui.adsabs.harvard.edu/abs/2017ApJ...836..187Z/abstract)) of a Gaussian PSF:

$(S/N)^{2}_{\rm meas} = Ft - 2\pi\sigma^{2} Bt \ln{(1+\frac{F}{2\pi\simga^{2}B})}$

### The optimal way to do photometry
An important question is what is the best way to do photometry? Should we sum the counts in some aperture? or do some weighted summation of the flux? Specifically, we are looking for the method that will maximize the S/N for measurments. Under the simplified assumption that the PSF shape (or the shape of the source) is exactly known, and its position is known, the answer is that one need to give each pixel a different weight. For a Guassian noise and In the limit that the background dominate the noise, the optimal weighting function is the shape of the PSF. However, when the source noise dominates the noise, the answer is a top-hat function (similar to what is done in aperture photometry).
In some cases, there may be additional complications like the fact that the source position is unknown.

## Types of phtometry
There are many ways to perform phtometric measurments, they mainly differ by the shape of the aperture (i.e., the region over we sum all the pixels), and or the wight we give each pixel (i.e., weighted averaging). Another difference is if we assume we know the exact source position, or we let it be a fitted parameter. Below, we summarize the main types of photometry definitions.
### Aperture photometry
In aperture photometry we sum all the pixels in some radius around the center of the source. This is the simplest form of photometry and in some cases it is prefered due to its simplicity, or near-optimality for bright sources.
A few questions arise:
What is the best aperture radius?
What shold we do about the fact that the image is pixelated, and the sum within a circular aperture is not straightforward to calculate.
#### Aperture radius
Since the variance of the read noise and background are increasing like the aperture radius squared, while the flux in the source is increasing slower, than there is an aperture radius that maximizes the S/N for measurments of an aperture photometry. For a circular symmetric PSF described by a function the S/N for measurment is given by:

