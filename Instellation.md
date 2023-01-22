<!DOCTYPE html PUBLIC "-//W3C//DTD HTML 4.01 Transitional//EN">
<html><head><meta http-equiv="Content-Type" content="text/html; charset=utf-8"><meta http-equiv="X-UA-Compatible" content="IE=edge,IE=9,chrome=1"><meta name="generator" content="MATLAB 2021a"><title>AstroPack Installation Manual</title><style type="text/css">.rtcContent { padding: 30px; } .S0 { margin: 3px 10px 5px 4px; padding: 0px; line-height: 28.8px; min-height: 0px; white-space: pre-wrap; color: rgb(213, 80, 0); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 24px; font-weight: normal; text-align: left;  }
.S1 { margin-bottom: 20px; padding-bottom: 4px;  }
.S2 { margin: 0px; padding: 10px 0px 10px 5px; line-height: 21px; min-height: 0px; white-space: pre-wrap; color: rgb(0, 0, 0); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 14px; font-weight: normal; text-align: start;  }
.S3 { margin: -1px 0px 0px; padding: 10px 0px 10px 7px; line-height: 21px; min-height: 0px; white-space: pre-wrap; color: rgb(0, 0, 0); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 14px; font-weight: normal; text-align: start;  }
.S4 { margin: 20px 10px 5px 4px; padding: 0px; line-height: 20px; min-height: 0px; white-space: pre-wrap; color: rgb(60, 60, 60); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 20px; font-weight: bold; text-align: left;  }
.S5 { margin: 2px 10px 9px 4px; padding: 0px; line-height: 21px; min-height: 0px; white-space: pre-wrap; color: rgb(0, 0, 0); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 14px; font-weight: normal; text-align: left;  }
.S6 { margin: 10px 0px 20px; padding-left: 0px; font-family: Helvetica, Arial, sans-serif; font-size: 14px;  }
.S7 { margin-left: 56px; line-height: 21px; min-height: 0px; text-align: left; white-space: pre-wrap;  }
.CodeBlock { background-color: #F7F7F7; margin: 10px 0 10px 0;}
.S8 { border-left: 1px solid rgb(233, 233, 233); border-right: 1px solid rgb(233, 233, 233); border-top: 1px solid rgb(233, 233, 233); border-bottom: 0px none rgb(0, 0, 0); border-radius: 4px 4px 0px 0px; padding: 6px 45px 0px 13px; line-height: 17.234px; min-height: 18px; white-space: nowrap; color: rgb(0, 0, 0); font-family: Menlo, Monaco, Consolas, "Courier New", monospace; font-size: 14px;  }
.S9 { border-left: 1px solid rgb(233, 233, 233); border-right: 1px solid rgb(233, 233, 233); border-top: 0px none rgb(0, 0, 0); border-bottom: 0px none rgb(0, 0, 0); border-radius: 0px; padding: 0px 45px 0px 13px; line-height: 17.234px; min-height: 18px; white-space: nowrap; color: rgb(0, 0, 0); font-family: Menlo, Monaco, Consolas, "Courier New", monospace; font-size: 14px;  }
.S10 { border-left: 1px solid rgb(233, 233, 233); border-right: 1px solid rgb(233, 233, 233); border-top: 0px none rgb(0, 0, 0); border-bottom: 1px solid rgb(233, 233, 233); border-radius: 0px 0px 4px 4px; padding: 0px 45px 4px 13px; line-height: 17.234px; min-height: 18px; white-space: nowrap; color: rgb(0, 0, 0); font-family: Menlo, Monaco, Consolas, "Courier New", monospace; font-size: 14px;  }
.S11 { margin: 10px 10px 9px 4px; padding: 0px; line-height: 21px; min-height: 0px; white-space: pre-wrap; color: rgb(0, 0, 0); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 14px; font-weight: normal; text-align: left;  }
.S12 { border-left: 1px solid rgb(233, 233, 233); border-right: 1px solid rgb(233, 233, 233); border-top: 1px solid rgb(233, 233, 233); border-bottom: 1px solid rgb(233, 233, 233); border-radius: 4px; padding: 6px 45px 4px 13px; line-height: 17.234px; min-height: 18px; white-space: nowrap; color: rgb(0, 0, 0); font-family: Menlo, Monaco, Consolas, "Courier New", monospace; font-size: 14px;  }
.S13 { margin: 15px 10px 5px 4px; padding: 0px; line-height: 18px; min-height: 0px; white-space: pre-wrap; color: rgb(60, 60, 60); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 17px; font-weight: bold; text-align: left;  }
.S14 { margin: 10px 10px 5px 4px; padding: 0px; line-height: 18px; min-height: 0px; white-space: pre-wrap; color: rgb(60, 60, 60); font-family: Helvetica, Arial, sans-serif; font-style: normal; font-size: 15px; font-weight: bold; text-align: left;  }</style></head><body><div class = rtcContent><h1  class = 'S0' id = 'T_65E10F18' ><span>AstroPack Installation Manual</span></h1><div  class = 'S1'><div  class = 'S2'><span style=' font-weight: bold;'>Table of Contents</span></div><div  class = 'S3'><a href = "#H_B90C4E33"><span>General
</span></a><a href = "#H_003DB9E3"><span>Requirements
</span></a><a href = "#H_BCEB3D18"><span>Environment Variables
</span></a><a href = "#H_44B1C4B6"><span>Instellation
</span></a><a href = "#H_56E77EBB"><span>Startup file
</span></a><a href = "#H_79E7A284"><span>Compile mex files
</span></a><a href = "#H_C5CF0F2F"><span>Install additional data files (Installer class)
</span></a><a href = "#H_CA6BAF6D"><span>Install additional software
</span></a><span>    </span><a href = "#H_E8E8A83B"><span>ds9 and xpa
</span></a><span>    </span><a href = "#H_CFD8252F"><span>Python
</span></a><a href = "#H_375703B7"><span>More information on git
</span></a><span>        </span><a href = "#H_E05E831E"><span>Git Configuration
</span></a><span>        </span><a href = "#H_5C8F970A"><span>Generate Git Token
</span></a><span>        </span><a href = "#H_2A6303FD"><span>Additional Settings
</span></a><a href = "#H_0F788D83"><span>See Also
</span></a><a href = "#H_5B5120A8"><span>Notes</span></a></div></div><h2  class = 'S4' id = 'H_B90C4E33' ><span>General</span></h2><div  class = 'S5'><span></span></div><div  class = 'S5'><span></span></div><h2  class = 'S4' id = 'H_003DB9E3' ><span>Requirements</span></h2><ul  class = 'S6'><li  class = 'S7'><span>Ubuntu Linux 16.04 or later</span></li><li  class = 'S7'><span>Windows 7 or 10</span></li><li  class = 'S7'><span>MATLAB </span><span style=' font-weight: bold;'>v2020b</span><span> or later on Linux or Windows</span></li><li  class = 'S7'><span>The following matlab toolboxes are required: communication_toolbox, image_toolbox, map_toolbox, signal_blocks, signal_toolbox, statistics_toolbox, symbolic_toolbox.</span></li></ul><h2  class = 'S4' id = 'H_BCEB3D18' ><span>Environment Variables</span></h2><div  class = 'S5'><span></span></div><ul  class = 'S6'><li  class = 'S7'><span style=' font-weight: bold;'>Set ASTROPACK_PATH to AstroPack repoistory root folder</span></li></ul><div  class = 'S5'><span style=' font-weight: bold;'></span></div><h2  class = 'S4' id = 'H_44B1C4B6' ><span style=' font-weight: bold;'>Instellation</span></h2><div  class = 'S5'><span style=' font-weight: bold;'></span></div><div  class = 'S5'><span>To install, download from github: </span><a href = "https://github.com/EranOfek/AstroPack,"><span>https://github.com/EranOfek/AstroPack,</span></a><span> or alternatively install git (version 2.33 or higher) and run the following commands:</span></div><div  class = 'S5'><span>We recomend to instal AstroPack in the user ~matlab directory (altough this is not mandatory).</span></div><div class="CodeBlock"><div class="inlineWrapper"><div  class = 'S8'><span style="white-space: pre"><span >git </span><span style="color: rgb(170, 4, 249);">clone https://github.com/EranOfek/AstroPack</span></span></div></div><div class="inlineWrapper"><div  class = 'S9'><span style="white-space: pre"><span >mv </span><span style="color: rgb(170, 4, 249);">AstroPack AstroPack.git</span></span></div></div><div class="inlineWrapper"><div  class = 'S9'><span style="white-space: pre"><span >cd </span><span style="color: rgb(170, 4, 249);">AstroPack.git</span></span></div></div><div class="inlineWrapper"><div  class = 'S10'><span style="white-space: pre"><span >git </span><span style="color: rgb(170, 4, 249);">checkout dev1</span></span></div></div></div><div  class = 'S11'><span>More information on git is available below.</span></div><h2  class = 'S4' id = 'H_56E77EBB' ><span>Startup file</span></h2><div  class = 'S5'><span></span></div><div  class = 'S5'><span>matlab startup file allows for running a set of commands on matlab startup. MATLAB will automatically look for a startup.m file in its default search path, and execute this file.</span></div><div  class = 'S5'><span>As part of AstroPack we maintain our recomended startup file. This file is available in: </span><span style=' font-family: monospace;'>AstroPack/matlab/startup/startup.m</span></div><div  class = 'S5'><span>IMPORTANT: Do not modify this file.</span></div><div  class = 'S5'><span>If you want to use this startup file, then copy it to the default matlab path (e.g., user dir, or ~/matlab/) and edit it. Alternatively, you can call this startup file from an external startup file.</span></div><div  class = 'S5'><span>The startup main function is to:</span></div><ol  class = 'S6'><li  class = 'S7'><span>Add several AstroPack directories to the search path (using the </span><span style=' font-family: monospace;'>addpath</span><span> command).</span></li><li  class = 'S7'><span>Set the default axes fonts and their size.</span></li><li  class = 'S7'><span>Introduce a variable RAD=180./pi to the base.</span></li><li  class = 'S7'><span>Set: format short g</span></li><li  class = 'S7'><span>Set: rng('shuffle'); % will shuffle the random number generator seed.</span></li></ol><h2  class = 'S4' id = 'H_79E7A284' ><span>Compile mex files</span></h2><div  class = 'S5'><span>AstroPack contains several mex files (MATLAB executable). These function requires compilation, which may be platform specific. </span></div><div  class = 'S5'><span>By default the code is compiled on a linux 64-bit machine.</span></div><div  class = 'S5'><span>If needed, after instellation, or update, it is recomended to recompile the code. This is possible using a single command:</span></div><div class="CodeBlock"><div class="inlineWrapper"><div  class = 'S12'><span style="white-space: pre"><span >Installer.compileAllMex</span></span></div></div></div><h2  class = 'S4' id = 'H_C5CF0F2F' ><span>Install additional data files (Installer class)</span></h2><div  class = 'S5'><span>Some functionality of AstroPack depends on additional data files. Some of these data files are updated constantly, or are very large, and therefore are not distributed with AstroPack.</span></div><div  class = 'S5'><span>Examples for external data files includes:</span></div><ol  class = 'S6'><li  class = 'S7'><span>the +</span><span style=' font-family: monospace;'>cats</span><span> catalog package - a package of intermidiate size astronomical catalogs (about 54GB).</span></li><li  class = 'S7'><span>Orbital elements of minor planets.</span></li><li  class = 'S7'><span>VSOP87 planetary theory.</span></li><li  class = 'S7'><span>IERS earth orientation and time files.</span></li><li  class = 'S7'><span>Several spectral linraries.</span></li></ol><div  class = 'S5'><span>In order to see the available external data files:</span></div><div class="CodeBlock"><div class="inlineWrapper"><div  class = 'S8'><span style="white-space: pre"><span >I = Installer; </span><span style="color: rgb(2, 128, 9);">% create an Installer object</span></span></div></div><div class="inlineWrapper"><div  class = 'S10'><span style="white-space: pre"><span >I.seeAvailableData</span></span></div></div></div><div  class = 'S11'><span>Next, you can install a data set using its DataName - e.g.,</span></div><div class="CodeBlock"><div class="inlineWrapper"><div  class = 'S8'><span style="white-space: pre"><span >I = Installer;</span></span></div></div><div class="inlineWrapper"><div  class = 'S9'><span style="white-space: pre"><span >I.install(</span><span style="color: rgb(170, 4, 249);">'earthGravity'</span><span >);</span></span></div></div><div class="inlineWrapper"><div  class = 'S9'><span style="white-space: pre"><span >I.install(</span><span style="color: rgb(170, 4, 249);">'MinorPlanets'</span><span >);</span></span></div></div><div class="inlineWrapper"><div  class = 'S10'><span style="white-space: pre"><span >I.install(</span><span style="color: rgb(170, 4, 249);">'cats'</span><span >);</span></span></div></div></div><div  class = 'S11'><span>By default, the data directory will be located in ~matlab/data/</span></div><h2  class = 'S4' id = 'H_CA6BAF6D' ><span>Install additional software</span></h2><div  class = 'S5'><span>Some AstroPack functionaliyt requires additional software:</span></div><h3  class = 'S13' id = 'H_E8E8A83B' ><span>ds9 and xpa</span></h3><div  class = 'S5'><span>ds9 is an astronomical image viewing software, while xpa is a protocol that allows to communicate with ds9 from the command line.</span></div><div  class = 'S5'><span>ds9 is available from: </span><a href = "https://sites.google.com/cfa.harvard.edu/saoimageds9"><span>https://sites.google.com/cfa.harvard.edu/saoimageds9</span></a></div><div  class = 'S5'><span>To install xpa download it from: </span><a href = "https://github.com/ericmandel/xpa"><span>https://github.com/ericmandel/xpa</span></a><span> and follows the INSTALL instructions.</span></div><h3  class = 'S13' id = 'H_CFD8252F' ><span>Python</span></h3><div  class = 'S5'><span>AstroPack comes with several non-mandaory python scripts. This scripst are mainly used for automatic generation of documentation.</span></div><div  class = 'S5'><span>This scripts requires Python 3.9: </span><a href = "https://www.python.org/downloads/"><span style=' text-decoration: underline;'>https://www.python.org/downloads/</span></a></div><div  class = 'S5'><span style=' text-decoration: underline;'></span></div><h2  class = 'S4' id = 'H_375703B7' ><span style=' font-weight: bold;'>More information on git</span></h2><div  class = 'S5'><span style=' font-weight: bold;'>Git installation on Linux</span></div><div class="CodeBlock"><div class="inlineWrapper"><div  class = 'S8'><span style="white-space: pre"><span >sudo </span><span style="color: rgb(170, 4, 249);">add-apt-repository ppa:git-core/ppa -y</span></span></div></div><div class="inlineWrapper"><div  class = 'S9'><span style="white-space: pre"><span >sudo </span><span style="color: rgb(170, 4, 249);">apt-get update</span></span></div></div><div class="inlineWrapper"><div  class = 'S9'><span style="white-space: pre"><span >sudo </span><span style="color: rgb(170, 4, 249);">apt-get install git -y</span></span></div></div><div class="inlineWrapper"><div  class = 'S10'><span style="white-space: pre"><span >git </span><span style="color: rgb(170, 4, 249);">--version</span></span></div></div></div><div  class = 'S11'><span style=' font-family: monospace;'></span></div><h4  class = 'S14' id = 'H_E05E831E' ><span>Git Configuration</span></h4><div class="CodeBlock"><div class="inlineWrapper"><div  class = 'S8'><span style="white-space: pre"><span >git </span><span style="color: rgb(170, 4, 249);">config --global user.name "your_github_username"</span></span></div></div><div class="inlineWrapper"><div  class = 'S9'><span style="white-space: pre"><span >git </span><span style="color: rgb(170, 4, 249);">config --global user.email "your_github_email"</span></span></div></div><div class="inlineWrapper"><div  class = 'S10'><span style="white-space: pre"><span >git </span><span style="color: rgb(170, 4, 249);">config --global credential.helper store</span></span></div></div></div><div  class = 'S11'><span></span></div><h4  class = 'S14' id = 'H_5C8F970A' ><span>Generate Git Token</span></h4><div  class = 'S5'><a href = "https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token"><span style=' text-decoration: underline;'>https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token</span></a></div><div  class = 'S5'><span></span></div><h4  class = 'S14' id = 'H_2A6303FD' ><span>Additional Settings</span></h4><div  class = 'S5'><span>Required on Linux if you get a message about pull/push with list of three merge strategies</span></div><div class="CodeBlock"><div class="inlineWrapper"><div  class = 'S12'><span style="white-space: pre"><span >git </span><span style="color: rgb(170, 4, 249);">config pull.rebase false # merge (the default strategy)</span></span></div></div></div><h2  class = 'S4' id = 'H_0F788D83' ><span>See Also</span></h2><div  class = 'S5'><span></span></div><h2  class = 'S4' id = 'H_5B5120A8' ><span>Notes</span></h2><div  class = 'S5'><span></span></div><div  class = 'S5'><span></span></div><div  class = 'S5'><span></span></div><div  class = 'S5'></div>
<br>
<!-- 
##### SOURCE BEGIN #####
%% AstroPack Installation Manual
%% General
% 
% 
% 
%% Requirements
%% 
% * Ubuntu Linux 16.04 or later
% * Windows 7 or 10
% * MATLAB *v2020b* or later on Linux or Windows
% * The following matlab toolboxes are required: communication_toolbox, image_toolbox, 
% map_toolbox, signal_blocks, signal_toolbox, statistics_toolbox, symbolic_toolbox.
%% Environment Variables
% 
%% 
% * *Set ASTROPACK_PATH to AstroPack repoistory root folder*
%% 
% 
%% *Instellation*
% 
% 
% To install, download from github: <https://github.com/EranOfek/AstroPack, 
% https://github.com/EranOfek/AstroPack,> or alternatively install git (version 
% 2.33 or higher) and run the following commands:
% 
% We recomend to instal AstroPack in the user ~matlab directory (altough this 
% is not mandatory).

