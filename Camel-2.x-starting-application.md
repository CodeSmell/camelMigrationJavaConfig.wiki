This application is a very simple example of a Camel 2.x application that will be used to demonstrate some of the key steps to consider when migrating to Camel 3.x 

This application will consume EDI X12 messages from a directory and write them to a directory as JSON
(using [the Gozer parser](https://github.com/walmartlabs/gozer) and object model).

The starting point:
- a small Camel 2.x application
- using Spring 5.x
- using JDK 8

## Camel as a standalone application
The application will be built using the Spring Java-Config capability to configure the `CamelContext`. 
This expects a configuration class to extend the `CamelConfiguration` which will allow configuration of Camel context.

This application is built using Camel `Main` which allows the [application to be run as a standalone Java application](http://people.apache.org/~dkulp/camel/running-camel-standalone.html)
(instead of packaging it up as a WAR). The application will run until it is terminated (Ctrl-C).

**Notes**
- Camel 2.25.x would not work with the Camel Spring Main standalone approach so decided to use the 2.24.x versions
- Camel Spring Main in 2.x requires a Spring XML file to kick things off

## Access to this version of the migration
The branch `camel2x` will contain the Camel 2.x version of the application
To access that version of the code locally

    git checkout tags/camel2x -b camel2xBranch

### Building the application
From a terminal the application can be built:

	mvn clean install

### Running the application
From a terminal the application can be run:

    mvn camel:run

