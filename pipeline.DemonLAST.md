# Description

The pipeline.DemonLAST class is a demon that excute the LAST image processing pipeline when ever new images are available.

# Properties

# Methods


## The main method

Its main method waits for new images in the 'new' directory, process them, store the processed images in the <BasePath>/YYYY/MM/DD/proc/#/ dir,
and the raw images are copied to: <BasePath>/YYYY/MM/DD/raw/.
Calibration images are stored <BasePath>/calib,
and failed images in: <BasePath>/failed,


# Examples:

To execute the LAST pipline:

```matlab
D = pipeline.DemonLAST;
D.main
```

To modify the working directory/camera, you can use the following options:
```matlab
D.BasePath = <Base dir>  % e.g., '/last08e/data1/archive/LAST.01.08.01'
D.DataDir  = <1|2>  %    % e.g., 1 for disk1, or 2 for disk2
D.CamNumber = <1|2|3|4|[]>  % If empty, will use DataDir
```

To run specific tasks - e.g., generate master dark and flat:

```matlab
D = pipeline.DemonLAST;
D.prepMasterDark
% or
D.prepMasterFlat
```

Note that the calibration images will be stored in the CI property which contains a <a href="https://github.com/EranOfek/AstroPack/wiki/CalibImages">CalibImages</a> object.