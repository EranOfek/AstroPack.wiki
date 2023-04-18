# Description

The imUtil package contains functions for image and catalog analysis. All the functions work directly on images in matrix format or catalogs in matrix format (i.e., functions that do not use classes like <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a>).  ImUtil contains low-level functions that are being used by the functions in <a href="https://github.com/EranOfek/AstroPack/wiki/imProc">imProc</a>.

# Sub packags

## imUtil.art

Basic, low-level, tools for creating artificial images.

## imUtil.asteroids

Search moving sources in catalogs using KD-tree and generate MPC reports.

## imUtil.background

Estimate background and variance of images.

## imUtil.calib

Photometric calibration of catalogs.

## imUtil.cat

Catalog related functions.

## imUtil.ccdsec

Catalogs for generating and reading the CCDSEC.
CCDSEC is a vector of [Xmin Xmax Ymin Ymax].

## imUtil.cut

Tools for cut/crop images.

## imUtil.dimm

Tools for DIMM analysis.

## imUtil.filter

Filtering, convolution, and auto-correlation of 2D images.

## Convolution

* conv2_fast - Convolution of a 2D image with a kernel. The function uses either direction convolution (i.e., using MATLAB <a href="https://www.mathworks.com/help/matlab/ref/conv2.html">conv2</a> function), or using fft. The fft convolution is implemented in imUtil.filter.conv2_fft.
* conv2_fft - Convolution using fft.
* conv2_nan - 2D convolution ignoring NaNs in the first input matrix.

## Cross-correlation
* filter2_fast - Filtering of a 2D image with a kernel. The function uses either direction convolution (i.e., using MATLAB <a href="https://www.mathworks.com/help/matlab/ref/filter2.html">conv2</a> function), or using fft. The fft convolution is implemented in imUtil.filter.filter2_fft.
* filter2_fft - Filtering using fft.
* filter2_fftfft - Filtering using fft, where the inputs may be ffted.
* filter2_sn - Filter an image with a PSF and calculate the S/N and Flux estimators
* filter2_snBank - Filter an image with a bank of PSFs and calculate the S/N and Flux estimators
* filter2_var - Calculate the variance and mean filter of an image.
* filter_sources - Generate a background image filtered from sources using successive filtering
* xcorr2_fft - Cross-correlation of two matrices using fft, and search local maxima.

## Additional functions
* autocor - Auto correlation of a matrix.
* crdetect_lacos - Cosmic ray detection using an algorithm similar to LACOS 
* imlaplacian - Laplacian filter.
* threshold_fluctuations - Estimate the number of random events above threshold.
* unpad_array - unpad array.


## imUtil.headerCell

Manipulate header-like information contains in a 3-columns cell arrays.

## imUtil.image

## imUtil.interactive

## imUtil.interp

## imUtil.kernel2

## imUtil.patternMatch

## imUtil.poissNoise

## imUtil.proj

## imUtil.properCoadd

## imUtil.properSub

## imUtil.psf

## imUtil.sources

## imUtil.spec

## imUtil.trans

## imUtil.util
