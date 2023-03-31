# Description

The AstroCatalog class is a container for storing and manipulating astronomical catalogs (i.e., tables with two-dimensional coordinates like X, Y or RA, Dec). This class inherits from AstroTable.
The class includes the basic functionality needed for catalog manipulation.
Additional help is available using:
```matlab
help AstroCatalog
help AstroCatalog.AstroCatalog
% to see this file
open +manuals.AstroCatalog
AstroCatalog.help

% while a list of properties and methods is available by typing AstroCatalog followed by <tab>, or using
methods(AstroCatalog)
```

## Class properties
This class inherits from AstroTable inherits from Component that inherits from Base.
Additional properties for this class are:
* ColX  - X/RA/Lon column index or column name.
* ColY - Y/Dec/Lat column index or column name.
* CooType - Indicating the main coordinate type 'pix' | 'sphere'.
* CooUnits - Indicating the spherical coordinate units - 'deg'|'rad'|'pix'.

In addition, the following are inherited from AstroTable:

* Catalog - Containing the table data. This can be either a matrix, or a table.
* ColNames - A cell array of column names.
* ColUnits - A cell array of column units.
* ColDesc - A cell array of column descriptions.
* SortByCol - An array of column indices, or a cell array of column names by which the catalog is sorted.
* IsSorted - A logical indicating if the catalog is sorted.

In addition, the following hidden constant properties are available in Astrocatalog:
* DefNamesX = {'X','X_IMAGE','XWIN_IMAGE','X1','X_PEAK','XPEAK'};
* DefNamesY = {'Y','Y_IMAGE','YWIN_IMAGE','Y1','Y_PEAK','YPEAK'};
* DefNamesRA = {'RA','ALPHA','ALPHAWIN_J2000','ALPHA_J2000','RA_J2000','RAJ2000','RightAsc'};
* DefNamesDec = {'Dec','DELTA','DELTAWIN_J2000','DELTA_J2000','DEC_J2000','DEJ2000','Declination'};
* DefNamesPMRA     = {'PMRA'};
* DefNamesPMDec     = {'PMDec'};
* DefNamesRV         = {'RV'};
* DefNamesPlx       = {'Plx'};
* DefNamesMag     = {'Mag','PSF_MAG','MAG_PSF','Mag_BP','Mag_G','Mag_RP'};

## Constructor
The AstroCatalog constructor can be used to generate empty objects, or load tables into an AstroTable object. A few examples:
```matlab
% create a single element AstroTable with an empty Catalog.
AC = AstroCatalog
% Create a 2x2 AstroTable with an empty Catalog
AC = AstroCatalog([2 2])
% Created a 1x2 AstroTable. In each catalog store a rand(10,2) matrix
AC = AstroCatalog({rand(10,2),rand(10,2)})
% THe same as the previous line + set the Column names to 'a' and 'b'
AC = AstroCatalog({rand(10,2),rand(10,2)},'ColNames',{'X','Y'});
% store tables
AC=AstroCatalog({array2table(rand(10,2))});
% Create an AstCat object (an old version of AstroTable)
A = AstCat;
A(1).Cat=rand(10,2);
A(2).Cat=rand(10,2); A(1).ColCell={'RA','Dec'};
A(1).ColUnits={'rad','rad'};
% read the AstCat object and convert it to AstroTable
AC = AstroCatalog(A);
% read from a FITS table
AC=AstroCatalog('asu.fit','HDU',2);
```

## Setters and getters
The setters and getters will set the IsSorted to false when a Catalog is changed. Furthermore, when the ColNames is modified, if the Catalog property contains a table, it will be updated accordingly.
In Addition getter for CooUnits - if empty, attempt to obtain from the catalog. Note this is not cleared when the catalog is changed.

