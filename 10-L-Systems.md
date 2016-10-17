# Introduction
The L-System example shows how to set up L-Systems and generate meshs from them by using the iModelDataIO interface.

# Build
The code for this example can be found in the folder examples/10 L-Systems. In a vs[ver] sub folder you will find a visual studio solution which contains example project but also all dependent projects. So you just open this one and than build and start. If everything went right you gonna see the following screen. If not please don't hesitate to contact [tanzfisch](https://github.com/tanzfisch).

![L-System Example](https://github.com/tanzfisch/Igor/blob/gh-pages/screenshots/L-Systems.png)

#Interaction
* Press **Left Mouse Button** and drag to rotate the camera position around center of interest.
* Use **Mouse Wheel** to zoom in and out
* Press **Space** to regenerate plants

#Code
All the meat about how to use the iLSystem class is in the methods initStyle1, initStyle2 and initStyle3. We will only have a closer look at one of them because they are mostly the same except for the values ins use.

The first line is a typical replacement rule F will be remove with FF.

    _lSystem.addRule('F', "FF");

TODO