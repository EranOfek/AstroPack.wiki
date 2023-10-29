# Description
**Class Hierarchy: Base -> Component -> AstroSpec**

AstroSpec is a container for source spectra and relevant auxiliary data, 
as well as of basic functions for spectral data manipulation.

## Properties

* Data -- main data table 
* MaskData -- a MaskImage
* Z  -- spectrum redshift-frame [0 - restframe]
* Vel -- velocity (overrides Z)
* DistZ -- redshift for ditsnace
* LumDist  
* Ebv  -- the color excess
* Zext -- the redshift of extinction
* R -- the extinction ratio (R_V)

## Dependent Properties 

These dependent properties allow accessing the spectral data directly.

* Wave
* Flux
* FluxErr
* Back
* Cont
* Mask
* WaveUnits
* FluxUnits

## Additional & Hidden Properties 

## Constructor

## Setters and getters

## Methods

## Static methods

* blackBody - Create an AstroSpec object with black body spectra
* synspecGAIA - Load GAIA synthetic spectra and if necessary interpolate over temperature (other parameters are not interpolated)
* specGalQSO - Get galaxy/qso template spectrum from ../spec/SpecGalQSO/ data directory
* specStarsPickles - Load Pickles stellar spectra into an AstroSpec object
* specHSTStarlib23 - Get Starlib spectra from ../spec/Starlib23/ data directory
* specCALSPEC - Get STSCI CALSPEC template spectrum from ../spec/CALSPEC/ data directory

### Examples
```matlab
% get a 2-element array of AstroSpec containing black body spectra for each of the 2 temperatures spanning the given wavelength range:
BB = AstroSpec.blackBody((4000:10:9000)', [5000; 6000])
% get an AstroSpec object containing the template spectrum of a G2V star from the Pickles' library
Spec = AstroSpec.specStarsPickles('G2','V')
% get a list of all the spectra available in the CALSPEC library:
AstroSpec.specCALSPEC
% get a list of all the spectra available in the Starlib library:
AstroSpec.specHSTStarlib23
% create an AstroSpec object containing the spectrum of the HD 216640 star:
S = AstroSpec.specHSTStarlib23('HD216640');
% create a table containing the spectrum of the HD 216640 star:
Tab = AstroSpec.specHSTStarlib23('HD216640','table');
```