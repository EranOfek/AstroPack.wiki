# Description

**UNDER CONSTRUCTION**

**Class Hierarchy: Base -> Component -> PhotonsList**


PhotonsList is a class that can be used to store photon time-tagged images (i.e., events list). PhotonsLis objects are arrays and may contain multiple event lists (images). The class includes the basic functionality for working with event lists.

Additional tools that are in the packages: _imUtil.poissNoise_.

# Properties

* Events - An AstroCatalog object that contains the list of time-tagged photons and their properties (e.g., time, coordinates, energy, flags).
* BadTimes - A two column matrix of bad times [StartTime, EndTime] to be excluded from the events list.
* Image - An optional image constructed from events list.
* X - TBD
* Y - TBD
* HeaderData - An AstroHeader object   
* Back - A BackImage object.
* Mask - A MaskImage object.
* WCS - A AstroWCS object.
        
* ColTime - Name of time column. Default is 'time'.
* ColEnergy - Name of energy column. Default is 'energy'.
* ColTDet - Name of Tiled Detector X,Y coordinates. Default is {'tdetx','tdety'}. E.g., a tiled detector, an artificial system to show the whole instrument plane.
* ColDet - Name of Detector X,Y coordinates. Default is {'detx','dety'}. E.g., detector or mirror coordinates.
* ColChip - Name of Chip X,Y coordinates. Default is {'chipx','chipy'}. E.g., pixel numbers on ACIS chip or HRC segment.
* ColSky - Name of sky X,Y coordinates. Default is {'x','y'}. E.g., a pixel plane aligned with ICRS RA and Dec.
                                         

# Methods

* _getCol_ - get the content of a column in the photon list table.
* _readPhotonsList1_ - Read time-tagged photons list from a FITS file into a PhotonsList object. Read also the header and WCS from the header.
* _events2image_ - Generate an image (by binning) from a list of [X,Y] positions.
* _nphotons_ - count photons in an image, including photons in good images.
* _populateBadTimes_ - Identify bad times and populate the bad times property.
* _removeBadTimes_ - Remove bad times from PhotonsList.
* _selectEnergy_ - Select photons within some energy ranges.

