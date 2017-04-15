# Overview / Dependencies

Igor tries to depend on as few 3rd party libraries as possible but in cases that are too common to write it all over again or if it's not within the author's expertise it has to. In the following diagram you can see all the dependencies of Igor. Dependencies to the operating system are left out because it's not relevant except that Igor currently runs only on Windows. Maybe in future Linux will be supported as it was in the beginning of this engine.

![Dependencies](https://github.com/tanzfisch/Igor/blob/gh-pages/pics/dependencies.png)

The dependency to OpenAL does currently not apply because since the last reincarnation of this engine sound support was not reintegrated yet but of course will be integral part of Igor again.

And of course the dependency to Virtual Leak Detector is optional and can be activated by using the preprocessor directive __USE_VLD__ when building IgorAux.

## Igor

The Igor library is the core of Igor it ...

## IgorAux

The Igor Auxiliary library contains Low level tools that are not specifically related to what a game engine would do. So for re usability reasons this kind of functionality was moved to a separate library.

## OMPF

OMPF is a library that implements import and export of Igor's own binary file format called OMPF. "OMPF" has no specific meaning other then it sounds cool. Why an own file format? Because every engine has it's own features and because of that it's own requirements to a data format.

## ModelViewer
## OBJ2OMPF