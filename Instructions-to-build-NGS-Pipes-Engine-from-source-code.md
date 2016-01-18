## Building the _NGSPipes engine_ component

### Requirements 

No specific tools must be installed to build the _NGSPipes engine_. The code is available at git hub repository, which can be downloaded as a zip. 

The  source code repository can also be *cloned*. In the last case, the [git version control tool](https://git-scm.com/downloads) must be installed first.

### Build commands

To build the _NGSPipes engine_ follow these steps:

* Download the zip or clone the [git repo](https://drive.google.com/drive/folders/0B05WAal0CKo3YVU1VXNxaDQ2YU0) to your local file system.
* At the repo's root directory run ``gradlew build``. This will install [Gradle](http://gradle.org/whygradle-build-automation/), if necessary, and build the three main components of the *engine*: [DSL](https://github.com/ngspipes/dsl/wiki), [Tools repository](https://github.com/ngspipes/tools/wiki) and the [Engine](https://github.com/ngspipes/engine/wiki) (both console and UI version)
* For convenience, it also possible to pack all projects into a single JAR file. Run ``gradlew oneJar`` at the repo's root directory. The file [ngsengine-1.0.jar](https://drive.google.com/drive/folders/0B05WAal0CKo3bnVxX3U3eFlObWM) was produced in this way.