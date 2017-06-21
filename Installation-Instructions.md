1. Clone this repo along side [EsriJson](https://github.com/steveoh/EsriJson) and [GeoJSON.Net](https://github.com/steveoh/GeoJSON.Net)
1. Create a `webapi` website in IIS
    1. Point the website to the `WebAPI.API` project folder 
    1. Add `webapi` to the host name field to filter all `webapi` requests to the new website
    1. Modify your `hosts` file to map `127.0.0.1` to `webapi`
1. Create a `dashboard` website in IIS
    1. Point the website to the `WebAPI.Dashboard` project folder
    1. Add `dashboard` to the host name field to filter all requests to the new website
    1. Modify your `hosts` file to map `127.0.0.1` to `dashboard`
1. Install [RavenDB](https://ravendb.net/). The currently configured version is **3.5.3**
    1. Make sure the RavenDB version matches  the NuGet [package reference version](../blob/master/WebAPI.API/packages.config)
    1. Create a new database called `WSUT`
    1. To get the current user list and api keys, import a `.ravendump` file from the hosting server
1. Install [Redis](https://github.com/MSOpenTech/redis/releases) and accept the default options
    1. Refer to [the wiki](Save-Load-Redis-Backup) for creating and importing a backup
1. Create a copy of `Soe.Common/App.sample.config` as `App.config` and fill in the
1. ArcGIS Server services
1. Add entries to hosts file
1. Build project in Visual Studio