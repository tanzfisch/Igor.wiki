# Introduction
In this very first example is explained how to get Igor up and running for the first time. Where to get it and what is minimum needed to start loop a bit and end an application using Igor. 

# Where to get it
Currently there is no installers for download so please get a source copy from
https://github.com/tanzfisch/Igor.git


# Build
The code for this example can be found in the folder examples/FirstSteps. In a vs[ver] subfolder you will find a visual studio solution which contains example project but also all dependent projects. So you just open this one.

Build and start. I everything went right you gonna see the following screen. If not please don't hasitate to contact [tanzfisch](https://github.com/tanzfisch).
![FirstSteps](https://github.com/tanzfisch/Igor/blob/gh-pages/screenshots/FirstSteps.png)

## Main
So what is it doing. Let's open main.cpp first.

`#include "FirstSteps.h"

#include <Igor.h>
using namespace Igor;

int main(void)
{
    /*! call this before you call anything else of Igor
    */
	Igor::startup();

    // create and run first steps class
    FirstSteps* firstSteps = new FirstSteps();
    firstSteps->run();
	delete firstSteps;

    /*! call this after you are done with using Igor
    */
    Igor::shutdown();

	return 0;
}`

Besides including Igor.h you might notice only two Igor related commands are called. Igor::startup and Igor::shutdown.
It is important that all other calls to Igor are made between those calls. Or in other words the very first thing to call from Igor is startup and the very last to call is shutdown.

Igor's startup is not doing much more then initializing the console and reading a configuration file if available but shutdown is doing a lot of cleanup and checking to give you a report e.g. about not release resources.

## FirstSteps class

The class called FirstSteps is what we are going to have a look next. It is just personal flavor to put everything in that class you can also directly start making calls to Igor.





TODO