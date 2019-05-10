# Get the database software

Head over to http://graphdb.ontotext.com and download "GraphDB Free".
* It asks for your name / company / position / industry and will email you a link to download the application. 
* There is an ".app/.exe" version that lets you launch the application and it will host the database on your local machine at http://localhost:7200. This is the easiest way to get started, but there is also a server installation package that lets you install it in a developer-style build and deploy.

# Loading RDF using the database GUI

Go to http://localhost:7200/import#user, "Upload RDF files", "Choose" [drinking-buddies.trig](https://github.com/timrdf/sparql-paths/blob/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/drinking-buddies.trig) on your file system, click the orange "Import" button on the right of the new row entry in the table. Choose "From data" radio button, then click "Import".

# Looking at the full database 

Going to the [Explore > Explore Graphs](http://localhost:7200/graphs) from the left menu and clicking on the link "https://github.com/timrdf/sparql-paths/wiki" will show a table of all of the triples that you've loaded:

<a href="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/graphdb-spoc-table.png"><img src="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/graphdb-spoc-table.png"/></a>

A diagram of the same graph:

<a href="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/drinking-buddies.trig.png"><img src="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/drinking-buddies.trig.png"/></a>

# Running some SPARQL queries 

Go to http://localhost:7200/sparql and type in [people.sparql](https://github.com/timrdf/sparql-paths/blob/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/people.sparql) and click orange "Run" button to see the results as in:

<img src="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/people.png"/>

Do the same for [people-nick.sparql](https://github.com/timrdf/sparql-paths/blob/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/people-nick.sparql) to get:

<img src="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/people-nick.png"/>

and for [people-nick-knows.sparql](https://github.com/timrdf/sparql-paths/blob/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/people-nick-knows.sparql) to get:

<img src="https://raw.githubusercontent.com/timrdf/sparql-paths/master/data/source/timrdf.github.com/drinking-buddies/version/2019-05-09/manual/people-nick-knows.png"/>