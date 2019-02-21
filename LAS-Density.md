## LAS Density

Given a set of LiDAR points in an input LAS file, this function calculates LiDAR point density.

### Inputs

**inLAS** - the file path to the LAS file for which you wish to calculate the LiDAR point density.

**outTiff** - the file path to where you wish to save the TIFF of LiDAR point density

### Output

A TIFF file that has the point density calculation for LiDAR point data within each grid cell.

### Executable Example

![LASDensityexe.PNG](https://bitbucket.org/repo/XXgd49n/images/2626061593-LASDensityexe.PNG)

### Code Example

In the Visual Studio Project:

    TestLASDensity("inLAS", "outTiff");

For Example: 

    TestLASDensity("D/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/example.tif");