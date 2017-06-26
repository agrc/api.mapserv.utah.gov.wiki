### Server Object Extensions (SOE)

1. Publish the `\maps\Empty.mxd` to ArcGIS Server twice with the following names into a folder named `Soe`
      1. `SearchApi`
          - Capabilities: `Mapping`, `WebAPI.Searching`
      1. `WSUTUpgrade`
          - Capabilities: `Mapping`, `WSUT.Upgrade`
1. Service Properties
      - Pooling: min: `1` max: `2` Timeouts: `30;30;300`

### Locators

1. Create a `locators.gdb` in `c:\MapData\`
1. Import `SGID10.Location.AddressPoints` and `SGID10.Transportation.Roads`
1. Run the below python script
1. Publish the services to ArcGIS Server in a folder named `Geolocators`

```py
#!/usr/bin/env python
# * coding: utf8 *
'''
CreateLocators.py

A module that contains code to create the mapserv locators
'''

from os.path import join
import arcpy

reference_data_path = 'C:\\MapData\\locators.gdb\\'
output_location = 'C:/MapData/'

fields = [
    "'Feature ID' OBJECTID VISIBLE NONE;", "'*From Left' L_F_ADD VISIBLE NONE;", "'*To Left' L_T_ADD VISIBLE NONE;", "'*From Right' R_F_ADD VISIBLE NONE;",
    "'*To Right' R_T_ADD VISIBLE NONE;", "'Prefix Direction' PREDIR VISIBLE NONE;", "'Prefix Type' <None> VISIBLE NONE;",
    "'*Street Name' STREETNAME VISIBLE NONE;", "'Suffix Type' STREETTYPE VISIBLE NONE;", "'Suffix Direction' SUFDIR VISIBLE NONE;",
    "'Left City or Place' ADDR_SYS VISIBLE NONE;", "'Right City or Place' ADDR_SYS VISIBLE NONE;", "'Left ZIP Code' <None> VISIBLE NONE;",
    "'Right ZIP Code' <None> VISIBLE NONE;", "'Left State' <None> VISIBLE NONE;", "'Right State' <None> VISIBLE NONE;", "'Left Street ID' <None> VISIBLE NONE;",
    "'Right Street ID' <None> VISIBLE NONE;", "'Display X' <None> VISIBLE NONE;", "'Display Y' <None> VISIBLE NONE;",
    "'Min X value for extent' <None> VISIBLE NONE;", "'Max X value for extent' <None> VISIBLE NONE;", "'Min Y value for extent' <None> VISIBLE NONE;",
    "'Max Y value for extent' <None> VISIBLE NONE;", "'Left Additional Field' <None> VISIBLE NONE;", "'Right Additional Field' <None> VISIBLE NONE;",
    "'Altname JoinID' <None> VISIBLE NONE"
]

arcpy.CreateAddressLocator_geocoding(
    in_address_locator_style='US Address - Dual Ranges',
    in_reference_data=join(reference_data_path, "Roads 'Primary Table'"),
    in_field_map=''.join(fields),
    out_address_locator=join(output_location, 'Roads_AddressSystem_STREET'),
    config_keyword='',
    enable_suggestions='DISABLED')

fields = [
    "'Feature ID' OBJECTID VISIBLE NONE;", "'*From Left' L_F_ADD VISIBLE NONE;", "'*To Left' L_T_ADD VISIBLE NONE;", "'*From Right' R_F_ADD VISIBLE NONE;",
    "'*To Right' R_T_ADD VISIBLE NONE;", "'Prefix Direction' PREDIR VISIBLE NONE;", "'Prefix Type' <None> VISIBLE NONE;",
    "'*Street Name' ACSNAME VISIBLE NONE;", "'Suffix Type' <None> VISIBLE NONE;", "'Suffix Direction' ACSSUF VISIBLE NONE;",
    "'Left City or Place' ADDR_SYS VISIBLE NONE;", "'Right City or Place' ADDR_SYS VISIBLE NONE;", "'Left ZIP Code' <None> VISIBLE NONE;",
    "'Right ZIP Code' <None> VISIBLE NONE;", "'Left State' <None> VISIBLE NONE;", "'Right State' <None> VISIBLE NONE;", "'Left Street ID' <None> VISIBLE NONE;",
    "'Right Street ID' <None> VISIBLE NONE;", "'Display X' <None> VISIBLE NONE;", "'Display Y' <None> VISIBLE NONE;",
    "'Min X value for extent' <None> VISIBLE NONE;", "'Max X value for extent' <None> VISIBLE NONE;", "'Min Y value for extent' <None> VISIBLE NONE;",
    "'Max Y value for extent' <None> VISIBLE NONE;", "'Left Additional Field' <None> VISIBLE NONE;", "'Right Additional Field' <None> VISIBLE NONE;",
    "'Altname JoinID' <None> VISIBLE NONE"
]

arcpy.CreateAddressLocator_geocoding(
    in_address_locator_style='US Address - Dual Ranges',
    in_reference_data=join(reference_data_path, "Roads 'Primary Table'"),
    in_field_map=''.join(fields),
    out_address_locator=join(output_location, 'Roads_AddressSystem_ACALIAS'),
    config_keyword='',
    enable_suggestions='DISABLED')

