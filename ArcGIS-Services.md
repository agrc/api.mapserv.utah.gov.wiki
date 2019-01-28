### Server Object Extensions (SOE)

1. Publish the `\maps\Empty.mxd` to ArcGIS Server twice with the following names into a folder named `Soe`
      1. `SearchApi`
          - Capabilities: `Mapping`, `WebAPI.Searching`
      1. `WSUTUpgrade`
          - Capabilities: `Mapping`, `WSUT.Upgrade`
1. Service Properties
      - Pooling: min: `1` max: `2` Timeouts: `30;30;300`

### Locators

Locators are built via the [LocatorsPallet](https://github.com/agrc/warehouse/blob/master/mapserv/LocatorsPallet.py).