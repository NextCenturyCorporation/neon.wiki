## Languages ##
Neon provides a Javascript API, which is the simplest way to connect your software to the Neon server. 

Alternatively, Neon provides web endpoints, so you can execute queries with any languages capable of making HTTP GET and POST requests.

## External Dependencies ##
You need to download and install the following dependencies to build and/or run Neon.

#### Java JDK ####
Neon is a Java application and therefore requires Java JDK. Java version 7 is required.
 * Download [Java JDK 7][2]

#### Git ####
The Neon source code is hosted on GitHub. In order to download the code from the [Neon repository][3], download Git and following the instruction for [cloning an existing repository][4]. 
 * Download [Git][5]

#### Gradle ####
Neon uses Gradle 1.x as its build system. We recommend that you use the Gradle wrapper, `./gradlew ` when building and working with Neon to avoid version conflicts and so you do not have to download and install Gradle yourself. Instructions for building Neon using the Gradle wrapper are found in the [[Building Neon|Build Instructions#building-neon]] section.

#### Node.js/npm ####
Node.js and npm are used to build the Neon JavaScript code. The simplest way to install Node.js and npm is to [download the latest version][6] and then run the following commands:
<br> 

         cd /usr/local
         tar --strip-components 1 -xzf /path/to/node-download.tar.gz

You may need to run as sudo if you do not have permission to write to directories in **/usr/local**.

Alternatively, you can install Node.js from the package manager as described on the [Node.js wiki][7] and install npm by running
<br>

        curl https://www.npmjs.org/install.sh | sudo sh


#### Mongo Database ####
Neon supports Mongo and Shark database systems. We recommend first time users download Mongo and configure Neon to use this database. Mongo provides excellent documentation for its product including installation instructions in the [Mongo DB manual][8].
 * Download [Mongo][9] (version 2.4 or later)

**Shark Database \(optional)**
<br>Neon also supports Shark database systems. Installation instructions for the Shark database are found [here](https://github.com/amplab/shark/wiki).
<br>Download [Shark](https://github.com/amplab/shark/releases)

**Tomcat**
<br>For production environments, we recommend running Neon inside a Tomcat web server. Tomcat is not required to build Neon, but you should download it to run the application. Instructions for running Neon inside of Tomcat are found on the [Deploying Neon](https://github.com/NextCenturyCorporation/neon/wiki/Deploying-Neon) page. 
<br>Download [Tomcat](http://tomcat.apache.org/download-70.cgi) (version 7.0 or later)

**Supported Browsers**
<br>Neon has been tested in Firefox and Chrome browsers.