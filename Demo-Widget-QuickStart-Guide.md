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

Click on the 'Choose Dataset' button on the upper left.  Select 'Earthquake' from the menu.  The other two datasets are not delivered with Neon Demo Widgets.  If you are interested in the dataset, you can learn more about it from http://earthquake.usgs.gov/earthquakes/feed/v1.0/csv.php.  The USGS web page will tell you what all the columns mean and allow you to download other datasets.

# Demo Widgets

The demo application comes with 5 widgets.  They are:

1. The Timeline widget:  This provides a histogram of events over the entire range of the data.  The widget can be used to select (i.e. Filter) a particular time period of interest.
1. The Line/Bar graph widget:  Data can be plotted in either line (XY scatterplot) or bar chart form.  As discussed below, you can select what parts of the data that you want to show in this widget.
1. The Tag Cloud widget:  Unfortunately, this dataset does not have any data that is appropriate for this widget, so it is empty.  If any of the data columns had data containing 'tags' or other groups of information, the widget would show them, changing the size according to tag frequency.
1. The Map widget:  Data on the map is shown either in heatmap (default) or point format.  When there are more than several hundred data points, the heat map shows the data better
1. The Circular Heat widget:  The circular heat chart accumulates the data as a function of what day of the week and what hour of the data the events occurred in.  

![The Demo Widgets](https://github.com/NextCenturyCorporation/neon/wiki/neondemowidgets_2_earthquakeLoaded.png)

# Selecting a Time Range

Here, we use the Timeline widget to look at a particular time range.  Left-click on the Timeline widget to start the beginning of the time range and drag to set the end of the time range.  When you release the mouse, the other widgets will update based on the time range selected.  Note that the number of records changed to 1998 (rather than the original number) and the map has changed.  In Neon terminology, we have added a **Filter** to the data;  Neon is using the Alerting API to let the other widgets know that the data has changed, and uses the Data API to apply the Filter to those widgets.  Note that there is a new 'Filter X' icon on the upper right.

![The Timeline Widget](https://github.com/NextCenturyCorporation/neon/wiki/neondemowidgets_4_timeRangeLowEurope.png)

Try clicking in the middle of the selected time range and dragging it left and right. The other widgets will update appropriately.  

# Changing the Line/Bar Graph

The Line/Bar Graph widget can be used to plot most of the types of data in the dataset.  Click the Gear icon to change change the type of plot from line to bar;  then select 'net' to create a bar graph based on the network that the earthquake was reported on.  (Note that if you select a field, the bar graph can be overwhelmed and will not be able to show all the data).  

![The Line and Bar Widget](https://github.com/NextCenturyCorporation/neon/wiki/neondemowidgets_3_selectbar_net.png)


