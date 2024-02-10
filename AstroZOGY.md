# AstroZOGY class for ZOGY and Translient image subtraction and transients detection

AstroZOGY (inherits from AstroDiff, which by itself inherits from <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a>), is a container for the New and Ref images as well the ZOGY D image.

## ZOGY Background


## Translient Background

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






# AstroDiff and AstroZOGY

AstroZOGY inherits from AstroDiff which inherits from <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a>.

## Properties

Here we list all the main properties of AstroZOGY, including those its inherits from AstroDiff and AstroImage.

The AstroImage main properties include:
* Image - The difference image (ZOGY, D image).
* Back - The background image.
* Var - The variance image.
* Mask - The bit mask image.
* CatData - Catalog of sources detected in the Image.
* PSFData - The PSF of the D image.
* WCS - The WCS.
* HeaderData - Header

Additional AstroImage properties are listed in the AstroImage class page.

* New - An AstroImage containing the New image.
* Ref - An AstroImage containing the Reference image.
* IsRegistered - A logical indicating if the New and Ref are registered.

Numerical properties containing additional information:
 
* Fn - Flux normalization factor for the New image. By default, this is set to 1 (i.e., Ref is scaled to New). The getter of this function will populate it (and Fr) using the zero-point information from the header. The zero point header keyword is defined as an input arguments of the estimateFnFr function. By default the header keyword name in which the zero point is searched is 'PH_ZP' and it is assumed to be in units of magnitudes.
* Fr - Flux normalization factor for the Ref image.
* Fd - 
* BackN
* BackR
* VarN
* VarR

Hidden and dependent properties (created on demand)
* Nbs - A background subtracted New image.
* Rbs - A background subtracted Reference image. 

Hidden properties, for padding additional rows and columns in FFT operations. If [] (default), then no padding.

* ZeroPadRowsFFT   
* ZeroPadColsFFT  

Properties in AstroZOGY (Hidden):

* S 
* Scorr
  
* R_hat
* Pr_hat
* N_hat
* Pn_hat

* D_hat
* Pd_hat
* S_hat
        
* D_den_hat
* D_num_hat
* D_denSqrt_hat
* P_deltaNhat
* P_deltaRhat
        
* F_S
        
* Z2
* S2
* Sflux   % S in units of flux (prior to normalization
        
* Zvec_hat


## Methods

Here we list all the main functions of AstroZOGY, including those it inherits from AstroDiff, but not the methods of AstroImage.

## Examples




