# telescope.Scheduler

A class for telescope and observatory scheduling tools. The class enables managing observing lists including their selection and observation properties, tools to calculate visibility, select targets, and simulate observations.

This class uses variables in deg or days units.

## Properties

Important properties

* _ListName_ - Optional list name.
* _JD_ - JD, this can be user-specified (see UseRealTime property). Return current time JD.
* _List_ - List of targets. This is an AstroCatalog that contains a table object. The table contains a long list of columns which are described in the columns list section.
* _UseRealTime_ - A logical indicating if to use real time. If false, then use user specified time, if the user did not updated the JD property, then JD will be empty.

Additional properies:

* _Defaults_ - Structure containing default columns value (see Columns list section).
* _MaxSunAlt_ - Max. Sun altitude. Default is -11.5 (use +90 to ignore Sun).
* _MinSunDist_ - Min. Sun angular distance for target visibility. Default is 30 deg.
* _CadenceMethodMap_ - Cadence method mapping. Currently only periodic is supported. Do not touch.
* _AltConstraints_ - A two-column matrix of [Az, Alt] constraints. Default is [0 15; 90 15; 180 15; 270 15; 360 15].
* _MountAltConstraints_ - An optional AltConstraints per mount. A structure array in which each element contains a 'Con' field with [Az, Alt].
* _MoonConstraints_ - Moon angular distance constraints. A two-column matrix of [Moon Illum. frac, Ang. Dist]. Default is [0 0; 0.1 1; 0.2 1; 0.3 1; 0.4 2; 0.5 3; 0.6 5;0.7 10;0.8 15; 0.9 30; 1.0 30].
* _GeoPos_ - Geodetic position of observatory [Lon, Lat, Height(m)]. Default is [35.041201 30.053014 415].
* _FileName_ - Optional file name.

Hidden properties

* _RA_ - Access and modify J2000 RA in the targets table.
* _Dec_ - Access and modify J2000 Dec in the targets table.
* _TotalExpTime_ - Total exposure time (Nexp*ExpTime) per target.

The following are populated by the popNightVisibility function:

* _NightVisibility_ - (FFU) A matrix of night visibility. Line per target. Column per time.
* _NightSunSet_ - SunSet.
* _NightSunRise_ - SunRise.
* _TimeRes_ - Time resolution for visibility calculations. Default is 5./1440.

Hidden, dependent properties (useful for target selection):

* _FieldName_ - FieldName in targets list.
* _LST_ - Current LST.
* _HA_ - Current HA of targets (use getHA to calculate HA for specific JD).
* _EclLon_ - Ecl. Lon. of targets.
* _EclLat_ - Ecl. Lat. of targets.
* _GalLon_ - Gal. Lon. of targets.
* _GalLat_ - Gal. Lon. of targets.
* _Az_ - Current Azimuth of targets.
* _Alt_ - Current Altitude of targets.
* _AirMass_ - Current Hardie airmass of targets. 
* _ParAng_ - Current Parallactic Angle of targets.
* _GalExt_ - Galactic extinction [E(B-V)] of targets.
* _SunAz_ - Current Sun Az.
* _SunAlt_ - Current Sun Alt.
* _MoonAz_ - Current Moon Az.
* _MoonAlt_ - Current Moon Alt.
* _MoonPhase_ - Current Moon Phase.

Additional hidden properties

* _ColRA_ - Name of column containing J2000 RA. Default is 'RA'.
* _ColDec_ - Name of column containing J2000 Dec. Default is 'Dec'.
* _ColFieldName_ - Name of column containing FieldName Default is 'FieldName'.
* _ColKeep_ - Columns to keep when using loadTable merge and merge_replace options. See loadTable for details. Default is {'Priority','NightCounter','GlobalCounter','LastJD'}.

## Columns list

The targets table contains by default the following columns.
Some of the columns are optional, and additional columns may be added.
Some of the columns are used for the cadence and priority calculations, which is described in the Cadence and prioritization section.

* "FieldName" - Field Name string.
* "RA" - J2000 RA [deg].
* "Dec" - J2000 Dec [deg].
* "MinAlt" - Min. Alt [deg]. Default is 15.
* "MaxAlt" - Max. Alt [deg]. Default is 90+eps.
* "MaxHA" - Max. abs value of HA [deg]. Default is 120.
* "MountNum" - Mount number. If NaN, then MountNum is not used when assigning targets. Default is NaN.
* "Nexp" - Number of exposures. Default is 20.
* "ExpTime" - Exp. Time per exposure. Default is 20 [s].
* "BasePriority" - Base priority. Minimum priority for the target. Default is 0.1.
* "Priority" - Not used. FFU.
* "NightCounter" - Counter specifying the number of times the target was observed, so far, during the night. Use the increaseCounter method to increase its value.
* "MaxNightCounter" - Not used. Default is NaN.
* "GlobalCounter" - Global counter specifying the total number of times the target was observed, so far. Use the increaseCounter method to increase its value.
* "MaxCounter" - Max. number of times to observe the target. Default is Inf.
* "LastJD" - JD of latest observation. Use the increaseCounter method to increase its value.
* "CadenceMethod" - Not used.
* "StartJD" - Min. JD to observe target. Default is 0.
* "StopJD" - Max. JD to observe target. Default is Inf.

