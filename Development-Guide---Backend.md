The backend is a Java Spring Boot Application and makes use of [MongoDB](https://www.mongodb.com/de/what-is-mongodb) for persistence and [Docker](https://www.docker.com/).

# Setting up your development environment

To start developing you need to install the following applications:
1. [Git](https://git-scm.com/downloads)
2. [Docker](https://docs.docker.com/v17.12/install/)
3. Java Development Kit 8+ ([Oracle](https://www.oracle.com/technetwork/java/javase/downloads/jdk8-downloads-2133151.html)or [OpenJDK](https://adoptopenjdk.net/) is recommended)
4. [Apache Maven](https://maven.apache.org/download.cgi)

It is also recommended to use one of the following IDEs:
1. [IntelliJ IDEA](https://www.jetbrains.com/idea/download) (I use the Ultimate version for better Spring support, but the free Community version should be fine)
2. [Visual Studio Code](https://code.visualstudio.com/) (I recommend reading [this guide](https://code.visualstudio.com/docs/languages/java) and installing [Spring Tools for VSCode](https://marketplace.visualstudio.com/items?itemName=Pivotal.vscode-boot-dev-pack))
3. [Eclipse](https://www.eclipse.org/downloads/packages/release/2019-03/r/eclipse-ide-java-developers) (I recommend installing [Spring Tools 4 for Eclipse](https://spring.io/tools)

Use whatever works best for you, as far as I'm concerned you can use Notepad and javac as long as you write good code :)
However since I use IntelliJ IDEA Ultimate the following explanations may not be suitable for your needs. Most of the functionality should be in the other IDEs, however if that's not the case just give me a heads up so we can complete this guide together.

Once you installed the necessary applications and the IDE of your choice it's time to set up my source code.

Use git to pull the latest version of my source code:
```
git pull https://github.com/grimsi/accservermanager.git
```
or use your IDE:

[[images/ide_clone_repo.png]]

Once you cloned the repository, open the project in your IDE. You should see a directory tree similiar to this:

[[images/backend_file_tree.png]]

We will discuss the names of the folders and the location of the files later. Let's set up our IDE so you can run and debug my application:

## Setting up Java and Maven

Since we will use Java to write this application we need to tell our IDE that it should use the correct JDK.
Go to "File" -> "Project Structure" and select "Project" on the lefthand side. If your JDK is detected correctly it should look like this:

[[images/jdk_project_settings.png]]

To test if Maven works just enter the following command into the Terminal (make sure your current working directory is the root directory of the project):

```
mvn clean install
```

This may take a while but it should finish with "BUILD SUCCESS." and create a new directory "target" in the project root directory.

## Creating Run and Debug configurations

The best way to start the application is by using a so called "Run configuration".
Create a new Run Configuration of the type "Spring Boot" and enter the following values:

Main class: `grimsi.accservermanager.backend.ACCServerManager`

Environment variables:

[[images/run_config_envvars.png]]

The important options here are "folder-path" (which you have to set to your value, not mine) and "active-profile" (you can make a second Run configuration without this property to test how the application works in a production environment)

Save this configuration. You can now start the application by selecting the Run configuration and clicking the "Start" or "Debug" button.
Setting the active Spring profile to "dev" makes the application use an embedded MongoDB instance instead of a full installation. This is very useful for developing since no values are persisted between restarts and you dont need to install MongoDB just to write code. However if you want to perform integration tests you have remove the "active-profile" parameter from the Run configuration or create a second Run configuration without this parameter.

# Source code overview

Here I want to explain where certain classes are located and how the code works in general.

_Currently under maintenance_