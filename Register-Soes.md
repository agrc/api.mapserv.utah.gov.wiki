#### First Time
1. Open [arcgis server manager](http://localhost:6080/arcgis/manager)
1. Click `Site`
1. Click `GIS Server`
1. Click `Extensions`
1. Click `Add Extension`
1. Browse to the the two `*.soe` files 
     1. `\api.mapserv.utah.gov\WSUT.Upgrade.Soe\bin\Debug\WSUT.Upgrade.Soe.soe`
     1. `\api.mapserv.utah.gov\WebAPI.Search.Soe\bin\Debug\WebAPI.Search.Soe.soe`
1. Click `Add`

#### Reload
1. Open a terminal window
1. Make your current working direction the `\api.mapserv.utah.gov\scripts` folder
1. Execute `python -m webapi soe-publish WSUT.Upgrade.Soe Debug`