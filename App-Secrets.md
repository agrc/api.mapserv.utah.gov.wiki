#### python webapi module

1. Create a `secrets.py` from the `secrets.template.py`. Add the ArcGIS Server administrator username and password. This allows the module to manage the arcgis server soe's. 
1. The python module requires an `agrc@sgid10.sde` that points to the SGID for PO Box and Post office data. 
1. A google oath key json file named `gspread-71262bb748ee.json` needs to be in the `/scripts/webapi/data` folder to access the following google sheets:
   - [USPS Delivery Points](https://docs.google.com/spreadsheets/d/1rgqNweBxiqWVwxTlMWgX-sN8IJguvlUcY0yOvmI8JuQ/edit#gid=0)
   -[City, place names, and abbreviations with address systems](https://docs.google.com/spreadsheets/d/1Dc77HLVn9YXgY1JkcqqaMh1Tm0cemwXxFfyHb7dP0Cs/edit#gid=0)
   - [Zip Codes In Address Quadrants](https://docs.google.com/spreadsheets/d/1HX47abPQ24LqB8iUHu6HTSmTnbU1YN9WvxO6BDsHCLg/edit#gid=0)

#### 
Create a copy of `Soe.Common/App.sample.config` as `App.config` and fill in the