The cadence has two time scales. Long-cadence which is used to specify cadence over time scales larger than a day, and nightly cadence that is used to specify the cadence of multiple observations taken at the same night.
The default cadence function has a Fermi-function shape.
First it rises from BasePriority to WeightHigh/WeightLow, at time of Cadence/NightCadence after the last observations (LastJD). The function rises on time scale of CadenceRiseTime/NightCadenceRiseTime.
Next, the function decays on time scale of WeightDecayTime/NightWeightDecayTime to the level of WeightLow/NightWeightLow.

Long-cadence parameters:

* "Cadence" - Multi-night cadence [day] to observe the target. Default is 0.7.
* "WeightHigh" - WeightHigh in Fermi-function weight. Default 1.1.
* "WeightLow" - WeightLow in Fermi-function weight. Default 1.0.
* "CadenceRiseTime" - The time scale on which the priority increase from BasePriority to WeightHigh. Default is 0.2.
* "WeightDecayTime" - The time scale on which the priority decay from WeightHigh to WeightLow. Default is 10.

Nightly-cadence parameters:

* "NightCadence" - Night cadence [day] to observe the target. Default is 1./24.
* "NightWeightHigh" - WeightHigh in Fermi-function weight. Default 1.5.
* "NightWeightLow" - WeightLow in Fermi-function weight. Default 1.4.
* "NightCadenceRiseTime" - The time scale on which the priority increase from BasePriority to NightWeightHigh. Default is 0.005.
* "NightWeightDecayTime" - The time scale on which the priority decay from NightWeightHigh to NightWeightLow. Default is -100.
* "MaxNightN" - Max. number of times to observe the target per night. Default is 8.

Additional constraints:

* "MinMoonDist" - Min. Moon angular distance. If -1, then use MoonConstraints property. Default is -1.
* "MinVisibility" - Minumum time of visibility from first obseravtion of the night. I.e., the target need to be observable for at least this time. Default is 2./24.

For the first observation during the night, you can increase the priority above the calculated weight if the target is in the HA range of MinHA1 and MaxHA1. This allow the user to maximize the obsevations of minimum airmass targets.

* "ExtraPriorityHA" - Default is 0.2.
* "MinHA1" - Default is -2./24.
* "MaxHA1" - Default is -1./24.


## Methods

### Important high level methods

Generate target lists, load and save:

* _generateRegularGrid_ - Generate a regular grid of targets using tile_the_sky.
* _loadTable_ - Read file (mat, csv) or data, and merge it into an existing telescope.Scheduler object.
* _populateMountAltConstraints_ - populate MountAltConstraints.
* _save_ - save the Targets object as a MAT file.

Running LAST scheduler demon:

* _demon_ - (Static method) Execute scheduler in listening mode. This method executes the telescope.Scheduler in an infinite loop. In each loop, check if a new ToO file exists, and if so load it. Look for new target for mount and send it to mount. The communication with mounts is done using a user provided functions.

* Visibility:

* _isVisible_ - Check if targets are visible given all their specified criteria
* _leftVisibilityTime_ - Left visibility time for all targets

* _getSunSetRise_ - Get Sun rise/set above some reference altitude.
* _mountConstraintsAnalaysis_ - Analyze mount obscuration constraints for target visibility.

Target selecttion:

* _increaseCounter_ - Increase Global/Night counters for target
* _initNightCounter_ - Set NightCounter to 0 for all targets
* _getTarget_ - Get properties of selected targets by index or target name
* _selectTarget_ - Select best target for observation

Targets search:

* _searchFieldName_ - Search target list by FieldName (exact or substring).
* _coneSearch_ - Search indices of targets in list by coordinates
* _cooInField_ - Search for fields that contain a list of coordinates
* _fieldsCoverHealpix_ - Given a list of healpix pixels, return the indices of target fields that contains the healpix pixels.


Visibility plots

* _dailyObservability_ - Daily observability plot for target
* _yearlyObservability_ - Yearly observability plot for target
* _plot_ - plot a sky map with fields position in Aitoff projection.
* _plotMountConstraints_ - Plot Az/Alt mount constraints.

Simulations:

* _simulate_ - Simulate scheduler and target selection.

Check Status:

* _sunAlt_ - Return Sun geometric Alt and Az [no refraction] (Static)
* _earthShadow_ - Calculate the J2000.0 equatorial coordinates of the Earth shadow at a given height


### Additional (mostly internal) methods

