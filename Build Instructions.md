## Purpose ##
The following build instructions are designed to help you build the Neon application WAR file from the source code. If you have already built Neon or have downloaded a copy of the **neon.war** file from [the Neon site][1], proceed to the [[Deploying Neon]] for instructions on running Neon in a web server (e.g., Jetty or Tomcat). 

    The build instructions assume the developer is running on a Linux operating system.

## External Dependencies ##
You need to download and install the following dependencies to build and/or run Neon.

#### Java JDK ####
Neon is a Java application and therefore requires Java JDK. Java version 7 is required.
 * Download [Java JDK 7][2]

#### Git ####
The Neon source code is hosted on GitHub. In order to download the code from the [Neon repository][3], download Git and following the instruction for [cloning an existing repository][4]. 
 * Download [Git][5]

#### Gradle ####
Neon uses Gradle as its build system. We recommend that you use the Gradle wrapper, ` gradlew ` when building and working with Neon to avoid version conflicts and so you do not have to download and install Gradle yourself. Instructions for building Neon using the Gradle wrapper are found in the [[Building Neon|Build Instructions#building-neon]] section.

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

##Initial Setup##
Prior to building Neon from source, create a **gradle.properties** file and configure it to your Mongo and/or Shark databases. Place this file in the top level NEON directory or in your user home directory. See the [gradle.properties.sample](https://github.com/NextCenturyCorporation/neon/blob/master/gradle.properties.sample) for example file configurations. For more information on **gradle.properies**, see the [Gradle docs](http://www.gradle.org/docs/current/userguide/tutorial_this_and_that.html).

Use the following steps to create and configure the **gradle.properties** file:

1. Open a terminal and `cd` into the Neon project directory.
2. Copy [gradle.properties.sample](https://github.com/NextCenturyCorporation/neon/blob/master/gradle.properties.sample) to **gradle.properties** using the following command:
  <br>

         cp gradle.properties.sample gradle.properties

    
    *Alternatively*: Instead of creating the **gradle.properties** file, configure the **GRADLE_OPTS** environment variable
  
	     GRADLE_OPTS=-Xmx1024M -XX:MaxPermSize=512M -Dorg.gradle.daemon=true 

    and pass the additional Neon properties in using the `-P` flag (when running Gradle). For example:

         gradlew jettyRun -Pmongo.hosts=localhost

3. Customize the **gradle.properties** file with your system details. You may delete any properties you are not using. For example, delete the Tomcat deploy properties if you are not deploying to Tomcat. Configurable properties in the **gradle.properties** include:
	
	- **NEON_SERVER** - Set this property to your Tomcat server location. 
	- **mongo.host** - Set this property to your Mongo database instance(s). Use comma separation to add more than one Mongo database.
	
	- **hdfs.url** - Set this property to the port of the Hadoop Distributed File System (HDFS) namenode.
	
	- **shark.host** - Set this property to your Shark database instance.


## Building Neon ##
After the external dependencies are installed and you've configured the **gradle.properties** file, use the following steps to build the Neon application.

1. Open a terminal and `cd` into the Neon project directory.

2. Execute the following command to build Neon:
   
        gradlew build

This command compiles the source code, runs the unit tests, executes static code quality checks and builds the **neon.war** file. The WAR file is added to the **neon-server/build/libs** directory. 

###Now you're ready to run Neon!###

Proceed to the [Deploying Neon](https://github.com/NextCenturyCorporation/neon/wiki/Deploying-Neon) page for deployment instructions for [running Neon in a Jetty](https://github.com/NextCenturyCorporation/neon/wiki/Deploying-Neon#running-neon-in-jetty) container (best for development environments) or in a [Tomcat](https://github.com/NextCenturyCorporation/neon/wiki/Deploying-Neon#deploying-neon-to-tomcat) container (best for production environments).

### Alternative Build and Test Commands ###
Additional Gradle commands are available to test the Neon source code. The following commands will execute acceptance, integration and performance tests, respectively. Neon developers have extensively tested the application, therefore executing these commands is necessary only when you are making changes to the source code. 

1. Open a terminal and `cd` into the Neon project directory.
2. Run the Gradle command to build Neon from source code and execute the following test:

	- `gradlew acceptanceTest` - Runs end-to-end acceptance tests. (Requires Mongo) 

	- `gradlew integrationTest` - Runs integration tests against the existing data sources. (Requires Mongo and Shark)  

	- `gradlew gatling` - Runs multi-user concurrency tests. (Requires Mongo and Shark) 

[1]: http://neonframework.org
[2]: http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
[3]: https://github.com/NextCenturyCorporation/neon.git
[4]: http://git-scm.com/book/en/Git-Basics-Getting-a-Git-Repository
[5]: http://git-scm.com/book/en/Getting-Started-Installing-Git
[6]: http://nodejs.org/download/
[7]: https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager
[8]: http://docs.mongodb.org/manual/
[9]: http://www.mongodb.org/downloads