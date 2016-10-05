#Installing Java JDK
There are two versions of Java JDK that could be installed. One is OpenJDK version and the other is the Oracle version. For production use, the latter is recommended.

## Linux users
Steps to install Oracle Java JDK in Ubuntu are presented. For information on installing Java JDK in another linux distribution, refer to Oracle Java Documentation.

From a shell execute the following commands, you will need sudo privileges:

* Prepare repositories and update sources
````sh
sudo apt-get install python-software-properties
sudo add-apt-repository ppa:webupd8team/java
sudo apt-get update
````

* Install Java JDK (version 8 is recommended, you can choose a different version)
````sh
sudo apt-get install oracle-java8-installer
````

* Check Java installation

````sh
java -version
`````
Java version should be displayed.

## Windows users

1. Go to the Java [downloads page](http://www.oracle.com/technetwork/java/javase/downloads/index.html) and download the JDK installer (.exe) for your OS architecture and version
2. Once downloaded open the installer and follow the setup wizard using default options. You will need administrator privileges.

Java JDK is installed by default at C:/Program Files/Java (a folder exists for each JDK version). Environment variables are configured by default so you can use Java JDK from anywhere.

### Check java installation

Open console or a command line prompt and write the following command

````sh
java -version
````
Java version should be displayed.
