# NGSPipes engine

The _NGSPipes engine_ starts with a pipeline description and transform it into a sequence of calls to the designated tools. After this, _NGSPipes engine_ automatically configures and executes each tool in isolation from the remaining system environment (using a dedicated virtual machine).

The _NGSPipes engine_ is available in two flavors: a command line user interface (CUI) and a graphic user interface (GUI). The first is ideal to use when running on remote servers (either physical or deployed as virtual machines in the cloud). The second one is to be used in systems where a graphical display is available.

The following sections show how to run the engine. To build from source code please follow these [instructions](https://github.com/ngspipes/engine/wiki/Instructions-to-build-NGS-Pipes-Engine-from-source-code).

## Index

1. [Requirements to run the NGSPipes Engine](#requirements)

1. [Install NGSPipes Engine](#install)

1. [Run the NGSPipes Engine](#engine)

   1. [Command line tool](#console)

   1. [Use case](#usecase)

   1. [User Interface tool](#ui)

##  <a name="requirements"></a>1. Requirements to run the NGSPipes Engine

The machine where _NGSPipe engine_ is to be executed needs the following tools:

* Java 8 Development Kit (http://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html).
* VirtualBox version >= 5.0 (https://www.virtualbox.org/wiki/Downloads). NOTE: Ensure the command `VBoxManage` can be found by the *command line* of your operating system

##  <a name="install"></a>2. Install NGSPipes Engine

The _NGSPipes engine_ is made of a regular Java application and a VirtualBox's compliant image (also known as _executor_). To deploy this in your system:

1. Download [engine-1.0-zip](http://link.inesc-id.pt/pipes/engine-1.0.zip) from our file server and uncompress to a working directory (`WD`)
1. download the _executor_ image from [here](http://link.inesc-id.pt/pipes/NGSPipesEngineExecutor.zip) and uncompress to your work directory (`WD`)
1. follow the instructions bellow to either run in a system in a [text console](#console) or with a [graphical interface](#ui).

##  <a name="engine"></a>3. Run the NGSPipes Engine

The engine is provider as a console application or a graphical user interface application.

### <a name="engine"></a>Engine command line tool

This is a regular Java application packed as a JAR file. To run, use the following command line at the working directory (`WD`):

#### Windows:

``engine-1.0\bin\engine.bat <mandatory arguments> [<optional arguments>]``

#### OSX/Linux

``engine-1.0/bin/engine <mandatory arguments> [<optional arguments>]``

The command line tool has the following mandatory parameters :

`-pipes` <arg>      Relative ou absolute path of the pipeline description (mandatory). This file must be a .pipes extension file, where the pipeline is written using the NGSPipes language.

`-in` <arg>         Absolute path at the user machine where the input data files are located (mandatory).

`-out` <arg>        Absolute path at the user machine where the output data file will be placed (mandatory).

The command line tool has the following *optional* parameters :

 `-cpus` <arg>       Assigned cores. Default is 1 cpu.

 `-mem` <arg>        Assigned memory (in Gigabytes). If not present, the number of gigabytes allocated to the engine will be inferred by analyzing the tools in the pipeline.  

 `-from` <arg>       Initial pipeline step. If not present, the first step will be executed.

 `-to` <arg>         Final pipeline step. If not present, the pipeline will execute all the steps.

 `-executor` <arg>   Executor image name. If not present, uses the image located at WD/NGSPipesEngineExecutor.

#### Example

*Windows*

```e:\work\engine-1.0\bin\engine.bat -in e:\work\research\inputs -out e:\work\research\outputs -pipes e:\work\research\pipeline.pipes```

*OSX/Linux*

```$engine-1.0/bin/engine -in /Users/username/WorkingDirectory/Inputs/ -out /Users/username/WorkingDirectory/Outputs -pipes /Users/username/WorkingDirectory/pipeline.pipes```

###  <a name="ui"></a> Engine GUI

The GUI version of the _NGSPipes Engine_ allows the same operations but using a graphical interface. When installed at a working directory (`WD`), the tool can be executed in the file explorer of your operating system:

#### Windows

``WD/engine-1.0\bin\engine-ui.bat``

#### OSX/Linux

``WD/engine-1.0/bin/engine-ui``

The following image shows a screenshot of the main windows and a short description of each button. 

[[screen-main.png]]

There are two main tabs: **Recent pipelines** and **Engines**. The **Recent pipelines** tab lists the last pipelines loaded by the application. It also allows the [configuration](#config) of parameters for a selected pipeline. The **Engines** tab shows the previously used instances. In each engine, different tools can already be installed. The user can choose which instance to execute based on his knowledge of the pipeline.

#### Load pipeline

When loading a pipeline the user chooses the file with the pipeline description, the directory at the user's computer where the results are to be written and the path from where the data is to be loaded. The user can also choose which engine instance to use.

[[screen-load.png]]

#### <a name="config"></a>Configure pipeline

When a pipeline description in already loaded by the UI, several execution parameters can be changed: paths, engine instance, memory and number of cores.

[[screen-config.png]]

#### <a name="execute"></a>Execute pipeline

When an engine instance is selected and the "Run Pipeline" button is pressed, the UI will show the following window, where output information regarding the execution steps are presented.

[[screen-execute.png]]

###  <a name="usecase"></a> Use case



##  Appendix: Libraries dependencies

The _NGSPipes engine_ is dependent of the following libraries:

* JSON (JSON-java)[http://www.json.org/java/index.html]
* ANTLR - ANother Tool for Language Recognition (ANTLR-complete)[http://www.antlr.org/download.html]