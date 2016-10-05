# What is Cordova

From the official Web page:

>Apache Cordova is an open-source mobile development framework. It allows you to use standard web technologies - HTML5, CSS3, and JavaScript for cross-platform development. Applications execute within wrappers targeted to each platform, and rely on standards-compliant API bindings to access each device's capabilities such as sensors, data, network status, etc

#Installing Apache Cordova

You must have nodejs properly installed and configured because npm (node package manager) is used to install cordova. Should you need to install nodejs refer to the wiki page on how to do it.

Type the following command in a shell (for Windows users, console or command prompt)
````sh
sudo npm install -g cordova
````

If you are a Windows user, drop the sudo prefix. npm should resolve cordova dependencies and install it.

## Check cordova installation

Type the following command in a shell (for Windows users, console or command prompt)

````sh
cordova -version
````

Apache Cordova version should be displayed