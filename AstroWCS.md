# PAGE UNDER CONSTRUCTION

# Description
**Class Hierarchy: Base -> Component -> AstroWCS**

AstroWCS is a container for astronomical World Coordinate System (WCS) data. The class also provides basic functionality with WCS data such as pixel coordinates to/from sky coordinates conversion.

See the follwoing papers for general definitions:
* Greisen & Calabretta 2002, \aap, 395, 1061. doi:10.1051/0004-6361:20021326
* Calabretta & Greisen 2002, \aap, 395, 1077. doi:10.1051/0004-6361:20021327

AstroWCS currently suports only the following projection types: TAN, TAN-SIP, TPV.

Also, it currently does not support WCSAXES>2.


## Properties

* NAXIS -- Number of axes
* WCSAXES -- WCS dimensionality
* CTYPE -- a cell array of WCS projection type, e.g., 'RA---TAN', 'RA-TAN-SIP', 'RA---TPV'
* CUNIT -- a cell array of Axis units, e.g., 'deg'
* RADESYS -- Astrometric system, e.g., 'ICRS'
* LONPOLE -- Native Longitude of the Celestial Pole
* LATPOLE -- Native Latitude of the Celestial Pole
* EQUINOX
* CRPIX -- Reference pixel
* CRVAL -- World coordinates of the reference pixel
* CD -- Linear projection matrix
* PV -- Struct of projection distortion
* RevPV -- Struct of reverse projection distortion
* ProjType -- Projection type, e.g., 'TAN', 'TAN-SIP', 'TPV'
* ProjClass -- Projection class, e.g., 'Zenithal'
* CooName -- a cell array of Corrdinate names, e.g., 'RA', 'Dec'

For the following paramters, see definitions in Calabretta & Greisen 2002, \aap, 395, 1077. doi:10.1051/0004-6361:20021327:
* AlphaP -- Celestial longitude of the native pole
* DeltaP -- Celestial latitude of the native pole
* PhiP -- Native Longitude of the Celestial Pole
* Alpha0 -- Celestial longitude of the fiducial point
* Delta0 -- Celestial latitude of the fiducial point
* Phi0 -- Native longitude of the fiducial point
* Theta0 -- Native latitude of the fiducial point
* Tran2D -- Objcet of an astrometric transformation class

Parameters for quality of solution:
* Success -- boolean, is astrometry solution reasnoable?
* ErrorOnMean -- assymptotic-rms/sqrt(Ngood)
* AssymRMS -- assymptotic-rms
* AssymRMS -- number of good matches used for the solution
* Additonal parameters: Resid, RefMag, RefColor, SrcX, SrcY, ResFit (structure with additional information. % setter will attempt to populate the other properties)

Why is this here? In principle this can be located in Tran2D. However, Tran2D describes only part of the full transformaion.

## Methods

**Main functions:**
* AstroWCS -- Basic constructor for AstroWCS class. User should usually use AstroWCS.header2wcs or AstroWCS.tran2wcs
* header2wcs -- Create and populate an AstroWCS object from an AstroHeader object
* tran2wcs -- Create and populate an AstroWCS object from a Tran2D object
* xrayHeader2wcs -- Read X-Ray telescope/mission header into WCS object
* wcs2header -- Convert AstroWCS object to new AstroHeader object or update an existing AstroHeader object
* wcs2keyCell -- Create a cell array of WCS fields from AstroWCS object
* cropWCS -- Update AstroWCS for a cropped region
* sky2xy -- Convert celestial coordinates to pixel coordinates
* xy2sky -- Convert pixel coordinates to celestial coordinates
* xy2refxy -- Given X, Y coordinates in an image, convert to X,Y in reference coordinate system, by using WCS info of both images to tranlstae XY to refXY.
* xy2refxyDisp -- Calculate the displacement field D between current image to refernce image, by using WCS info of both images to tranlstae XY to refXY.
* getScale -- Get pixel scale from CD matrix
* addCornersCoo2header -- Add RA/Dec of image corners to header
* isSkyCooInImage -- Check if RA/Dec are within image footprint (CCDSEC)
* cooImage -- Return the image center and corners coordinates
* plotRMS -- plot RMS vs. magnitude plot for astrometric solution

**Low-level functions:**

General:
* populate_projMeta -- Populate projection metadata (Alpha0,Delta0,AlphaP,DeltaP,Phi0,Theta0,PhiP)
* populateSucess -- Populate the sucess flag in the AstroWCS object The success flag indicate if the WCS solution and residuals are reasnoble.
* set.ResFit -- setter for ResFit - will automatically populate related properties
* polyTPVdef -- Return a table of TPV polynomial definition 
* polyTPVstruct -- Return a struct of TPV polynomial definition
* copyElement - Custom copy of object properties Called from copy() of matlab.mixin.Copyable decendents

