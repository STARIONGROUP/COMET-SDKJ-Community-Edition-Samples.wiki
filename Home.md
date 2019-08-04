# How to run the sample application

To be able to run the sample application it is required to have Java 11 or higher installed on your computer. This application will work fine with both - OpenJDK and OracleJDK.

If you would like to use OracleJDK then please download it from [here](https://www.oracle.com/technetwork/java/javase/downloads/jdk11-downloads-5066655.html) for your OS. Our primary focus here is to install and use OpenJDK, because it is completely free and requires no registration. To have OpenJDK installed on your computer please follow next steps:

1. The most preferable way to download OpenJDK for your OS is from [here](https://adoptopenjdk.net/releases.html). Also it is possible to download OpenJDK 12 from [here](https://jdk.java.net/12/) or OpenJDK 11 from [here](https://jdk.java.net/archive/). Please choose what is more suitable for you.
1. Install OpenJDK on your computer:
### Windows
#### Windows installer
Just double click on the installer and follow the process. Please include "Set JAVA_HOME variable" feature to be installed, otherwise it will be necessary to supply a full path to Java executable. Once the installation process is finished check the result by executing the command `java -version` in Command Prompt and if the process was successful then you should observe something like this:

    openjdk version "11.0.4" 2019-07-16
    OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.4+11)
    OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.4+11, mixed mode)

Congratulations! You have Java installed.

To change/repair/remove installed Java please use the same installer.

#### Zip archived build
1. Extract the zip file into a folder, e.g. C:\Program Files\Java\ and it will create a jdk-11 folder (where the bin folder is a direct sub-folder). You may need Administrator privileges to extract the zip file to this location.
2. Set a PATH:
- Select Control Panel and then System.
- Click Advanced and then Environment Variables.
- Add the location of the bin folder of the JDK installation to the PATH variable in System Variables.
- The following is a typical value for the PATH variable: `C:\WINDOWS\system32;C:\WINDOWS;"C:\Program Files\Java\jdk-11\bin"`
3. Set JAVA_HOME:
- Under System Variables, click New.
- Enter the variable name as JAVA_HOME.
- Enter the variable value as the installation path of the JDK (without the bin sub-folder).
- Click OK.
- Click Apply Changes.

To see if it worked, open up the Command Prompt and execute `java -version` and see if it prints something like this:

    openjdk version "11.0.4" 2019-07-16
    OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.4+11)
    OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.4+11, mixed mode)

Congratulations! You have Java installed.

If you want to uninstall - just undo the above steps.

**Note:** You can also point JAVA_HOME to the folder of your JDK installations and then set the PATH variable to %JAVA_HOME%\bin. So when you want to change the JDK you change only the JAVA_HOME variable and leave PATH as it is.

### Running sample application
#### Windows
Open up the Command Prompt and execute the command:

    java -jar <path_to_the_jar_file>

    For instance:
    java -jar ./cdp4sdkj-sample-0.1.0-jar-with-dependencies.jar

The application should be up and running.