git clone https://github.com/EranOfek/AstroPack
mv AstroPack AstroPack.git
cd AstroPack.git
git checkout dev1
%% 
% More information on git is available below.
%% Startup file
% 
% 
% matlab startup file allows for running a set of commands on matlab startup. 
% MATLAB will automatically look for a startup.m file in its default search path, 
% and execute this file.
% 
% As part of AstroPack we maintain our recomended startup file. This file is 
% available in: |AstroPack/matlab/startup/startup.m|
% 
% IMPORTANT: Do not modify this file.
% 
% If you want to use this startup file, then copy it to the default matlab path 
% (e.g., user dir, or ~/matlab/) and edit it. Alternatively, you can call this 
% startup file from an external startup file.
% 
% The startup main function is to:
%% 
% # Add several AstroPack directories to the search path (using the |addpath| 
% command).
% # Set the default axes fonts and their size.
% # Introduce a variable RAD=180./pi to the base.
% # Set: format short g
% # Set: rng('shuffle'); % will shuffle the random number generator seed.
%% Compile mex files
% AstroPack contains several mex files (MATLAB executable). These function requires 
% compilation, which may be platform specific. 
% 
% By default the code is compiled on a linux 64-bit machine.
% 
% If needed, after instellation, or update, it is recomended to recompile the 
% code. This is possible using a single command:

