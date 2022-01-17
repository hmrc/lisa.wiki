# Overview
This is the backend microservice for Lifetime ISA microservice.

## Requirements
This service is written in [scala 2.12](http://www.scala-lang.org/) and [Play 2.8](https://www.playframework.com/), so needs at least a [JRE 1.8](http://www.oracle.com/technetwork/java/javase/downloads/index.html) to run.

## APIs
* Get subscriptions for groupID
* Register
* Subscribe
* Callback

# Starting this Service
To start this service Locally you can use `sm --start LISA_FRONTEND_ALL` via service manager which will start this service and all the required dependencies.

If running the service through command line, you can also run `sbt clean run` which will start the service on the correct port of `8886`.

# Tests
To run the unit tests along with ScalaStyle and Scoverage use `sbt clean scalastyle coverage test coverageReport`.

There are also accompanying [Journey Tests](https://github.com/hmrc/lisa-api-tests) and [Performance Tests](https://github.com/hmrc/lisa-performance-tests) for this service.

# License
This code is open source software licensed under the Apache 2.0 License