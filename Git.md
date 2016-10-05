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

1. Go to the git [downloads page](https://git-scm.com/download/win) and download the installer (.exe) for your OS architecture and version
2. Once downloaded open the installer and follow the setup wizard using default options. You will need administrator privileges.

Git is installed by default at C:/Program Files/Git. Environment variables are configured by default so you can use git from anywhere.

### Check git installation

Open console or a command line prompt and write the following command

````sh
git --version
````
git version should be displayed.
