### python webapi module

1. Create a `secrets.py` file based on the `secrets.template.py`. Add the ArcGIS Server administrator username and password. This allows the module to manage the arcgis server soe's.

### WebApi.API

1. Create a `connections.config` file base on the [connections.template.config](../blob/master/WebAPI.API/connections.template.config).
     1. Fill out the URI to your ravendb instance. eg: `Url=http://ip:port;Database=WSUT;`
1. Create a `secrets.config` file based on the [secrets.template.config](../blob/master/WebAPI.API/secrets.template.config).
1. Place an esri connection string named `sgid10.sde` that points to the SGID for PO Box and Post office data in the root of this project.
1. Place a [google service account key](https://console.developers.google.com/apis) json file named `client_secrets.json` in the root of this project. This is necessary to access the following google sheets:
   - [USPS Delivery Points](https://docs.google.com/spreadsheets/d/1rgqNweBxiqWVwxTlMWgX-sN8IJguvlUcY0yOvmI8JuQ/edit#gid=0)
   - [City, place names, and abbreviations with address systems](https://docs.google.com/spreadsheets/d/1Dc77HLVn9YXgY1JkcqqaMh1Tm0cemwXxFfyHb7dP0Cs/edit#gid=0)
   - [Zip Codes In Address Quadrants](https://docs.google.com/spreadsheets/d/1HX47abPQ24LqB8iUHu6HTSmTnbU1YN9WvxO6BDsHCLg/edit#gid=0)
   - [Zip9 Corrections](https://docs.google.com/spreadsheets/d/1ZqXyQflKQ8q-sBHCHLaYaQXY90aOFU0JPc4-M_41GM0/edit#gid=0)

### WebAPI.Api.Tests

1. Create an `secrets.config` file based on the [secrets.template.config](../blob/master/WebAPI.API.Tests/secrets.template.config). It _should_ contain the same values from the `WebAPI.API/secrets.config` data. 

### WebAPI.Common

1. Create a `secrets.config` file based on the [secrets.template.config](../blob/master/WebAPI.Common/secrets.template.config). 

### WebAPI.Dashboard

1. Create a `connections.config` file base on the [connections.sample.config](../blob/master/WebAPI.API/connections.sample.config). This _should_ be the same as the `WebAPI.API/connections.config` file.
     1. Fill out the URI to your ravendb instance. eg: `Url=http://ip:port;Database=WSUT;`
1. Create a `secrets.config` file based on the [secrets.template.config](../blob/master/WebAPI.Dashboard/secrets.template.config).

### Soe.Common

1. Create an `secrets.config` file based on [secrets.template.config](../blob/master/Soe.Common/secrets.template.config)