*Note: Our documentation is a work in progress. We are also building some new visualization demos. Check back for updated documentation soon.*

# Overview  
Neon is a technology-agnostic composition framework for data and visualizations in a common browser-based display and interaction environment. It facilitates the development of rich data exploration applications through domain-specific combinations of generic, reusable components.
Neon consists of two components:
* The Data Access API is a database-agnostic abstraction layer for executing queries using a SQL-like language. This allows developers to focus on developing their applications without getting bogged down by the database-specific constructs. Neon queries can be specified through a JavaScript library or RESTful endpoints, which provides maximum flexibility for developers.
* The Interaction API provides a way for disparate components to communicate with each other about user actions so that developers can orchestrate complex, interactive visualizations using components that are completely decoupled from each other.

Learn more at http://neonframework.org

# Purpose
This guide will take you through the process of setting up a Neon demonstration, allowing you to see an interactive demo of Neon.

## External Dependencies
### Java JDK
http://www.oracle.com/technetwork/java/javase/downloads/jdk7-downloads-1880260.html
### Git
Neon is hosted on github here: https://github.com/NextCenturyCorporation/neon

Instructions for installing git can be found at the following link: http://git-scm.com/book/en/Getting-Started-Installing-Git.
### Nodejs/Npm 
Node.js and npm are used to build the javascript code
Instructions for installing nodejs (version 0.10.17+ is required) can be found at the following link: https://github.com/joyent/node/wiki/Installing-Node.js-via-package-manager.

Instructions for installing npm (version 1.3.10+ is required) can be found at the following link:
https://github.com/isaacs/npm.

### Gradle 
Neon uses gradle as its build system. Installing gradle is optional, as the gradle wrapper can be used instead. If you would like to install gradle, it can be downloaded at the following link: http://www.gradle.org/downloads. 
### Mongo
Mongo is one of the database systems that Neon supports. Mongo (version 2.4+ is required) can be downloaded at the following link: http://www.mongodb.org/downloads.

## Initial Setup
### Gradle Properties 
In your Neon project directory, create a gradle.properties file with the following lines:

>org.gradle.jvmargs=-Xmx1024m -XX:MaxPermSize=256m 

>org.gradle.daemon=true 

>NEON_SERVER=&lt;path to tomcat installation&gt;

### Sample Data Set
We have provided a small sample data set that can be used to show visualization applications working with Neon. In order to import this data, run the following command:  
> mongoimport --db sampleDB --collection sampleTable --file &lt;path to sampleData.json&gt;

sampleData.json is located in the root level of the neon project.

### Running the demo
The demo can be run from the neon source code by running
> gradle jettyRun

Navigate to http://localhost:8080/neon/examples. This will show you a list of the example applications. Click on any of them and you should see data appear. These are not visualization examples but illustrate the usage of the API.

## Using Configuration Bundles 
Configuration bundles are a convenient feature of Neon that help users to save time by automatically configuring the options for each widget when a new database and table are selected. When neon starts up, it looks for a file named Metadata.groovy on its classpath. For instance, tt can be dropped into <Tomcat Installation>/lib. They are not used in this demo but are available for your applications.

Metadata files can be generated automatically from mongo databases or manually created. The top level neon directory contains a [Metadata.groovy.sample](https://github.com/NextCenturyCorporation/neon/blob/master/Metadata.groovy.sample) file to use as a template.

The metadata file has 3 sections:

* init - The "init" section contains any data that widgets use as part of their startup.
* columns -  The "columns" section contains any information identifying the data type of a particular column in a database/table pair
* widgets - The "widgets" section defines mappings for a particular dataset and specifies which HTML elements will default to which values

More details are provided in the [Metadata.groovy.sample](https://github.com/NextCenturyCorporation/neon/blob/master/Metadata.groovy.sample)

### columns metadata generation

The "columns" section of the metadata can be automatically generated for a mongo database/table by running the following command:

>gradlew generateMongoDatabaseMetadata -PmetadataDatabase=&lt;database&gt; -PmetadataTable=&lt;table&gt; -PmetadataOutputFile=&lt;output-file&gt; -PmetadataHost=&lt;mongo-host&gt; -PmetadataPort=&lt;mongo-port&gt;