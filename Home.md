# Welcome to the GPU-Enabled High-Performance LiDAR Data Processing Toolset

The GPU-Enabled High-Performance LiDAR Data Processing Toolset uses parallel computing methods to implement various LiDAR data processing functions. This toolset uses CUDA-enabled NVIDIA GPUs to accelerate the processing of LiDAR datasets for scientific research. 

## Overview of the Library

A user has two options to use the GPU-Enabled High-Performance LiDAR Data Processing Toolset: 1) the executable files 2) view the code of the library. For users who simply want to use the library to manipulate LiDAR data and derived products, simply downloading the executable files is sufficient. For more information regarding how to download and install the toolset please see the [Windows](https://bitbucket.org/Geography/gpulidarproj/wiki/Windows%20Installation%20Guide) and [Linux](https://bitbucket.org/Geography/gpulidarproj/wiki/Linux%20Installation%20Guide) Installation Guides. 

If you are uncertain how to run the functions from the executable files see the [How to Run GPU LiDAR Functions from Executables in Windows](https://bitbucket.org/Geography/gpulidarproj/wiki/How%20to%20Run%20the%20GPU%20LiDAR%20Functions%20from%20Executable%20Files%20in%20Windows) or "[How to Run GPU LiDAR Functions in Linux](https://bitbucket.org/Geography/gpulidarproj/wiki/How%20to%20Run%20the%20GPU%20LiDAR%20Functions%20in%20Linux)" pages. 

For users who wish to access the code of the toolset, one must download and configure the library in Visual Studio (following the [Configuration Guide](https://bitbucket.org/Geography/gpulidarproj/wiki/Visual%20Studio%20Configuration%20Guide)) or use the provided AWS image.

## System Requirements

This toolset requires a Windows machine with either Windows 7, 8, or 10 or Linux with an NVIDIA GPU (either single or multiple GPUs can be used). This project requires additional libraries, please download the following libraries:

+ [Boost v. 1.65.1](http://www.boost.org/users/download/)
+ [LasTools](https://rapidlasso.com/lastools/)
+ [GDAL v. 2.2.1](http://www.gdal.org)
+ [CUDA Libraries](https://developer.nvidia.com/cuda-toolkit)
+ [PROJ4](http://download.osgeo.org/proj/proj-4.9.3.tar.gz)
+ [LibTif v. 4.0.7](http://download.osgeo.org/libtiff/)
+ [GeoTiff v. 1.4.2](http://download.osgeo.org/geotiff/libgeotiff/libgeotiff-1.4.2.zip)
+ [Liblas](https://www.liblas.org/compilation.html)

For more detailed information regarding the download and setup of the library please see the [Configuration Guide](https://bitbucket.org/Geography/gpulidarproj/wiki/Visual%20Studio%20Configuration%20Guide). For more information on how to run a tool from an executable file in Windows please see the "[How to Run the GPU LiDAR Functions from Executable Files in Windows](https://bitbucket.org/Geography/gpulidarproj/wiki/How%20to%20Run%20the%20GPU%20LiDAR%20Functions%20from%20Executable%20Files%20in%20Windowss)" or "[How to Run GPU LiDAR Functions in Linux](https://bitbucket.org/Geography/gpulidarproj/wiki/How%20to%20Run%20the%20GPU%20LiDAR%20Functions%20in%20Linux)" pages. 

## Included Functions

The following functions are included in the library. For more information regarding the tools see the detailed documentation for each function.

- [LAS Clip](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Clip)
- [LAS2Grid](https://github.com/lidarlib/gpulidarproj/wiki/LAS2Grid)
- [LAS Grid Contour](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Grid-Contour)
- [LAS Density](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Density)
- [LAS Duplicate](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Duplicate)
- [LAS Ground](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Ground)
- [LAS Height](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Height)
- [LAS Slope/Aspect](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Slope-Aspect)
- [LAS Statistics](https://github.com/lidarlib/gpulidarproj/wiki/LAS-Statistics)
- [LAS2TIN](https://github.com/lidarlib/gpulidarproj/wiki/LAS2TIN) . The triangulation function is based on the core function [gdel3D ](http://www.comp.nus.edu.sg/~tants/gdel3d.html).

## Contributors

Developed by a team at the University of Denver from the [Department of Geography and the Environment](https://www.du.edu/nsm/departments/geography/index.html) and the [Department of Computer Science](https://ritchieschool.du.edu/). 

- Dr. Jing Li, Department of Geography and the Environment, University of Denver, 
  developed all functions except the TIN and Contour functions. 
- Laura Atkinson, Department of Geography and the Environment, University of Denver, 
  integrated the TIN function. 
- You Xu, Department of Computer Science, University of Denver, developed the contour function.
- Hailey Macrander, Department of Geography and the Environment, University of Denver, tested
  the functions and prepared documentation.
- Tabris Thomas, Department of Computer Science, University of Denver, configured the 
  subprojects.
- Dr. Mario Lopez, Department of Computer Science, University of Denver, provided guidance
  and consulted on the project.

## Contributing and Seeking Help
To contribute to the toolset, report an issue, or seek support please contact:
Dr. Jing Li, Department of Geography and the Environment, University of Denver: Jing.Li145@du.edu 

## License ##
We are currently applying for a license through the university. 

## Funding/Appreciation

This material is based upon work supported by the U.S. Geological Survey under Grant/Cooperative Agreement No. G16AC00152. 

Thank you to NVIDIA for a hardware donation and Amazon Web Services for offering cloud credits.

## The views and conclusions contained in this document are those of the authors and should not be interpreted as representing the opinions or policies of the U.S. Geological Survey. Mention of trade names or commercial products does not constitute their endorsement by the U.S. Geological Survey.

