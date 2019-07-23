Building Fiji is no small feat. Luckily we have a number of tools at our disposal (developed internally over time) that help with this task

### [sci-java.pom](https://github.com/scijava/pom-scijava)
This POM provides a parent from which SciJava-based projects can declare their build configurations. It ensures that projects all use a compatible build environment, as well as versions of dependencies and plugins. Projects extending this POM inherit the unified SciJava [Bill of Materials](http://imagej.net/BOM): component versions which have been tested to work together.

###  [ SciJava component status table](https://status.scijava.org/)
This table shows which components of the [SciJava component collection](https://imagej.net/Architecture#Definitions):
1. Have a newer release version than the one managed by the [SciJava Bill of Materials (BOM)](https://imagej.net/BOM) 
2. Contain changes on the master branch which have not yet been released;
3. Have broken CI builds.
The script that generates this table can be found [here](https://github.com/scijava/status.scijava.org). Travis-CI runs this script once a day.

### [melting-pot.sh script](https://github.com/scijava/scijava-scripts/blob/master/melting-pot.sh)
Tests all components of a project affected by changes in its dependencies.


