The **neon.war** file can be deployed in a web server. The easiest, and recommended, deployment method is to download the war file from [neonframework.org][1] and run Neon in a Tomcat server. Alternatively, one can [[build and deploy|Deploying Neon#build and deploy]] the war to a local Tomcat server.

Additional instructions are included for running Neon inside of an embedded Jetty server, which is ideal for development environments. 

    Note that Neon is configured by default to use CORS (Cross-Origin Resource Sharing)
    to allow easy communication with servers running on other ports/hosts.

##Vagrant and Puppet##
A CentOS server running the Neon *war* within Tomcat7 can easily be created using [Vagrant][2] with the *VagrantFile* included in the [Neon repository][5]. See the [[Running with Vagrant]] and [[Configuring with Puppet]] pages for more details.

##Deploying Neon to Tomcat##
###Download and Deploy###
 * The latest Neon *war* file can be conveniently downloaded at [neonframework.org][1]. 
 * Once downloaded, the *war* can be copied to the Tomcat webapps folder to deploy.
   * For Help deploying a *war* file to a Tomcat server, refer to the [Tomcat webapp how-to guide][3].

###Build and Deploy###
Use the following steps to deploy Neon to a Tomcat server.
 
> Note: These instructions assume that your system has Tomcat installed. If you do not have Tomcat installed, read the "Tomcat" section under Neon's [[External Dependencies|Build Instructions#external dependencies]] in the Build Instructions.

> Note: We also assume that you have completed the steps found in Neon's [[Initial Setup|Build-Instructions#initial-setup]], which provides instructions for creating and configuring the **gradle.properties** file.

1. In the **gradle.properties** file, set the **NEON_SERVER** property to the location of the Tomcat server. See the [gradle.properties.sample][4] for an example.
1. Then, open a terminal and run the following command:

        ./gradlew deployToTomcat

1. If your Tomcat server is not running, start it by running the **bin/startup.sh** file.

The Neon library is now available at **http://\<tomcat-server>/neon/js/neon.js**, where *\<tomcat-server>* is the location set in your Tomcat instance.

##Running Neon in Jetty##

You can also run the Neon framework directly from the source tree using an embedded Jetty server. The Jetty server is available through Gradle. Run Neon in Jetty by executing the following command:

        ./gradlew jettyRun

Neon will be available at **http://localhost:8080/neon/js/neon.js** and the examples are available at **http://localhost:8080/neon/examples**.  The example angular application is at **http://localhost:8080/neon/examples/angular-demo/app/**. 

When running Neon using Jetty, the Jetty server does not need to be restarted when source code changes are made. However, when you modify groovy code, you will need to recompile the code with the command, `groovy compileGroovy`, for Jetty to reload the changes.

[1]: http://neonframework.org/versions/latest
[2]: http://vagrantup.com
[3]: http://tomcat.apache.org/tomcat-7.0-doc/deployer-howto.html
[4]: https://github.com/NextCenturyCorporation/neon/blob/master/gradle.properties.sample
[5]: https://github.com/NextCenturyCorporation/neon