Installer.compileAllMex
%% Install additional data files (Installer class)
% Some functionality of AstroPack depends on additional data files. Some of 
% these data files are updated constantly, or are very large, and therefore are 
% not distributed with AstroPack.
% 
% Examples for external data files includes:
%% 
% # the +|cats| catalog package - a package of intermidiate size astronomical 
% catalogs (about 54GB).
% # Orbital elements of minor planets.
% # VSOP87 planetary theory.
% # IERS earth orientation and time files.
% # Several spectral linraries.
%% 
% In order to see the available external data files:

I = Installer; % create an Installer object
I.seeAvailableData
%% 
% Next, you can install a data set using its DataName - e.g.,

I = Installer;
I.install('earthGravity');
I.install('MinorPlanets');
I.install('cats');
%% 
% By default, the data directory will be located in ~matlab/data/
%% Install additional software
% Some AstroPack functionaliyt requires additional software:
% ds9 and xpa
% ds9 is an astronomical image viewing software, while xpa is a protocol that 
% allows to communicate with ds9 from the command line.
% 
% ds9 is available from: <https://sites.google.com/cfa.harvard.edu/saoimageds9 
% https://sites.google.com/cfa.harvard.edu/saoimageds9>
% 
% To install xpa download it from: <https://github.com/ericmandel/xpa https://github.com/ericmandel/xpa> 
% and follows the INSTALL instructions.
% Python
% AstroPack comes with several non-mandaory python scripts. This scripst are 
% mainly used for automatic generation of documentation.
% 
% This scripts requires Python 3.9: <https://www.python.org/downloads/ https://www.python.org/downloads/>
% 
% 
%% *More information on git*
% *Git installation on Linux*

sudo add-apt-repository ppa:git-core/ppa -y
sudo apt-get update
sudo apt-get install git -y
git REPLACE_WITH_DASH_DASHversion
%% 
% 
% Git Configuration

git config REPLACE_WITH_DASH_DASHglobal user.name "your_github_username"
git config REPLACE_WITH_DASH_DASHglobal user.email "your_github_email"
git config REPLACE_WITH_DASH_DASHglobal credential.helper store
%% 
% 
% Generate Git Token
% <https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token 
% https://docs.github.com/en/github/authenticating-to-github/keeping-your-account-and-data-secure/creating-a-personal-access-token>
% 
% 
% Additional Settings
% Required on Linux if you get a message about pull/push with list of three 
% merge strategies

git config pull.rebase false # merge (the default strategy)
%% See Also
% 
%% Notes
% 
% 
% 
% 
% 
% 
%
##### SOURCE END #####
-->
</div></body></html>