#What is node

From the official webpage:

>Node.js® is a JavaScript runtime built on Chrome's V8 JavaScript engine. Node.js uses an event-driven, non-blocking I/O model that makes it lightweight and efficient. Node.js' package ecosystem, npm, is the largest ecosystem of open source libraries in the world

#Installing node js

## Linux users
Steps to install nodejs v4.x in Ubuntu are presented. For information on installing node in another linux distribution, refer to [node documentation](https://nodejs.org/en/download/package-manager/#debian-and-ubuntu-based-linux-distributions).

From a shell execute the following commands, you will need sudo privileges:

* Install build tools

````sh
sudo apt-get install -y build-essential
````

* Add sources list and install nodejs

````sh
curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
sudo apt-get install -y nodejs
````

* Check node installation

````sh
node --version
`````
Node version should be displayed.

## Windows users

1. Go to the node js [downloads page](https://nodejs.org/en/download/) and download the installer (.msi) for your OS architecture and version
2. Once downloaded open the installer and follow the setup wizard. You will need administrator privileges.

Node is installed by default at C:/Program Files/nodejs

### Set environment variables
In order to use node from anywhere, you must include the installation folder path to your environment variables.

1. Go to Control Panel -> System -> Advanced System Settings -> Environment variables
2. Select PATH and click edit
3. Add an entry to the node install folder

### Check node installation

Open console or a command line prompt and write the following command

````sh
node --version
````
Node version should be displayed.
