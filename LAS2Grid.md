## LAS2Grid

The LAS2Grid function converts a LAS file into a GeoTiff by first interpolating the LiDAR cloud points. The output raster will include the original LAS file's spatial referencing information. For more information regarding the interpolation process see [http://desktop.arcgis.com/en/arcmap/10.3/tools/spatial-analyst-toolbox/understanding-interpolation-analysis.htm](http://desktop.arcgis.com/en/arcmap/10.3/tools/spatial-analyst-toolbox/understanding-interpolation-analysis.htm).


### Inputs

**inLAS** - the file path to the LAS file from which you want to create a raster image

**outTiff** - the file path and file name where you want to save the output GeoTiff

### Output

This function's output is a GeoTiff raster derived from the LiDAR data.

###Executable Example

![LAS2Gridexe.PNG](https://bitbucket.org/repo/XXgd49n/images/842955318-LAS2Gridexe.PNG)

### Code Example

If one looks at the project in Visual Studio, there are many different LAS2Grid functions because we tested different techniques.

The LAS2GridSimple is the version that provides the best performance:

    TestLAS2GridSimple(inLAS, outTiff);

For Example:

    TestLAS2GridSimple("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/000845.tif");


The LAS2Grid is based on Inverse Distance Weighting (IDW):

    TestLAS2Grid(inLAS, outTiff);

For Example:

    TestLAS2Grid("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/000845.tif");

All other functions have integrated different indexing techniques.