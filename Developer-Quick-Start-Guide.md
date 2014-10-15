####This guide will walk you through creating a simple Neon application.####

--

#What's Needed#
####Language####
Neon provides a JavaScript API, which is the quickest and easiest way to query the Neon server. Alternatively, the Neon server provides web endpoints, so any language capable of executing HTTP GET and POST requests can work with Neon. Using the JavaScript API is the easiest method of working with Neon, so that is the method this guide will cover.

####External Dependencies####
Additionally, there are several software dependencies needed in order to run the Neon Server. These dependencies can be found on [[the requirements page|Requirements]].

####Database and Data####
The Neon server queries against a **MongoDB** or **Spark SQL** server.
Because MongoDB is the easiest to install and start, this guide will assume that you are using a 
MongoDB server. Switching between the database types is easy, so if you will eventually write 
applications for use with Spark SQL, then the material here will apply equally well. 

To load an example 
data set into your MongoDB server, the instructions in [the examples README file][1] will create an *earthquakes* collection in the *test*
database.

# Starting the Neon server
Before you can start, you'll need to [[build Neon|Build Instructions]]. Then, from your Neon source directory, 
you can easily start the server with

    ./gradlew jettyRun

# Hello, Neon
To start with, create a minimal Neon web page as below.  Create a directory called quickstart under examples.  In that directory, create a file called index.html and copy the following into it:

```html
<html>
<head>
    <script src="http://localhost:8080/neon/js/neon.js"></script>
    <script>
        neon.SERVER_URL = "/neon";
        var connection = new neon.query.Connection();
        connection.connect(neon.query.Connection.MONGO,"localhost");
        connection.use("test");

        var query = new neon.query.Query().selectFrom("earthquakes").aggregate("avg", "depth");

        //Execute the query and display the results.
        connection.executeQuery(query, function (result) {
            $("#result").html(JSON.stringify(result.data));
        });
    </script>
</head>
<body>
    <p>Query Results:</p>
    <p id="result"></p>
</body>
</html>
```

This page connects to the Neon server at http://localhost:8080/neon (which is where the
`gradlew jettyRun` server appears by default), and executes a query against the example data
collection.  Navigate to the page http://localhost:8080/neon/examples/quickstart/.  The result should look like

    Query Results:
    
    [{"_id":{},"avg(depth)":20.69557173747143}]

# Handling Updates 
The previous example was essentially a static page; it would have been just as easy for a
server-side program to run the query and generate the resulting page. Neon is meant for interactive
apps, so the next example will allow the user to select the host, database, and collection.

```html
<html>
<head>
    <script src="http://localhost:8080/neon/js/neon.js"></script>
    <script>
        neon.SERVER_URL = "/neon";

        // In a separate scope, create the code that will update the 'result' field.
        (function() {
            var messenger = new neon.eventing.Messenger();
            var connection = new neon.query.Connection();
            var table = "";
            // This function issues a query and updates the 'result' field.
            var updateResult = function() {
                var query = new neon.query.Query().selectFrom(table).aggregate("avg", "depth");
                connection.executeQuery(query, function(result) {
                    $("#result").html(JSON.stringify(result.data));
                });
            };
            // Update the result when the dataset changes or the filters change
            messenger.events({
                activeDatasetChanged: function(message) {
                    connection.connect(message.datastore, message.hostname);
                    connection.use(message.database);
                    table = message.table;
                    updateResult();
                },
                filtersChanged: updateResult
            });
        })();

        neon.ready(function() {
            $("#connectBtn").on('click', function () {
                var message = {
                    datastore: neon.query.Connection.MONGO,
                    hostname: $("#hostName").val(),
                    database: $("#dbName").val(),
                    table: $("#tableName").val()
                };
                var messenger = new neon.eventing.Messenger();
                messenger.publish(neon.eventing.channels.ACTIVE_DATASET_CHANGED, message);
            });
        });
    </script>
</head>
<body>
<p>
    Host:<input type="text" id="hostName" value="localhost"/>
    <br/>Database:<input type="text" id="dbName" value="test"/>
    <br/>Table:<input type="text" id="tableName" value="earthquakes"/>
    <br/><button id="connectBtn">Connect</button>
</p>
<p>Query results:</p>
<p id="result"></p>
</body>
</html>
```
Notice that the click handler and the query code are completely independent thanks to Neon's 
messenger. When the click handler sends the `neon.eventing.channels.ACTIVE_DATASET_CHANGED`
message, the `activeDatasetChanged` handler is called. The `filtersChanged` handler isn't being 
used in this example, but the next section will change that.

Also, for a more polished application, you would want to use the Connection functions
`getDatabaseNames()` and `getTableNames()` to present users with a list of databases and tables
on the host that they specified.

# Filtering
This section will allow the user to filter by earthquake magnitude. To the 
example above, add the following JavaScript (at the beginning or the end of the script tag, it
doesn't matter where):

```javascript
neon.ready(function() {
    var $magnitude = $("#magnitude");
    var filterKey = "magnitudeFilter";
    var messenger = new neon.eventing.Messenger();
    var connection = new neon.query.Connection();
    var database = "";
    var table = "";

    var updateMagnitudeFilter = function() {
        var magnitude = Number($magnitude.val());
        var whereClause = neon.query.where("mag", ">=", magnitude);
        var filter = new neon.query.Filter().selectFrom(database, table).where(whereClause);
        messenger.replaceFilter(filterKey, filter);
    };

    // When the drop down selection changes, update the filters
    $magnitude.change(updateMagnitudeFilter);

    // When the dataset changes, update the drop down
    messenger.events({
        activeDatasetChanged: function(message) {
            database = message.database;
            table = message.table;
            connection.connect(message.datastore, message.hostname);
            connection.use(database);
            updateMagnitudeFilter();
        }
    });
});
```

And add this line of HTML between the connect button and the results:

```html
<p>Only earthquakes with magnitude of at least <input type="text" id="magnitude" value="0"/></p>
```

Reload the page, and as you change the magnitude, the average will update. Note that the query code
did not change at all; it gets the filter automatically. In fact, there could be many independent
pieces of code that are querying and/or filtering. Each thing that adds a filter would just
need to use a different filter key, and anything that queries would just need to update when a
`filtersChanged` event occurs.

[1]: https://github.com/NextCenturyCorporation/neon/blob/master/examples/angular-demo/data/README.md