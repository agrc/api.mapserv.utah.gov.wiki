#### Requirements

1. pip install glob2 gspread oauth2client jinja2

#### CLI options

```
Web API Tooling
Usage:
  webapi soe-publish <host> <name> <configuration>
  webapi create-test-addresses <fgdb_location> <output>
  webapi update-cache
  webapi (-h | --help | --version)
Options:
  -h --help                         Show this screen.
  -v --version                      Show version.
Argument values:
  <host>            The ip address for the arcgis server instance. Port 6080 is added to this.
  <name>            The name of the soe to upload. `.soe` is appended to this name.
  <configuration>   The configuration for the build you are running. `Debug` and `Release` are the most common.
```

The webapi python module speeds up the development cycle when working on the soe's. After a successful project build, run the `soe-publish` command to update server.

The `WebApi.Api.Tests` project has a [Baseline address test](../blob/master/WebAPI.API.Tests/GeocodingBaselineTests.cs) that takes all of the addresses from a file geodatabase that contains the `address`, `city`, `zipcode`, `point_x`, and `point_y` columns and with NUnit's ability to create tests from a CSV file, creates _a lot_ of tests. Use the `create-test-addresses` cli option any time the Quality Assurance address geodatabase changes to update the csv's that the tests reference.

The web api depends on google spread sheets to keep certain data evergreen. Run the `update-cache` cli method and place the output in the [CacheConfig](../blob/master/WebAPI.API/App_Start/CacheConfig.cs) file.