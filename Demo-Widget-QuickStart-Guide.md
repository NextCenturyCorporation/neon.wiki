# Neon Demo Widgets

Neon is a framework and provides middleware services to widget developers.  As a way to demonstrate Neon, a number of widgets are provided, along with a dataset that the widgets can operate on.  

# Pre-Requisites

To view the Demo, you will need to connect to an instance of Neon and the demo widgets running on a system.  We hope to set up a demonstration system.  In the meantime, to run the demo on your own system, you need to have: 
* downloaded Neon 
* installed mongodb and started it 
* have loaded the earthquake data (under neon/examples/angular-demo/data) into Mongo
* started the Neon server, either through the vagrant file, dropping the war into Tomcat, or starting it using the command line with jettyRun

# Connecting to the Neon Demo 

Assuming that you are running on your local system using Jetty, then the URL would be:  http://localhost:8080/neon/examples/angular-demo/app/  .  If you are using a non-local server, then change localhost to the machine name.  

# Initial Screen

When you connect to the Demo Widgets application, you will be presented with a screen with 5 widgets on it.  There will not do anything without a dataset, so the first step is to select the dataset.

![Initial Demo Widgets screen](https://github.com/NextCenturyCorporation/neon/wiki/neondemowidgets_1_initscreen.png)



