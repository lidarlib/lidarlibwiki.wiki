## LAS Ground

The LAS Ground function identifies ground points in an input file and writes only points identified as ground to an output LAS file. For more information about LiDAR point classification see [http://desktop.arcgis.com/en/arcmap/10.3/manage-data/las-dataset/lidar-point-classification.htm](http://desktop.arcgis.com/en/arcmap/10.3/manage-data/las-dataset/lidar-point-classification.htm)

### Inputs

**inLAS** - the file path to the LAS file that you want to identify the ground points of.

**outLAS** - the file path and name of the output LAS file with only ground points.

### Output

A LAS file containing LiDAR points identified by the function as ground points.

### Executable Example

![LASGroundexe.PNG](https://bitbucket.org/repo/XXgd49n/images/1529789027-LASGroundexe.PNG)

### Code Example

In Visual Studio:

    TestLASGround("inLAS", "outLAS");

For example:

    TestLASGround("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phas1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/example.las");