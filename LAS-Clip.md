## LAS Clip

The LAS Clip functions cut out pieces of the input LAS files much like a cookie cutter and write the LiDAR points from the specified shape/area to the output LAS file. There are two types of clipping in the LAS Clip function. One can cut by a rectangular box or by an irregular shapefile polygon. The method for clipping based on a shapefile will depend on the complexity of the polygon's shape (i.e., convex, self-intersecting).

### Inputs

**inLAS** - the file path to the LAS file containing LiDAR points that you want to clip

**inShape** - the file path to the shapefile containing a polygon that you want to clip your LiDAR data

**outLAS** - the file path and file name for the output LAS file

### Output

A new LAS file containing only the points inside the bounding box or polygon shapefile.

### Executable Example

1. Open "LasClipProj.exe" in your computer.

2. Under "Path to input LAS file" either click and drag the LAS file from your file in your file browser to the black executable window or type the file path to the LAS file in the window. Then press enter.


3. Under "Path to input Shapefile" either click and drag the shapefile from your file browser to the black executable window or type the file path to the shapefile in the window. Then press enter.

4. Under "Output LAS file" type the file path and name of the output LAS file.

     
5. Your inputs should look like this:

     Path to input LAS file: D:\LIDAR_Project\TestingDatasets\Grass\NC_Phase1B_2001_000845.las

     Path to input Shapefile: D:\LIDAR_Project\TestingDatasets\Grass\000845shptest.shp

     Output LAS file: D:\LIDAR_Project\TestingDatasets\Grass\example.las

![LASClipexe.PNG](https://bitbucket.org/repo/XXgd49n/images/2531556040-LASClipexe.PNG)

6. Then press enter to run the function.

### Code Example

To run the function from the Visual Studio project:

    TestLASClip("inLAS", "inShape", "outLAS");

For example:

     TestLASClip("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/000845.shp", "D:/LIDAR_Project/TestingDatasets/Grass/example.las");