Functions helping to construct AstroWCS from AstroHeader:
* read_ctype -- Read Obj.CTYPE to populate the fields: ProjType, ProjClass, CooName, and CUNIT (if empty or nan)
* read_radesys_equinox -- Read from AstroHeader the RADESYS and EQUINOX. If any are missing fill with deafults.
* build_CD -- Construct the CD matrix from AstroHeader. Either directly CD matrix, or PC+CDELT, or CDELT
* build_PV_from_Header -- Construct a PV (distoration) structure from AstroHeader.
* build_TPV_from_Header -- Construct a PV (distoration) structure from AstroHeader with TPV projection.
* build_TANSIP_from_Header - Construct a PV or RevPV structure from AstroHeader with TAN-SIP projection.

Functions helping to construct AstroWCS from Tran2D:
* build_PV_from_Tran2D - Construct a PV (distoration) structure from Tran2D object.
* fill_TPV_KeyNames - Fill TPV keynames in a PV (distoration) structure.
* fill_TANSIP_KeyNames - Fill TANSIP keynames in a PV (or RevPV) structure.

Functions related to xy2sky:
* pix2interm -- Convert pixel coordinates (P) to intermediate coordinates (X), if requested also include distortion
* interm2native -- Project intermediate coordinates to native coordinates
* native2celestial -- Convert native coordinates to celestial coordinates
* phitheta2alphadelta - Convert naitive coordinates (Phi,Theta) to celestial coordinates (alpha,delta)
* forwardDistortion - Apply distortion to X,Y coordinates using the PV sturcture

Functions related to sky2xy:
* celestial2native -- Convert celestial coordinates to native coordinates
* native2interm -- Project native coordinates to intermediate coordinates
* interm2pix -- Convert intermediate pixel coordinates to pixel coordinates, if requested also include distortion
* alphadelta2phitheta - Convert celestial coordinates to native coordinates
* backwardDistortion - Apply reverse (i.e. backward) distortion to X,Y coordinates using the PV sturcture



### Examples

```matlab
% create an empty AstroPSF object and fill the DataPSF property with a simple 2D stamp:
AP = AstroPSF; P = imUtil.kernel2.gauss; AP.DataPSF = P;
% create an AstroPSF object with the DataPSF property immediately filled with a synthetic 2D stamp:
AP = AstroPSF('Synthetic','gauss','GaussSigma',[3 4 0],'StampSize',[15 19]); 
AP = AstroPSF('Synthetic','lorentzian','LorentzianGamma',2); 
AP = AstroPSF('Synthetic','cosbell','CosbellRadii',[6 10],'StampSize',21); 
AP = AstroPSF('Synthetic','moffat','MoffatAlphaBeta',[0.7 3]); 
% get a radial profile of the PSF stamp:
[R, V] = AP.radialProfile;
% measure the moments and make an aperture photometry of the PSF:
[M1,M2,Aper] = moment2(AP,'moment2Args',{'Momradius',4,'Annulus',[3, 4]});
% a multi-D example involving a database of ULTRASAT PSFs:
% load the ULTRASAT PSFs as AP.DataPSF
I = Installer; PSF_db = sprintf('%s%s%g%s',I.getDataDir('ULTRASAT_PSF'),'/ULTRASATlabPSF5.mat'); ReadDB = struct2cell ( io.files.load_check(PSF_db) ); PSFdata = ReadDB{2}; 
AP.DataPSF = PSFdata;
% two additional PSF dimensions:
AP.DimVals{1} = 2000:100:11000;
AP.DimVals{2} = linspace(0,10,25);
% get the default ``average'' stamp (at mean the radius and the mean wavelength):  
Pg1 = AP.getPSF;
% get the stamp at the default radius and at the given wavelength:
Pg2 = AP.getPSF('PsfArgs',{'Wave',2210});
% get the stamp at the given position in the radius-wavelength space:
Pg3 = AP.getPSF('PsfArgs',{'Wave',3550,'PosX',5.5});
% the same with the interpolation method 'linear' instead of the default 'nearest neighbor':
Pg3 = AP.getPSF('PsfArgs',{'Wave',3550,'PosX',5.5},'InterpMethod','linear');
% get a cube of PSFs at the given set of wavelengths:
Pg4 = AP.getPSF('PsfArgs',{'Wave',[2210 3400 6800]}); 
% resample the output PSF stamp to the given value of oversampling:    
Pg5 = AP.getPSF('Oversampling',5,'PsfArgs',{'Wave',2500,'PosX',7});
% make a spectrum-weighted PSF with the default (flat) spectrum:
Pw1 = AP.specWeightedPSF;
% the same at the given radius instead of the mean radius:
Pw2 = AP.specWeightedPSF('Pos',{'PosX',2});
% weight the PSF with the spectrum given as an explicit grid:
Pw3 = AP.specWeightedPSF('Pos',{'PosX',6},'Wave',[2000 3000 4000 5000],'Spec',[0.5 1 1 0.3]);
% weight the PSF with a blackbody spectrum of the given temperature T on defined on the given wavelength grid:
T = 3500; Sp = AstroSpec.blackBody(2000:11000,T);
Pw4 = AP.specWeightedPSF('Pos',{'PosX',6},'Wave',Sp.Wave,'Spec',Sp.Flux');
```

More examples can be found in **AstroWCS.unitTest** (https://github.com/EranOfek/AstroPack/blob/dev1/matlab/image/%40AstroWCS/unitTest.m).