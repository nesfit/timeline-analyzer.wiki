# TimelineAnalyzer Installation Guide

TimelineAnalyzer is built around a central RDF repository that stores the event data. For the event data acquisition, several client applications are provided that may run locally (mainly the event data extractors). For browsing and analyzing the gathered events, a client web applications is available that is installed on a web server.

## RDF Repository
The following RDF repositories are supported by TimelineAnalyzer:

- [Eclipse rdf4j](https://rdf4j.org/) -- the **rdf4j server** must be installed in a web container as described in the [rdf4j documentation](https://rdf4j.org/documentation/tools/server-workbench/).
- [Halyard](https://merck.github.io/Halyard/) -- a scalable repository that uses rdf4j and Apache HBase for data storage. The Halyard infrastructure must be installed according to the [installation manual](https://merck.github.io/Halyard/tools.html#installation) including the [web applications](https://merck.github.io/Halyard/tools.html#rdf4j-web-applications) that provide the rdf4j server as well.

In both cases, a separate repository must be created on the running server using the console tool or a web-based *RDF4J Workbench* that is contained in both software packages. The repository is identified by its ID assigned during its creation (e.g. `testRepo`). The rdf4j SPARQL endpoint must be accessible via the HTTP URL (e.g. `http://localhost:8080/rdf4j-server/repositories/testRepo`).

See the corresponding [rdf4j console documentation](https://rdf4j.org/documentation/tools/console/) or [Halyard console documentation](https://merck.github.io/Halyard/tools.html#rdf4j-console) for more details.

## Local Client Applications
The client applications are written in Java and are controlled via a command-line interface (see the [[User guide|User-guide]] for invocation details). The executable JAR archives are provided as a part of the TimelineAnalyzer release (see [Releases](https://github.com/nesfit/timeline-analyzer/releases)) or they may be built from source using Maven.

The client applications require the Java 8 Runtime Environment or higher for running. The Java Development Kit and Maven are required for building from source.

### Installing the Pre-Built Applications

Download the `ClientApps.zip` archive from [Releases](https://github.com/nesfit/timeline-analyzer/releases) and unzip it. It contains the runnable JAR archives that may be used as described in the [[User guide|User-guide]].

### Building the Client Applications

As a prerequisite the [sqljet](https://github.com/radkovo/sqljet) third-party library must be built according to its build instructions. Then, the client applications may be build using maven:
- Clone the complete [GitHub repository](https://github.com/nesfit/timeline-analyzer).
- Execute `mvn clean package`. In the root of the repository.

After the build completion, the resulting executable JAR files will be available in `timeline-analyzer-fb/target`, `timeline-analyzer-twitter/target` and `timeline-analyzer-local/target`.
