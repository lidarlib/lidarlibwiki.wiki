## LAS Duplicate

Finds duplicate points in an input LAS file. i.e., multiple points at the same x, y coordinates.

### Inputs

**inLAS** - the file path to the input LAS file containing LiDAR points

**outLAS** - the path and name of the output LAS file that has the duplicate points removed

### Output

This function creates a new LAS file that has the duplicate points removed.

### Executable Example

![LASDupexe.PNG](https://bitbucket.org/repo/XXgd49n/images/2189970763-LASDupexe.PNG)

### Code Example

In Visual Studio:

    TestLASDuplicate("inLAS", "outLAS");

For Example:
    
    TestLASDuplicate("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/example.las");