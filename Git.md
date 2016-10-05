#What is git

From the official web page:

> Git is a free and open source distributed version control system designed to handle everything from small to very large projects with speed and efficiency

#Installing git client

## Linux users
Steps to install git in Ubuntu are presented. For information on installing git in another linux distribution, refer to [git documentation](https://git-scm.com/download/linux).

From a shell execute the following commands, you will need sudo privileges:

````sh
sudo apt-get install -y git
````

* Check git installation

````sh
git --version
`````
git version should be displayed.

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
