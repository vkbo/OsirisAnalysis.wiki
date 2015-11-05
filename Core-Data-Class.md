## Content

* [OsirisData](Core Data Class#OsirisData)
 * [Accessing Data](Core Data Class#Accessing Data)
 * [Data Set Information](Core Data Class#Data Set Information)
* [OsirisConfig](Core Data Class#OsirisConfig)
* [Naming Conventions](Core Data Class#Naming Conventions)

## OsirisData

Usage:
```matlab
>> od = OsirisData;
```

This is the main data wrapping class. If search paths have been specified in the [LocalConfig.m](Getting Started#Basic Usage) file, these folders will be scanned and a tree of datasets stored in a struct accessible as `od.DataSets`. OsirisData also creates an OsirisConfig object that is stored as `od.Config`.

### Accessing Data

To access the data from the datasets, run the function `od.Data()`.

Example:
```matlab
>> aData = od.Data(0,'DENSITY','Charge','EB');
```

This returns a matrix of the charge density for the electron beam from data dump 0 (start of simulation). The Data function mainly just forwards the request to the hdf5 library to extract the data requested, but also checks of ot actually exists first. The Osiris data dump has a slightly varying naming scheme, so this class makes it easier to access these.

**Special case for RAW data**

In the case of requesting RAW data dumps (the macro particles), these are returned as a 8-by-N matrix instead of 7 (for 2D) or 8 (for 3D) individual arrays, which is the way Osiris stores the data.

The columns are as follows:
 1. **x1** - Longitudinal axis.
 2. **x2** - Radial or horizontal axis.
 3. **x3** - Azimuthal or vertical axis. For 2D this one is zero.
 4. **p1** - Longitudinal momentum
 5. **p2** - Radial or horizontal momentum.
 6. **p3** - Azimuthal or vertical momentum.
 7. **ene** - Particle energy
 8. **q** - Particle charge
 9. **tag1** - Particle tag 1
 10. **tag2** - Particle tag 2

### Data Set Information

There are three functions that will print some simulation information to the workspace.

 * `od.Info()` - Prints general simulation info.
 * `od.PlasmaInfo()` - Prints information about the plasma.
 * `od.BeamInfo('EB')` - Prints infomration about a specific beam.

## OsirisConfig

This class looks for the input file used for the Osiris simulation and tries to extract the simulation variables. It generates a tree of extracted variables and conversion factors accessible through the OsirisData class as `od.Config.Variables`. The raw data from the input file is available from `od.Config.Raw`.

The `od.Config` struct also contains four switches:

 * **HasData** is 1 if the folder `MS` (Osiris data folder) exists, otherwise 0.
 * **HasTracks** is 1 if the folder `MS/TRACKS` exists (particle tracking data), otherwise 0.
 * **Completed** is 1 if the simulation is completed by checking if the folder `MS/TIMINGS` exists, otherwise 0.
 * **Consistent** is 1 if all data dump folders have the same number of files, otherwise 0.

## Naming Conventions

OsirisAnalysis tries to translate the names of the species in the input file to a specific naming scheme that it uses internally. Best practice is to use this naming scheme in the input file in the first place as the flexibility of the code has not been tested. The naming convention is as follows:

**Beam Particle Species**

Beams are named in camel case as species name followed by "Beam". Example: ElectronBeam, ProtonBeam, IonBeam.

**Plasma Particle Species**

Plasma is named in camel case with "Plasma" followed by species name. Example: PlasmaElectrons, PlasmaIons.