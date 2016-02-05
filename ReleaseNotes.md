## Release Notes ##

### Version 1.1.5 ###

New widgets, linking to outside applications, performance improvements, ElasticSearch support, and more.

 * ElasticSearch support!  In addition to MongoDB and SparkSQL, Neon can access ElasticSearch indexes
 * Themes:  Change the color scheme between light and dark backgrounds.  Changing the CSS will allow more colors.
 * New Widgets:
   * Scatter plot
   * GANTT Chart
   * News Feed
 * Widget Improvements:
   * Swapped out data table library, now using ag-grid
 * Expanded config.json, allowing user to set more options.  Now allowing config.yaml. 
 * Data Import capability to MongoDB, if configured in config.json
 * Linking:  When enabled, widgets allow the linking of Tweets, URLs, and mentions.
 * Several widgets allow translation, including news feeds and tag clouds
 * Remove filters through the navbar
 * Improved graph capability, showing development of the graph over time, clustering in the graph, and hiding small links
 * Caching service for MongoDB, enabled by setting the number of queries to cache in neon/WEB-INF/classes/cache.ccf to > 0
 * Admin page, at neon/admin.html, allowing admin to clear the MongoDB cache or get statistics about it
 

### Version 1.1.0 ###

Major increase in functionality of widgets, new widgets, and configurability.

 * All configuration data is put into neon-gtd/app/config/config.json.  An example file is in sample.config.json
   * Multiple datasets can be set, each with their own layout.  One of them can be loaded automatically.
   * Configurable names for widgets
 * Filters are controlled centrally, using named filters, and the ability to view them in the navbar
 * Export of data to Excel or CSV format
 * New widgets:
   * Filter builder, for arbitrary boolean queries
   * Data table
   * Graph
 * Widget improvements:
   * Added configurable maximum number of points returned for most, so not to exceed memory
   * Timeline: Year and month granularity, a focus timeline, animation (allowing play of all data over time)
   * Map: new cluster and node (graph) capabilities, improved configuration, including new layers on the fly
   * Linechart: selectable time range, connected to the timeline
 * Error handling and reporting improved, adding to output in the dashboard if configured


### Version 1.0 ###

Initial release of Neon and Neon GeoTemporal Dashboard.  Major features:

 * Multiple widget types:  Timeline, Map, Linechart, Barchart, OpsClock, TagCloud, CountBy, Sunburst
 * Movable widgets, using gridster, and dynamic adding and removing of widgets
 * Widget layout controlled in neonDemoController.js, database connections in databaseConfig.js
 * Map has points and heatmap layers
 * Support for connections to MongoDB and Spark SQL
 * Custom connections can be created to multiple databases
