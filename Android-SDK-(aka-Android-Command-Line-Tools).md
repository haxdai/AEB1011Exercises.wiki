# What is Android SDK
The Android SDK provides API libraries and developer tools necessary to build, test, and debug mobile apps for Android OS. Android SDK can be used in several IDEs for App development, such as Eclipse or Android Studio.

#Installing Android SDK

1. Go to the Android studio [downloads page](https://developer.android.com/studio/index.html) and scroll down to _Get just the command line tools_ section. Select and download the package for your operating system (android-sdk-windows.zip or android-sdk-linux.tgz)
2. You will be required to accept terms and conditions.
3. Once downloaded extract the package to a safe location.

### Set environment variables
In order to use the Android SDK tools from anywhere, you must include the installation folder path to your environment variables, as well as references to _tools_ and _platform-tools_ subfolders.

#### For Windows users
1. Go to Control Panel -> System -> Advanced System Settings -> Environment variables
2. Click New
3. Set new variable name to ANDROID_HOME and value to the path where you extracted Android SDK
4. Click OK
5. Select PATH from the variables list and click edit
6. Add two new entries with values <code>%ANDROID_HOME%\tools</code> and <code>%ANDROID_HOME%\platform-tools</code>

#### For linux users
Update your bashrc file to include the corresponding variables.