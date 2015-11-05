## Content

 * [General](Data Type Classes#General)
 * [Classes](Data Type Classes#Classes)
  * [BField and EField](Data Type Classes#BField and EField Classes)
  * [Charge](Data Type Classes#Charge Class)


## General

All classes have a similar constructor, but different methods for processing data. They all take an OsirisData object as first input, and species type as second if relevant. These are the obly required inputs.

The object is initiated at data dump 0, but this can be changed by setting the property `Time` to a data dump number.

Optional inputs can be used to set the units to something other than "N", which is simulation, or normalised, units. At the moment these classes only support SI units. The scale is the defaulting to metres, but can set to for instance &mu;m or mm. Other units are also available, but not really practical.

Example:
```matlab
oCH = Charge(od, 'EB', 'Units', 'SI', 'X1Scale', 'mm', 'X2Scale', 'mm');
oCH.Time = 10;
```

## Classes

The currently available data type classes are:

### BField and EField Classes

These wraps the electric and magnetic field data sets and perform whatever unit conversion desired as well as any x and y size limits. The only method is currently returning a matrix of the density of the field with the given restrictions.

### Charge Class

