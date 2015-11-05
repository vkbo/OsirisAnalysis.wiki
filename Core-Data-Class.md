## Content

* [OsirisData](Core Data Class#OsirisData)
* [OsirisConfig](Core Data Class#OsirisConfig)

## OsirisData

Usage:
```matlab
>> od = OsirisData;
```

This is the main data wrapping class. If search paths have been specified in the [LocalConfig.m](Getting Started#Basic Usage) file, these folders will be scanned and a tree of datasets stored in a struct accessible as `od.DataSets`. OsirisData also creates an OsirisConfig object that is stored as `od.Config`.

To access the data from the datasets, run the function `od.Data()`.

Example:
```matlab
>> aData = od.Data(0,'DENSITY','Charge','EB');
```

This returns a matrix of the charge density for the electron beam from data dump 0 (start of simulation). The Data function mainly just forwards the request to the hdf5 library to extract the data requested, but also checks of ot actually exists first. The Osiris data dump has a slightly varying naming scheme, so this class makes it easier to access these.

In the case of requesting RAW data dumps (the macro particles), these are returned as a 8-by-N matrix instead of 7 (for 2D) or 8 (for 3D) individual arrays, which is the way Osiris stores the data.

The columns are as follows:
 1. x1 - Longitudinal axis.
 2. x2 - Radial or horizontal axis.
 3. x3 - Azimuthal or vertical axis. For 2D this one is zero.
 4. p1 - Longitudinal momentum
 5. p2 - Radial or horizontal momentum.
 6. p3 - Azimuthal or vertical momentum.
 7. ene - Particle energy
 8. q - Particle charge
 9. tag1 - Particle tag 1
 10. tag2 - Particle tag 2

## OsirisConfig