The ABWCF is intended to be used as a dependency. This guide explains how to set up an ABWCF project with [sbt](https://www.scala-sbt.org/).

> [!TIP]
> Use the [amin-aoulkadi/ABWCF-Development](https://github.com/amin-aoulkadi/ABWCF-Development) repository as a reference. It uses the ABWCF with sbt, PostgreSQL, Logback, OpenTelemetry and Docker.

# Step 1: Project Setup
Create a new Scala project with sbt. Use Scala 3.3.6, as this is the Scala version used by the ABWCF.

Other tools (e.g. Maven or Gradle) or Scala versions *may* work too, but are not covered by this guide.

# Step 2: Dependencies
### ABWCF
Adding the ABWCF as a dependency is easier said than done, because the ABWCF is not (yet) available from the Maven Central Repository. Currently, there are three options:
1. Clone the ABWCF source code and use `sbt publishLocal` to publish the ABWCF artifacts to the local Ivy repository. Then add the ABWCF as a dependency in the `build.sbt` file of the project:
   ```scala
   libraryDependencies += "abwcf" %% "abwcf" % "1.0.0-SNAPSHOT"
   ```
2. Clone the ABWCF source code and use `sbt assembly` to generate a fat ABWCF JAR. Then copy the JAR into the `lib` folder of the project.
3. Add the ABWCF as a Git Submodule and configure the ABWCF as a subproject of the main project. \
This approach is used by [amin-aoulkadi/ABWCF-Development](https://github.com/amin-aoulkadi/ABWCF-Development).

### JDBC Driver
Add a JDBC driver for the database you want to use. The database has to be supported by Slick (see [Slick: Supported Databases](https://scala-slick.org/doc/3.5.1/supported-databases.html)).

### Logging Backend
The ABWCF uses the logging infrastructure provided by Pekko, which, in turn, uses SLF4J. Because SLF4J is a facade, you have to set up a logging backend that implements the SLF4J API (see [Pekko: Logging](https://pekko.apache.org/docs/pekko/current/typed/logging.html)).

# Step 3: Configuration
Create an `application.conf` file under `src/main/resources/application.conf` and copy the following configuration into it:
```hocon
abwcf {
  # Required
  persistence.slick.database {
    profile = "slick.jdbc.PostgresProfile$"
    db {
      url = "jdbc:postgresql://localhost:5432/postgres?reWriteBatchedInserts=true"
      username = "postgres"
      password = "changeme"
      numThreads = 5 # The number of threads for the Java Executor that handles database communication.
      minConnections = 1
    }
  }
}

pekko {
  # Required
  actor {
    provider = "cluster"
    allow-java-serialization = on
  }

  # Required
  remote.artery.canonical {
    hostname = "127.0.0.1"
    port = 7354
  }

  # Required
  cluster {
    downing-provider-class = "org.apache.pekko.cluster.sbr.SplitBrainResolverProvider"
    seed-nodes = ["pekko://crawler@127.0.0.1:7354"]
  }

  # Optional
  http {
    client.user-agent-header = "pekko-http/"${pekko.http.version} # Use this property to adjust the user agent of the crawler.
    host-connection-pool.response-entity-subscription-timeout = "5 seconds" # Reduces the number of "Response entity was not subscribed after ..." errors under high loads.
  }

  # Optional
  coordinated-shutdown.phases.before-service-unbind.timeout = "15 seconds" # Gives the Fetcher actors more time to shut down during coordinated shutdown.
}
```

> [!NOTE]
> Both the ABWCF and Pekko use the HOCON configuration format. See [lightbend/config: HOCON](https://github.com/lightbend/config/blob/main/HOCON.md) to learn more about HOCON.
>
> See [`reference.conf`](https://github.com/amin-aoulkadi/ABWCF/blob/main/src/main/resources/reference.conf) to learn more about configuration properties supported by the ABWCF.
>
> See [Slick: `DatabaseConfig.forConfig`](https://scala-slick.org/doc/3.5.1/api/slick/basic/DatabaseConfig$.html#forConfig[P%3C:slick.basic.BasicProfile](path:String,config:com.typesafe.config.Config,classLoader:ClassLoader)(implicitevidence$1:scala.reflect.ClassTag[P]):slick.basic.DatabaseConfig[P]) and [Slick: `DatabaseFactoryDef.forConfig`](https://scala-slick.org/doc/3.5.1/api/slick/jdbc/JdbcBackend$DatabaseFactoryDef.html#forConfig(path:String,config:com.typesafe.config.Config,driver:java.sql.Driver,classLoader:ClassLoader):JdbcBackend.this.Database) to learn more about configuration properties supported by `abwcf.persistence.slick.database`.
>
> See [Pekko: Default Configuration](https://pekko.apache.org/docs/pekko/current/general/configuration-reference.html) and [Pekko HTTP: Configuration](https://pekko.apache.org/docs/pekko-http/current/configuration.html) to learn more about configuration properties supported by Pekko and Pekko HTTP.

# Step 4: API
TODO
