# Dependencies

Igor tries to depend on as few 3rd party libraries as possible but in cases that are too common to write it all over again or if it's not within the author's expertise it has to. In the following diagram you can see all the dependencies of Igor. Dependencies to the operating system are left out because it's not relevant except that Igor currently runs only on Windows. Maybe in future Linux will be supported as it was in the beginning of this engine.

![Dependencies](https://github.com/tanzfisch/Igor/blob/gh-pages/pics/dependencies.png)

The dependency to OpenAL does currently not apply because since the last reincarnation of this engine sound support was not reintegrated yet but of course will be integral part of Igor again.

And of course the dependency to Virtual Leak Detector is optional and can be activated by using the preprocessor directive __USE_VLD__ when building IgorAux.