fields = [
    "'Feature ID' OBJECTID VISIBLE NONE;", "'*From Left' L_F_ADD VISIBLE NONE;", "'*To Left' L_T_ADD VISIBLE NONE;", "'*From Right' R_F_ADD VISIBLE NONE;",
    "'*To Right' R_T_ADD VISIBLE NONE;", "'Prefix Direction' PREDIR VISIBLE NONE;", "'Prefix Type' <None> VISIBLE NONE;", "'*Street Name' ALIAS1 VISIBLE NONE;",
    "'Suffix Type' ALIAS1TYPE VISIBLE NONE;", "'Suffix Direction' SUFDIR VISIBLE NONE;", "'Left City or Place' ADDR_SYS VISIBLE NONE;",
    "'Right City or Place' ADDR_SYS VISIBLE NONE;", "'Left ZIP Code' <None> VISIBLE NONE;", "'Right ZIP Code' <None> VISIBLE NONE;",
    "'Left State' <None> VISIBLE NONE;", "'Right State' <None> VISIBLE NONE;", "'Left Street ID' <None> VISIBLE NONE;",
    "'Right Street ID' <None> VISIBLE NONE;", "'Display X' <None> VISIBLE NONE;", "'Display Y' <None> VISIBLE NONE;",
    "'Min X value for extent' <None> VISIBLE NONE;", "'Max X value for extent' <None> VISIBLE NONE;", "'Min Y value for extent' <None> VISIBLE NONE;",
    "'Max Y value for extent' <None> VISIBLE NONE;", "'Left Additional Field' <None> VISIBLE NONE;", "'Right Additional Field' <None> VISIBLE NONE;",
    "'Altname JoinID' <None> VISIBLE NONE"
]

arcpy.CreateAddressLocator_geocoding(
    in_address_locator_style='US Address - Dual Ranges',
    in_reference_data=join(reference_data_path, "Roads 'Primary Table'"),
    in_field_map=''.join(fields),
    out_address_locator=join(output_location, 'Roads_AddressSystem_ALIAS1'),
    config_keyword='',
    enable_suggestions='DISABLED')

fields = [
    "'Feature ID' OBJECTID VISIBLE NONE;", "'*From Left' L_F_ADD VISIBLE NONE;", "'*To Left' L_T_ADD VISIBLE NONE;", "'*From Right' R_F_ADD VISIBLE NONE;",
    "'*To Right' R_T_ADD VISIBLE NONE;", "'Prefix Direction' PREDIR VISIBLE NONE;", "'Prefix Type' <None> VISIBLE NONE;", "'*Street Name' ALIAS2 VISIBLE NONE;",
    "'Suffix Type' ALIAS2TYPE VISIBLE NONE;", "'Suffix Direction' SUFDIR VISIBLE NONE;", "'Left City or Place' ADDR_SYS VISIBLE NONE;",
    "'Right City or Place' ADDR_SYS VISIBLE NONE;", "'Left ZIP Code' <None> VISIBLE NONE;", "'Right ZIP Code' <None> VISIBLE NONE;",
    "'Left State' <None> VISIBLE NONE;", "'Right State' <None> VISIBLE NONE;", "'Left Street ID' <None> VISIBLE NONE;",
    "'Right Street ID' <None> VISIBLE NONE;", "'Display X' <None> VISIBLE NONE;", "'Display Y' <None> VISIBLE NONE;",
    "'Min X value for extent' <None> VISIBLE NONE;", "'Max X value for extent' <None> VISIBLE NONE;", "'Min Y value for extent' <None> VISIBLE NONE;",
    "'Max Y value for extent' <None> VISIBLE NONE;", "'Left Additional Field' <None> VISIBLE NONE;", "'Right Additional Field' <None> VISIBLE NONE;",
    "'Altname JoinID' <None> VISIBLE NONE"
]

arcpy.CreateAddressLocator_geocoding(
    in_address_locator_style='US Address - Dual Ranges',
    in_reference_data=join(reference_data_path, "Roads 'Primary Table'"),
    in_field_map=''.join(fields),
    out_address_locator=join(output_location, 'Roads_AddressSystem_ALIAS2'),
    config_keyword='',
    enable_suggestions='DISABLED')

fields = [
  "'Point Address ID' OBJECTID VISIBLE NONE;'Street ID' <None> VISIBLE NONE;'*House Number' AddNum VISIBLE NONE;Side <None> VISIBLE NONE;'Full Street Name' <None> VISIBLE NONE;",
  "'Prefix Direction' PrefixDir VISIBLE NONE;'Prefix Type' <None> VISIBLE NONE;'*Street Name' StreetName VISIBLE NONE;'Suffix Type' StreetType VISIBLE NONE;",
  "'Suffix Direction' SuffixDir VISIBLE NONE;'City or Place' AddSystem VISIBLE NONE;County <None> VISIBLE NONE;State <None> VISIBLE NONE;'State Abbreviation' <None> VISIBLE NONE;",
  "'ZIP Code' <None> VISIBLE NONE;'Country Code' <None> VISIBLE NONE;'2-Digit Language Code' <None> VISIBLE NONE;'1-Digit Language Code' <None> VISIBLE NONE;",
  "'Admin Language Code' <None> VISIBLE NONE;'Block ID' <None> VISIBLE NONE;'Street Rank' <None> VISIBLE NONE;'Display X' <None> VISIBLE NONE;'Display Y' <None> VISIBLE NONE;",
  "'Min X value for extent' <None> VISIBLE NONE;'Max X value for extent' <None> VISIBLE NONE;'Min Y value for extent' <None> VISIBLE NONE;'Max Y value for extent' <None> VISIBLE NONE;",
  "'Additional Field' <None> VISIBLE NONE;'Altname JoinID' <None> VISIBLE NONE;'City Altname JoinID' <None> VISIBLE NONE"
]

arcpy.geocoding.CreateAddressLocator(
    in_address_locator_style="US Address - Single House", 
    in_reference_data=join(reference_data_path, "AddressPoints 'Primary Table'"),
    in_field_map=''.join(fields), 
    out_address_locator=join(output_location, 'AddressPoints_AddressSystem'),
    config_keyword=None, 
    enable_suggestions="DISABLED")
```