# Introduction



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




