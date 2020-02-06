This page provides an introductory run down of the Innovus Place & Route flow. It shows the commands to be run for an example netlist generated from the Genus tutorial, and briefly describes what each command does.

# Startup
Create a directory (preferably next to your Genus folder), and navigate into it.
```bash
mkdir innovus
cd innovus
```
Create this script [this script](../blob/master/startup%20scripts/startup.innovus.181) in the directory.
This script configures the Cadence base directory, license directory, and license file so that a copy of Genus can be checked out.  
It then adds the path to the Innovus binaries to $PATH.

Navigate to your cadence home directory, where your cds.lib is located.  
Create a file named `.cdsinit` (or edit the existing one) and add this to it.
```
load "opt/local/cadence/INNOVUS181/tools/innovus/gift/AoT/VEXface/virLaunchInnovusIC61x.il"
```
This tells the CIW to load `virLaunchInnovusIC61x.il`, which adds Innovus as an option under Layout XL.

Source the startup.innovus.181 file in a tcsh.
```tcsh
$ tcsh
% source /path/to/startup.innovus.181
```
Now relaunch Cadence Virtuoso, and open Virtuoso Layout XL.
<p align="center">
  <img src="https://github.com/dinokev6/Cadence-Notes/blob/master/pics/innovus/VirtuosoLaunchInnovus.png">
</p>
From the Launch-> dropdown menu, you should now see `Innovus` as an option. Select it.

_**Note:** This option only appears on Virtuoso Layout XL or GXL. Layout L will not have it._

<p align="center">
  <img src="https://github.com/dinokev6/Cadence-Notes/blob/master/pics/innovus/InnovusLaunchGUI.png">
</p>
This box should now apppear.  
Innovus uses the process node for optimization purposes.