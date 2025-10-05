# Project Setup
The ABWCF is intended to be used as a dependency.

1. Create a new Scala project (e.g. with Maven, Gradle or sbt).
2. Add the following dependencies to the project:
   * **ABWCF** — This is easier said than done, as the ABWCF is not (yet) available from the Maven Central Repository. Currently, there are two options:
      * Clone the ABWCF source code and use `sbt package` to generate the ABWCF JAR or use `sbt publishLocal` to publish the ABWCF JAR to the local Ivy repository.
      * Add the ABWCF as a Git submodule and configure the ABWCF as a subproject of the main project (probably requires using sbt for the main project). This approach is used by [amin-aoulkadi/ABWCF-Development](https://github.com/amin-aoulkadi/ABWCF-Development).
   * **JDBC Driver** — A JDBC driver for the database you want to use. The database has to be supported by Slick (see [Slick: Supported Databases](https://scala-slick.org/doc/3.5.1/supported-databases.html)).
   * **Logging Backend** — The ABWCF uses the logging infrastructure provided by Pekko, which, in turn, uses SLF4J. Because SLF4J is a facade, you have to set up a logging backend that implements the SLF4J API (see [Pekko: Logging](https://pekko.apache.org/docs/pekko/current/typed/logging.html)).

> [!TIP]
> Use the [amin-aoulkadi/ABWCF-Development](https://github.com/amin-aoulkadi/ABWCF-Development) repository as a reference. It uses the ABWCF with sbt, PostgreSQL, Logback, OpenTelemetry and Docker.

# Configuration
TODO

# API
TODO
