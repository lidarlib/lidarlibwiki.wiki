## LAS Slope/Aspect

The following function calculates the slope (terrain steepness, also known as the change in rise/run) and aspect (the direction the terrain faces) from a GeoTIFF raster input. The output TIFF carries the spatial reference as the original.

The slope and aspect formulas involve converting radians to angular measurements (degrees). For more information on the slope, formula see [see: http://desktop.arcgis.com/en/arcmap/10.3/tools/spatial-analyst-toolbox/how-slope-works.htm](see: http://desktop.arcgis.com/en/arcmap/10.3/tools/spatial-analyst-toolbox/how-slope-works.htm).

### Inputs

**inTiff** - the file path to the raster file (derived from the LiDAR point cloud) that you want to find the slope and aspect for.

**outTiff** - the file path and name of the output raster files that contain the slope and aspect calculations.

### Output

This function returns a geoTIFF file for the slope and a geoTIFF for the aspect calculated from the input TIFF file.

### Executable Example

![LASslopeaspectexe.PNG](https://bitbucket.org/repo/XXgd49n/images/1945497534-LASslopeaspectexe.PNG)

### Code Example

In Visual Studio:

    TestLASSlopeAspect(inTiff, outTiff);

For example:

    TestLASSlopeAspect("D:/LIDAR_Project/TestingDatasets/Grass/000845.tif", "D:/LIDAR_Project/TestingDatasets/Grass/examples.tif");