The installation is a bit complicated currently until I manage to move the backend inside its own container.
Until then you have to install the dependencies yourself.

1. Install [Java Runtime Environment 8](https://www.oracle.com/technetwork/java/javase/downloads/jre8-downloads-2133155.html) or newer
2. Install [MongoDB](https://docs.mongodb.com/manual/installation/#tutorials)
3. Set the configuration options in the "application.properties" file according to your needs
4. [Set up the folder which contains all the server executables the backend will support](https://github.com/grimsi/accservermanager-backend/wiki/Set-up-the-server-executable-folder)
5. Start the backend with the following command: `java -jar <path-to-backend>\backend-<version>.jar`

The backend should now be up and running!