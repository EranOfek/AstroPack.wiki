# Introduction

Image subtraction (differencing) is the method of choice for the detection of transients, variability, or motion, in the presence of a complicated background (e.g., galaxies, blended stars). We will refer to the pair of images we would like to subtract as New ($N$) and Reference ($R$).
The image formation model is given by:

$N = F_{n} T \otimes P_{n} + \epsilon_{n}$

$R = F_{r} T \otimes P_{r} + \epsilon_{r}$

Here $T$ is the true image of the sky, which is generally unknown,
$\otimes$ is the convolution operator,
$F$ is the flux normalization of the images,
$P_{n}$ and $P_{r}$ is the PSF of the New and Reference images, respectively,
and $\epslion$ corresponds to the noise.
For simplicity, we will assume the noise is Gaussian and independent and identically distributed (i.i.d.).
This assumption is usually correct in the background-noise-dominated regime, and later on we will discuss this assumption some more.

For simplicity, we will assume that the images are background subtraction, and they were flux normalized such that $F_{n}=F_{r}=1$.
Since in many case the PSF of the two images is not identical, simple subtraction of the two images is not useful.

One of the first solutions to this problem was suggested by Phillips et al. - assuming that the PSF of the Reference image is sharper than the PSF of the New image over all axes, then we can look for a kernel $k$ that convolved with $R$ will mimic the appearance of $N$, such that:

$N - R\otimes k \approx 0$.

Taking the Fourier transform (denoted by hat) of this expression, one can write a simple expression for $k$:

$\widehat{k} = \frac{\widehat{N}}{\widehat{R}} $

Alternatively, this is equivalent to writing a system of linear equations for $k$.







## ZOGY


## Translient

Translient (Translational transient) is a hypothesis-testing method for detecting source motion between a reference and new images.
Detection and measurement of sub-pixel motions of sources in astronomical images 
is required for two major science cases: 
(i) Detecting motion due to any kind of astrometric noise, or astrophysical motion,
that leads to subtraction artifacts seen in image differencing methods,
and in turn, leads to false alarms in transient detection;
(ii) Measuring astrophysical motion.


Our model for the reference image ($R$) and the new image ($N$) is given by:

$R = (T + \alpha_r\delta_{\vec{q}})\otimes P_r + \epsilon_r$

$N = (T + \alpha_n\delta_{\vec{p}})\otimes P_n + \epsilon_n$

Here $P$ denotes the PSF, $\epsilon$ is i.i.d. noise, $\delta$ is the Dirac delta function at position $\vec{p}$ or $\vec{q}$.
Here we assume that the images are registered and flux-matched.

We would like to seperate between the following two hypothesis:

$H_0 : \vec{q}=\vec{p}$

$H_1 : \vec{q}\neq \vec{p}$

In <a href="">Springer et al. (2024)</a> we use the Neyman-Pearson lemma to derive the Translient statistics $Z^{2}$.

$Z^{2} = \vert\vert \Im ( F^{-1} [ \frac{4\pi\vec{k}}{m}\frac{\bar{\widehat{P}}_n \bar{\widehat{P}}_r(\widehat{P}_n\widehat{R} - \widehat{P}_r \widehat{N})}{|\widehat{P}_r|^2\sigma_n^2 + |\widehat{P}_n|^2\sigma_r^2} ) ] \vert\vert^{2}$.

Here $\Im$ is the imaginary-part function, $F^{-1}$ is the invers Fourier Transform operator, and $\sigma^{2}$ is the image variance.
$Z^{2}$ distributed like $\chi^{2}$ distribution with two degrees of freedom.




