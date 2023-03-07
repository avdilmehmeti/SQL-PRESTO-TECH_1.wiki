### Table of Contents:
1. [Ubuntu](#ubuntu)
1. [Java](#java)


# Ubuntu

We need to create an Ubuntu virtual machine. 

The recommended ubuntu version is 20.04

# Java

To install this version, first update the package index:

```bash
sudo apt update
```

Next, check if Java is already installed:

```bash
java -version
```

Execute the following command to install the default Java Runtime Environment (JRE), which will install the JRE from OpenJDK 11:

```bash
sudo apt install default-jre
```

Verify the installation with:

```bash
java -version
```

You may need the Java Development Kit (JDK) in addition to the JRE in order to compile and run some specific Java-based software. To install the JDK, execute the following command, which will also install the JRE:

```bash
sudo apt install default-jdk
```

Verify that the JDK is installed by checking the version of javac, the Java compiler:

```bash
javac -version
```

Many programs written using Java use the `JAVA_HOME` environment variable to determine the Java installation location. To set this environment variable, first determine where Java is installed. Use the `update-alternatives` command:

```bash
sudo update-alternatives --config java
```

Copy the path from your preferred installation. Then open `/etc/environment`
 using `nano` or your favorite text editor:

```bash
sudo nano /etc/environment
```

At the end of this file, add the following line, making sure to replace the highlighted path with your own copied path, but **do not** include the `bin/`portion of the path:

```bash
JAVA_HOME="/usr/lib/jvm/java-11-openjdk-amd64"
```

Modifying this file will set the `JAVA_HOME` path for all users on your system. Save the file and exit the editor. Now reload this file to apply the changes to your current session:

```bash
source /etc/environment
```

Verify that the environment variable is set:

```bash
echo $JAVA_HOME
```

You’ll see the path you just set.

