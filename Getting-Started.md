## Content

* [Configuration](Getting Started#Configuration)
* [Minimal Usage Example](Getting Started#Minimal Usage Example)

## Configuration

There root directory contains a file named `LocalConfig.m`. This file contains settings for standard output directories and a Matlab struct of the folders where the user stores Osiris simulation datasets. The folders are only used to avoid having to enter full paths to load datasets. It is sufficient to just enter the name of the subfolder and OsirisData will load the first one it finds in these folders.

## Minimal Usage Example

For simple loading of data with OsirisAnalysis, create and OsirisData object and set the path to a dataset. OsirisData will automatically scan for the input file in the subfolder and check whether data folders exist. If no input file is found, OsirisData will ask you to choose one.

Example:
```matlab
>> od = OsirisData;
Scanning default data folder(s)
Scanning /scratch/OsirisData
>> od.Path = 'PPE-U10A';
Path is /scratch/OsirisData/PPE-U10A
Config file set: InputDeck.in
```