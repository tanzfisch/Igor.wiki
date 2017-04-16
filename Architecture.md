# Dependencies

Igor tries to depend on as few 3rd party libraries as possible but in cases that are too common to write it all over again or if it's not within the author's expertise it has to. In the following diagram you can see all the dependencies of Igor. Dependencies to the operating system are left out because it's not relevant except that Igor currently runs only on Windows. Maybe in future Linux will be supported as it was in the beginning of this engine.

![Dependencies](https://github.com/tanzfisch/Igor/blob/gh-pages/pics/dependencies.png)

The dependency to OpenAL does currently not apply because since the last reincarnation of this engine sound support was not reintegrated yet but of course will be integral part of Igor again.

And of course the dependency to Virtual Leak Detector is optional and can be activated by using the preprocessor directive __USE_VLD__ when building IgorAux.

## Libraries
### Igor

The Igor library is the core of the Igor game engine. It contains resource management (like textures, models, tasks), the scene graph which you can understand as a projection of what ever the application works with in to the engine, some input output options and at last some rudimentary support for Entities (not a ECS).

![Modules](https://github.com/tanzfisch/Igor/blob/gh-pages/pics/Modules.png)

### IgorAux

The Igor Auxiliary library contains Low level tools that are not specifically related to what a game engine would do. So for re usability reasons this kind of functionality was moved to a separate library.

### OMPF

OMPF is a library that implements import and export of Igor's own binary file format called OMPF. "OMPF" has no specific meaning other then it sounds cool. Why an own file format? Because every engine has it's own features and because of that it's own requirements to a data format. 

OMPF currently supports the following kind of data chunks:
* Group Node
* Transform Node
* External Reference
* Resource Paths
* Meshs
* Materials
* Emitter
* Particle System
* Switch Node (planned)
* LOD Switch Node (planned)
* LOD Trigger Node (planned)
* Physics Collision (planned)
* Physics Body (planned)
* Physics Joints (planned)
* Transform Node 64bit (planned)

Under following link you can find the current version of the format definition. ![OMPF Documentation](https://github.com/tanzfisch/Igor/blob/master/doc/OMPF-Format.xlsx). The OMPF definition is still work in progress and there is no stable release yet.

## Applications
### ModelViewer

The ModelViewer is a tool to view and manipulate model or scene data.

Current Supported formats are:
* OMPF import/export
* Wavefront OBJ import

### OBJ2OMPF