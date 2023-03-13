# Installation

## Requirements

* Ubuntu Linux 16.04 or later
* Windows 7 or 10
* MATLAB v2020b or later on Linux or Windows
* The following matlab toolboxes are required: communication_toolbox, image_toolbox, map_toolbox, signal_blocks, signal_toolbox, statistics_toolbox, symbolic_toolbox.

## Install

To install, download from github: https://github.com/EranOfek/AstroPack, or alternatively install git (version 2.33 or higher) and run the following commands:
We recommend installing AstroPack in the user ~matlab directory (although this is not mandatory).


```bash
git clone https://github.com/EranOfek/AstroPack
mv AstroPack AstroPack.git
cd AstroPack.git
git checkout dev1
```

## startp file

matlab startup file allows for running a set of commands on matlab startup. MATLAB will automatically look for a startup.m file in its default search path, and execute this file.
As part of AstroPack we maintain our recomended startup file. This file is available in: AstroPack/matlab/startup/startup.m
IMPORTANT: Do not modify this file.

If you want to use this startup file, then copy it to the default matlab path (e.g., user dir, or ~/matlab/) and edit it.
However, the best option is to call this startup file (with arguments) from an external startup file.
The startup main function is to:
* Add several AstroPack directories to the search path (using the addpath command).
* Set the default axes fonts and their size.
* Introduce a variable RAD=180./pi to the base.
* Set: format short g
* Set: rng('shuffle'); % will shuffle the random number generator seed.

## compile mex files

AstroPack contains several mex files (MATLAB executable). These function requires compilation, which may be platform specific. 
By default the code is compiled on a linux 64-bit machine.
If needed, after instellation, or update, it is recomended to recompile the code. This is possible using a single command:

```matlab
Installer.compileAllMex
```

## Install data files

Some functionality of AstroPack depends on additional data files. Some of these data files are updated constantly, or are very large, and therefore are not distributed with AstroPack.
Examples for external data files includes:
* The +cats catalog package - a package of intermidiate size astronomical catalogs (about 54GB).
* Orbital elements of minor planets.
* VSOP87 planetary theory.
* IERS earth orientation and time files.
* Several spectral libraries.

In order to see the available external data files:
```matlab
I = Installer; % create an Installer object
I.seeAvailableData
```

Next, you can install a data set using its DataName - e.g.,
```matlab
I = Installer;
I.install('earthGravity');
I.install('MinorPlanets');
I.install('cats');
```

## ds9 and xpa

ds9 is an astronomical image viewing software, while xpa is a protocol that allows to communicate with ds9 from the command line.
ds9 is available from: https://sites.google.com/cfa.harvard.edu/saoimageds9
To install xpa download it from: https://github.com/ericmandel/xpa and follows the INSTALL instructions.

