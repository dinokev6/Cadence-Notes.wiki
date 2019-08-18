This page provides an introductory run down of the Genus synthesis flow. It configures Genus to be run in Physical Layout Estimation mode, and configures the libraries and search paths for the GPDK045 process.
# Table Of Contents
[Startup](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#startup)  
[Setup](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#setup)
* [Configuring Libraries](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#configuring-libraries)
* [Configuring HDL Path](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#configuring-hdl-path)

[Read HDL](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#reading-hdl)  
[Elaboration](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#elaboration)  
[Synthesis](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#synthesis)  
[Reporting](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#reporting)  
[Write HDL](https://github.com/dinokev6/Cadence-Notes/wiki/Genus#write-hdl)
# Startup
Create a directory for Genus in which you will run the program, and navigate into it.
```bash
$ mkdir genus
$ cd genus
```
Create a startup script.
```bash
$ vi startup.genus.181
```
Paste the contents of [this script](../blob/master/startup%20scripts/genus.startup.181) into the file, and source it in a tcsh. 
```tcsh
$ tcsh
% source genus.startup.181
```
This script configures the Cadence base directory, license directory, and license file so that a copy of Genus can be checked out.

It then appends to the $PATH variable the path to the Genus binaries. _**Note:** This script gives you access to 32bit Genus. 64bit requires an additional path._

Once the path is updated, you can run Genus simply through the `genus` command.
```tcl
% genus
TMPDIR is being set to /tmp/genus_temp_18772_ece-d01181524s.coeit.osu.edu_du.566_B0LC8B
Cadence Genus(TM) Synthesis Solution.
Copyright 2018 Cadence Design Systems, Inc. All rights reserved worldwide.
Cadence and the Cadence logo are registered trademarks and Genus is a trademark
of Cadence Design Systems, Inc. in the United States and other countries.

Version: 18.12-s018_1, built Thu Oct 25 18:11:18 EDT 2018
Options: 
Date:    Fri Aug 16 16:59:24 2019
Host:    ece-d01181524s.coeit.osu.edu (x86_64 w/Linux 2.6.32-754.18.2.el6.x86_64) (14cores*56cpus*2physical cpus*Intel(R) Xeon(R) Gold 6132 CPU @ 2.60GHz 19712KB) (196946180KB)
OS:      Red Hat Enterprise Linux Workstation release 6.10 (Santiago)

Checking out license: Genus_Synthesis

Loading tool scripts...

Finished loading tool scripts (11 seconds elapsed).

WARNING: This version of the tool is 294 days old.
@genus:root: 1>
```

The `@genus:root: 1>` indicates that you are now in the genus shell, and you can now begin executing genus commands.

# Setup
Create setup and run tcl scripts by running 
```tcl
@genus:root: 2> write_template -split -outfile run.tcl
```
This will generate a setup script that can be configured to load the libraries, as well as a run script that can be configured to automate the synthesis run. `-split` separates the setup and run into two scripts, setup_run.tcl and run.tcl.
### Configuring Libraries
Edit the setup script and configure the library search paths. Additional environment variables are defined to simplify the paths. They can also be absolute filepaths.
```tcl
set libpath /opt/local/cadence/design_kits/gpdk045/lan/flow/t1u1/reference_libs/GPDK045
set timingpath $libpath/gsclib045_all_v4.4/gsclib045/timing
set lefpath $libpath/gsclib045_all_v4.4/gsclib045/lef
set qrcpath $libpath/gsclib045_all_v4.4/gsclib045/qrc/qx
#######################################################################################
set_db / .init_library_search_path [list $timingpath $lefpath $qrcpath]
```
The `set_db / .init_library_search_path` tells Genus where to search for library files. When setting the technology files, LEF files, and QRC tech files, Genus will either search an absolute filepath, or within one of the directories specified with this command. The `/` indicates that the attribute will be set for the root level, configuring it for the entire Genus run. If `/` is used, a `.` must precede the attribute.

_**Note:** If you want to specify multiple strings to an attribute in Genus, you must do so simultaneously using TCL List format. If you specify them sequentially, the new value will replace the old one.  
Exceptions to this exist such as_ `read_lefs -lef <leffile1>` _and_ `read_lefs -add_lef <leffile2>`_; those accomplish the same thing as set_db._

_**Note:** TCL list format can be specified using_ `{a b}` _or_ `[list a b $c]`_. Braces indicate that everything within should be interpreted as a string literal, therefore variable substitutions don't work, so we use the alternative._

Once the library search paths are specified, the libraries can be loaded.
```tcl
set_db library fast_vdd1v0_basicCells.lib
set_db lef_library {gsclib045_tech.lef gsclib045_macro.lef gsclib045_multibitsDFF.lef}
set_db qrc_tech_file 
```
Specify _all_ LEF files when using `set_db lef_library`. It is a good idea to specify the tech.lef first; if you fail to do so and specify the macro.lef first, Genus will warn you.

_**Note:** By specifying the LEF files, Genus will automatically configure the_ `interconnect_mode` _attribute from the default_ `wireload` _value to_ `ple`_. This sets the synthesis mode to Physical Layout Estimation (PLE), in which physical information is used by Genus to provide better closure with back-end tools._

_**Note:** Again, if multiple LEF files are being specified using the_ `set_db lef_library` _command, they must be specified simultaneously, otherwise the new library will replace the old one._

### Configuring HDL Path
Similar to the `init_lib_search_path` attribute` specifying the library paths, the `init_hdl_search_path` tells Genus where to look when reading HDL files. The paths can be specified in the exact same way as the library paths, with multiple being concatenated in TCL list format.
```tcl
set some_path1 /path/to/files1
set some_path2 /path/to/files2
set some_path3 $some_path1/morefiles

set_db / .init_hdl_search_path [list $some_path1 $some_path2 $some_path3]
```
If `init_hdl_search_path` is not set, it will default to searching in the current directory.  
Alternatively, absolute filepaths can be used when reading HDL source files.
# Reading HDL
HDL files can be read into Genus using the `read_hdl` command.
```tcl
read_hdl {top.v block1.v block2.v}
```
Unlike reading in attributes, HDL files **can** be read in sequentially.
```
read_hdl top.v
read_hdl block1.v
read_hdl block2.v
```
By default, Genus synthesizes Verilog files, and assumes they are written in Verilog-2001.
# Miscellaneous
Show all settings
```
vls -long -attribute /
```