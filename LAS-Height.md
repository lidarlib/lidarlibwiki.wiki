## LAS Height

The LAS Height function computes the height of each LAS point above the ground. This function assumes that ground points have already been identified and classified (classification == 2) so they can be identified and used to construct a ground TIN.

### Inputs

**tri** - the file path to a text file containing the points identified as ground.

**pt** - the file path to the LAS file of LiDAR points that you want to find the heights for.

**outputpt** - the file path and desired name for the output text file containing the heights above ground for the LiDAR points.

### Output

A text file with the heights above ground for LiDAR data.

### Executable Example

![LASHeight.PNG](https://bitbucket.org/repo/XXgd49n/images/706776568-LASHeight.PNG)

### Code Example

In Visual Studio:

    TestLASHeight(tri, pt, outputpt);

For example:

    TestLASHeight("D:/LIDAR_Project/TestingDatasets/Grass/000845Ground.txt", "D:/LIDAR_Project/TestingDatasets/Grass/NC_Phase1B_2001_000845.las", "D:/LIDAR_Project/TestingDatasets/Grass/000845heights.txt");