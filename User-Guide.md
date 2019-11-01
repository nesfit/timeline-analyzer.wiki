# TimelineAnalyzer User Guide

TimelineAnalyzer consists of a central RDF respository, *local client applications* that are used for acquiring the event data from social networks and local browser profiles and a *web client application* used for browsing and analyzing the data. The installation of the individual components is described in the [[Installation Guide|Installation-Guide]]. All the tools described below expect that the RDF repository server is properly configured and running.

## Local Client Applications
The following three local applications are provided for acquiring the data:

- **DownloadFB** -- obtains events from public Facebook profiles
- **DownloadTwitter** -- downloads events from Twitter profiles
- **DecodeProfiles** -- analyzes the browser profiles on a local filesystems and extracts the events

The applications are controlled via command line interface and may share a common configuration.

### Common Configuration
All the command-line tools try to load a common configuration in a file called `config.properties` in the current working directory. The structure of the file is the following:

```properties
# An example TimelineAnalyzer client configuration
# The repository URL is required
repo.url=http://localhost:8080/rdf4j-server/repositories/timeline
# Optionally, download start date, end date and limit may be specified
download.startDate=2019-01-01
download.endDate=2019-08-25
download.limit=500
```

The repository URL must point to an existing repository on a running RDF4J server. Optionally, the `download.startDate`, `download.endDate` properties may be used for specifying the date of the first event, last event extracted from the corresponding data source. For social network sources, the `download.limit` specifies the maximal number of posts downloaded via the API.

Alternatively, the configuration options may be specified in the command line using the `-D` option, such as
```bash
java -Drepo.url=http://localhost:8080/rdf4j-server/repositories/ta -jar DecodeProperties.jar /home/test
```

