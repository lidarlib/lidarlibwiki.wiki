## LAS Statistics

Identifies the aggregated statistical information within the LAS file. This function finds the mean of z values, minimum z value, maximum z value, standard deviation of z values, and count for LiDAR points.

### Inputs

**inLAS** - the file path to the LAS file containing LiDAR data

### Ouput

The function returns the statistical information for the LAS file.

### Executable Example

![LASStatsexe.PNG](https://bitbucket.org/repo/XXgd49n/images/188588557-LASStatsexe.PNG)

### Code Examples:

In Visual Studio:

    TestLASStats(inLAS);

For example:

    TestLASStats("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las");