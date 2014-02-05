# Overview  
Neon is a technology-agnostic composition framework for data and visualizations in a common browser-based display and interaction environment. It facilitates the development of rich data exploration applications through domain-specific combinations of generic, reusable components.
Neon consists of two components:
* The Data Access API is a database-agnostic abstraction layer for executing queries using a SQL-like language. This allows developers to focus on developing their applications without getting bogged down by the database-specific constructs. Neon queries can be specified through a JavaScript library or RESTful endpoints, which provides maximum flexibility for developers.
* The Interaction API provides a way for disparate components to communicate with each other about user actions so that developers can orchestrate complex, interactive visualizations using components that are completely decoupled from each other.

Learn more at http://neonframework.org

# Purpose
This guide will take you through the process of setting up Neon within OWF, allowing you to see an interactive demo of Neon. The demo will show how generic visualization applications can make use of Neon to query, aggregate, filter, and select data from an ad hoc data source. These applications can perform these operations in a variety of ways most suitable for their needs.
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
### Tomcat  
Tomcat (version 7 is required) can be downloaded at the following link: http://tomcat.apache.org/download-70.cgi.
### OWF
Ozone Widget Framework (OWF) is a web application and the framework used to run Neon's widgets. OWF can be downloaded at the following link: https://www.owfgoss.org/download.html.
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
### Deploying Neon
In this demo, we are going to run Neon and the visualization war files out of one Tomcat installation, and OWF out of a separate Tomcat installation that ships with the OWF distribution. You will need to configure your non-OWF Tomcat instance to run on ports that do not collide with the OWF distribution. To do this, head to your Tomcat installation's conf directory. There is a file called server.xml that needs to be modified. Make sure that SSLEnabled=”true.” Additionally, change every instance of the following: “8443” to “9443,” “8080” to “9080,” “8005” to “9005,” and “8009” to “9009.” This will ensure that this instance of Tomcat will not conflict with the OWF Tomcat.

Make sure your Tomcat instance is SSL enabled. A good guide for this can be found here: http://www.mulesoft.com/tcat/tomcat-ssl

Next, navigate to the Neon project directory and run the command 
> gradlew clean build deployToTomcat 

(Just use gradle clean build deployToTomcat if you opted to locally install gradle). This command will package the Neon and the visualization widgets into war files and copy them into Tomcat's webapps directory.

Now you are all set to begin running Neon! First OWF must be started. This can be done by browsing to the OWF Tomcat directory and running 
>./bin/catalina.sh run. 

