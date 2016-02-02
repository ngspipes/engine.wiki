## Building the _NGSPipes engine_ component

### Requirements 

No specific tools must be installed to build the _NGSPipes engine_. The code is available at git hub repository, which can be downloaded as a zip. 

The  source code repository can also be *cloned*. In the last case, the [git version control tool](https://git-scm.com/downloads) must be installed first.

### Build commands

To build the _NGSPipes engine_ follow these steps:

* Download the zip or clone the [git repo](https://github.com/ngspipes/main) to your working directory. The following command will build all the components -- [DSL](https://github.com/ngspipes/dsl/wiki), [Tools repository](https://github.com/ngspipes/tools/wiki) and the [Engine](https://github.com/ngspipes/engine/wiki) (both console and UI version).
   * `cd main`
   * `git submodule init`
   * `git submodule update`
   * `gradlew build` (This will install [Gradle](http://gradle.org/whygradle-build-automation/), if necessary)
* To generate the `engine-1.0.zip` and `editor-1.0.zip` distributions files, run `gradlew distZip`, at `main` directory. The files will be located at the respective `build/distributions` directory.