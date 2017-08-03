# Modules

Igor is made of multiple libraries and applications that form a whole ecosystem that only in a whole really is getting you productive. The core of course is the main library called Igor and it can be used independently of Igor's tools (e.g. ModelViewer) but they can be of great help to the development process.

Igor tries to depend on as few 3rd party libraries as possible because having a lot of dependencies puts you in the mercy of 3rd parties and might result in long term maintenance and support problems. Also when ever Igor depends on a 3rd party it has to be open source to minimize these potential 3rd party problems. So in general Igor would always prefer making over buying if you put it in business terms.

What does Igor depend on? Well in cases that are very common like an XML reader it would be silly to write it all over again so Igor depends e.g. on TinyXML. Or if it is not within the author's expertise like with physics Igor depends on Newton Dynamics.

And Igor has also a dependency to operating systems. Currently Igor only runs on Windows but as it did in an incarnation before Igor will support Linux again one day.

![Dependencies](https://github.com/tanzfisch/Igor/blob/gh-pages/pics/dependencies.png)

The dependency to OpenAL does currently not apply because since the last reincarnation of Igor sound support was not reintegrated yet but of course will be integral part of Igor again.

And of course the dependency to Virtual Leak Detector is optional and can be activated by using the preprocessor directive `__USE_VLD__` when building Igor, IgorAux and OMPF.

Last but not least Igor depends on stb_image. 

## Libraries Overview
### Igor

The Igor library is the core of the Igor game engine. It contains resource management (like textures, models, tasks), the scene graph which you can understand as a projection of what ever the application works with in to the engine, some input output options and at last some rudimentary support for Entities (not a ECS).

![Modules](https://github.com/tanzfisch/Igor/blob/gh-pages/pics/Modules.png)

### IgorAux

The Igor Auxiliary library contains Low level tools that are not specifically related to what a game engine would do. So for re usability reasons this kind of functionality was moved to a separate library.

### OMPF

OMPF is a library that implements import and export of Igor's own binary file format called OMPF. "OMPF" has no specific meaning other then it sounds cool. Why an own file format? Because every engine has it's own features and because of that it's own requirements to a data format. 

OMPF currently supports the following kind of data chunks:
* Group
* Transform 32bit
* External Reference
* Resource Path
* Mesh
* Material
* Emitter
* Particle System

Under following link you can find the current version of the format definition. [OMPF Documentation](https://github.com/tanzfisch/Igor/blob/master/doc/OMPF-Format.xlsx). The OMPF definition is still work in progress and there is no stable release yet.

## Applications Overview
### ModelViewer

The ModelViewer is a tool to view and manipulate model or scene data.

Current Supported formats are:
* OMPF import/export
* Wavefront OBJ import

### OBJ2OMPF

It's a command line tool to convert wavefront OBJ  files in to the OMPF format.