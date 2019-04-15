### Production Server

1. Install Server with chef
1. Add the IIS role with the Web Platform Installer
1. Install the IIS Recommended Configuration via the WPI
1. Create `api.mapserv.utah.gov` and `developer.mapserv.utah.gov` websites in iis
1. Enable 32 bit applications on the `api.mapserv.utah.gov` application pool
1. Install RavenDB
1. Install Redis
1. Publish map services and enable SOE capabilities
1. Create `C:\MapData`
1. Run the default grunt task to create the minified js/css items 

### Development Server

1. Release build the web api
1. Add the release SOE extensions to ArcGIS Server
1. Web deploy to those websites from `WebAPI.API` and `WebAPI.Dashboard`
