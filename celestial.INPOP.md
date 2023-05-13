# Description

celestial.INPOP is a container class for storing the high-accuracy <a href="https://www.imcce.fr/inpop">Solar-System INPOP ephemeris</a>, and using them to calculate the planet's position.

The class provides functionality for fast access, and generating, Solar-System ephemeris for multiple epochs simultaneously.

## Install

First, you have to download the INPOP tables.

```matlab
I=Installer;
I.install('INPOP');
% or
celestial.INPOP.download
% and 
celestial.INPOP.download('TimePeriod','1000','Version','inpop21a');

% Generate MAT files for faster first access
IP.convertAscii2mat
```

By default, the tables will be stored in ~/matlab/data/SolarSystem/INPOP/.
You can control the data location using the 'Location' argument of the celestial.INPOP.download function.

# Usage

```matlab
IP.populateTables('all');  % load all planets / 100 years
IP.Constant   % get all INPOP constants
JD=[2414106.00,2451545]';
% Get Eath Barycentric position, Equatorial J2000, in au
Pos = IP.getPos('Ear',JD);   
% Get Pluto Barycentric position, Ecliptic J2000, in km
Pos = IP.getPos('Plu',JD, 'IsEclipticOut',true, 'OutUnits','km');   

% Get Venus velocity, Equatorial J2000, in au/day
Vel = IP.getVel('Ven',JD);   

```

## Additional functionality

* celestial.INPOP.eqJ2000_2ecliptic - A static method to rotate [X;Y;Z] Equatorial J2000 coordinates to ecliptic [X;Y;Z]
* isPopulated - Check if the table for an object is populated with Chebyshev polynomials.
* getTT - Evaluate TT-TDB or TCG-TCB.


