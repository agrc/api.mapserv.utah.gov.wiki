1. Clone this repo along side [EsriJson](https://github.com/steveoh/EsriJson) and [GeoJSON.Net](https://github.com/steveoh/GeoJSON.Net)
1. Setup [IIS](IIS-Websites)
1. Setup [RavenDB](RavenDB)
1. Install [Redis](https://github.com/MSOpenTech/redis/releases) and accept the default options
    1. Refer to [save and load](Save-Load-Redis-Backup) article for creating and importing a backup
1. Fill out [Application Secrets](App-Secrets)
1. Install ArcObjects .NET SDK (for creating *.soe files)
1. Build project in Visual Studio 2015
1. [Add Extensions](Register-Soes) to ArcGIS Server
1. Create the [ArcGIS Server services](ArcGIS-Services)