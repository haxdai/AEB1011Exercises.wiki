# What is Ant

From the official Web page:

>Apache Ant is a Java library and command-line tool whose mission is to drive processes described in build files as targets and extension points dependent upon each other. The main known usage of Ant is the build of Java applications. Ant supplies a number of built-in tasks allowing to compile, assemble, test and run Java applications. Ant can also be used effectively to build non Java applications, for instance C or C++ applications. More generally, Ant can be used to pilot any type of process which can be described in terms of targets and tasks.

#Installing Apache Ant

## Linux users
Steps to install Ant in Ubuntu are presented. For information on installing Ant in another linux distribution, refer to Apache Ant documentation.

From a shell execute the following commands, you will need sudo privileges:

````sh
sudo apt-get install -y ant
````

* Check ant installation

````sh
ant -version
`````
Ant version should be displayed.

## Windows users

1. Go to the Ant [downloads page](http://ant.apache.org/bindownload.cgi) and download the package for the binary distribution (apache-ant-XXX-bin.zip or apache-ant-XXX-bin.tar.gz)
2. Once downloaded extract the package to a safe location (i.e. C:\ant).

### Set environment variables
In order to use Ant from anywhere, you must include the installation folder path to your environment variables.

1. Go to Control Panel -> System -> Advanced System Settings -> Environment variables
2. Select PATH and click edit
3. Add an entry to the Ant bin folder (i.e. C:\ant\bin)

### Check Ant installation

Open console or a command line prompt and write the following command

````sh
ant -version
````
Ant version should be displayed.