(These instructions can also be found in Step 2 on the OWF “Get Started” site:  https://www.owfgoss.org/getstarted.html ). Next, Neon can be started in the same way. In a new terminal window, browse to the Tomcat directory that you just installed and run the same command: 
>./bin/catalina.sh run

Open https://localhost:8443/owf/ in any supported browser and login using the default username “testAdmin1” and password ”password.” (These instructions can also be found in Step 3 on the OWF “Get Started” site: https://www.owfgoss.org/getstarted.html).

## Adding Widgets to OWF 
In OWF, click on the Administration icon, then click on Widgets. Click on the Create button in the lower left corner to add a new widget. The Neon widgets can easily be imported using descriptor URLs.
The descriptor URL for each Neon widget is listed below.
* Bar Chart: https://localhost:9443/charts/barchart_owfdescriptor.html 
* Circular Heat Chart: https://localhost:9443/circularheat/circularheat_owfdescriptor.html 
* Filter Builder: https://localhost:9443/filter-builder/filter_owfdescriptor.html 
* Map: https://localhost:9443/map/map_owfdescriptor.html 
* Query Builder: https://localhost:9443/query-builder/builder_owfdescriptor.html 
* Table: https://localhost:9443/tables/table_owfdescriptor.html 
* Timeline: https://localhost:9443/charts/timeline_owfdescriptor.html

Simply paste the descriptor URL, click load and then click apply. Then go to the Users tab at the top of the Widget Editor to add the widget for certain users. Click add, then select to which users you would like the widget to be available. Now your widget is ready to use!

## Widget Descriptions
### Filter Builder 
The filter builder widget gives a user a visual way to set the current data store (mongo or shark) and data set (the database and table or collection). It also provides a way to set arbitrary filters on data that take the form of a SQL WHERE clause (column name, operator, value). Once the database and table are selected in the filter builder widget, the other widgets will receive and load the data from the specified data set. A data set must be chosen in the filter builder widget before any of the other widgets can be used.
### Bar Chart 
The barchart widget displays a histogram of arbitrary categorical data. This can be useful to compare categories of data over a generic y axis value.
### Circular Heat Chart
The circular heat chart shows a heatmap of events, divided by the day of the week and time of the day. Users can understand at what times events are occurring relative to other events.
### Map 
The map widget shows the data as both points and densities over a geographic location. Users can understand in which locations events are occurring relative to other events.
The points on the default layer can be sized by any numeric field. If none is chosen, they will simply be sized by the count - the number of times that a location appears in the data. The points can be colored by any categorical columns within the data. 
### Query Builder 
Instead of composing queries through a SQL like javascript API that exists in Neon-client, a user may compose a query by writing text based queries. The text based query language is being developed to achieve this goal. Users may query various data stores and display results in an interactive table.
Example query with a database named 'database' and a table within that database named 'table':

>use database;

>select * from table limit 10;

### Table 
The table widget allows users to view data in tabular format. The table supports any number of columns and rows (browser memory permitting) and allows for sortable columns.
### Timeline 
The timeline widget displays a histogram of data as it changes over time. It is built generically to point to different data sets and display different types of data and time granularity, configurable on the fly. A user can filter out time periods and any Neon-enabled widget can react to this filter. The sliders at the bottom of the timeline can be used to select a certain time period.
The x-axis field must be a column in the data containing dates.

redraw bounds: After moving the sliders at the bottom, press this button to redraw the timeline based on the new time period selected.

reset time period: Press this button to redraw the timeline based on the initial time period, before the sliders were moved.

## Using Configuration Bundles 
Configuration bundles are a convenient feature of Neon that help users to save time by automatically configuring the options for each widget when a new database and table are selected. When neon starts up, it looks for a file named Metadata.groovy on its classpath. For instance, tt can be dropped into <Tomcat Installation>/lib.

Metadata files can be generated automatically from mongo databases or manually created. The top level neon directory contains a [Metadata.groovy.sample](https://github.com/NextCenturyCorporation/neon/blob/master/Metadata.groovy.sample) file to use as a template.

The metadata file has 3 sections:

* init - The "init" section contains any data that widgets use as part of their startup.
* columns -  The "columns" section contains any information identifying the data type of a particular column in a database/table pair
* widgets - The "widgets" section defines mappings for a particular dataset and specifies which HTML elements will default to which values

More details are provided in the [Metadata.groovy.sample](https://github.com/NextCenturyCorporation/neon/blob/master/Metadata.groovy.sample)

### columns metadata generation

The "columns" section of the metadata can be automatically generated for a mongo database/table by running the following command:

>gradlew generateMongoDatabaseMetadata -PmetadataDatabase=&lt;database&gt; -PmetadataTable=&lt;table&gt; -PmetadataOutputFile=&lt;output-file&gt; -PmetadataHost=&lt;mongo-host&gt; -PmetadataPort=&lt;mongo-port&gt;

The host and port are optional and will default to localhost/27017
## Additional Configuration and Data Sets
One of the most powerful features of Neon is that it can work with arbitrary data sets without redeploying the application. Neon is initially configured to look for data in mongo hosted at 'localhost', and to look for data in shark hosted at 'shark'. One can easily configure these locations by creating a neon.properties file in the &lt;Tomcat Installation&gt;/lib directory with the following properties:

>mongo.hosts=&lt;mongo host&gt;

>hive.host=&lt;shark host&gt;

>neon.url=https://localhost:9443/neon

>owf.url=https://localhost:8443/owf

After this is configured, you may load additional data into mongo or shark. Using the Filter Builder widget, connecting to the data source will allow one to see any data set imported in the given data store. Neon widgets can interact with this new data set at runtime without redeployment!