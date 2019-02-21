## LAS2TIN

This function turns an input LAS file into a triangulated irregular network (TIN). The function is based off the "[3D Delaunay Triangulation on the GPU](http://www.comp.nus.edu.sg/~tants/gdel3d.html)" method by Ashwin Nanjappa, Thanh-Tung Cao, Mingcen Gao, and Tio-Seng Tan of the School of Computing at the National University of Singapore.

### Inputs

**inLAS** - the file path to the LAS file from which you want to make a TIN.

**outText** - the file path and desired name of the TIN file.

### Output

This function creates a TIN file derived from LiDR data for the input LAS file and saves it as a text file.

### Executable Example

![LAS2TINexe.PNG](https://bitbucket.org/repo/XXgd49n/images/2208922612-LAS2TINexe.PNG)

### Code Example

To run the function in Visual Studio:

    TestLASTin("inLAS", "outText");

For example:

    TestLASTin("D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/845TIN.txt");