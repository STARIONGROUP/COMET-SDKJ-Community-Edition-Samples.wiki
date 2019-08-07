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

### Linux
#### Zip archived build (hard way)
1. Download the latest JDK from the official site. **NOTE:** Please specify your exact jdk version in the following instruction. Version 11 is used as an example.
2. Open the terminal and enter the following command:

       sudo mkdir /usr/lib/jvm

If the /usr/lib/jvm folder does not exist, this command will create the directory. If you already have this folder, you can ignore this step and move to the next step.
3. Enter the following command to change the directory:

       cd /usr/lib/jvm

4. Extract the `<jdk>.tar.gz` file in that directory using this command:

       sudo tar -xvzf ~/Downloads/<jdk>.tar.gz

According to this command, the JDK filename is `<jdk>.tar.gz` and which is located in the ~/Downloads folder. If your downloaded file is in any other location, change the command according to your path.

5. Enter the following command to open the environment variables file:

       sudo nano /etc/environment

According to your personal preference, you can choose any text editors instead of nano.

6. In the opened file, add the following bin folder to the existing PATH variable:

       /usr/lib/jvm/jdk-11/bin

The PATH variables must be separated by semicolon.

Add the following environment variables at the end of the file:

       JAVA_HOME="/usr/lib/jvm/jdk-11"

The environment file before the modification:

       PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games"

The environment file after the modification:

       PATH="/usr/local/sbin:/usr/local/bin:/usr/sbin:/usr/bin:/sbin:/bin:/usr/games:/usr/local/games:/usr/lib/jvm/jdk-11/bin"
       JAVA_HOME="/usr/lib/jvm/jdk-11"

Save the changes and close nano.

7. Enter the following commands to inform the Ubuntu about the Java's location. Depending on your JDK version, the paths can be different:

       sudo update-alternatives --install "/usr/bin/java" "java" "/usr/lib/jvm/jdk-11/bin/java" 0
       sudo update-alternatives --install "/usr/bin/javac" "javac" "/usr/lib/jvm/jdk-11/bin/javac" 0
       sudo update-alternatives --set java /usr/lib/jvm/jdk-11/bin/java
       sudo update-alternatives --set javac /usr/lib/jvm/jdk-11/bin/javac

8. To verify the setup enter the following commands and make sure that they print the location of java and javac as you have provided in the previous step:

       update-alternatives --list java
       update-alternatives --list javac

9. Restart the computer (or just log-out and login) and open the terminal again.

10. Enter the following command:

        java -version

If you get the installed Java version as the output, you have successfully installed the Oracle JDK in your system.

#### From a repository (easy way)
Some distributions of Linux might have much easier way to install JDK through a repository. Please look for it by yourself for your preferable distribution. One of the ways is to use a prepared script that is able to perform all manual operations for you. Please take a look for [this](https://github.com/jhenriquez418/linux-java-jdk-installer).

### MacOS
#### Installer
Just double click on the installer and follow the process. Once the installation process is finished check the result by executing the command `java -version` in Terminal and if the process was successful then you should observe something like this:

    openjdk version "11.0.4" 2019-07-16
    OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.4+11)
    OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.4+11, mixed mode)

Congratulations! You have Java installed.

#### Zip archived build
Extract the archive by double clicking on the file or, assuming it is in your Downloads folder, write this in your Terminal:

       cd ~/Downloads
       tar xf <jdk>.tar.gz

**NOTE:** Please specify your exact jdk version in the following instruction. Version 11 is used as an example. Next step, is to move the extracted folder to a place where macOS searches for Java JDK:

      sudo mv <jdk>.jdk /Library/Java/JavaVirtualMachines/

Now, check if you’ve successfully installed the JDK with:

       java -version

You should observe something like this:

    openjdk version "11.0.4" 2019-07-16
    OpenJDK Runtime Environment AdoptOpenJDK (build 11.0.4+11)
    OpenJDK 64-Bit Server VM AdoptOpenJDK (build 11.0.4+11, mixed mode)

Congratulations! You have Java installed.

### Running sample application
Open up the Command Prompt/Terminal and execute the command:

    java -jar <path_to_the_jar_file>

    For instance:
    java -jar ./cdp4sdkj-sample-0.1.0-jar-with-dependencies.jar

The application should be up and running.
