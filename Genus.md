# Setup
Create a directory for Genus in which you will run the program, and navigate into it.
```
$ mkdir genus
$ cd genus
```
Create a startup script.
```
$ vi startup.genus.181
```
Paste the contents of [this script](../blob/master/startup%20scripts/genus.startup.181) into the file, and source it in a tcsh. 
```
$ tcsh
% source genus.startup.181
```
This script configures the Cadence base directory, license directory, and license file so that a copy of Genus can be checked out.

It then appends to the $PATH variable the path to the Genus binaries. _**Note:** This script gives you access to 32bit Genus. 64bit requires an additional path._

Once the path is updated, you can run Genus simply through the `genus` command.
```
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
The `@genus:root: 1>` indicates that you are now in the builtin tcl interpreter within genus, and you can now begin executing synthesis commands.


