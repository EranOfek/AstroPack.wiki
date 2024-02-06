# AstroZOGY class for ZOGY and Translient image subtraction and transients detection

AstroZOGY (inherits from AstroDiff, which by itself inherits from <a href="https://github.com/EranOfek/AstroPack/wiki/AstroImage">AstroImage</a>), is a container for the New and Ref images as well the ZOGY D image.

## Background to ZOGY


## Background to Translient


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
 
* Fn
* Fr
* Fd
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




