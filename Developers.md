Guidelines for the CASSANDRA platform developers.

#Technologies

Below there is a list of technologies used in the development of the CASSANDRA platform:

* Java
* NetLogo
* Ant
* Git and github
* CI-Joe
* log4j

##Java
Programming in Java should follow **strictly** the [Java code conventions document](http://www.oracle.com/technetwork/java/codeconv-138413.html), while for writing javadoc comments one can use this [How To guide](http://www.oracle.com/technetwork/java/javase/documentation/index-137868.html).

##Tests

##Ant

Ant will be used in order to build the project. 

The project file tree is defined as (alphabetical order):

* '''root'''
    * '''bin''' (compiled binaries)
    * '''dist''' (the folder should contain the final distribution file tree ready to run the platform)
    * '''doc''' (documentation folder)
        * '''api''' (javadoc documentation)
    * '''jar''' (any jar files produced)
    * '''lib''' (required libraries)
    * '''models''' (CASSANDRA entity models)
    * '''modules''' (required modules, i.e. NetLogo)
    * '''resources''' (any resource files needed)
    * '''scripts''' (any necessary scripts for development, execution and version control)
    * '''src''' (any source files)
        * '''java''' (java source files)
        * '''nlogo''' (netlogo models)
    * '''tests''' (all unit tests)

The following targets exist: 

* build
* clean
* run
* test
* dist

##Git
The version control system of choice is Git and the repository is hosted on github.com.

###Comment Template

###Continuous Integration

##Eclipse
If you are using eclipse useful plugins to consider are:

* [FindBugs](http://findbugs.sourceforge.net/)
* [Metrics](http://metrics.sourceforge.net/)
* ...

Also in order to be in accordance with the Java Code Conventions document perform the following set-up:

> Window > Preferences > General > Editors > Text Editors

and set-up:

* Display tab width: 4
* Check insert spaces for tabs
* Show print margin
* Print margin column: 72
