# Description

_Class Hierarchy: Base -> Component -> MatchedSources_

The MatchedSources class is a container for epoch-dependent measurements (e.g., RA, Dec, Mag as a function of time) for multiple sources. MatchedSources objects contain matrices for properties like X, Y, RA, Dec, Mag. Each matrix contains measurements for all the sources in all the epochs. By default, the first dimension of the matrix is for the epoch, and the second dimension is for the source.
The MatchedSources object can be used to manipulate these data matrices, calibrate and create light curves.

