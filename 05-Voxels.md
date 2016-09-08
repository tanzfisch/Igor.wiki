# Introduction
So in the voxel example we basically learn two things. One is how to use the class iVoxelData and the other is how to write and register a model data loader that derives from iModelDataIO.

# Build
The code for this example can be found in the folder examples/05 Voxels. In a vs[ver] sub folder you will find a visual studio solution which contains example project but also all dependent projects. So you just open this one and than build and start. If everything went right you gonna see the following screen. If not please don't hesitate to contact [tanzfisch](https://github.com/tanzfisch).

![Voxel Example](https://github.com/tanzfisch/Igor/blob/gh-pages/screenshots/VoxelExample.png)

#Interaction
* click left and drag to rotate the camera around the point of interest
* press space to generate new voxel data

#Code
The most interesting part in this example happens in the method generateVoxelData(). So let's jump directly in it.