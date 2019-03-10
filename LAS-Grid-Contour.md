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

### Contour Tests - ArcGIS and GPU LiDAR Project

Testing Environment: AWS, g3.4xlarge with a GPU Memory of 8 GB

Results: See the figures below for test results in speedup ratios for 5 geoTiff raster files ranging from 11 MB (C1) to 530 MB.

![ArcGISvLAS.PNG](https://bitbucket.org/repo/XXgd49n/images/3621933064-ArcGISvLAS.PNG)

Figure 1: Comparison of the Speedup Ratio between ArcGIS Contour Tool and the GPU Lidar Project's Contour Line Creation

### Contour Tests - CPU versus GPU

Testing Environment: AWS, g3.4xlarge with a GPU Memory of 8 GB

Results: The intersection time was improved on average by 350% by utilizing the GPU. See the figures below for test results in milliseconds for 5 geoTiff raster files ranging from 11 MB (C1) to 530 MB.

![C1Figure.PNG](https://bitbucket.org/repo/XXgd49n/images/784587936-C1Figure.PNG)
Figure 2: C1.tif time (milliseconds)

![C2Figure.PNG](https://bitbucket.org/repo/XXgd49n/images/708135054-C2Figure.PNG)
Figure 3: C2.tif time (milliseconds)

![C3Figure.PNG](https://bitbucket.org/repo/XXgd49n/images/960640468-C3Figure.PNG)
Figure 4: C3.tif time (milliseconds)

![C4Figure.PNG](https://bitbucket.org/repo/XXgd49n/images/3948923372-C4Figure.PNG)
Figure 5: C4.tif time (milliseconds)

![C5Figure.PNG](https://bitbucket.org/repo/XXgd49n/images/771437001-C5Figure.PNG)
Figure 6: C5.tif time (milliseconds)