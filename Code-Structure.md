# Content

1. [Structure](Code Structure#Structure)
1. [Structure](Code Structure#Structure)

## Structure

OsirisAnalysis is organised into four levels. The tools can be used at any level depending on your needs.

## Level 1

**Classes**

* OsirisData
* OsirisConfig

The first level contains the base data class OsirisData. OsirisData wraps the dataset, and OsirisConfig wraps the Osiris input file.

Example:

```matlab
>> od = OsirisData;
Scanning default data folder(s)
Scanning /scratch/OsirisData
>> od.Path = 'PPE-U10A';
Path is /scratch/OsirisData/PPE-U10A
Config file set: InputDeck.in
```