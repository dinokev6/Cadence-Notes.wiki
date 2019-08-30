This page provides an introductory rundown on the NCLaunch portion of the Incisive Enterprise Simulator (IES).
# Table of Contents
[Startup](https://github.com/dinokev6/Cadence-Notes/wiki/Incisive#startup)  
[Compiling Verilog](https://github.com/dinokev6/Cadence-Notes/wiki/Incisive#compiling-verilog)

* [Source Files](https://github.com/dinokev6/Cadence-Notes/wiki/Incisive#source-files)
* [Standard Cells](https://github.com/dinokev6/Cadence-Notes/wiki/Incisive#standard-cells)

[Elaboration](https://github.com/dinokev6/Cadence-Notes/wiki/Incisive#elaboration)  

# Startup
Create a directory for Incisive in which you will run the simulator, and navigate into it.
```bash
$ mkdir incisive
$ cd incisive
```
Create a startup script.
```bash
$ vi startup.incisive.152
```
Paste the contents of [this script](../blob/master/startup%20scripts/incisive.startup.152) into the file, and source it in a tcsh. 
```tcsh
$ tcsh
% source incisive.startup.152
```
>This script configures the Cadence base directory, license directory, and license file so that a copy of Incisive can be checked out.
It then appends to the $PATH variable the path to the Incisive binaries.

>_**Note:** This script launches Incisive in 64bit mode._

Once the path is updated, you can run IES through the `nclaunch` command.
```tcsh
% nclaunch
```

-pic1-

Once IES starts, you should see an option to select the run mode. Select Multiple-Step.  
>Single step bundles the ncvlog compiler, ncelab elaborator, and ncsim simvision simulator into a single command named IRUN. I've experienced some weird caching issues with IRUN, so this guide will be using the multi-step tool.

-pic2-

>In IES, you should see on the left the file browser, and a virtual library managed by a cds.lib on the right.

# Compiling Verilog
### Source Files
Verilog source files can be compiled by using the `Verilog Compiler...` option in the tool menu.

Navigate in the file browser to the source files you want to compile.  
Select them either individually or using ctrl click, then invoke the `Tools -> Verilog Compiler...`

>Source files will be compiled into the virtual library, under the folder specified as the "work library". 
You can change which work library you would like to compile into through the dropdown menu.  
_**Note:** The dropdown menu will always default to what is specified as the default work library every time the_ `Verilog Compiler...` _is invoked. The default work library can be configured by right clicking on a library and selecting_ `set as work library` _._

Your files now show up on the right, in the specified work library (default `worklib`).
If you are doing behavioral simulation, skip to [Elaboration](https://github.com/dinokev6/Cadence-Notes/wiki/Incisive#elaboration)  

### Standard Cells
Create a new library for compiling standard cells to through `Edit -> Add -> New Library...`.  
>This is to contain all the cells within a separate library that you won't have to look at. This allows you to find the modules you care about faster, as only IES cares about the cells, and displaying 400 objects in the GUI is extremely laggy.

Compile the `fast_vdd1v0_basicCells.v` file to the newly created library. Expand the library to verify that the cells are properly compiled.

# Elaboration