* _injectDefaultColumns_ - Inject or replace the column in List with the default values.
* _serviceTargetRequests_ - Treat target requests posted (currently, only via the redis Mailbox)
* _unitsAskingTargets_ - poll the Mailbox (here the Redis cache on localhost by default), and return the number of the units which have aske for a target, together with the JD of their request. The results are sorted from oldest to newest
* _dispatchTargetToUnit_ - Aux fun.
* _radec2deg_ - (Static) convert RA,Dec to deg.
* _getHA_ - (Static) Calculate Hour Angle.
* _read2table_ - (Static) Read file (mat, csv) or data into a table object
* _popNightVisibility_ - Populate the NightVisibility matrix indicating the visibility of each source as a function of time from SunSet to SunRise
* _nextSunHorizon_ - look for next Sun horizon crossing (including refraction)


Constraints related functions

* _checkAltConstraints_ - Check Alt of targets agains the AltConstraints property.
* _checkMoonConstraints_ - Check Moon distance of targets against the MoonConstraints property (distance/illumination).
* _applyColumnConstraints_ - Apply for each column in List, its appropriate constraints
* _timeSinceSunSet_ - Time (days) since last Sunset.
* _isNewNight_ - Check if new night

Weight-related functions:

* _weight_ - Calculate priority weight (without visibility) for periodic cadence
* _fermiExpWeight_ - Fermi-rise exp-decay weight function for cadence priority

Aux:

* _radec2name_ - given RA/Dec [deg] generate names in cell array %03d+%02d

## Examples

### Running LAST pipeline

To run the LAST pipeline you need to execute on last0.
This is done automatically, so under normal circumstances you are not suppose to execute this command:
```matlab
telescope.Scheduler.demon;
```

In order to inject a ToO, create a ToO file an put it in:
last0:/home/ocs/Scheduler/

Use the ToO template file.

### Looking for a target

Looking for target by name:
```matlab
Ind=S.searchFieldName(1000)
Ind=S.searchFieldName('1000') 
Ind=S.searchFieldName('1000','Exact',true) 
```

Looking for target by coordinates
```matlab
Ind=S.coneSearch(100,-20,1e4)
Ind=S.coneSearch('10:10:10','-20:10:30',1e4)
```

Looking fir field IDs that covers a specific coordinate:
```matlab
[~,FieldName]=S.cooInField(109.143,+38.352)
```

Looking for field IDs that cover specific healpix pixels:
```matlab
F=find(S.fieldsCoverHealpix(2.^16,[100;101;200]))
```


### How to schedule a target: Regular cadence observations

To change the default cadence property of a target, first load the targets table mat file

```matlab
S = telescope.Scheduler;
S.loadTable('TargetList.mat');
```

Now you can edit the list. First, identify the target index you are interested in (using e.g., _coneSearch_, or _searchFiledName_).
Next, change the parameters of interests. For example, to increase the _BasePriority_:
```
Ind = S.searchFieldName(1000);
S.List.Catalog.BasePriority(Ind) = 0.3;
```

To change the minimum visibility at the time of first observation:
Next, change the parameters of interests. For example, to increase the _BasePriority_:
```
Ind = S.searchFieldName(1000);
S.List.Catalog.MinVisibility(Ind) = 1./24;
```
etc.

After done save the modified target list:
```
S.save('TargetList.mat');
```

### How to schedule a target: Critical time observations

To schedule a critical time observations:
1. Create your target or use the existing target:
2. Set the StartJD and StopJD to be in the needed JD range.
3. If needed, change other parameters like the cadence parameters and _BasePriority_.

### Simulate observations

Given the target list you can simulate observations using:
```matlab
TS=S.simulate;
```

### Targets visibility

Given a target in the target list. First look for the target index.
```matlab
Ind=S.searchFieldName(1000)
```

Plot nightly visibility for today:
```
S.dailyObservability(1000)
```

Plot nightly visibility for user-defined date:
```
S.dailyObservability(1000,[1 1 2000])
```
The output is something like this:

<img src="https://raw.githubusercontent.com/EranOfek/AstroPack/dev1/wiki_images/DailyObs.jpg" alt="Daily observability for target." width="400">



Plot yearly observability:

```
S.yearlyObservability(1000)
```
The output is something like this:

<img src="https://raw.githubusercontent.com/EranOfek/AstroPack/dev1/wiki_images/YearlyObs.jpg" alt="Yearly observability plot for a target. Default airmass limits (dashed lines) are for airmass 2" width="400">

### Mounts obscuration visibility

The _MountAltConstraints_ property allows to store Az/Alt constraints per telescope/mount. This may be relevant for systems like LAST in which there is a mount-to-mount obscuration.
In order to plan and analyze which mount is best for a specific target you can:

In case the _MountAltConstraints_ property is populated 

```matlab
% populate the MountAltConstaints - available on last0:
CMC = tools.cell.sprintf2cell('MountConst%d.txt',(1:1:12)');
S.populateMountAltConstraints(CMC);

% Plot all the mount alt constraints (per mount):
S.plotMountConstraints()

% perform visibility analysis of a target using all mounts:
[R,JD,MapAll]=S.mountConstraintsAnalaysis([180 30],[21 3 2000]);

% The best mount is indicated in R.BestMount:
R
```