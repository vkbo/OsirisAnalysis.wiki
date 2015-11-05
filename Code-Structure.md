## Content

1. [Structure](Code Structure#Structure)
 * [Level 1: Core Data Class](Code Structure#Level 1 Core Data Class)
 * [Level 2: Data Type Classes](Code Structure#Level 2 Data Type Classes)
 * [Level 3: Plot Functions](Code Structure#Level 3 Plot Functions)
 * [Level 4: Graphical User Interface](Code Structure#Level 4 Graphical User Interface)

## Structure

OsirisAnalysis is organised into four levels. The tools can be used at any level depending on your needs.

### Level 1: Core Data Class

**Contains**

* OsirisData Class
* OsirisConfig Class

The first level contains the base data class OsirisData. OsirisData wraps the dataset, and OsirisConfig wraps the Osiris input file.

This is the minimum usage level of the analysis tool. From here you can extract data as matrices and extract simulation variables and conversion factors.

### Level 2: Data Type Classes

**Contains**

* BField Class
* EField Class
* Charge Class
* Momentum Class
* Phase Class

These classes take an OsirisData object as input and perform various calculations on them. Most methods return data as structs, which can be used in the Matlab workspace and plotted directly. These data classes do conversion of units on the fly and also take the same units as input.

These classes are typically useful to access directly when making plot scripts for more complicated figures for publications.

### Level 3: Plot Functions

**Contains**

* fPlot... Functions
* fAnim... Functions

These functions output common and pre-formatted standard plots based on the data type classes. They take a minimum set of variables, and have a number of custom input options. These functions are mainly designed for analysis in order to speed up the process of analysing the data.

### Level 4: Graphical User Interface

**Contains**

* Analyse2D
* uiTrackDensity

These are graphical user interfaces designed to quickly browse through data and do preliminary data analysis. Analyse2D is simply a wrapper for the standard plot functions, and loads simulation datasets via button clicks and dropdown menus.

The uiTrackDensity tool is designed to study various smaller structures of the beam density data or the fields. This tool can also output this data for later usage, like tracking the position of a specific peak of a phase of the electric field. The main benefit of doing this visually is that you can makes sure you tracking is actually tracking the correct structure.

![Analyse2D](https://raw.githubusercontent.com/wiki/Jadzia626/OsirisAnalysis/Images/Analyse2D.png)