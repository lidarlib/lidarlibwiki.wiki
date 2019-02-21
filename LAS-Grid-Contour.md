## LAS Grid Contour

This function creates isolines by reading a LiDAR-derived raster in GeoTIFF format and extract isocontours.

### Inputs

**rasterfile** - the file path to the GeoTIFF file derived from LiDAR data

**outshpfile** - the file path and desired name of the output shapefile that contains isocontours

**interval** - the contour interval, the desired distance between each contour

### Output

This function creates a shapefile that contains isolines created from a raster file.

### Executable Example

![LASGridContourexe.PNG](https://bitbucket.org/repo/XXgd49n/images/2806644696-LASGridContourexe.PNG)

### Code Example

In Visual Studio:

    TestLASContour("rasterfile", "outshpfile", interval);

For example to make a contour with an interval of 5 meters:

    TestLASContour("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.tif", "D:/LIDAR_Project/TestingDatasets/Grass/examplecontour.shp", 5.0);